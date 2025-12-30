# Plotto Spine Code

## 0. 개요

본 문서는 로봇 드로잉 시스템 **Plotto**의 `Spine.js` 파일을 설명합니다.

Plotto 로봇 팔 코드의 구성 요소와 작동 방식을 다루며, 해당 코드는 2자유도(2-DOF) 로봇 팔을 제어하여 <br>SVG로 정의된 경로를 따라 펜으로 그림을 그리는 기능을 제공합니다. 

코드의 주요 상수, 클래스 속성, 함수, 그리고 전체적인 동작 흐름을 단계적으로 살펴보겠습니다.

---

## 1. 상수 정의

<details>
<summary><b>자세히 보기</b></summary>
<div markdown="1">

코드 상단에는 로봇 팔의 물리적인 치수와 초기 상태를 나타내는 상수들이 정의되어 있습니다.

- **`TOP_JOINT`**

  로봇 팔 상부 관절의 이미지 좌표입니다.

  ```javascript
  const TOP_JOINT_X = 220;
  const TOP_JOINT_Y = 547;
  ```

- **`UPPER_JOINT_BASE`**

  로봇 팔 상부 암(upper arm)이 기준(base)에 부착된 지점의 이미지 좌표입니다. 상부 암의 시작점이라고 볼 수 있습니다.

  ```javascript
  const UPPER_JOINT_BASE_X = 747;
  const UPPER_JOINT_BASE_Y = 226;
  ```

- **`UPPER_JOINT_ELBOW`**

  전완의 시작점(팔꿈치)의 이미지 좌표입니다. 이상적으로는 UPPER_JOINT_ELBOW와 동일한 위치여야 하지만, 측정 오차로 약간 차이가 있을 수 있습니다.

  ```javascript
  const UPPER_JOINT_ELBOW_X = 195;
  const UPPER_JOINT_ELBOW_Y = 383;
  ```

- **`FORE_JOINT_ELBOW`**

  전완의 시작점(팔꿈치)의 이미지 좌표입니다. 이상적으로는 UPPER_JOINT_ELBOW와 동일한 위치여야 하지만, 측정 오차로 약간 차이가 있을 수 있습니다.

  ```javascript
  const FORE_JOINT_ELBOW_X = 195;
  const FORE_JOINT_ELBOW_Y = 385;
  ```

- **`FORE_PEN`**

  로봇 팔 끝에 부착된 펜(Pen) 끝점의 이미지 좌표입니다. 전완의 끝점(펜이 위치한 지점)을 나타냅니다.

  ```javascript
  const FORE_PEN_X = 778;
  const FORE_PEN_Y = 612;
  ```

- **`imageScale`**

  이미지 좌표를 실제 로봇의 길이 단위로 변환하기 위한 스케일 계수입니다.

    예) `const imageScale = 0.5;` : 이미지 길이를 절반 스케일 후 실제 길이로 사용합니다.

> 이 값들은 로봇 팔의 기구학적 특성을 설정하고, 이미지 또는 설계도에서 측정된 좌표를 사용하여 로봇 팔의 길이와 각도를 계산하는 데 활용됩니다. 

</div>
</details>

---

## 2. 클래스 정의

**2.1. 필드(변수)**

모든 변수는 getter / setter가 정의되어 있습니다.

### #baseX, #baseY

로봇팔 기준 좌표입니다.<br>
joint1의 모터 부분이 위치하는 좌표를 나타냅니다.

### #link1, #link2

로봇 팔의 두 관절 사이 길이를 나타냅니다.<br> `#link1`은 상부 팔(`joint1 ~ joint2`)의 길이, `#link2`는 하부 팔(`joint2 ~ pen`)의 길이입니다. <br>
>이 값들은 initLinkGeometry()함수에서 계산됩니다.

### #upperRestAngle, #foreRestAngle

로봇팔이 기준 자세시 이미지 각도를 라디안 값으로 변환한 값 입니다.<br>
`upperRestAngle`은 상부 팔의 이미지 각도이고, `foreRestAngle`은 하부 팔의 이미지 각도 입니다.
>두 각도는 순 / 역 기구학 계산에 보정값으로 사용됩니다.

### #JOINT2_OFFSET

두번째 관절의 오프셋 각도(offset)입니다. 이 값은 로봇의 각도 기준과 맞추기 위한 offset으로, <br>로봇팔이 ㄷ자 모양일 때, joint2가 0도이기를 보장하는 offset 입니다. 

>예) 로봇 joint2 엔코더가 0일 때, 실제 로봇팔이 143도를 이루고 있다면<br> `JOINT2_OFFSET = 143`으로 설정하여 기구학 계산시 보정합니다.

### #minEncoderJoint1, #maxEncoderJoint1, #minEncoderJoint2, #maxEncoderJoint2

로봇팔 관절의 각도 한계(제약)을 나타냅니다. 로봇팔의 물리적 제한이나 안전 범위를 설정한 값으로, <br>각 관절이 움직일 수 있는 최소/최대 각도를 의미합니다.

### #STEP_DEG

엔코더 스텝당 각도를 나타냅니다. 즉, 관절을 한 스텝 움직였을 때 몇 도가 회전되는지 정의합니다.
>기본 정의 값 `0.0109...`는 `11.25 % 16 % 64`로 계산된 값입니다.

### #MAX_STEPS_PT

한 명령에 허용되는 최대 스텝수 입니다. 모든 motionJson에서의 명령은 `MAX_STEPS_PT`를 넘을 수 없습니다.

### #MAX_DELTA_DEG

두 점 사이 최대 허용 각도 변화량 입니다. `#STEP_DEG \* #MAX_STEPS_PT`를 곱하여 계산되며, 기본적으로 0.07도 정도가 됩니다.

### #SVG_BOX_SIZE

SVG 경로를 로봇 좌표에 매핑할 때의 정규화 박스 크기 입니다. 기본 250으로 매핑되어 있으며, <br>로봇팔이 `(0,0) ~ (250,250)` 박스 안에 있는 정보를 그릴 수 있어야 합니다. 
>로봇이 그릴 그림의 최대 크기를 정의한다고 볼 수 있습니다.

### #svgPathPoints

SVG 경로로부터 추출한 점 좌표 리스트 입니다. 이 리스트에는 `{x,y,pen}`의 형태로 객체들이 순서대로 들어 있으며, 이 경로를 통해 motionJson 생성을 진행합니다.

### #motionJson

로봇 팔이 경로를 따라 움직이기 위해 수행해야 할 세부 명령 목록 입니다.<br>
각 명령은 `{d1,d2,pen}`의 형태로 저장되며, d1, d2는 다음 목적지로 가기 위해 움직여야 할 step 정수 값을 나타냅니다.<br>
또한 pen은 해당 지점에서의 pen의 상태(0 = 들어올림, 1 = 내려놓음)입니다. 
>motionJson은 buildMotionJsonFromSvg()에서 생성됩니다.

### #plot

motionJson으로 생성된 1바이트 배열로, d1,d2,pen의 값에 따라 1바이트로 압축하여 표현한 배열입니다. plot의 표현 방식에 대해선 [Plotto_Path]를 참고해주세요

### #jsonBuilt

boolean 값으로, 현 svg에 대해 motionJson이 생성된 적이 있는지에 대한 변수입니다.<br> SVG 경로를 처리하여 `motionJson`를 만들면 `true`로 설정되며, `configure()`으로 설정이 변경되면 `false`로 리셋됩니다. 
>이 변수는 동일한 경로에 대해 motionJson 중복 생성을 방지하는데에 사용됩니다.

### constructor()

new Plotto()로 객체를 생성하면 호출되는 생성자입니다.<br>
`$("encoder.joint_1").d  = 0, $("encoder.joint_2").d  = 0`와 같은 엔코더 값 초기화, `$('pen').d = 0`로 초기값을 설정합니다.<br> 필드에 있는 변수들을 한번에 변경할 시 `configure()` 함수를 사용합니다.

### configure()

필드에 있는 모든 변수를 한번에 효율적으로 설정하는 함수입니다.
매개변수로 여러 옵션을 객체 형태로 받으며, 각 옵션은 다음과 같습니다.

1. **option**

    | 항목             | 설명                                                    | 기본값 / 비고                                            |
    | ---------------- | ------------------------------------------------------- | -------------------------------------------------------- |
    | `baseX`, `baseY` | 로봇 팔 베이스(Joint 1)의 기준 좌표를 설정합니다.       | `(0, 0)`                                                 |
    | `link1Length`    | 상부 암(link1)의 길이를 수동으로 지정합니다.            | 미지정 시 `initLinkGeometry()`에서 이미지 기반 자동 계산 |
    | `link2Length`    | 전완(link2)의 길이를 수동으로 지정합니다.               | 미지정 시 `initLinkGeometry()`에서 이미지 기반 자동 계산 |
    | `upperRestAngle` | 상부 암의 기준 자세 각도를 설정합니다. (라디안)         | 미지정 시 이미지 기반 자동 계산                          |
    | `foreRestAngle`  | 전완의 기준 자세 각도를 설정합니다. (라디안)            | 미지정 시 이미지 기반 자동 계산                          |
    | `JOINT2_OFFSET`  | 팔꿈치(Joint 2) 관절의 기계적 오프셋 각도를 설정합니다. | `143°`                                                   |
    | `SVG_BOX_SIZE`   | SVG 경로 정규화에 사용하는 기준 박스 크기입니다.        | `250`                                                    |
    | `STEP_DEG`       | 엔코더 1스텝당 회전 각도를 설정합니다.                  | 변경 시 `MAX_DELTA_DEG` 자동 재계산                      |
    | `MAX_STEPS_PT`   | 포인트 간 허용되는 최대 엔코더 스텝 수입니다.           | 변경 시 `MAX_DELTA_DEG` 자동 재계산                      |
    | `minJoint1`      | Joint 1(상부 암)의 최소 각도 제한                       | 사용자 설정                                              |
    | `maxJoint1`      | Joint 1(상부 암)의 최대 각도 제한                       | 사용자 설정                                              |
    | `minJoint2`      | Joint 2(전완)의 최소 각도 제한                          | 사용자 설정                                              |
    | `maxJoint2`      | Joint 2(전완)의 최대 각도 제한                          | 사용자 설정                                              |

**내부 동작 순서**

1. **기구학적 파라미터 설정**

    - 인자에 따라 `#baseX, #baseY, #link1, #link2,upperRestAngle, foreRestAngle, JOINT2_OFFSET` 값을 설정합니다.<br> 전달되지 않은 값은 이전 설정이나 기본값을 유지합니다.

2. **SVG / 양자화 파라미터 설정**
    - `SVG_BOX_SIZE, STEP_DEG, MAX_STEPS_PT` 값을 갱신합니다. 이때 STEP_DEG나 MAX_STEPS_PT가 변경되면 <br>내부적으로 `#MAX_DELTA_DEG` (최대 각도 변화량)도 새로운 값으로 업데이트됩니다.

3. **관절 제한 설정**
    - 만약 새로운 관절 각도 제한 값들이 주어지면 해당 값을 반영합니다.

4. **이전 경로 데이터 초기화**
    - 설정이 변경되었으므로, `#jsonBuilt`를 `false`로 하고, `#motionJson`과 `#plot` 배열을 빈 배열로 초기화합니다.
    - 또한 `initLinkGeometry()`를 호출하여, 현재 이미지 정보 상 `#link1, #link2, #upperRestAngle, #foreRestAngle`을 계산하여 <br> 필드에 설정합니다.

### fkPenXY_deg(j1Deg, j2Deg)

이 함수는 관절 각도(j1Deg, j2Deg)를 받아 펜 끝 좌표(x3,y3)를 계산해 줍니다.

**실행 동작**

1. **각도 변환** 
    - 우선 도 단위인 j1Deg를 라디안에 맞게 변환하며, 부호를 변환합니다.
      >로봇 좌표게(시계 -, 반시계 +)와 반대이기 때문입니다.
    - 변환된 값을 `theta1에` 저장합니다.

    - 이후 theta1에 upperRestAngle을 더한 각도를 theta1_ft에 저장합니다.<br> 이는 이미지 상의 로봇팔 각도를 더한 실제 관절 각도입니다.

    - `j2Deg + this.JOINT2_OFFSET`을 더한 실제 각도 값을 라디안으로 변환하고 부호를 뒤집습니다. <br>이를 `theta2`에 저장합니다.

2. **팔꿈치 좌표(x2,y2) 계산**  
    - 다음으로 좌표 계산을 진행합니다. 정기구학 공식과 동일합니다.

      ```javascript
      x2 = baseX + link1 * cos(theta1_fk);
      y2 = baseY + link1 * sin(theta1_fk);
      ```

    - `(baseX, baseY)`는 로봇 joint1 모터의 위치, link1은 상부 암 길이입니다.

3. **펜 끝 좌표(x3,y3) 계산**
    - 팔꿈치에서부터 theta2만큼 더 회전하므로, 팔꿈치에서의 절대 각도는 `theta1_ft + theta2`가 됩니다.

      ```javascript
      x3 = x2 + link2 * cos(theta1_fk + theta2);
      y3 = y2 + link2 * sin(theta1_fk + theta2);
      ```

    - 이 방향으로 link2만큼 더 나아간 지점이 펜 끝 좌표 입니다. <br>결과로 `{x : x3, y : y3}`를 반환합니다.

### inverseKinematics2DOF(targetX, targetY, prevJ1Deg, prevJ2Deg)

이 함수는 목표 펜 좌표(`targetX, targetY`)를 주면, 해당 지점에 펜을 위치시키기 위한 두 관절 각도(`joint1, joint2`)를 계산합니다. <br>2DOF 평면 로봇 팔 표준 역기구학 공식을 구현하고 있으며, 기존 각도에 가까운 각도를 반환합니다.

**실행 동작**

1. **목표 점까지 벡터 계산 및 작업 공간 체크**
    - 목표점까지 상대 좌표로 거리(d)를 계산하고, `| L1 - L2 | (최소 거리) ~ |L1 + L2| (최대 거리)` 안에 있는지 검사합니다.

2. **역 기구학 각도 계산**
    - 목표점이 도달 가능 하다면, 삼각법을 이용해 팔꿈치 관절 각도(theta2)를 구합니다.

      ```javascript
      let cos2 = (d * d - L1 * L1 - L2 * L2) / (2 * L1 * L2); // 삼각법으로 theta2 구하기

      const theta2Abs = Math.acos(cos2);
      const theta2List = [theta2Abs, -theta2Abs]; // theta2 후보(theta2는 안으로 굽힌 팔, 바깥으로 굽힌 팔 두가지임.)
      ```

    - 구한 팔꿈치 각도는 절대값으로 두가지 경우가 있는데, 팔꿈치가 안쪽으로 굽힌 경우와, 바깥쪽으로 굽힌 경우입니다.

3. **각 후보에 대해 theta1 구하기**

    - 역기구학을 통해 어깨관절의 각도 theta1를 얻습니다.

      ```javascript
      k1 = L1 + L2 * cos(theta2_fk);
      k2 = L2 * sin(theta2_fk);
      ```

      - 이 값들은 역기구학 공식에서 중간 단계로, 두 링크에 의해 형성된 삼각형에서 어깨 관절과 목표점 사이 각도를 구하는 데 사용하는 변수입니다.

      ```javascript
      const theta1_fk = Math.atan2(dy, dx) - Math.atan2(k2, k1);
      ```

      - theta2에 대한 절대 각도 theta1_fk를 구하고, offset 및 이미지 각도를 제외한<br> 기준 자세 기준(`ㄷ 자세 시 joint1 : 0, joint2 : 0도`) 각도 theta1, theta2를 구합니다.


  4. **해 결정**
  
     - `theta1, theta2`에 대해 최대/최소 각도 범위와 비교하여, 제한을 벗어나면 그 해는 사용 불가로 간주합니다.
        > (aVaild 또는 bVaild = false)

      - 만약 둘 다 사용 가능하다면, 인자로 받은 prevJ1Deg와 prevJ2Deg를 이용해 더 가까운 각도를 출력합니다.

### buildFromSvgText(svgText, opts = {})

SVG 경로 문자열을 받아 일련의 처리를 거처 로봇팔의 경로 데이터(`#motionJson`, `#plot`)를 만듭니다.

1. **매개변수**

    | 매개변수  | 타입     | 설명                                                                        | 기본값 / 비고 |
    | --------- | -------- | --------------------------------------------------------------------------- | ------------- |
    | `svgText` | `string` | SVG 파일의 전체 텍스트 내용입니다. <br>파싱되어 경로(path) 데이터로 변환됩니다. | 필수          |
    | `opts`    | `object` | SVG → 로봇 경로 변환 과정에서 사용되는 옵션 객체입니다.                     | 선택          |


2. **opts 세부 옵션**

    | 옵션명        | 타입      | 설명                                                                    | 기본값 / 비고        |
    | ------------- | --------- | ----------------------------------------------------------------------- | -------------------- |
    | `k`           | `number`  | 정규화된 SVG 박스를 로봇 좌표계로 매핑할 때 적용되는 스케일 계수입니다. | `1.0`                |
    | `flipY`       | `boolean` | SVG 좌표계의 Y축을 상하 반전할지 여부를 설정합니다.                     | `false`              |
    | `maxDeltaDeg` | `number`  | 포인트 간 허용되는 최대 관절 각도 변화량(도 단위)입니다.                | `this.MAX_DELTA_DEG` |


3. **실행 동작**

    1. **svg 경로를 통해 초기 점 배열 추출**
        - 매개변수 svgText를 `extractPathPointsFromSvg()`를 통해 점 배열을 추출하여, rawPts 배열에 저장합니다. 
        - 반환된 rawPts는 {x,y,pen} 객체들의 배열로, svg 경로를 따라 샘플링 된 점을 담고 있습니다.

    2. **좌표 정규화**
        - rawPts 배열은 원본 SVG 좌표계를 따르는 점 배열인데, 이를 (0,0) ~ (SVG_BOX_SIZE,SVG_BOX_SIZE) 범위에 매핑합니다. 
        - 이때, `SVG_BOX_SIZE x SVG_BOX_SIZE` 크기의 박스에 최대한 가득 차게 확대/축소하고 위치를 맞춥니다. 
          > 이렇게 정규화한 좌표를 ptsBox에 저장합니다.

    3. **로봇 좌표계로 매핑**
        - ptsBox는 (0,0) ~ (SVG_BOX_SIZE,SVG_BOX_SIZE)로 정규화되어 있는데, `mapBoxToRobotTargets()` 함수를 통해 <br>시작을 (`0,0`)이 아닌 (`baseX, baseY`)부터 시작하도록 평행이동합니다. 
          > 이 좌표를 `fitted` 배열에 저장합니다.

    4. **각도 변화 기반 리샘플링**

        - 로봇팔의 좌표 -> 좌표의 운동 각동 변화가 `#MAX_DELTA_DEG`보다 낮게 리샘플링 하는 작업입니다. 
        - 이 함수를 통해 fitted 배열에 있는 좌표가 더 미세하게 분할되며, 분할된 배열이 fitted에 다시 저장됩니다.

    5. **상태 저장**
        - fitted 배열을 `plotto.svgPathPoints`에 저장하고, `this.jsonBuilt = false`로 설정하여, <br>아직 이 새로운 경로에 대한 motionJson이 생성되지 않았음을 표시합니다.

    6. **motionJson 생성**
        - 마지막으로 `buildMotionJsonFromSvg()` 메서드를 호출하여, `svgPathPoints`를 기반으로 로봇 팔의 세부 동작 명령 목록을 생성합니다. 
        - `motionJson`이 완성되면, 내부에서 `plotEncode()`를 사용해 이 명령들을 이진 포맷으로 압축하여 `this.plot` 속성에 저장합니다.

### buildMotionJsonFromSvg()

`svgPathPoint`를 입력으로 받아, 로봇 팔 각 관절에 대한 세부 움직임 명령 리스트 motionJson을 생성합니다. <br>결과적으로 로봇팔이 처음 위치에서 시작하여 경로의 모든 점을 방문하고, 펜을 올리거나 내리는 동작까지 포함한 명령이 만들어집니다.

이때 모든 명령은 plotto에서 정의된 `MAX_STEPS_PT`를 넘지 않는 명령으로 변환합니다.

**실행 동작**

1. **초기 설정 및 유효성 체크**

    - 함수가 호출되면 `this.jsonBulit`를 확인하여, plotto 객체에서 motionJson이 생성되었는지 확인합니다. 생성 이력이 있다면 다시 만들지 않고 종료합니다.

    - 이후 plotto motionJson 리스트를 초기화하고, `curStepJ1`, `curStepJ2`를 0으로 초기화합니다. 
      > `curStepJ1`, `curStepJ2`는 현재의 관절 위치를 추적하는 변수입니다.

    - 또한 j1 ~ j2의 각도 최대/최소 스탭을 나타내는 변수도 스탭 단위로 각도 제한을 저장해둡니다.

    **cf. 보조 함수 moveToTarget(targetJ1, targetJ2, penState)**

    - 이 내부 함수는 현재 관절 위치에서 목표 관절 위치(targetJ1, targetJ2)까지 펜 상태 penstate로 이동하는데 필요한 d1,d2 명령을 motionJson에 추가합니다.

      ```javascript
      totalDiff1 = targetJ1 - curStepJ1,
      totalDiff2 = targetJ2 - curStepJ2,
      maxDiff = max(|totalDiff1|, |totalDiff2|)
      ```

    - 위 식에서 도출된 `totalDiff1`, `totalDiff2`, `maxDiff`를 통해, <br>만약 `maxDiff`가 0이면 펜 상태가 바뀌지 않으면 motionJson에 추가하지 않고, pen 상태가 바뀌는 경우만 motionJson에 추가합니다.

      ```javascript
      totalDiff1 = targetJ1 - curStepJ1,
      totalDiff2 = targetJ2 - curStepJ2,
      maxDiff = max(|totalDiff1|, |totalDiff2|)
      ```

    - maxDiff가 0이 아니라면, 실제 움직임이 필요한 것이므로, 큰 움직임을 한번에 하지 않고 MAX_STEPS_PT 이하의 작은 단계로 쪼개어 여러 움직임으로 추가합니다.

`rem1 = totalDiff1, rem2 = totalDiff2`으로 남은 이동 스텝을 저장하고, 반복문을 통해서 MAX_STEPS_PT까지 자릅니다. 이후 `$('pen').d = penState;`로 현재 펜 상태를 지정하고, 반복문 안에서는 펜 상태를 바꾸지 않으면서, rem1과 rem2가 0이 될때까지 반복합니다. 이 moveToTarget 함수를 통해 모든 d1, d2가 MAX_STEPS_PT 이하로 이루어집니다.

2. **홈 위치 -> 첫 번째 경로 점 이동**

    로봇팔이 처음에는 홈 위치(Joint1 : 0도, Joint2 : 0도)에서 시작한다 가정하고, 가장 처음으로 진행하는 일은 svgPathPoints[0]을 가져와서, inverseKinematics2DOF()함수를 호출하는 일 입니다.
    `inverseKinematics2DOF()`시, 처음 점에서 시작하므로, `prevJ1 = 0`, `prevJ2 = 0`으로 역기구학 계산을 진행합니다. 이후 얻은 각도 값을 `firstIk`에 반환하여, `firstIK`를 STEP 단위로 변환 후, penState = 0(시작할때 이므로)로 `moveToTarget()` 함수를 호출합니다.

이 호출로 인해 홈 위치에서 첫 점의 스탭까지의 명령이 plotto.motionJson에 추가됩니다. 이후 계산한 각도를 prevJ1Deg, prevJ2Deg에 저장합니다.

3. **경로를 따라 점 이동**

    - svgPathPoint의 모든 점을 차례대로 순회하며 처리합니다.
    - `for (let idx = 0; idx < totalPoints; idx++)` 반복문을 통해 순회합니다.
    - svgPathPoint에서 좌표를 얻어, `inverseKinematics2DOF() -> moveToTarget()` 를 반복합니다. 
    - `curStepJ1`, `curStepJ2`, `prevJ1Deg`, `prevJ2Deg`를 업데이트 합니다.

4. **마무리**

    - 루프가 끝난 후, prevPen !==0(펜이 내려진 상태)라면 펜을 올리는 명령을 추가합니다.<br>`this.motionJson.push({ d1: 0, d2: 0, pen: 0 })`
    - 이후 `this.plot = plotEncode(this.motionJson);`를 통해 motionJson을 plot에 저장합니다(1 byte 형태)

### initLinkGeometry()

로봇 팔 이미지에 정의된 기준 좌표를 이용해 상부 팔(link1)과 하부 팔(link2)의
길이와 기준 자세 각도(rest angle)를 계산하는 초기화 함수입니다.

> 계산된 값들은 이후 정·역기구학 계산 시 이미지 기준과 실제 관절 각도 간의 보정값으로 사용됩니다.

**실행 동작**

1. **상부 팔 길이 구하기**
    - `UPPER_JOINT_BASE`와 `UPPER_JOINT_ELBOW` 좌표 간의 거리를 계산하여 link1 길이로 설정합니다. 이 때, scale을 적용합니다.

2. **상부 팔 이미지 각도 구하기**
    - 두 점을 연결하는 선의 방향을 atan2로 계산하여 `upperRestAngle`로 저장합니다.

3. **하부 팔 길이 구하기**
    - `FORE_JOINT_ELBOW`와 `FORE_PEN` 좌표 간의 거리를 계산하여 link2 길이로 설정합니다.이때 scale을 적용합니다.
4. **하부 팔 이미지 각도 구하기**
    - 두 점을 연결하는 선의 방향을 atan2로 계산하여 `foreRestAngle`로 저장합니다.

## 3. 주요 함수

### normalizeAngle(angle)

주어진 각도를 –180° ~ 180° 범위로 정규화하는 유틸리티 함수입니다.

**실행 동작**

- 입력된 각도가 180°를 초과하면 360°를 반복적으로 빼서 범위 안으로 맞춥니다.
-  입력된 각도가 -180°보다 작으면 360°를 반복적으로 더해 범위 안으로 맞춥니다.
-  결과적으로 모든 각도를 동일한 기준 범위로 변환하여 각도 비교나 보간 시 발생할 수 있는 불연속 문제를 방지합니다.


### extractPathPointsFromSvg(svgText, opts = {})

SVG 이미지 소스 (svgText)를 입력받은 뒤, 안에 포함된 모든 도형(graphic element)들의 경로를 따라<br> 일정 간격의 점들을 추출하고, 이를 좌표 리스트로 반환하는 함수입니다. 
  > 자세한 내용은 [Parsing](Parsing#4-파싱-관련-함수-spinejs에서-정의됨) 문서의 `'4. 파싱 관련 함수 (spine.js에서 정의됨)'`를 참고하세요.

### normalizeToBox(points)

normalizeToBox 함수는 points의 모든 점을 `0 ~ SVG_BOX_SIZE` 범위에 매핑합니다. <br>즉 그림을 `SVG_BOX_SIZE * SVG_BOX_SIZE` 크기의 박스에 최대한 꽉 차게 축소/확대하고 위치를 맞춥니다.

**실행 동작**

1. **최대 최소 값 찾기**
    - points의 점을 모두 순회하며 `minX, maxX, minY, maxY`를 구합니다.

2. **원본 경로의 폭과 높이 계산**
   - `w = maxX - minX , h = maxY - minY`와 같은 식으로 원본 points의 폭과 높이를 계산합니다.

3. **정규화 스케일 계산**
    - 경로가 SVG_BOX_SIZE에 들어오도록 더 큰 길이를 기준으로 스케일 계수 s를 계산합니다.
`s = SVG_BOX_SIZE / max(w, h)`

4. **중앙 정렬을 위한 오프셋 계산**
    - 스케일 적용 후, 남는 여백을 양쪽에 동일하게 분배하기 위해 경로가 박스의 중앙에 위치하게 하는 오프셋을 계산합니다.

      ```javascript
      const offX = (plotto.SVG_BOX_SIZE - newW) / 2;
      const offY = (plotto.SVG_BOX_SIZE - newH) / 2;
      ```

5. **좌표 변환**
- 모든 점에 대해 다음과 같은 변환을 적용합니다.

    (1) **원점 이동**: (p.x - minX, p.y - minY)

    (2) **스케일 적용** : 곱하기 s

    (3) **오프셋 적용** : + offX / offY

  이때, pen 상태는 유지합니다. <br>좌표 변환 이후, 출력좌표는 항상 `0 ~ SVG_BOX_SIZE` 범위 내에 위치합니다.

### mapBoxToRobotTargets(points, k = 1.0, flipY = false)

정규화된 points 기준(normalizeToBox를 거친 points 배열 기준) 로봇 작업 좌표계로 변환하는 함수입니다. <br>
SVG 경로를 로봇 펜이 따라갈 절대 위치 좌표로 매핑합니다.

**실행 동작**

1. **로봇 기준점 계산**
    - `const home = plotto.fkPenXY_deg(0, 0);`으로 joint1, joint2가 각각 0도일 때 <br>펜 끝 위치를 home으로 사용합니다. 
    - 이후 모든 SVG 좌표는 이 기준점에 상대적으로 배치됩니다.

2. **SVG 좌표 추출 및 반전 처리**
    - `filpY === true`일 경우 로봇 좌표계 차이를 보정하기 위해 y축을 반전하며,<br> `u = p.x, v = p.y`로 좌표를 추출합니다.

3. **로봇 좌표계로 변환**
    - 정규화된 박스 좌표에 스케일 변수 `k`(기본값 1)를 적용한 뒤, 기준점 home을 더하여 <br>실제 로봇 좌표계로 변환합니다. 이때 pen의 상태는 유지합니다.

      ```javascript
      x = home.x + u * k;
      y = home.y + v * k;
      ```

    - 이후 변환된 배열을 반환합니다.

### resamplePathByAngle(points, maxDeltaDeg = plotto.MAX_DELTA_DEG)

`resamplePathByAngle` 함수는 연속된 두 점 사이의 관절 각도 변화가 `maxDeltaDeg`를 넘지 않도록 중간 점을 삽입하는 함수입니다.

**실행 동작**

1. **초기화 및 첫 점 추가**
    - 결과 리스트 `result`를 생성하고, 첫 점은 그대로 추가합니다. 또한, 첫 점의 역기구학 해도 미리 보관합니다. 
    - 이후 각 인접한 점 쌍`(prevPoint, currPoint)`에 대해 두 점의 역기구학 결과 각도를 구한 뒤, 각각 변화량을 확인합니다.
2. **중간 점 삽입**
    - 두 관절의 각도 변화가 `maxDeltaDeg` 이하라면 그대로 두고, 아니라면 중간값`mid`을 삽입합니다.
    - 중간 점의 pen 상태는 현재 세그먼트의 끝 점과 동일하게 설정합니다.
3. **재귀 분할**
    - `mid`에 대해 IK를 계산하고, `prevPoint -> mid`와 `mid -> currPoint`에 대해 두 구간에 재귀적으로 같은 과정을 적용합니다.
    - 재귀를 통해 분할이 완료되면 `PrevPoint`에서 `currPoint`에 이르는 작은 세그먼트 점이 생성됩니다.
4. **결과 반환**
    - 각 세그먼트의 점을 `result`에 추가 후, 최종적으로 result를 반환합니다.

---

### 2.5. 움직임 명령 압축 및 인코딩: plotEncode / plotDecode

### 작동 흐름

1. **encodeNibble(d) / decodeNibble(n)**

   - 생성된 `motionJson`을 하드웨어로 전송하기 위해
     이진 데이터로 압축합니다.

   - Plotto 코드에서는 두 관절의 변화량, 즉 Δ 명령들과 펜 업/다운 명령을 효율적으로 표현하기 위해 커스텀 인코딩을 사용합니다.
   - 이때 특수 바이트 값을 통해 타 명령들과 구분하면서도, 단 1byte 만으로 표현할 수 있습니다. (자세한 내용은 [Plotto Path](Plotto_Path) 문서를 참고하세요.)

   <details>
   <summary><b>참고 : 매핑 테이블</b></summary>
     
     | $\mathbf{d}$ 값 (10진수) | 4비트 이진수 (Nibble) | $\mathbf{d}$ 값 (10진수) | 4비트 이진수 (Nibble) |
     | :----------------------: | :-------------------: | :----------------------: | :-------------------: |
     |      $\mathbf{-7}$       |       $0b1001$        |       $\mathbf{0}$       |       $0b0000$        |
     |      $\mathbf{-6}$       |       $0b1010$        |       $\mathbf{1}$       |       $0b0001$        |
     |      $\mathbf{-5}$       |       $0b1011$        |       $\mathbf{2}$       |       $0b0010$        |
     |      $\mathbf{-4}$       |       $0b1100$        |       $\mathbf{3}$       |       $0b0011$        |
     |      $\mathbf{-3}$       |       $0b1101$        |       $\mathbf{4}$       |       $0b0100$        |
     |      $\mathbf{-2}$       |       $0b1110$        |       $\mathbf{5}$       |       $0b0101$        |
     |      $\mathbf{-1}$       |       $0b1111$        |       $\mathbf{6}$       |       $0b0110$        |
     |                          |                       |       $\mathbf{7}$       |       $0b0111$        |

   - Plotto_Path의 변환규칙에 의해, `0b1000`에 대한 엔트리가 없다는 점을 주의해야 합니다. `encodeNibble`에서 아예 생성하지 않으므로 `decodeNibble`에서도 기대하지 않습니다.
   </details>

   - **encodeNibble(d)** : -7 ~ 7 범위의 정수를 4비트 값(0x0~0xF)에 매핑합니다.
   - **decodeNibble(n)** : 4비트 값을 다시 -7~7 정수로 복원하는 매핑입니다.

2. **encodeDeltaByte(d1,d2) / decodeDeltaByte(byte)**

   - **encodeDeltaByte(d1,d2)**

     - 내부적으로 `encodeNibble`을 이용하여 상위 4비트는 d1을, 하위 4비트는 d2를 표현합니다.
     - 두 관절의 Δ스텝(d1, d2, 각각 -7~7 범위)을 받아 하나의 바이트 값으로 합칩니다.
     - 예: d1=3, d2=-1이라면 <br>`encodeNibble(3)=0b0011`, `encodeNibble(-1)=0b1111`이므로<br> 최종 값은 `0b00111111 (0x3F)`이 됩니다.

   - **decodeDeltaByte(byte)**
     - 4비트 값을 다시 -7~7 정수로 복원하는 매핑입니다.
     - 바이트를 받아 상위/하위 4비트를 각각 추출하고, `decodeNibble`을 통해 <br>정수 값으로 풀어낸 후 `{ d1: ..., d2: ... }` 객체를 반환합니다.

   > 이 두 함수는 **관절 및 펜 명령**을 압축/해제하는 기본 구성 요소입니다.

3. **plotEncode(motionJson)**

   - `motionJson` 배열을 입력으로 받아, 각 명령을 순차적으로 처리하면서 특수하게 인코딩된 바이트 배열을 생성합니다.

       <details>
       <summary><b>코드 보기</b></summary>

     ```javascript
     function plotEncode(motionJson) {
       const out = [];
       let prevPen = 0;
       for (let i = 0; i < motionJson.length; i++) {
         const cmd = motionJson[i];
         const pen = cmd.pen ? 1 : 0;
         if (pen !== prevPen) {
           out.push(pen === 1 ? 0x80 : 0x08);
           prevPen = pen;
         }
         out.push(encodeDeltaByte(cmd.d1, cmd.d2));
       }
       return out;
     }
     ```

     </details><br>

     **동작방식**

   1. 결과를 저장할 빈 배열 `out`을 생성하고,
      이전 펜 상태를 나타내는 `prevPen`을 `0`(pen up)으로 초기화합니다.

   2. `motionJson` 배열의 각 명령 `cmd`를 순차적으로 순회합니다.

   3. 현재 명령의 펜 상태를 숫자 값으로 정규화합니다.

      - `pen = cmd.pen ? 1 : 0`

   4. 현재 펜 상태(`pen`)와 이전 펜 상태(`prevPen`)를 비교하여
      펜 상태 변화가 있는지 확인합니다.

      4-1. 펜 상태가 변경되었다면, 상태에 따라 다음 명령 바이트를 추가합니다.

      - pen up → pen down : `0x80`
      - pen down → pen up : `0x08`

   5. 펜 상태 변경 명령을 기록한 후,
      `prevPen`을 현재 펜 상태로 갱신합니다.

   6. 두 관절의 Δ 이동량 `(d1, d2)`를
      `encodeDeltaByte(d1, d2)`를 통해 하나의 바이트로 인코딩하고
      결과를 `out` 배열에 추가합니다.

   7. 이 Δ 이동 바이트는 실제 이동이 없는 경우에도 항상 추가되며,
      `(d1, d2) = (0, 0)`일 경우 `0x00`이 기록됩니다.

   8. 모든 명령을 처리하면,
      `out` 배열에는 펜 상태 변화와 관절 이동이 순서대로 기록된
      바이트 시퀀스가 완성됩니다.

   9. 완성된 바이트 배열 `out`을 반환합니다.

4. **plotDecode(byteArray)**

   - `plotDecode`는 `plotEncode`의 역으로, 바이트 배열을 받아 다시 `{d1,d2,pen}` 명령 객체 리스트로 복원합니다.
   - 주로 디버깅이나 검증 용도로 쓰일 수 있습니다.

   <details>
   <summary><b>코드 보기</b></summary>

   ```javascript
   function plotDecode(byteArray) {
     if (!Array.isArray(byteArray)) {
       throw new Error("plotDecode: byteArray must be an array");
     }

     const out = [];
     let pen = 0;

     for (let i = 0; i < byteArray.length; i++) {
       const b = byteArray[i];

       if (b === 0x80) {
         pen = 1;
       } else if (b === 0x08) {
         pen = 0;
       } else {
         const { d1, d2 } = decodeDeltaByte(b);
         out.push({ d1, d2, pen });
       }
     }

     return out;
   }
   ```

   </details><br>

   **동작방식**

   1. **입력 검증**

      - `byteArray`가 배열인지 확인합니다. 그렇지 않으면 오류를 발생시킵니다.

   2. **초기화**

      - `out`: 결과 객체 배열
      - `pen`: 펜 상태 초기화 (0: 펜 업, 1: 펜 다운)

   3. **배열 순회**

      - `byteArray`의 각 바이트를 순차적으로 처리합니다.

   4. **펜 상태 처리**

      - `0x80`: 펜 다운 (pen = 1)
      - `0x08`: 펜 업 (pen = 0)

   5. **Δ 이동 명령 처리**

      - `0x80` 또는 `0x08` 외의 바이트는 Δ 이동 명령입니다.
      - `decodeDeltaByte`를 사용해 `(d1, d2)` 값을 복원하고, 현재 `pen` 상태와 함께 <>`{d1, d2, pen}` 객체를 `out` 배열에 추가합니다.

   6. **펜 상태만 변경될 경우**

      - `0x00`은 `d1 = 0`, `d2 = 0`, 현재 펜 상태로 복원됩니다.
      - 이 경우 제자리 이동 명령으로 해석됩니다.

   7. **결과 반환**
      - 최종적으로 `{d1, d2, pen}` 객체들의 배열을 반환합니다.

## 4. 객체 정의

**4.1. Plotto 객체 생성**

- Plotto 클래스의 인스턴스를 생성합니다.

  ```javascript
  const plotto = new Plotto();
  ```

**4.2. 로봇 팔 파라미터 설정**

- 로봇 팔의 기구학 모델 및 제어 해상도를 설정합니다.
  ```javascript
  plotto.configure({
    baseX: 0,
    baseY: 0,
    JOINT2_OFFSET: 143,
    STEP_DEG: plotto.STEP_DEG,
    MAX_STEPS_PT: plotto.MAX_STEPS_PT,
    SVG_BOX_SIZE: 250,
  });
  ```
  |       항목       |                설명                 |
  | :--------------: | :---------------------------------: |
  | `baseX`, `baseY` |       로봇 좌표계의 기준 원점       |
  | `JOINT2_OFFSET`  |      2번 관절의 기계적 오프셋       |
  |    `STEP_DEG`    |       모터 1스텝당 회전 각도        |
  |  `MAX_STEPS_PT`  | 한 포인트에서 허용되는 최대 스텝 수 |
  |  `SVG_BOX_SIZE`  | SVG 좌표를 정규화할 기준 박스 크기  |

**4.3. 대기 유틸리티 함수 정의**

  - 비동기 실행 환경에서 **시간 지연(wait)** 및 **무한 대기(wait_forever)** 를 제공하는 보조 유틸리티입니다.

    ```javascript
    let wait, wait_forever;

    async function setup(spine) {
      const wait = function (n) {
        return new Promise((r) => setTimeout(r, n));
      };

      const wait_forever = function () {
        return wait(0x7fffffff);
      };

      await wait(3000);
    }
    ```
   - 주로 프로그램 시작 시 안정화를 위한 지연이나, 실행 종료 후 대기 상태 유지 등에 사용될 수 있습니다.

**4.4. 각도 ↔ 스텝 변환 유틸리티**

- **관절 각도**와 **모터 스텝** 간 변환을 담당하는 보조 함수입니다.

  ```javascript
  function degToStep(deg) {
    return Math.round(deg / plotto.STEP_DEG);
  }

  function stepToDeg(step) {
    return step * plotto.STEP_DEG;
  }
  ```

- `degToStep(deg)`
  - 입력된 관절 각도(deg)를 모터 스텝 수로 변환합니다.
  - STEP_DEG는 모터 1스텝당 회전 각도를 의미합니다.
  - 반올림(Math.round)을 사용하여 가장 근접한 정수 스텝으로 변환합니다.
    > 역기구학 결과를 실제 모터 명령으로 변환할 때 사용됩니다.
- `stepToDeg(step)`
  - 모터 스텝 수를 실제 관절 각도로 환산합니다.

**4.5. 직렬화 인터페이스 및 루프**

- `RoboidModeler` 기본 함수이나 현재는 활용하지 않습니다.

  ```javascript
  function serialize() {
    return;
  }

  function deserialize() {}

  // put control code here, to run repeatedly
  function loop() {}
  ```

## 5. 결론

`Plotto`는 2-DOF 펜 로봇 팔을 위한 경로 생성 및 제어 명령 생성기입니다.

사용자는 SVG 형태로 그리려는 형상을 입력하고, 코드는 이를 로봇 팔의 작업 영역에 맞게 <br>스케일링 및 변환하여 연속된 펜 움직임 좌표 목록을 만듭니다.

이후 로봇 팔이 원활하게 움직일 수 있도록 해당 경로를 세분화하고, 각 구간에 대한 관절의 세부 스텝 명령을 생성합니다.

마지막으로 이 명령들을 효율적인 바이트 코드로 인코딩하여, 실제 제어 하드웨어로 쉽게 전달될 수 있도록 합니다.

각 구성 요소는 다음과 같은 역할을 담당합니다:

1. **기구학 계산 (FK & IK)**

   - **`로봇 팔 좌표` ↔ `관절 각도` 변환**을 담당하여 경로 점을 관절 명령으로 변환합니다.

2. **SVG 경로 처리**

   - 복잡한 SVG 도형도 **일련의 직선 점들로 분해**하여 따라갈 수 있게 합니다.

3. **경로 최적화 (resample)**

   - 관절의 물리적 제약을 고려해 경로를 부드럽고 안전하게 다듬습니다.

4. **모션 JSON 생성**

   - 시작부터 끝까지 펜의 움직임과 그림 그리기 동작을 모두 포함한 **스텝 명령 리스트**를 만듭니다.

5. **명령 인코딩**
   - 이 스텝 명령 리스트를 최소한의 데이터로 표현해 전송할 수 있게 합니다.

---

인계받는 개발자는 위 내용을 바탕으로 다음과 같이 개선할 수 있습니다.

- 로봇 팔의 물리적 파라미터를 조정하거나 다른 로봇에 적용할 경우<br> `configure()` 부분과 `kinematics` 부분을 조정할 수 있습니다.
- SVG 입력에 따라 로봇 움직임을 생성하는 로직을 이해하여 필요 시<br> 세분화 단계(`MAX_DELTA_DEG`)나 샘플링 밀도(`samplesPerPath`) 등을 튜닝할 수 있습니다.
- 또한 `motionJson`과 `plot` 결과를 이용해 실제 하드웨어 제어 코드와 연동하거나,<br> 시뮬레이션에서 움직임을 검증할 수 있습니다.

감사합니다.

**파이프라인**

![Image](https://github.com/user-attachments/assets/9f13e787-d523-4bd3-91fc-b0ceb89c5a49)

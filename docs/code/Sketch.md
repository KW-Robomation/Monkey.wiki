# Plotto Sketch Code

## 0. 개요

본 문서는 로봇 드로잉 시스템 **Plotto**의 `Sketch.js` 파일을 설명합니다.

sketch는 spine에서 해석된 svg 정보 **motionJson**을 바탕으로 화면 상에 그래픽으로 시뮬레이션합니다.

로봇팔은 두가지 회전 관절(joint 1, joint 2)을 가지고, 코드에서는 정기구학을 통해 주어진 관절 각도에서 펜 끝의 각도를 계산하고 대응하는 이미지를 회전/이동 시켜서 화면에 그립니다.

또한 펜 그리기 결과 궤적을 화면에 표시할 수 있으며, 수동 조작 모드(drawMode 0)과 자동 조작 모드(drawMode 1, 2, 3)를 지원합니다.

이 문서에서는 sketch의 주요 변수, 함수, 동작 흐름을 설명합니다.

## 1. 주요 변수

<details>
<summary><b>자세히 보기</b></summary>
<div markdown="1">

### drawMode

```javascript
let drawMode = 0;
```

로봇 시뮬레이터 동작 모드를 나타내는 변수입니다.

- 모드 0 : 수동 모드를 나타내며, dashboard를 통해 로봇 팔을 움직일 수 있습니다.
- 모드 1: 기본 재생 모드를 나타내며, `plotto.motionJson`에 저장된 동작 시퀀스를 한 프레임당 한번 실행합니다.
- 모드 2 : 가속 재생 모드를 나타내며, 프레임 하나에 가능한 많은 스텝을 처리합니다.
- 모드 3 : 결과 모드를 나타내며, 한번에 그리기 결과를 볼 수 있습니다.

### bakeOnce

```javascript
let bakedOnce = false;
```

전체 경로를 한번 그렸는지 여부를 나타내는 변수입니다.

한번에 그리는 함수 `bakeAllToTrailLayer`에서 중복 호출을 방지하거나,

이미 그린 경로를 또 그리는 것을 방지하기 위한 변수입니다.

### jsonIndex

```javascript
let jsonIndex = 0;
```

자동 모드 실행 시 사용되는 index 입니다.

`plotto.motionJson`의 현재 인덱스로, 로봇의 동작 명령을 순차적으로 따라갈 때 사용합니다.

`playJsonStep` 및 `playJsonStepAndBake` 함수가 이 값을 사용하며, 경로 시작 시 `0°`으로 초기화됩니다.

### JOINT2_OFFSET

```javascript
const JOINT2_OFFSET = 143;
```

기본 모양일 때(로봇팔이 ㄷ자 모양) `currentAngleJoint2`가 0도임을 보장하기 위해 정의한 offset 각도입니다.

### foreRestAngle / upperRestAngle

```javascript
let foreRestAngle = 0;
let upperRestAngle = 0;
```

forearm / upperarm의 이미지 상 팔꿈치 관절과 펜 끝 각도 변수입니다. 회전 각도 계산에 활용됩니다.

### baseX, baseY

```javascript
let baseX, baseY;
```

`initBasePosition()`에서 설정되며, 로봇팔의 첫번째 관절이 그려질 위치를 정합니다.

### link1Length, link2Length

```javascript
let link1Length, link2Length;
```

UpperArm, ForeArm의 실제 이미지 상 길이(px)를 저장하는 변수입니다.
`initLinkGeometry()`에서 계산되며, 실제 UpperArm과 ForeArm의 `(관절 - 관절) 길이 / (관절 - 펜) 길이`를 측정하여 저장하는 변수입니다.

### imgTop, imgUpper, imgFore

```javascript
let imgTop, imgUpper, imgFore;
```

로봇팔의 각 부분에 해당되는 p5 이미지 객체입니다.

`spine.images.get()` 호출을 통해 topPath, upperPath, forePath에 이미지 경로를 얻어, 그 이미지 경로를 활용해 p5 이미지를 로딩하여 각각 imgTop, imgUpper, imgFore에 저장합니다.

이후 `p.image(imgTop)`와 같은 형태로 이미지를 렌더링 할 수 있습니다.

### currentAngleJoint1, currentAngleJoint2

```javascript
currentAngleJoint1 = 0;
currentAngleJoint2 = 0;
```

**joint1, joint2의 현재 각도**를 나타내며, 로봇팔이 ㄷ자 모양일 때 두 값 모두 `0°`입니다.

- 시계방향 : (-) 값
- 반시계 방향 : (+) 값

### minJoint1, maxJoint1, minJoint2, maxJoint2

```javascript
let minJoint1 = 1e9;
let maxJoint1 = -1e9;
let minJoint2 = 1e9;
let maxJoint2 = -1e9;
```

시뮬레이션 중 기록한 joint1, joint2의 최대/최소 각도를 저장합니다.

### scale

```javascript
const scale = 0.7;
```

전체 캔버스 스케일 비율입니다.

주로 캔버스 크기를 조정하고, 로봇 그림을 화면에 알맞은 크기로 보이게 하기 위해 사용됩니다.

### moreHeight

```javascript
const moreHeight = 100;
```

추가 캔버스 높이 보정값입니다.

`canvasHeight` 계산 시 사용되어, 기본 `800\*scale` 높이에 100`px`을 추가합니다.

> 로봇 팔 하단에 여유 공간을 추가하여, 그림이 잘리는 현상을 방지합니다.

### J1_MIN(), J1_MAX(), J2_MIN(), J2_MAX()

```javascript
function J1_MIN() {
  return plotto.minJoint1;
}
function J1_MAX() {
  return plotto.maxJoint1;
}
function J2_MIN() {
  return plotto.minJoint2;
}
function J2_MAX() {
  return plotto.maxJoint2;
}
```

plotto에서 정의된 각 관절의 최대/최소 각도를 반환하는 함수입니다.

### isPlaying

```javascript
let isPlaying = false;
```

현 재생 상태를 나타내는 변수입니다.

> True는 자동, False는 수동입니다.

### trailLayer

```javascript
let trailLayer = null;
```

펜 궤적을 그리는 별도 그래픽 레이어입니다.

`p.createGraphics(canvasWidth, canvasHeight)`로 메인 캔버스와 동일 크기의

오프스크린 버퍼를 생성하여 사용합니다.

이 레이어에 펜이 이동한 자취를 축적해서 그려두고, 메인 화면에 overlay하는 방식으로 사용합니다.

> Q. 별도 레이어를 두는 이유?

→ 로봇팔 렌더링 시 기존 이미지를 지워야 하는데, 이때 매 프레임 배경을 지우더라도 기존 궤적을 보존한 채 지속적으로 표시하기 위함입니다.

### prevPenScreenX, prevPenScreenY

```javascript
let prevPenScreenX = null;
let prevPenScreenY = null;
```

펜의 이전 프레임 화면 좌표를 기록하는 변수입니다.
마지막으로 있던 펜 위치를 기록하여, 현 위치와 연결하는 선을 그리는데 사용합니다.
`prevPenState`와 함께 활용하여, 펜이 내려간 상태에서만 선을 그립니다.

### prevPenState

```javascript
let prevPenState = 0;
```

펜의 이전 상태를 저장합니다.

cf. _Line Sketch_

- 이전 프레임에서 펜이 내려간 상태(`prevPenState === 1`)였고,
- 현재도 내려간 상태(`$('pen').d === 1`)일 경우

  -> 두 점 사이 선을 그립니다.

### plotto 객체 관련 변수

시뮬레이션 상에 사용되는 plotto 객체를 간단히 다룹니다. 자세한 내용은 [Plotto Path](Plotto_Path) 문서를 참고하세요.

#### $('pen').d

```javascript
$("pen").d = 0;
```

펜의 현재 상태를 저장하는 변수입니다.

- 1 : Pen Down, **sketching 상태**
- 0 : Pen Up, **non-sketching 상태**

#### $("encoder.joint_1").d, ("encoder.joint_2").d

```javascript
$("encoder.joint_1").d;
$("encoder.joint_2").d;
```

`currentAngleJoint1`, `currentAngleJoint2`에 저장된 값을

**STEP** 단위의 정수로 변환하여 저장합니다.

#### plotto.motionJson

```javascript
plotto.motionJson;
```

`spine`에서 해석한 svg 바탕 로봇 동작을 저장하는 변수입니다.

> `motionJson`에서 정의한 동작 명령을 바탕으로 sketch에서 시뮬레이션 합니다.

</div>
</details>

## 2. 주요 함수

### 2.1. sketch() / openRobotPopup()

```javascript
// 시뮬레이터 UI 실행
function sketch() {
  openRobotPopup();

  new p5((p) => {
    p.setup = () => setupSimulator(p);
    p.draw = () => drawSimulator(p);
  }, "p5-canvas");
}
// 팝업 함수
function openRobotPopup() {
  const option = {
    title: "2DOF Robot Simulator",
    body: '<div id="p5-canvas"></div>',
    width: 1,
    height: 1,
    modal: true,
    actions: {},
  };
  w2custompopup.open(option);
}
```

`sketch()` 함수는 로봇 시뮬레이터 UI를 실행하고, `openRobotPopup()`은 시뮬레이터의 팝업 창을 표시합니다.

`openRobotPopup()` 함수를 호출하여 시뮬레이터를 띄울 팝업 창(모달 창)을 생성한 뒤, `new p5(...)`를 통해 인스턴스를 초기화합니다.

> p5 인스턴스 생성자에 콜백 함수를 넘겨서, `p.setup`과 `p.draw`를 코드의 `setupSimulator`와 `drawSimulator`로 연결하고, `"p5-canvas"`라는 DOM 요소를 캔버스로 사용하도록 지정하고 있습니다.

> `p.setup`은 실행 시 한 번, p.draw는 일정 간격에 따라 실행되는 함수입니다.

### 2.2. initLinkGeometry()

```javascript
function initLinkGeometry() {
  // upperarm 길이, 각도
  {
    const dx = (UPPER_JOINT_ELBOW_X - UPPER_JOINT_BASE_X) * imageScale;
    const dy = (UPPER_JOINT_ELBOW_Y - UPPER_JOINT_BASE_Y) * imageScale;
    link1Length = Math.hypot(dx, dy);

    const dxImg = UPPER_JOINT_ELBOW_X - UPPER_JOINT_BASE_X;
    const dyImg = UPPER_JOINT_ELBOW_Y - UPPER_JOINT_BASE_Y;
    upperRestAngle = Math.atan2(dyImg, dxImg);
  }

  // forearm 길이, 각도
  {
    const dx = (FORE_PEN_X - FORE_JOINT_ELBOW_X) * imageScale;
    const dy = (FORE_PEN_Y - FORE_JOINT_ELBOW_Y) * imageScale;
    link2Length = Math.hypot(dx, dy);

    const dxImg2 = FORE_PEN_X - FORE_JOINT_ELBOW_X;
    const dyImg2 = FORE_PEN_Y - FORE_JOINT_ELBOW_Y;
    foreRestAngle = Math.atan2(dyImg2, dxImg2);
  }
}
```

`initLinkGeometry()` 함수는 로봇 팔 링크의 기하 정보(길이와 기준 각도)를 계산하여 전역 변수에 설정합니다.

이 함수에서 계산된 `upperRestAngle`, `foreRestAngle`은 링크 회전 시 오프셋으로 활용되며,

`link1Length`, `link2Length`는 길이 계산시 활용됩니다.

### 2.3. initBasePosition()

```javascript
// 그리기 베이스 위치 계산
function initBasePosition() {
  baseX = 800;

  const topMargin = 80; // 화면 위에서 조금 내려온 위치

  if (imgTop) {
    const jointFromTop = TOP_JOINT_Y * imageScale;
    // 이미지의 위쪽에서 관절까지 거리만큼 내려오기
    baseY = topMargin + jointFromTop;
  } else {
    baseY = topMargin + 100;
  }
}
```

`initBasePosition()` 함수는 로봇 베이스 관절(joint1)의 화면 위치 (baseX, baseY)를 설정합니다.

계산되는 baseX, baseY는 `plotto.configure()`를 통해 `plotto.baseX`, `plotto.baseY`로 복사되며,

정 기구학 연산과 이미지 위치 결정에 사용됩니다.

> 이 위치는 로봇 팔 전체의 기준점이 됩니다.

### 2.4. startJsonPlayback(jsonData)

```javascript
function startJsonPlayback(jsonData) {
  if (jsonData) {
    plotto.motionJson = jsonData;
  }
  jsonIndex = 0;
  isPlaying = false;
  bakedOnce = false;

  // 로봇팔 자세 초기화
  currentAngleJoint1 = 0;
  currentAngleJoint2 = 0;
  // 펜 상태 초기화
  $("pen").d = 0;
  // 이전 프레임 정보 초기화
  prevPenScreenX = null;
  prevPenScreenY = null;
  prevPenState = 0;
  // 궤적 레이어 초기화
  if (trailLayer) {
    trailLayer.clear();
  }
}
```

`startJsonPlayback(jsonData)` 함수는 새로운 그림 그리기나 모션 재시작시 호출되며,

로봇팔 자동 실행을 하기 전 관련 변수를 초기화하는 역할을 합니다.

> 인수로 새로운 motion JSON 데이터를 받을 수도 있고, 없으면 기존 `plotto.motionJson`을 사용합니다.

**실행 동작**

1. **로봇팔 자세 초기화**

   `currentAngleJoint1`, `currentAngleJoint2`를 0으로 되돌립니다.

   이는 현 로봇팔 joint 0,0이 아닐 시 제한 각도를 넘을 수 있기 때문입니다.

2. **펜 상태 초기화**

   `$('pen').d = 0`으로 펜을 올린 상태로 만듭니다.

3. **이전 프레임 정보 초기화**

   `prevPenScreenX`, `prevPenScreenY`, `prevPenState` 모두 초기화합니다. (null 또는 0)

   펜 궤적 그리기용 이전 기록들을 지워주는 것입니다.

4. **궤적 레이어 초기화**

   `trailLayer.clear()`를 호출하여, 이전에 그려진 모든 펜 궤적를 지웁니다.

### 2.5. playJsonStep()

<details>
<summary><b>코드 보기</b></summary>

```javascript
function playJsonStep() {
  if (jsonIndex >= plotto.motionJson.length) {
    // 길이 넘지 않았는지 체크
    return;
  }

  const cmd = plotto.motionJson[jsonIndex]; //  cmd 가져오

  // d1, d2는 step 증분이니까 각도로 변환
  const deltaDeg1 = cmd.d1 * plotto.STEP_DEG;
  const deltaDeg2 = cmd.d2 * plotto.STEP_DEG;

  // 각도 적용
  currentAngleJoint1 += normalizeAngle(deltaDeg1);
  currentAngleJoint2 += normalizeAngle(deltaDeg2);

  // 관절 제한 클램프 (범위 넘어가면 자르기)
  currentAngleJoint1 = Math.max(
    J1_MIN(),
    Math.min(J1_MAX(), currentAngleJoint1)
  );
  currentAngleJoint2 = Math.max(
    J2_MIN(),
    Math.min(J2_MAX(), currentAngleJoint2)
  );

  // 펜 상태 반영
  $("pen").d = cmd.pen;

  // 엔코더 값도 같이 업데이트
  $("encoder.joint_1").d = degToStep(currentAngleJoint1);
  $("encoder.joint_2").d = degToStep(currentAngleJoint2);

  //각도 처리 후 index ++
  jsonIndex++;
}
```

</details><br>

`playJsonStep()` 함수는 자동 모드에서 한 스탭의 각도, 펜 상태를 갱신하는 역할을 합니다.

> 이 함수는 'drawMode 1'일 경우, 매 프레임마다 호출됩니다.

**실행 동작**

```
1. jsonIndex가 motionJson 길이를 넘지 않았는지 체크합니다.
2. 이후 현재 index에 해당되는 명령 객체 cmd를 가져옵니다.
3. 스텝 증분을 각도로 변환하여 현재 각도와 펜 상태를 갱신 후,
   엔코더 값($("encoder.joint_1").d, $("encoder.joint_2").d)을 업데이트합니다.
```

### 2.6. playJsonStepAndBake()

<details>
<summary><b>코드 보기</b></summary>

```javascript
function playJsonStepAndBake() {
  if (jsonIndex >= plotto.motionJson.length) return false;

  // 1) 한 스텝 진행 (기존 playJsonStep 내용)
  const cmd = plotto.motionJson[jsonIndex];

  const deltaDeg1 = cmd.d1 * plotto.STEP_DEG;
  const deltaDeg2 = cmd.d2 * plotto.STEP_DEG;

  currentAngleJoint1 += normalizeAngle(deltaDeg1);
  currentAngleJoint2 += normalizeAngle(deltaDeg2);

  currentAngleJoint1 = Math.max(
    J1_MIN(),
    Math.min(J1_MAX(), currentAngleJoint1)
  );
  currentAngleJoint2 = Math.max(
    J2_MIN(),
    Math.min(J2_MAX(), currentAngleJoint2)
  );

  $("pen").d = cmd.pen;
  $("encoder.joint_1").d = degToStep(currentAngleJoint1);
  $("encoder.joint_2").d = degToStep(currentAngleJoint2);

  jsonIndex++;

  // 2) “이 스텝의 결과”를 trailLayer에 적용하기
  if (!trailLayer) return true;

  const pos = plotto.fkPenXY_deg(currentAngleJoint1, currentAngleJoint2); // 전역 fk 사용
  const penScreenX = pos.x * scale;
  const penScreenY = pos.y * scale;

  if (
    prevPenScreenX !== null &&
    prevPenScreenY !== null &&
    prevPenState === 1 &&
    $("pen").d === 1
  ) {
    trailLayer.push();
    trailLayer.stroke(255, 0, 0);
    trailLayer.strokeWeight(2);
    trailLayer.noFill();
    trailLayer.line(prevPenScreenX, prevPenScreenY, penScreenX, penScreenY);
    trailLayer.pop();
  }

  prevPenScreenX = penScreenX;
  prevPenScreenY = penScreenY;
  prevPenState = $("pen").d;

  return true;
}
```

</details>

<br>

`playJsonStepAndBake()` 함수는 `playJsonStep()`과 유사하게 한 스텝의 명령을 처리하면서,

동시에 그 스텝에 해당하는 펜 궤적을 바로 trailLayer에 그려주는 기능을 추가한 것입니다.

> 이 함수는 `drawMode 2`에서 사용되며, 한 프레임당 여러 번 실행되므로
> 기존 `drawMode 1`보다 더 빠른 스케치를 볼 수 있습니다.

**실행 동작**

1. **스텝 각도 적용하기**

   - jsonIndex 경계 검사, cmd 가져오기, 각도 증분 계산 및 적용, 클램핑, 펜 상태/엔코더 업데이트 등을 진행하며, <br>이는 `playJsonStep()`와 동일합니다.

   - 이후 `const pos = plotto.fkPenXY_deg(currentAngleJoint1, currentAngleJoint2)` 에서 현재의 펜 끝 좌표를 정밀 계산합니다.

   - 계산한 pos를 바탕으로 `const penScreenX = pos.x _ scale; const penScreenY = pos.y _ scale;` 스케일을 곱하여 화면 픽셀 좌표계의 펜 위치를 구합니다.

2. **궤적 그리기**

   - 펜 위치를 구한 뒤, penState에 따라서 그릴지 말지를 결정하고, prevPenScreenX/Y, prevPenState를 갱신합니다.

   - 마지막으로 `return true;`를 반환하는데, 이 함수의 호출부에서는 반환값을 체크하여 false면 루프를 멈추고, true면 계속 반복합니다. <br>즉, 더 그릴 명령이 남아있는 한 true를 반환하고, index가 끝까지 순회하면 처음 부분에서 `return false` 되어 루프가 종료됩니다.

   - `playJsonStepAndBake()`는 '한 스텝의 시뮬레이션 + 해당 선분 즉시 그리기
     를 수행합니다.

   - 이 때, 로봇팔 이미지의 렌더링은 `drawMode 1`과 같이 프레임당 한번 진행되고, <br> 그리기 궤적만 빠르게 진행되어 사용자가 그리기가 빠르게 진행되는 것처럼 느끼게 됩니다.

### 2.7. bakeAllToTrailLayer()

<details>
<summary><b>코드 보기</b></summary>

```javascript
function bakeAllToTrailLayer() {
  if (bakedOnce) return;
  bakedOnce = true;

  // 재생상태 초기화
  jsonIndex = 0;
  currentAngleJoint1 = 0;
  currentAngleJoint2 = 0;
  $("pen").d = 0;

  prevPenScreenX = null;
  prevPenScreenY = null;
  prevPenState = 0;

  if (trailLayer) trailLayer.clear();

  let prevX = null,
    prevY = null,
    prevPen = 0;
  // 반복문 순회
  while (jsonIndex < plotto.motionJson.length) {
    playJsonStep();

    const pos = plotto.fkPenXY_deg(currentAngleJoint1, currentAngleJoint2);
    const x = pos.x * scale;
    const y = pos.y * scale;

    if (prevX !== null && prevY !== null && prevPen === 1 && $("pen").d === 1) {
      trailLayer.push();
      trailLayer.stroke(255, 0, 0);
      trailLayer.strokeWeight(2);
      trailLayer.line(prevX, prevY, x, y);
      trailLayer.pop();
    }

    prevX = x;
    prevY = y;
    prevPen = $("pen").d;
  }
  // 수동모드 설정
  isPlaying = false;
  drawMode = 0;
  $("pen").d = 0;
  prevPenState = 0;
  prevPenScreenX = null;
  prevPenScreenY = null; //
}
```

</details>
<br>

`bakeAllToTrailLayer()` 함수는 현재 `plotto.motionJson`에 담긴 전체 경로를 한꺼번에 모두 그려주는 기능입니다.
그리기 형식은 `playJsonStepAndBake()` 함수와 유사하나, motionJson의 끝까지 한번에 그립니다.

> 이 함수는 drawMode 3일 때 실행됩니다.

**실행 동작**

1. **재생상태 초기화**

   `jsonIndex, currentAngleJoint1, currentAngleJoint2, $('pen').d` 등 변수를 초기화하고, trailLayer도 초기화합니다.

2. **반복문 순회**

   - `while (jsonIndex < plotto.motionJson.length)`을 통해 `motionJson`의 모든 명령을 처리합니다.

   - `playJsonStep`을 통해 한스텝의 각도값 / 펜 상태를 갱신하고, 이 정보를 trailLayer에 누적합니다.

이를 `motionJson`의 끝까지 진행합니다.

3. **수동모드 설정**

   - 루프가 끝나면, **`isPlaying = false`로 설정**하고, **모드 0으로 초기화**하며, **펜 정보도 초기화**합니다.

   - 함수 실행이 끝나면 `trailLayer`에는 주어진 motionJson 전체 경로가 한 번에 그려져 있게 됩니다. <br>또한 `drawMode 0`으로 초기화했기에 이후 drawSimulator에서 자동 재생 루틴이 돌지 않고, 로봇은 멈춘 상태(마지막 위치)로 유지됩니다.

### 2.8. setupSimulator(p)

<details>
<summary><b>코드 보기</b></summary>

```javascript
function setupSimulator(p) {
  // 캔버스 크기 설정
  canvasWidth = 1200 * scale + 400;
  canvasHeight = 800 * scale + moreHeight;

  p.frameRate(100);

  // Spine에서 이미지 리소스 / 경로 가져오기
  topPath = spine.images.get("top_reverse.png");
  upperPath = spine.images.get("upperarm_reverse.png");
  forePath = spine.images.get("forearm_reverse.png");
  imgTop = p.loadImage(topPath);
  imgUpper = p.loadImage(upperPath);
  imgFore = p.loadImage(forePath);

  // 링크 길이 및 기본 각도 계산 / 베이스 위치 계산
  initLinkGeometry();
  initBasePosition();
  // plotto 초기 값 설정
  plotto.configure({
    baseX,
    baseY,
    link1Length,
    link2Length,
    upperRestAngle,
    foreRestAngle,
    JOINT2_OFFSET,
  });
  // 펜 궤적 레이어 설정
  trailLayer = p.createGraphics(canvasWidth, canvasHeight);
  trailLayer.clear();

  // 팝업, 캔버스 크기 조정
  w2custompopup.resize(canvasWidth + 16, canvasHeight + 96);
  p.createCanvas(canvasWidth, canvasHeight);
}
```

</details>
<br>

`setupSimulator(p)` 함수는 p5.js가 요구하는 setup 함수로, 시뮬레이터 초기 설정 작업을 수행합니다.

> 이 함수는 sketch()에서 p5 인스턴스를 생성할 때 연결되었으므로, 한 번만 실행됩니다.

**실행 동작**

1.  **캔버스 크기 설정**

    canvasWidth, canvasHeight를 통해 캔버스 크기를 결정합니다.
    <br>또한 `p.frameRate(100)`을 통해 p5의 프레임레이트를 100으로 설정합니다.

2.  **이미지 리소스**

    `spine.images.get()`을 통해 이미지의 실제 경로를 얻고, p.loadImage()를 호출하여 경로의 이미지를 로드합니다.

3.  **초기 값 설정**

    `initLinkGeometry()`, `initBasePosition()` 함수 호출을 통해 baseX,baseY와 링크 길이와 각도(`link1Length, link2Length, upperRestAngle, foreRestAngle`)를 계산합니다.<br> 이후 계산한 값을 `plotto.configure({ ... })`을 통해 plotto 객체에 전달합니다.

4.  **펜 궤적 레이어 설정**

    - `trailLayer = p.createGraphics(canvasWidth, canvasHeight)`를 통해 p5의 레이어를 생성합니다.

    - 이후 trailLayer.clear()를 통해 방금 생성한 그래픽에 투명 배경을 지정합니다.

    - 선을 그릴 때 배경이 투명하므로, 메인 화면에 겹쳐 그려도 선 외의 다른 것은 보이지 않습니다.

5.  **팝업 크기 조정 및 캔버스 생성**

    `w2custompopup.resize(canvasWidth + 16, canvasHeight + 96)`를 통해 팝업창의 크기를 캔버스 크기에 맞게 재조정하며,

    `p.createCanvas(canvasWidth, canvasHeight)`를 통해 실제 p5 캔버스를 생성합니다.

    > cf. 16, 96은 여유 offset의 예시 값입니다.

`setupSimulator()`는 시뮬레이터가 동작하기 위한 모든 초기 준비 작업을 수행합니다. <br>
화면 구성, 리소스 로드, 기하 계산, 전역상태 세팅, UI 동기화 등을 마친 후 마지막에 캔버스를 생성했으므로, <br>이후 p5가 자동으로 `drawSimulator` 함수를 매 프레임 호출하게 됩니다.

### 2.9. drawSimulator(p)

<details>
<summary><b>함수 보기</b></summary>
<div markdown="1">

```javascript
function drawSimulator(p) {
  debugFrame++; // 디버그 프레임 증가

  // 모드에 따른 상태 설정
  if (drawMode === 0) {
    // ---------- 수동 모드 ----------
    isPlaying = false;
    // 대시보드에서 조절한 엔코더 값을 현재 각도로 사용
    const step1 = $("encoder.joint_1").d;
    const step2 = $("encoder.joint_2").d;

    currentAngleJoint1 = normalizeAngle(stepToDeg(step1));
    currentAngleJoint2 = normalizeAngle(stepToDeg(step2));
  } else if (drawMode === 1 || drawMode === 2 || drawMode === 3) {
    // ---------- 자동 모드 ----------
    isPlaying = true;
  }
  // 배경
  p.background(245);

  // trailLayer가 있으면 그대로 그림
  if (trailLayer) {
    p.image(trailLayer, 0, 0);
  }

  // 스케일 적용
  p.scale(scale);
  // 자동 모드 명령 처
  if (plotto.motionJson.length > 0) {
    if (drawMode === 1) {
      playJsonStep();
    } else if (drawMode === 2) {
      const start = performance.now();
      //1 프레임 안에서 playJsonStepAndBake()를 0.1ms당 한번 실행함
      while (performance.now() - start < 0.1) {
        if (!playJsonStepAndBake()) break;
      }
    } else if (drawMode === 3) {
      bakeAllToTrailLayer();
    }
  }

  // 정기구학 계산
  const theta1 = p.radians(currentAngleJoint1) * -1;

  //    joint2: 새 기준(0이었던 곳이 140)이므로,
  //    물리각 = currentAngleJoint2 + 140
  const physicalJ2 = currentAngleJoint2 + plotto.JOINT2_OFFSET;
  const theta2 = p.radians(physicalJ2) * -1;

  const theta1_fk = theta1 + plotto.upperRestAngle;

  const x2 = plotto.baseX + plotto.link1 * p.cos(theta1_fk);
  const y2 = plotto.baseY + plotto.link1 * p.sin(theta1_fk);

  const x3 = x2 + plotto.link2 * p.cos(theta1_fk + theta2);
  const y3 = y2 + plotto.link2 * p.sin(theta1_fk + theta2);
  // 3) Upperarm 렌더링
  if (imgUpper) {
    p.push();
    p.translate(plotto.baseX, plotto.baseY);
    p.rotate(theta1); // upper는 joint1만 반영
    p.scale(imageScale);
    p.image(imgUpper, -UPPER_JOINT_BASE_X, -UPPER_JOINT_BASE_Y);
    p.pop();
  }

  // 4) Forearm 렌더링
  if (imgFore) {
    p.push();
    p.translate(x2, y2);

    const foreRotate = theta1_fk + theta2 - foreRestAngle;
    p.rotate(foreRotate);

    p.scale(imageScale);
    p.image(imgFore, -FORE_JOINT_ELBOW_X, -FORE_JOINT_ELBOW_Y);
    p.pop();
  }

  // 5) Top 렌더링
  if (imgTop) {
    p.push();
    p.translate(baseX, baseY);
    p.scale(imageScale);
    p.image(imgTop, -TOP_JOINT_X, -TOP_JOINT_Y);
    p.pop();
  }

  // 펜 위치 및 실시간 궤적 추가
  const penX = x3;
  const penY = y3;

  if (trailLayer) {
    const penScreenX = penX * scale;
    const penScreenY = penY * scale;

    if (
      prevPenScreenX !== null &&
      prevPenScreenY !== null &&
      prevPenState === 1 &&
      $("pen").d === 1
    ) {
      trailLayer.push();
      trailLayer.stroke(255, 0, 0);
      trailLayer.strokeWeight(2);
      trailLayer.noFill();
      trailLayer.line(prevPenScreenX, prevPenScreenY, penScreenX, penScreenY);
      trailLayer.pop();
    }

    prevPenScreenX = penScreenX;
    prevPenScreenY = penScreenY;
    prevPenState = $("pen").d;
  }

  // 관절 범위 기록
  if (debugFrame > 5) {
    minJoint1 = Math.min(minJoint1, currentAngleJoint1);
    maxJoint1 = Math.max(maxJoint1, currentAngleJoint1);
    minJoint2 = Math.min(minJoint2, currentAngleJoint2);
    maxJoint2 = Math.max(maxJoint2, currentAngleJoint2);
  }

  // 디버그 텍스트 출력
  p.push();
  p.fill(0);
  p.textSize(12);
  p.text(`J1: ${currentAngleJoint1.toFixed(2)} deg`, 50, 50);
  p.text(`J2: ${currentAngleJoint2.toFixed(2)} deg`, 50, 70);
  const encStep1 = $("encoder.joint_1").d;
  const encStep2 = $("encoder.joint_2").d;

  p.text(`ENC1: ${encStep1} step`, 50, 90);
  p.text(`ENC2: ${encStep2} step`, 50, 110);
  p.text(`Pen X: ${x3.toFixed(1)} px`, 50, 130);
  p.text(`Pen Y: ${y3.toFixed(1)} px`, 50, 150);

  p.text(isPlaying ? "Playing" : "Paused", 50, 170);
  p.text(`Pen: ${$("pen").d}`, 50, 190);
  p.text(`MIN J1: ${minJoint1.toFixed(2)}`, 50, 290);
  p.text(`MAX J1: ${maxJoint1.toFixed(2)}`, 50, 310);
  p.text(`MIN J2: ${minJoint2.toFixed(2)}`, 50, 330);
  p.text(`MAX J2: ${maxJoint2.toFixed(2)}`, 50, 350);
  p.pop();
}
```

</div>
</details>

`drawSimulator(p)` 함수는 p5.js의 draw 루프 함수로, 화면을 지속적으로 업데이트하여 애니메이션과 상호작용을 처리합니다.

> 이 함수는 매 프레임 호출되며, 내부에서 현재 모드와 상태에 따라 로봇 팔의 움직임과 그리기를 수행합니다.

**실행 동작**

1.  **디버그 프레임 증가**

    프레임마다 debugFrame 변수를 1 씩 증가시킵니다.

2.  **모드에 따른 상태 설정**

    drawMode에 따라 모드를 설정합니다.

    2.1. **수동 모드 (drawMode가 1일 경우)**

    ```javascript
    const step1 = $("encoder.joint_1").d;
    const step2 = $("encoder.joint_2").d;
    currentAngleJoint1 = normalizeAngle(stepToDeg(step1));
    currentAngleJoint2 = normalizeAngle(stepToDeg(step2));
    ```

    `$("encoder.joint_1").d`, `$("encoder.joint_2").d` 엔코더 값을 `currentAngleJoint1`, `currentAngleJoint2`에 대입합니다.

    이로써 사용자 입력이 로봇팔 각도에 바로 반영됩니다.

    2.2. **자동 모드 (drawMode가 1이 아닐 경우)**

    ```javascript
    isPlaying = true;
    ```

    isPlaying 변수를 true로 변경하여 자동모드 변수를 변경합니다.

3.  **화면 초기화**

    p.background(245)로 캔버스 전체를 밝은 회색 배경으로 채웁니다.

    이때, 이전 프레임에 그린 로봇, 텍스트가 지워집니다.

    ```javascript
    if (trailLayer) {
      p.image(trailLayer, 0, 0);
    } // 이전 궤적 그리기
    ```

    trailLayer가 존재하면, 그것을 현재 프레임에 그립니다.

    > trailLayer에는 그동안 펜으로 그린 궤적이 저장되어 있으므로, 이전에 그린 빨간 선 경로가 캔버스에 유지됩니다.

4.  **스케일 적용**

    ```javascript
    p.scale(scale);
    ```

    이후의 그리기 연산은 미리 정한 scale을 적용합니다.

5.  **자동 명령 처리(수동은 제외)** :

    ```javascript
      if (plotto.motionJson.length > 0) {
        if (drawMode === 1) { ... }
        else if (drawMode === 2) { ... }
        else if (drawMode === 3) {...}
    }
    ```

    - drawMode 1 : playJsonStep()을 호출하여 한 스텝만 처리합니다.
    - drawMode 2
      - performance.now() 함수를 사용하여, 0.1밀리초(빠른 속도) 단위로 `playJsonStepAndBake()`를 실행합니다.
      - 한 프레임 내에 많은 스텝을 처리하여 빠른 그리기를 구현하였습니다.
      - 이때 그리기는 한 프레임에 여러 번 실행되고, 로봇팔 이미지 렌더링은 한 프레임에 한번 실행되기 때문에 <br> 빠르게 그려지는 효과가 있습니다.
    - drawMode 3 : `bakeAllToTrailLayer()`를 사용하여, motionJson를 while문을 통해 한번에 탐색하여 <br>한번에 trailLayer에 그리기를 수행합니다.

6.  **관절 위치 계산**

    모드를 통해 정해진 currentAngleJoint1 / 2에 맞는 로봇 관절의 위치와 펜 위치를 계산합니다.

    ![](https://github.com/user-attachments/assets/2935e8ba-e0ed-43f8-bd0b-fc826958382d)

    그림은 `currentAngle1`, `currentAngle2`가 0일 때를 가정한 예시입니다.

         <참고>
         > `theta1 + upperRestAngle : 노란 부채꼴 각도
         > currentAngleJoint2 + JOINT2_OFFSET : 파란 부채꼴 각도

    - joint2가 있는 좌표 x2,y2를 구하기 위해, 각도는 `theta1 + upperRestAngle`(노란 부채꼴 영역)이 필요합니다.

    - theta1는 `p.radians(currentAngleJoint1) \* -1` 값으로, <br>사용자 입력 각도(로봇 기준) 와 화면 좌표계(p5.js, 반시계가 +) 간의 방향 차이를 보정하기 위함입니다.

    - 두 값을 더한 만큼의 각도를 이용하여 정기구학을 사용해 x2,y2 좌표를 계산합니다.

    - pen이 있는 좌표 x3,y3를 구하기 위한 각도 값으로 <br> `theta1 + upperRestAngle(노란 부채꼴 각도) - (currentAngleJoint2 + JOINT2_OFFSET(파란 부채꼴 각도))`<br>가 필요합니다.

    - 이때, JOINT2_OFFSET은 현재 이미지 기준으로 143도 정도로, <br>로봇 팔이 `ㄷ`모양일 때 currentAngleJoint2가 0임을 보장하기 위한 OFFSET입니다.

    - x2,y2를 구할 때 사용한 각도 `theta1 + upperRestAngle`에 반대 방향(-)으로<br> `currentAngleJoint2 + JOINT2_OFFSET`만큼 뺀 각도를 사용하여 계산합니다

7.  **이미지 렌더링** :

    ![](https://github.com/user-attachments/assets/fa0ff823-0654-4730-b21b-0e54b57b1845)

    - 이미지 렌더링은 관절위치 계산과 유사하지만, `p.rotate`가 이미지가 아닌 **좌표계를 회전**시킨다는 것과, <br>이미지 자체가 이미 회전된 상태(rest angle)임을 고려해야 합니다.

    - 우선, upperArm 이미지는 `currentJointAngle = 0` 일 때, x축으로 평행함으로,<br> `p.rotate( - currentJointAngle)`를 사용하여 렌더링 합니다.

    - 이후, ForeArm 이미지 렌더링 각도는 $x_3, y_3$을 구할 때의 각도와 비슷하지만, `p.rotate()`는 이미지를 회전하는 것이 아닌, <br>좌표계를 회전하는 방식이므로 이미지 자체의 회전된 각도(`foreRestAngle`)만큼 각도 차이가 발생하게 됩니다.

    - 해당 각도 만큼 보정하여 이미지의 회전 각도 만큼을 더 회전하여 x3,y3와 이미지의 pen 위치와 맞게 합니다.
      > `-foreRestAngle`이므로 반시계방향입니다.

8.  **펜 위치 및 실시간 궤적 추가**

    1. penX, penY에 x3, y3의 펜 끝 좌표를 저장합니다.
    2. scale 만큼을 곱한 penScreenX, penScreenY를 계산합니다.
    3. prevPenState와 $('pen').d를 통해 궤적을 추가합니다.

    > 이 궤적 추가는 수동 모드와, 자동모드 (drawMode === 1)에서 그리기를 보장하기 위함입니다.

9.  **관절 범위 기록** :

    ```javascript
    if (debugFrame > 5) {
      minJoint1 = Math.min(minJoint1, currentAngleJoint1);
      maxJoint1 = Math.max(maxJoint1, currentAngleJoint1);
      minJoint2 = Math.min(minJoint2, currentAngleJoint2);
      maxJoint2 = Math.max(maxJoint2, currentAngleJoint2);
    }
    ```

    `debugFrame > 5` 일 때, `currentAngleJoint` 값에서 기록된 관절 범위를 저장합니다.

10. **디버그 텍스트 출력**

    ```javascript
    p.push();
    p.fill(0);
    p.textSize(12); // 글자색을 검정, 크기를 12px로 설정하고 그래픽 상태 저장
    p.text(`J1: ${currentAngleJoint1.toFixed(2)} deg`, 50, 50); // 현재 joint 1 각도(도 기준)
    p.text(`J2: ${currentAngleJoint2.toFixed(2)} deg`, 50, 70); // 현재 joint 2 각도(도 기준)
    const encStep1 = $("encoder.joint_1").d;
    const encStep2 = $("encoder.joint_2").d;

    p.text(`ENC1: ${encStep1} step`, 50, 90); // 현재 joint 1 각도(Step 기준)
    p.text(`ENC2: ${encStep2} step`, 50, 110); // 현재 joint 2 각도(Step 기준)
    p.text(`Pen X: ${x3.toFixed(1)} px`, 50, 130); // penX 좌표
    p.text(`Pen Y: ${y3.toFixed(1)} px`, 50, 150); // penY 좌표

    p.text(isPlaying ? "Playing" : "Paused", 50, 170); // Playing 여부(자동 / 수동 여부)
    p.text(`Pen: ${$("pen").d}`, 50, 190); // pen이 1인지 0인지 표시
    p.text(`MIN J1: ${minJoint1.toFixed(2)}`, 50, 290); // minJont1의 값(작동된 joint1각도 중 최소 값)
    p.text(`MAX J1: ${maxJoint1.toFixed(2)}`, 50, 310); // maxJont1의 값(작동된 joint1각도 중 최대 값)
    p.text(`MIN J2: ${minJoint2.toFixed(2)}`, 50, 330); // minJont2의 값(작동된 joint2각도 중 최소 값)
    p.text(`MAX J2: ${maxJoint2.toFixed(2)}`, 50, 350); // maxJont2의 값(작동된 joint2각도 중 최대 값)
    p.pop();
    ```

`drawSimulator`는 이와 같은 과정을 매 프레임 반복합니다.

| 상태      | 설명                                                                                |
| --------- | ----------------------------------------------------------------------------------- |
| 수동 모드 | 사용자가 값을 설정할 때마다 <br>`currentAngleJoint`에 반영되어 로봇팔이 움직입니다. |
| 자동 모드 | motionJson을 따라 그림을 그립니다.                                                  |

## 3. 동작 흐름 정리

### 주요 기능

1. **시뮬레이터 실행 시작**

   `sketch()` 함수가 실행되면, 모달 팝업과 p5 인스턴스를 생성하여 `setupSimulator`과 `drawSimulator`를 연결합니다.

2. **초기 설정**

   - 팝업창 / 캔버스 / 프레임 설정 및 이미지 리소스를 불러오고,
     spine으로부터 받은 이미지 좌표 데이터를 이용하여 링크 길이와 각도를 계산합니다.

   - 이후 로봇 베이스 위치를 결정하고 plotto 객체에 configure를 통해 각종 설정값을 전달합니다.

   - 또한 펜 궤적을 그릴 trailLayer를 생성한 뒤, p5 canvas를 생성하면 draw 루프가 실행됩니다.

3. **메인 루프 (drawSimulator)**

   - p5가 설정한 100fps를 목표로 `drawSimulator`를 계속 호출하면서 시뮬레이션이 진행됩니다.

   - 각 프레임마다 현재 모드를 확인하고 수동 / 자동 모드 분기 처리를 진행합니다.

   (1) **수동 모드**

   - 입력값을 읽어 currentAngleJoint에 반영하고, 아닐 시 isPlaying 변수만 세팅합니다.
   - 이후 배경을 지우고, 이미 그려진 궤적(`trailLayer`)를 다시 그립니다.

     > 이전 프레임에서 그린 궤적을 유지하기 위함입니다.

   (2) **자동 모드**

   - drawMode 값에 따라 한 스텝씩 또는 여러 스텝을 빠르게 처리합니다.

   - 이 과정에서 currentAngleJoint와 펜 상태 등이 갱신되고, jsonIndex가 진행됩니다.

     > 고속모드의 경우 동시에 선도 그려집니다.

     a. **drawMode 1**

     - drawSimulator가 매 프레임 playJsonStep()을 호출하여 한 스텝씩 진행하며 currentAngleJoint가 갱신됩니다.

     b. **drawMode 2**

     - drawSimulator가 한번 호출 될 때, 여러 스탭을 소비하며 궤적을 그립니다.

     c. **drawMode 3**

     - 내부에서 루프를 돌며(while) drawSimulator의 개입 없이, 즉시 trailLayer에 그림을 완성합니다.

4. **로봇팔 이미지 렌더링**

   계산된 각도와 좌표를 이용해, 상부팔, 하부팔, 베이스 이미지를 적절한 위치와 회전으로 그립니다.

5. **펜 궤적 그리기**

   펜 끝 좌표를 이용하여, 펜 다운 판단 시(`prevPenState, $('pen').d`의 변수에 따름)

   `trailLayer`에 추가로 선을 그립니다.

6. **디버그 정보 업데이트**

   관절 각도의 min/max, 상태 텍스트 등 여러 텍스트를 출력합니다.

## 결론

sketch는 spine이 생성한 motionJson을 실행해 `currentAngleJoint`과 `pen` 상태를 갱신하고,

그 상태를 기반으로 FK와 이미지 변환을 적용해 로봇과 궤적을 렌더링하는 시뮬레이터입니다.

**파이프라인**

![Image](https://github.com/user-attachments/assets/a3f4f3d6-530a-44ab-9759-c5e2620c8454)

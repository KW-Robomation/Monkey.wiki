# Plotto Spine Code

## 0. 개요

본 문서는 로봇 드로잉 시스템 **Plotto**의 `Spine.js` 파일을 설명합니다.
이 문서는 Plotto 로봇 팔 코드의 구성 요소와 작동 방식을 설명합니다. 해당 코드는 2자유도(2-DOF) 로봇 팔을 제어하여 SVG로 정의된 경로를 따라 펜으로 그림을 그리는 기능을 제공합니다. 코드의 주요 상수, 클래스 속성, 함수, 그리고 전체적인 동작 흐름을 단계적으로 살펴보겠습니다.

---

## 1. 상수 정의

<details>
<summary><b>자세히 보기</b></summary>
<div markdown="1">

코드 상단에는 로봇 팔의 물리적인 치수와 초기 상태를 나타내는 상수들이 정의되어 있습니다. 자세한 설명은 다음과 같습니다.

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

  : 전완의 시작점(팔꿈치)의 이미지 좌표입니다. 이상적으로는 UPPER_JOINT_ELBOW와 동일한 위치여야 하지만, 측정 오차로 약간 차이가 있을 수 있습니다.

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

> 이 값들은 로봇 팔의 기구학적 특성을 설정하고, 이미지 또는 설계도에서 측정된 좌표를 사용하여 로봇 팔의 길이와 각도를 계산하는 데 활용됩니다. 다음으로 주요 Plotto의 클래스를 살펴보겠습니다.

</div>
</details>

---

## 2. 클래스 정의
## 3. 객체 정의
## 4. 주요 함수
이후 알잘딱깔센 조져
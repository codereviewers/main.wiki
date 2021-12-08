## Refactoring 이란 무엇인가?
> 기능은 그대로 동작하도록 두고, 소프트웨어 내부를 수정하는 작업 
  1. 대상: 실행은 구조가 완전하지 못한 코드를 대상으로 작업
  2. 방법: 코드를 이해하고 수정하기 더 쉽도록 소프트웨어 내부를 변경
  3. 목표: 기능 동작에는 영향을 주지 않음
  4. 선행요소: 기능 변경이 없음을 증명해주는 테스트 코드가 필요

## 왜 Refactoring을 하는가?
* 소프트웨어 이해 용이: 코드가 이해하기 쉬워져 수정이 용이해짐
* 소프트웨어 설계 개선: 코드 중복 등 코드 스멜이 사라지며 설계가 개선됨
* 소프트웨어 개발 속도 개선: 더 나아진 설계로 소프트웨어 개발속도가 높아짐
* 버그 발견 용이: 프로그램 구조의 단순/명료화로 버그 원인을 쉽게 찾을 수 있음 

## 언제 리팩토링을 하는가?
* 리팩토링을 위한 시간을 따로 내고자 하지 않고, **일상적으로(routine) 하는 것이 좋음**
  - 기능을 추가할 때
  - 버그를 수정할 때
  - 코드리뷰를 할 때
* 코드 스멜이 발견될 때는 필수적으로 진행해야 함.
  - 코드를 알아보기 힘들 때
  - 중복된 로직이 들어있을 때
  - 추가 기능을 넣어야 해서 레거시 코드를 변경해야 할 때
  - 조건문 구조가 복잡할 때

## 리팩토링 방법
1. 코드 스멜 발견
2. 코드 단순화 방법 결정
3. 코드 단순화(리팩토링)
4. 테스트
5. 1~4 반복

## 코드 스멜(Code Smell)
> 코드에서 더 심오한 문제를 일으킬 가능성이 있는 프로그램 소스 코드의 증상
  - 코드 스멜인지 아닌지의 여부를 결정하는 일은 주관적인 것
  - 언어와 개발자, 개발 방법에 따라 다양함
  - 코드 스멜을 확인하기 위한 다양한 도구들이 있음 (PMD, FindBugs 등)

### ![1 duplicatedcode](https://user-images.githubusercontent.com/8435910/52395663-5fd8b280-2af2-11e9-948b-2b43fc322fb4.GIF)
* 메서드 추출
  - 코드를 메서드로 빼냄
  - 메서드가 너무 길거나 코드에 주석을 달아야만 의도를 이해할 수 있을 때
  - 메서드의 이름은 코드의 목적을 나타내는 직관적인 이름의 메서드여야 한다.
![extractmethod](https://user-images.githubusercontent.com/8435910/58397898-ddb6ce80-808d-11e9-8ed2-cc881c55b58f.JPG)

### ![2 longmethod](https://user-images.githubusercontent.com/8435910/52395666-61a27600-2af2-11e9-9a23-e0ffb27a7e57.GIF)
* 조건문 쪼개기
  - if, then, else 부분을 각각 메서드로 빼낸다.
![DecomposeConditional](https://user-images.githubusercontent.com/8435910/58398052-7fd6b680-808e-11e9-836d-3e409526596d.JPG)

### ![3 longparameterlist](https://user-images.githubusercontent.com/8435910/52395670-6404d000-2af2-11e9-9caf-632794041b72.GIF)
* 매개변수 세트를 메서드로 전환
  - 매개변수를 없애고 직접 메서드를 호출하도록 수정한다.
  - 매개변수를 전달하는 메서드를 전달받는 쪽에서도 호출할 수 있을 때
  - 호출한 메서드의 매개변수가 계산에 사용될 땐 삭제할 수 없다.
![replaceparameterwithmethod1](https://user-images.githubusercontent.com/8435910/58398237-5d916880-808f-11e9-9d2e-9c9e51a7a93d.JPG)
![replaceparameterwithmethod2](https://user-images.githubusercontent.com/8435910/58398239-5f5b2c00-808f-11e9-9fa9-21839869a491.JPG)

* 객체를 통째로 전달
  - 매개변수를 객체로 전달해 매개변수를 줄인다.
  - 객체에서 가져온 여러 값을 매개변수로 전달할 때 객체를 통째로 전달하도록 수정한다.
  - 매개변수가 많아지면 코드가 복잡해지므로 가능한 줄여야 한다. 단, 전달되는 객체와 의존성이 강화되므로 주의해야 한다.
![parameter](https://user-images.githubusercontent.com/8435910/58402927-63417b00-809c-11e9-8a09-cb9d5aa076d8.JPG)

* 매개변수 세트를 객체로 전환
  - 늘 함께 전달되는 매개변수 뭉치를 객체로 전달하도록 수정한다.
  - 매개변수 세트가 짧게 줄어서 코드가 간결해진다.
  - 반복되는 관련 기능을 새로운 클래스로 옮겨 코드 중복을 없앨 수 있다.

![introduce1](https://user-images.githubusercontent.com/8435910/58403078-cdf2b680-809c-11e9-824f-cc520c9563dc.JPG)

![introduce2](https://user-images.githubusercontent.com/8435910/58403084-d0551080-809c-11e9-8c52-047fff943a49.JPG)

### ![4 divergentchange](https://user-images.githubusercontent.com/8435910/52395675-65ce9380-2af2-11e9-9353-1053c079375d.GIF)
* 클래스 추출
  - 클래스의 일부를 떼내어 새로운 클래스로 만든다.
  - 개발하면서 클래스는 기능 추가로 점차 방대해진다.
  - 여러 클래스가 처리해야 할 기능이 하나의 클래스에 들어있을 때
![extractclass1](https://user-images.githubusercontent.com/8435910/58403645-31c9af00-809e-11e9-97d9-366692e0c936.JPG)
![extractclass2](https://user-images.githubusercontent.com/8435910/58403649-33937280-809e-11e9-8299-4c2913b0152c.JPG)

### ![5 shotgunsurgery](https://user-images.githubusercontent.com/8435910/52395679-6830ed80-2af2-11e9-9155-9f67a4789635.GIF)
* 메서드 이동(Move Method)
  - 메서드를 다른 클래스로 이동하는 기법
  - 메서드가 자신의 클래스보다 다른 클래스의 기능을 더 많이 이용할 때
  - 클래스에 기능이 너무 많거나 클래스가 의존성이 지나칠 때
![movemethod](https://user-images.githubusercontent.com/8435910/58404505-368f6280-80a0-11e9-9a25-ee9842e101a4.JPG)
* 필드 이동(Move Field)
  - 클래스 내의 필드를 다른 클래스로 옮긴다.
  - 자신이 속한 클래스보다 다른 클래스에서 더 많이 사용될 때
![movefield1](https://user-images.githubusercontent.com/8435910/58404595-6fc7d280-80a0-11e9-887e-cd4df0d461e7.JPG)
![movefield2](https://user-images.githubusercontent.com/8435910/58404604-735b5980-80a0-11e9-8e3b-388713a11d5f.JPG)
* 클래스 내용 직접 삽입(Inline Class)
  - 클래스의 모든 기능을 다른 클래스로 합쳐 넣는다.
  - 클래스 추출 (Extract Class)과 반대되는 개념
  - 클래스의 기능 대부분을 이동시켜 남은 기능이 거의 없을 때
  - 해당 클래스를 가장 많이 사용하는 다른 클래스를 하나 골라서 합친다.

### ![6 featureenvy](https://user-images.githubusercontent.com/8435910/52395686-69fab100-2af2-11e9-8c72-4aaea9cc878d.GIF)

### ![7 switchstatement](https://user-images.githubusercontent.com/8435910/52395689-6bc47480-2af2-11e9-9399-9f38cda7e8b4.GIF)
* Replace Type Code with State / Strategy
  - 분류 부호를 상태/ 전략 패턴으로 전환
  - 상태 / 전략 패턴을 이용해서 분류 기호를 없애는 기법
  - 분류 부호를 하위클래스로 전환 (with Subclasses)과 비슷한 기법
  - 분류 부호가 객체 수명주기 동안 변할 때나 하위 클래스를 만들 수 없는 경우 사용
![r1](https://user-images.githubusercontent.com/8435910/58404935-465b7680-80a1-11e9-9940-c422db641221.JPG)
![r2](https://user-images.githubusercontent.com/8435910/58404939-48bdd080-80a1-11e9-9e0c-74a787e7c850.JPG)

### ![8 comment](https://user-images.githubusercontent.com/8435910/52395695-6e26ce80-2af2-11e9-93cc-ecf2e94e1a7f.GIF)

## Refactoring Use Case
> 케이스 별 리팩토링 사례

### 1. Naming
![cleancode1](https://user-images.githubusercontent.com/8435910/58442936-b4e41700-8129-11e9-8517-02312ab76167.JPG)

### 2. Style
![cleancode2](https://user-images.githubusercontent.com/8435910/58442939-b6adda80-8129-11e9-8886-d0e7c0a4b1fe.JPG)

### 3. Comment
![cleancode3](https://user-images.githubusercontent.com/8435910/58442940-b9a8cb00-8129-11e9-97fc-f561515afbdf.JPG)

### 4. Dead(Unused) Code
![cleancode4](https://user-images.githubusercontent.com/8435910/58442941-ba416180-8129-11e9-954d-326e3b7c6369.JPG)

### 5. Method (Parameter)
![cleancode5-1](https://user-images.githubusercontent.com/8435910/58442942-ba416180-8129-11e9-934a-eba092bf10d3.JPG)

### 5. Method (Implementation)
![cleancode5-2](https://user-images.githubusercontent.com/8435910/58442944-bb728e80-8129-11e9-9d14-832f371dc5ec.JPG)

### 6. Method (Single Responsibility)
![cleancode5-3](https://user-images.githubusercontent.com/8435910/58442945-bb728e80-8129-11e9-8ab8-7e4b1d984297.JPG)
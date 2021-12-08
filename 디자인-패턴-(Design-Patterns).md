# SOLID 객체지향 디자인 원칙 (SOLID Design Principles)
## 1. 객체지향(Object-oriented)
### 객체지향이란?
> 객체를 주된 관심으로 삼는 프로그래밍 방법론

### 좋은 소프트웨어 설계의 시작
> 낮은 결합도(Loosely Coupled) & 높은 응집도(Highly Cohesive)

- 모듈화
    - 소프트웨어를 각 기능별로 분할, 설계 및 구현하는 기법
- 결합도
    - 모듈간 상호의존하는 정도, 연관관계
- 응집도
    - 클래스 내의 멤버 변수 & 메서드 간의 결합도
    

### 객체지향 4가지 기본 원리
- 추상화(Abstraction)
- 캡슐화(Encapsulation)
    - 정보 은닉
- 상속(Inheritance)
    - 클래스간의 관계를 계층구조화하여 구체화 & 일반화함
    - 구체화될수록 고유특징이 늘어나고, 일반화 될수록 더 많은 객체에 영향을 미침
- 다형성(Polymorphism, 여러가지 형태를 가질 수 있는 능력)
    - 하나의 속성이나 행위가 여러 형태로 존재하는 것
    - Overriding과 Overloading


## 2. 객체의 관계표현과 설계

### 객체의 관계 표현 방법

객체의 관계 표현 방법은 결국 객체 간의 의존성에 대한 설계이다.

- UML Diagram
    - 연관관계
        - 점선과 실선
    - 의존관계
    - 구체화관계
    - 일반화관계

- 관련자료: [우아한 객체지향](https://www.slideshare.net/baejjae93/ss-151545329)

## 3. 객체지향 설계 원칙
### SRP (Single Responsibility Principle) 단일 책임의 원칙
> 클래스 설계할때 단 한개의 기능만 수행하도록 해야 하며, 그 기능에 집중해야한다.

* 기능이 한 개만 있으므로 책임영역이 확실하며, 코드 가독성이 좋고, 유지보수에 유리함

### OCP (Open Close Principle) 개방 폐쇄의 원칙
> 소프트웨어 구성요소 (컴포넌트, 클래스, 모듈, 함수)는 기능 확장은 가능하지만, 수정은 하지 않아야 한다.

* 변경에 의한 비용은 줄이고, 확장을 위한 비용은 극대화 해야 한다.
* 추가 요구사항이 있어도 기존 구성요소의 수정은 없도록 하며, 기존요소를 확장하여 재사용 할 수 있어야 한다.
* OCP가 가능하려면 추상화 다형성이 필요하며, 재사용 코드를 만드는 기반이 된다.

### LSP (Liskov Substitution) 리스코브 치환의 원칙
* 부모 클래스와 자식 클래스 사이의 기능은 일관성이 있어야 한다는 의미
* 부모클래스로 동작하던 프로그램이 속성의 변경 없이 자식 클래스로 치환되었을 때 동작해야 한다.
* 상위 클래스는 공통속성이나 추상화된 기능만을 가지고 있어야 한다.

### ISP (Interface Segregation Principle) 인터페이스 분리의 원칙
> 한 클래스는 자신이 사용하지 않는 인터페이스는 구현하지 말아야 한다.

* 어떤 클래스가 다른 클래스에 종속될때 가능한 최소한의 인터페이스만 사용해야 함
* 인터페이스 분리를 통해 시스템 내부의 의존성이 약화되며, 리팩토링 및 수정 배포가 쉬워짐

### DIP (Dependency Inversion Principle) 의존성역전의 원칙
> High Level 모듈은 Low Level 모듈에 의존하면 안되며, 추상화된 것은 구체적인 것에 의존하면 안된다.

* 모듈간의 직접적인 의존을 끊고, 상위 레벨 모듈에서 정의한 추상을 하위레벨 모듈이 구현하게 하는 원칙


# 디자인 패턴(Design Patterns)

## 1. 디자인 패턴이란?  

> "Descriptions of communicating objects and classes that are customized to solve a general design problem in a particular context."  
> 특정한 상황에서 일반적인 설계 문제를 해결하기 위해 커스터마이징 된 상호교류하는 객체와 클래스에 대한 설명.  
>
> - GoF 디자인 패턴

- 설계 문제에 대한 해답을 문서화 하기 위해 고안된 형식 방법(넓은 의미)  
- 프로그램 개발에서 자주 나타나는 과제를 해결하기 위한 방법 중 하나  
- 과거의 소프트웨어 개발 과정에서 발견된 설계의 노하우를 축적하여 이름을 붙여, 이후에 재이용하기 좋은 형태로 특정의 규약을 묶어서 정리한 것  
- 알고리즘과 같이 프로그램 코드로 바로 변환될 수 있는 형태는 아니지만, 특정한 상황에서 구조적인 문제를 해결하는 방식을 설명해 준다.  


### 1.1 디자인 패턴의 요소
- 패턴이름(Pattern name)    
	- 한 두 단어로 표현될 설계와 해법에 대한 서술.  
	- 패턴의 이름을 정의해 두면 문서에서 이름을 사용하여 설계의 의도를 표현할 수 있다.  
	- 개발자간 의사소통이 원활해 진다.  
- 문제(Problem)  
	- 언제 패턴을 사용하는가, 문제와 배경을 설명  
	- 유연성 없는 설계가 될 징조를 보이는 클래스와 객체의 구조를 제시한다.  
	- 사례정의  
- 해법(Solution)  
	- 설계를 구성하는 요소들과 그간의 관계, 책임, 협력관계를 서술한다.  
	- 해법이 구체적인 설계나 구현을 설명하지는 않는다.  
	- 패턴은 일반화된 템플릿임  
	- 문제에 대한 추상적인 설명과 클래스와 책체의 나열 방법을 제공한다.  
- 결과(Consequence)  
	- 디자인 패턴을 적용해서 얻는 결과와 장단점 서술  

## 2. 디자인 패턴 카탈로그  
![디자인 패턴 카탈로그](https://user-images.githubusercontent.com/3126047/52611793-8881f300-2eca-11e9-8038-d93d77a163a7.png)  

- 디자인패턴은 크게 목적(purpose)과 범위(scope)로 분류할 수 있다.  
	* purpose : 패턴이 무엇을 정의하는가에 따라 생성, 구조, 행동의 목적을 갖는다.  
		+ creational :객체의 생성에 관여  
		+ structural : 클래스나 객체의 합성에 관한 패턴  
		+ behavioral : 클래스나 객체들이 상호작용하는 방법과 책임을 분산하는 방법을 정의  
	* scope : 패턴을 주로 클래스에 적용하는지 객체에 적용하는지를 구분한다.  
		+ class : 클래스와 서브클래스간의 관련성을 다루는 패턴으로 주로 상속과 관련.컴파일 타임에 정적으로 결정된다.  
		+ object : 객체관련성을 다루는 패턴으로 런타임에 변경할 수 있으며 더 동적인 성격을 가진다.  

## 3. 디자인 패턴간의 관계
- 일부패턴은 함께 사용해야 할 때도 있다.  
	+ Composite, Iterator, visitor  
- 어떤패턴은 다른패턴의 대안이 되기도 한다.  
	+ Prototype, Abstract Factory  
- 패턴간의 의도는 다르지만 결과적으로 유사한 설계구조를 만드는 패턴도 있다.  
	+ Composite, Decorator  

![디자인 패턴간의 관계](https://user-images.githubusercontent.com/3126047/52612496-4f974d80-2ecd-11e9-9945-c50b35ae6fdc.png)

## 4. 디자인 패턴을 이용하여 문제를 푸는 방법
- 적당한 객체찾기  
- 객체의 크기 결정  
- 객체 인터페이스 명세  
- 객체 구현 명세  
	* Class versus Interface Inheritance  
	* Programming to an Interface, not an Implementation  
		+ Clients remain unaware of the specific types of objects they use, as long as the objects adhere to the interface that clients expect.  
		+ Clients remain unaware of the classes that implement these objects. Clients only know about the abstract class(es) defining the interface.  
- 재사용 가능한 설계   
	* Inheritance versus Composition  
		+ Favor object composition over class inheritance.  
	* Delegation  
	* Inheritance versus Parameterized Types    
		+ composition을 사용하면 런타임에 동작을 변경할 수 있지만 간접 지정이 필요하고 비효율적 일 수 있다.  
		+ inheritance을 사용하면 작업에 대한 기본 구현을 제공하고 하위 클래스에서 이를 재정의 할 수 있다.  
		+ Parameterized Types을 사용하면 클래스에서 사용할 수 있는 type을 변경할 수 있다.  
		※ 그러나 inheritance나 Parameterized Types은 런타임에 변경 될 수 없다.  
- 런타임 및 컴파일 타임의 구조를 관계짓기  
- 변화에 대비한 설계  

## 5. 디자인 패턴을 고르는 방법
- 패턴이 어떻게 문제를 해결하는지 파악한다.  
- 패턴의 의도를 파악한다.  
- 패턴들 간의 관련성을 파악한다.  
- 비슷한 목적의 패턴들을 모아서 공부한다.  
- 재설계의 원인을 파악한다.  
- 설계에서 가변성을 가져야 하는 부분이 무엇인지 파악한다.  

## 참고
- [Refactoring & Design Pattern](http://refactoring.guru/)  
- [DESIGN PATTERNS QUICK REFERENCE](http://www.mcdonaldland.info/2007/11/28/40/)  

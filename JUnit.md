## Unit Test
### Unit Test (단위 테스트)?
* 소프트웨어의 특정 단위 또는 구성 요소를 테스트하는 소프트웨어 테스트 유형
* 코드의 특정 단위가 예상대로 작동하는지 확인하는 행위
* 개발자가 코딩 중 수행
* 단위(Unit)은 객체지향/절차지향 언어에서 함수/메서드/프로시져/모듈/객체 등을 의미

### Unit Test Tools 종류 
* JUnit – Java / 테스트 메서드를 식별하는 Assertions 제공 / 테스트를 먼저 작성하고 소스 코드를 작성한다
* EMMA – Java / 클래스, 메서드, 라인, 블록 등의 커버리지 정보를 제공하고 리포팅 / 자바 기본 API 사용
* TestNG – Java / 단위, 기능, 통합 테스트를 데이터 기반 테스트로 지원
* NUnit - .net / 스크립트를 수정 또는 자동으로 작성 / 병렬 실행 가능한 데이터 기반 테스트를 지원
* unittest - Python
* 이 외 PHPUnit, HtmlUnit, ABAP Unit 등 다양한 언어에 대한 단위 테스트 도구들이 존재

## JUnit
> “De Facto Standard of Unit-testing Framework”
* 다양한 mocking framework 지원, 다양한 오픈 소스에서 활용

### JUnit의 특징
* 오픈 소스 프레임워크
* 대부분의 자바를 지원하는 도구에서 사용 가능
* Assertions 제공으로 테스트 결과를 판별
* Annotation 기반으로 유연한 활용 가능 (JUnit 4 이상)
* `@Test`가 호출될 때마다 새로운 인스턴스를 생성해 독립적인 테스트를 수행

### JUnit 환경 구성
#### JAR 직접 설치
https://mvnrepository.com/artifact/junit/junit
- junit.jar
- hamcrest-core.jar

#### Maven 활용
POM에 junit:junit을 test 범위로 추가
```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.12</version>
  <scope>test</scope>
</dependency>
```

#### IDE의 라이브러리 추가 기능
* IntelliJ 라이브러리 추가 기능 활용

### JUnit 테스트 코드 생성
* Maven 프로젝트 생성 > POM에 dependency 추가
* src/main/java에 패키지 생성 > HelloWorld 클래스 생성 > 소스 코드 작성
```java
public class HelloWorld {
    public String hello() {
        return "Hello, World!";
    }
}
```

* src/test/java에 패키지 생성 > HelloWorldTest 클래스 생성 > 테스트 코드 작성
```java
public class HelloWorldTest {
    @Test
    public void say_hello() {
        fail();
    }
}
```

* 테스트 코드 완성
```java
public class HelloWorldTest {
    @Test
    public void say_hello() {
        // arrange
        HelloWorld helloWorld = new HelloWorld();
        // act
        String actualResult = helloWorld.hello();
        // assert
        String expectedResult = "Hello, World!";
        assertEquals(expectedResult, actualResult);
    }
}    
```

### 테스트 코드 실행
* Run 메뉴를 통해 테스트 코드 실행 (클래스, 메서드 단위)
* 하단의 탭으로 테스트 실행 결과(성공 여부) 확인
* IDE의 커버리지 확인 기능

### JUnit Test Method의 구조
* Test 클래스로 production 코드와 분리시켜 관리 (e.g. `src/main/…`, `src/test/…`)
* 각 테스트는 `@Test` + `public void` 메서드로 구성
* `assert` 메서드를 통해 결과를 검증

```java
public class PersonTest {
    @Test
    public void testGetName() {
        // 1. arrange
        Person person = new Person("Gogh", "Vincent");
        // 2. act
        String name = person.getName();
        // 3. assert
        assertEquals("Vincent Gogh", name);
    }
}
```

### JUnit Assertions
* `assertEquals(“message”, expected, actual)`

* `assertArrayEquals(“message”, expected, actual)`

* `assertFalse(“message”, condition)`

* `assertNotNull(“message”, actual)`

* `assertNull(“message”, actual)`

* `fail(“message”)`

* `assertThat([value], [matcher statement])`

```java
// JUnit Matchers assertThat
@Test
public void testAssertThatBothContainsString() {
    assertThat("albumen", both(containsString("a")).and(containsString("b")));
}
@Test
public void testAssertThatHasItems() {
    assertThat(Arrays.asList("one", "two", "three"), hasItems("one", "three"));
}
@Test
public void testAssertThatEveryItemContainsString() {
    assertThat(Arrays.asList(new String[] { "fun", "ban", "net" }), everyItem(containsString("n")));
}
// Core Hamcrest Matchers with assertThat
@Test
public void testAssertThatHamcrestCoreMatchers() {
    assertThat("good", allOf(equalTo("good"), startsWith("good")));
    assertThat("good", not(allOf(equalTo("bad"), equalTo("good"))));
    assertThat("good", anyOf(equalTo("bad"), equalTo("good")));
    assertThat(7, not(CombinableMatcher.<Integer> either(equalTo(3)).or(equalTo(4))));
    assertThat(new Object(), not(sameInstance(new Object())));
}

```

### Matchers
#### JUnit Matchers
* `org.junit.matchers.JUnitMatchers`
* https://junit.org/junit4/javadoc/latest/org/junit/matchers/JUnitMatchers.html

#### Hamcrest CoreMatchers
* `org.hamcrest.CoreMatchers`
* https://junit.org/junit4/javadoc/latest/org/hamcrest/CoreMatchers.html
* JUnit 안에 Hamcrest Core 가 포함되어 있어 바로 사용 가능 (버전 4.11 이상)
* static import 설정 후 사용

```java
import static org.hamcrest.CoreMatchers.*;
import static org.hamcrest.CoreMatchers.is;

```

### Fixture
![fixture](http://1.bp.blogspot.com/-1zmilP-MNfE/UjVyAcziSeI/AAAAAAAAApc/UancmQS4Mps/s1600/junit4+Fixture+Method.001.001.jpg)

```java
@BeforeClass
public static void setUpClass() {
    System.out.println("BeforeClass");
}

@Before
public void setUp() {
    System.out.println("- Before");
}

@Test
public void testForSample() {
    System.out.println("- Sample Test");
}

@After
public void tearDown() {
    System.out.println("- After");
}

@AfterClass
public static void tearDownClass() {
    System.out.println("AfterClass");
}

```
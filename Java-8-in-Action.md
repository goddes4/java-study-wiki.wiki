## 1장. 자바 8을 눈여겨 봐야하는 이유

### 병렬 처리 선행 조건
 * 공유된 가변 데이터에 접근 하지 않는다.
 * 이런 함수를 pure 함수, side-effect-free 함수, stateless 함수라 부른다.

### Functional programming <=> Imperative programming

### First-class value
자바 8 이전 버전에서는 메서드와 클래스 그 자체가 값이 될수 없었다. 
 * 메서드를 값으로 취급할 수 있는 기능
 * 메서드 레퍼런스
 * 람다 : 익명함수 (이용할 수 있는 편리한 클래스나 메서드가 없을 때) 

### External iteration vs Internal iteration

### 멀티쓰레딩은 어렵다
 * 멀티 쓰레딩 환경에서 공유된 데이터 접근 및 갱신이 가능하므로 잘 제어하지 못하면 원치 않는 결과를 얻을 수 있다.
 * 멀티쓰레딩 모델은 순차적 모델보다 다루기 어렵다.
 * 두 개의 쓰레드가 적절하게 제어되지 못한 상태에서 공유된 sum 변수에 숫자를 더하면 문제가 발생할 수 있다.

### 컬렉션 데이터를 처리할 때 반복되는 패턴
 * 데이터를 필터링 (filtering)
 * 데이터를 추출 (extracting)
 * 데이터를 그룹화 (grouping)

### 컬렉션 vs 스트림
 * 컬렉션은 데이터를 어떻게 처리할지에 중점
 * 스트림은 데이터에 어떤 계산을 할것인지 묘사하는 것에 중점

### 디폴트 메서드

***

## 2장. 동작 파라메터화 코드 전달하기

### DRY(Don’t repeat yourself)
### 동작 파라메터화
 * Strategy design pattern
 * 코드를 메서드 인수로 전달
 * 동작을 추상화해서 변화하는 요구사항에 대응할 수 있는 코드를 구현
 * 동작을 전달하려면 인터페이스를 구현하는 클래스를 정의한다음에 인스턴스화해야한다.
 * 클래스 선언과 인스턴스화를 동시에 수행하는 익명 클래스 제공
 * 람다 표현식 이용

***

## 3장. 람다 표현식

### 함수형 인터페이스
 * 오직 하나의 추상 메서드를 지정하는 인터페이스 (Comparator, Runnable, Callable)
 * 디폴트 메서드의 유무와는 상관없음

### @FunctionalInterface
 * Predicate : boolean test(T t)
 * Consumer : void accept(T t)
 * Function : R apply(T t)
 * Boxing 에 대한 비용을 제거하기 위해 프리미티브 전용 함수형 인터페이스 제공 (IntPredicate)

### 함수 디스크립터
| Function descriptor | Functional Interface |
|:--|:--|
| T -> R | Function<T, R>
| (int, int) -> int | IntBinaryOperator
| T -> void | Consumer<T>
| () -> T | Supplier<T>
| (T, U) -> R | BiFunction<T, U, R>

### 형식 검사, 형식 추론

### 메서드 레퍼런스
		
| 람다 | 메서드 레퍼런스 단축 표현 |
|:--|:--|
| (Apple a) -> a.getWeight() | Apple::getWeight |
| () -> Thread.currentThread().dumpStack() | Thread.currentThread()::dumpStack |
| (str, i) -> str.substring(i) | String::substring |
| (String s) -> System.out.println(s) | System.out::println |
| (s1, s2) -> s1.compareToIgnoreCase(s2) | String::compareToIgnoreCase |

### 메서드 레퍼런스 만드는 방법
 1. 정적 메서드 레퍼런스
  - Integer 의 parseInt 정적 메소드 => Integer::parseInt
 2. 다양한 형식의 인스턴스 메서드 레퍼런스
  - String 의 length 인스턴스 메소드 => String::length
  - (String s) -> s.length()
 3. 기존 객체의 인스턴스 메서드 레퍼런스
  - 변수 transaction 의 인스턴스 메소드 getValue => transaction::getValue 
  - () -> transaction.getValue()

### 생성자 레퍼런스
		
| 람다 표현식 | 생성자 레퍼런스 |
|:--|:--|
| Supplier<Apple> c1 = () -> new Apple(); | Supplier<Apple> c1 = () -> Apple::new; |
| Function<Integer, Apple> c2 = (weight> -> new Apple(weight); | Function<Integer, Apple> c2 = Apple:new |
| BiFunction<String, Integer, Apple> c3 = (color, weight> -> new Apple(color, weight); | BiFunction<String, Integer, Apple> c3 = Apple:new |

### 람다, 메서드 레퍼런스 활용
#### 1. 코드 전달
```java
public class AppleComparator implements Comparator<Apple> {
    public int compare(Apple a1, Apple a2) {
        return a1.getWeight().compareTo(a2.getWeight());
    }
}
inventory.sort(new AppleComparator());
```

#### 2. 익명 클래스 사용
한번 사용될 클래스라면 익명 클래스를 이용하는 것이 좋다.
```java
inventory.sort(new Comparator<Apple>() {
    public int compare(Apple a1, Apple a2) {
        return a1.getWeight().compareTo(a2.getWeight());
    }
});
```

#### 3. 람다 표현식 사용
```java
inventory.sort((a1, a2) -> a1.compareTo(a2.getWeight());
```
```java
import static java.util.Comparator.comparing;
inventory.sort(comparing((a) -> a.getWeight()));
```

#### 4. 메서드 레퍼런스 사용
```java
import static java.util.Comparator.comparing;
inventory.sort(comparing(Apple::getWeight));
```

### 람다 표현식을 조합할 수 있는 유용 메서드
#### Comparator 조합
* revered, thenComparing
역배열
```java
Inventory.sort(comparing(Apple::getWeight).revered));
```
조합 (무게를 내림차순으로, 무게가 같으면 국가별로 정렬)
```java
Inventory.sort(comparing(Apple::getWeight)
         .revered));
         .thenComparing(Apple::getContry));
```

#### Predicate 조합
* negate, and, or
* a.or(b).and(c) => (a || b) && c
```java
Predicate<Apple> redApple = (a) -> "red".equals(a.getColor());
Predicate<Apple> notRedApple = redApple.negate();
Predicate<Apple> redAndHeavyApple = redApple.and(a -> a.getWeight() > 150);
Predicate<Apple> redOrGreenApple = redApple.or(a -> "red".equals(a.getColor()));
```

#### Function 조합
* compose, andThen
```java
Function<Integer, Integer> f = x -> x + 1;
Function<Integer, Integer> g = x -> x * 2;
Function<Integer, Integer> h1 = f.andThen(g); // g(f(x))
Function<Integer, Integer> h2 = f.compose(g); // f(g(x))
int result1 = h1.apply(1); // result1 is 4
int result2 = h2.apply(1); // result2 is 3
```

## 4장. 스트림 소개

### 예제) 저칼로리의 요리명을 반환하고, 칼로리를 기준으로 요리를 정렬 하라
#### 자바 7
```java
List<Dish> lowCaloricDishes = new ArrayList<>();
for (Dish d: menu) {
    if (d.getCalories() < 400) {
        lowCaloricDishes.add(d)
    }
}

Collections.sort(lowCaloricDishes, new Comparator<Dish>() {
    public int compare(Dish d1, Dish d2) {
        return Integer.compare(d1.getCalories(), d2.getCalories());
    }
});

List<String> lowCaloricDishesName = new ArrayList<>();
for (Dish d: lowCaloricDishes) {
    lowCaloricDishesName.add(d.getName());
}
```

#### 자바 8
```java
import static java.util.Comparator.comparing;
import static java.util.stream.Collectors.toList;

List<String> lowCaloricDishesname = mene.stream().filter(d -> d.getCalories() < 400)
                                                 .sorted(comparing(Dish::getCalories))
                                                 .map(Dish::getName)
                                                 .collect(toList());
```




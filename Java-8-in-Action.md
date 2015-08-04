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

***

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
데이터 처리 연산을 지원하도록 소스에서 추출된 연속된 요소
 * 선언형 : 더 간결하고 가독성이 좋아진다.
 * 조립할 수 있음 : 유연성이 좋아진다.
 * 병렬화 : 성능이 좋아진다.

#### 예제) 저칼로리의 요리명을 반환하고, 칼로리를 기준으로 요리를 정렬 하라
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

### 스트림과 컬렉션
 * 컬렉션
   - DVD
   - 자료구조가 포함하는 모든 값을 메모리에 저장 (요소 추가, 삭제 가능)
   - 생산자 중심 (supplier-driven)
   - 외부 반복
 * 스트림
   - 스트리밍
   - **요청할 때만 요소를 계산**하는 고정된 자료구조 (요소 추가, 삭제 불가)
   - 요청 중심 (demand-driven manufacturing)
   - 무제한 소수(2,3,5,7,11, ...)를 간단히 만들 수 있음
   - 한번만 소비할 수 있음.
   - 내부 반복

### 스트림 연산

#### 중간 연산
 * filter, sorted, map

#### 최종 연산
 * forEach, collect, count

***

## 5장. 스트림 활용

### 필터링과 슬라이싱
 * filter, distinct, limit, skip

### 매핑
 * map, flatMap

### 검색과 매칭
 * allMatch, anyMatch, noneMatch, findFirst, findAny

#### 쇼트 서킷 평가
allMatch, noneMatch, findFirst, findAny, limit 등의 연산은 모든 스트림의 요소를 처리하지 않고 원하는 요소를 찾았으면 즉시 결과를 반환한다.

#### Optional
 * Optional<T> 는 값의 존재나 부재 여부를 표현하는 컨테이너 클래스다.
 * isPresent() : 값을 포함하면 true, 그렇지 않으면 false
 * ifPresent(Cunsumer<T> block) : 값이 있으면 주어진 블록 실행
 * get() : 값이 존재하면 반환, 없으면 NoSuchElementException
 * orElse(T other) : 값이 있으면 반환, 없으면 기본값 반환

```java
menu.stream()
    .filter(Dish::isVegetarian)
    .findAny()
    .iFPresent(d -> System.out.println(d.getName()); // 값이 있으면 출력, 없으면 아무일도 일어나지 않음
```

#### findFirst와 findAny는 언제 사용하나?
 * 병렬성에서는 첫 번째 요소를 찾기 어렵다.
 * 요소의 반환 순서가 상관없다면 병렬스트림에서는 findAny를 사용한다.

### 리듀싱
 * 2개의 인수 (초기값, BinaryOperator<T>)
#### java 7
```java
int sum = 0;
for (int x: numbers) {
    sum += x;
}
```
#### java 8
```java
int sum1 = numbers.stream().reduce(0, (a, b) -> a + b);
int sum2 = numbers.stream().reduce(0, Integer::sum);
```

#### reduce 메서드의 장점과 병렬화
 * reduce를 이용하면 내부 반복이 추상화 되면서 병렬 처리가 가능하다.
 * 외부 반복을 이용한 합계에서는 sum 변수를 공유해야 하므로 쉽게 병렬화 하기 어렵다.
 * 강제적으로 동기화시킨다 하더라도 결국 병렬화로 얻어야 할 이득이 스레드간 소모적인 경쟁 때문에 상쇄되어 버린다.

#### 스트림의 연산
 * map, filter : **내부 상태를 갖지 않는 연산** (stateless operation)
 * reduce, sum, max : 내부 상태의 크기는 한정되어 있다. 
 * sorted, distinct : 요소를 정렬하거나 중복을 제거하려면 과거의 이력을 알고 있어야 한다. **내부 상태를 갖는 연산** (stateful operation)

### 숫자형 스트림
```java
int calories = menu.stream()
                   .map(Dish::getCalories)
                   .reduce(0, Integer::sum);
```
위 코드는 박싱 비용이 숨어 있다.
```java
int calories = menu.stream()
                   .map(Dish::getCalories)
                   .sum(); // 에러 발생
```
위 코드는 Stream<T> 에는 sum() 메소드가 존재하지 않으므로 에러가 발생한다.
이를 위해 기본형 특화 스트림을 제공한다.

#### 숫자 스트림으로 매핑
```java
int calories = menu.stream()
                   .mapToInt(Dish::getCalories)
                   .sum();
```

#### 객체 스트림으로 복원하기
```java
IntStream intStream = menu.stream().mapToInt(Dish::getCalories);
Stream<Integer> stream = intStream.boxed();
```

#### OptionalInt
```java
IntStream intStream = IntStream.range(0, 0);
OptionalInt max = intStream.max(); // OptionalInt.empty
System.out.println(max.orElse(-1));
```

### 스트림 만들기

#### 값으로 스트림 만들기
```java
Stream<String> stream = Stream.of("Java 8", "Lambdas");
Stream<String> emptyStream = Stream.empty();
```

#### 배열로 스트림 만들기
```java
int[] numbers = {2, 3, 4, 5};
IntStream stream = Arrays.stream(numbers);

String[] names = {"Kim", "Terry"};
Stream<String> strStream = Arrays.stream(names);
```

#### 파일로 스트림 만들기
```java
long uniqueWorkds = 0;
try (Stream<String> lines = Files.lines(Paths.get("data.txt"))) {
    uniqueWords = lines.flatMap(line -> Arrays.stream(line.split(" ")))
                       .distinct().count();
} catch (IOException e) {
}
```

#### 함수로 무한 스트림 만들기
iterate
```java
Stream.iterate(0, n -> n + 2)
      .limit(10)
      .forEach(System.out::println);
```
generate
```java
Stream.generate(Math::random)
      .limit(5)
      .forEach(System.out::println);
```

***

## 6. 스트림으로 데이터 수집

### 같은 연산의 다양한 방식
 * 다음은 하나의 연산을 다양한 방법으로 해결할 수 있음을 보여준다.
 * 스트림 인터페이스 제공 메서드를 이용하는 것에 비해 컬렉터를 이용하는 코드가 더 복잡하다는 사실도 보여준다.
 * 컬렉터는 코드가 좀더 복잡한 대신 재사용성과 커스터마이즈 가능성을 제공한다.
 * 문제를 해결할 수 있는 다양한 방법중에 가장 일반적으로 문제에 특화된 해결책을 고르는 것이 바람직하다. (가독성과 성능)
```java
int totalCalories1 = menu.stream().collect(reducing(0, Dish::getCalories, Integer::sum));
int totalCalories2 = menu.stream().map(Dish::getCalories).reduce(Integer::sum)).get();
int totalCalories3 = menu.stream().mapToInt(Dish::getCalories).sum();
```
```java
String shortMenu1 = menu.stream().collect(reducing("", Dish::getName, (s1, s2) -> s1 + s2)); 
String shortMenu2 = menu.stream().map(Dish::getName).collect(reducing((s1, s2) -> s1 + s2)).get();
String shortMenu3 = menu.stream().map(Dish::getName).collect(joining());
```

### 그룹화
```java
Map<Dish.Type, List<Dish>> dishesByType = menu.stream().collect(groupingBy(Dish::getType));
```
{FISH=[prawns, salmon], OTHER=[french fries, rice, pizza], MEAT=[pork, beef, chicken]}


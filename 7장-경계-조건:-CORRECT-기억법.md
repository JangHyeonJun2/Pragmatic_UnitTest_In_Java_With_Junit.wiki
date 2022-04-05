# 단위 테스트를 만들 때 고려해야 할 경계 조건들
- [C]onformance(준수) : 값이 기대한 양식을 준수하고 있는가?
- [O]rdering(순서) : 값의 집합이 적절하게 정렬되거나 정렬되지 않았나?
- [R]ange(범위) : 이성적인 최솟값과 최댓값 안에 있는가?
- [R]eference(참조) : 코드 자체에서 통제할 수 없는 어떤 외부 참조를 포함하고 있는가?
- [E]xistence(존재) : 값이 존재하는가(널이 아니거나(non-null), 0이 아니거나(nonzero), 집합에 존재하는가 등)?
- [C]ardinality(기수) : 정확히 충분한 값들이 있는가?
- [T]ime(절대적 혹은 상대적 시간) : 모든 것이 순서대로 일어나는가? 정확한 시간에? 정시에?

# 7.1 [C]ORRECT : [C]onformance(준수)
- 기대하는 구조에 입력 데이터가 맞는지 확인해 볼 수 있는 방법을 더 많이 브레인스토밍하면 더욱 좋은 테스트가 된다.

# 7.2 C[O]RRECT : [O]rdering(순서)
- 데이터 순서 혹은 커다란 컬렉션에 있는 데이터 한 조각의 위치는 코드가 쉽게 잘못될 수 있는 CORRECT 조건에 해당한다.

### 예제코드
```java
**잘못된 코드**
public List<Profile> ranked() {
   Collections.sort(profiles, (p1, p2) → ((Integer)p1.score()).compareTo(p2.score()));
   return profiles;
}
```

```java
**수정코드**
public List<Profile> ranked() {
   Collections.sort(profiles, (p1, p2) → ((Integer)p2.score()).compareTo(p1.score()));
   return profiles;
}
```
→ 테스트를 통과하려면 compareTo 메서드에 넘기는 변수를 p1이 아닌 p2를 수신자로 해야하는 것처럼 순서를 잘 생각해야한다.

# 7.3 CO[R]RECT : [R]ange(범위)
- 자바 기본형으로 변수를 만들 때 대부분은 필요한 것보다 훨씬 많은 용량을 가지게된다. 기본형의 과도한 사용에 대한 코드 냄새를 `기본형 중독` 이라 표현.
자바 같은 객체 지향 언어의 장점은 사용자 정의 추상화를 클래스로 만들 수 있다. 밑에서 한 가지 예를 들어보겠습니다.

### 샘플코드
```java
public class BearingTest {
   @Test
   void throwsWhenBearingTooLarge {
      assertThatThrownBy(() -> new Bearing(-1)).isInstanceOf(BearingOutOfRangeException.class);
   }

   @Test
   void throwsWhenBearingTooLarge() {
      assertThatThrownBy(() -> new Bearing(Bearing.MAX + 1)).isInstanceOf(BearingOutOfRangeException.class);
   }

   @Test
   void answersValidBearing() {
      assertThat(new Bearing(Bearing.MAX).value(), equalTo(Bearing.MAX));
   }
   
   ...
}
```

```java
public class Bearing {
   public static final int MAX = 359;
   private int value;

   public Bearing(int value) {
      if (value < 0 || value > MAX) throw new BearingOutOfRangeException(); 
      this.value = value;
   }

   public int angleBetween(Bearing bearing) {
      return value - bearing.value;
   }
}
```

7.4 COR[R]ECT : [R]eference(참조)
- 어떤 메서드를 테스트할 때는 다음을 고려해야한다.
1. 범위를 넘어서는 것을 참조하고 있지 않은지
2. 외부 의존성은 무엇인지
3. 특정 상태에 있는 객체를 의존하고 있는지 여부
4. 반드시 존재해야 하는 그 외 다른 조건들 

- 예를 들어 자동차의 마이크로 프로세서로 동작하는 변속기 관련 코드를 개발 중이라고 하자.<br>
  차량이 이동 중일 때와 그렇지 않을 때 변속기 동작이 어떻게 달라지는지 테스트하고자 한다.
1. 가속 이후에 변속기를 주행으로 유지하는 가
2. 주행 중에 주차로 바꾸는 파괴적인 요청을 무시하는가
3. 차량이 움직이지 않으면 주차로 변속기 변경을 허용하는가

```java
@Test
void remainsInDriveAfterAcceleration() {
   transmission.shift(Gear.DRIVE);
   car.accelerateTo(35);
   assertThat(transmission.getGear(), equalTo(Gear.DRIVE));
}

@Test
void ignoresShiftToParkWhileInDrive() {
   transmission.shift(Gear.DRIVE);
   car.accelerateTo(30);
   
   transmission.shift(Gear.PARK);

   assertThat(transmission.getGear(), equalTo(Gear.DRIVE));
}

@Test
void allowsShiftToParkWhenNotMoving() {
   transmission.shift(Gear.DRIVE);
   car.accelerateTo(30);
   car.brakeToStop();

  transmission.shift(Gear.PARK);

  assertThat(transmission.getGear(), equalTo(Gear.PARK));
}
```

# 7.5 CORR[E]CT : [E]xistence(존재)
- 스스로에게 "주어진 값이 존재하는가?" 라고 물어봄으로써 많은 잠재적인 결함을 발견할 수 있다.<br>
  우리는 프로그래머로서 보통 행복 경로를 만드는 데 무엇보다 주력한다. 예상하는 데이터가 없을 때 발생하는 불행 경로는 그 다음에 생각하고는 한다. 잠재적인 지옥으로 향하는 고속도로처럼 테스트를 추가하고 싶다면 호출된 메서드가 null을 반환하거나, 기대하는 파일이 없거나, 네트워크가 다운되었을 때 어떤 일이 일어나는지 확인하는 테스트를 작성해야한다.

# 7.6 CORRE[C]T : [C]ardinality(기수)


# 7.7 CORREC[T] : [T]ime(시간)
1. 상대적 시간(시간 순서)
2. 절대적 시간(측정된 시간)
3. 동시성 문제들

### 상대적 시간(시간순서)
- 어떤 인터페이스들은 태생적으로 상태를 가지고 있다. login()은 logout() 메서드 앞서 호출되어야한다. 또한 read()에 앞서 open() 메서드를 호출해야 한다..<br>
  메서드들의 호출 순서가 맞지 않았을 때 어떤 일이 일어날지 생각해봐야한다. 데이터 순서가 중요한 것처럼 `메서드의 호출 순서`도 중요하다.

- 타임아웃 문제도 포함 가능. 수명이 짧은 자원에 대해 코드가 얼마나 기다릴 수 있는지 결정해야 한다. 또 하나의 예시는 발생하지 않을 일을 기다리느라 코드가 무한 대기에 빠지지는 않았는지 체크해봐야한다.

# 마무리
- 모든 경계를 알 필요가 있습니다. 테스트에서는 더욱 그렇다. 경계 조건들은 자주 고약하고 작은 결함들을 만들어 내는 곳이다. CORRECT 약어는 단위 테스트를 작성할 때 고려해야하는 경계들을 기억하는 데 도움을 준다.
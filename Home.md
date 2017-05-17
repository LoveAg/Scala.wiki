8장. 함수와 클로저
***

8.1 메소드
- 객체의 멤버인 함수
8.2 지역 함수
- 자바에서 private을 이용해 목적을 달성했던 메소드를 스칼라에서 함수 안에 함수를 정의하여 사용 가능
- 지역 변수와 같이 함수 안에 정의한 지역함수도 그 정의를 감싸고 있는 블록 내에서만 접근 가능
8.3 1급 계층 함수
- 함수를 일반적인 다른 값과 마찬가지로 자유롭게 반환, 할당, 전달이 가능해서 제약 없는 값을 일컫는 말로 1급 계층 함수라고 함
-


# __11장. 스칼라의 계층구조__

* 스칼라의 모든 클래스는 공통의 슈퍼클래스 Any를 상속하며 Any에 정의한 Null과 Nothing은 모든 다른 클래스의 서브 클래스이다.

## 11.1 스칼라의 클래스 계층구조
* 모든 객체에서 사용 가능하며 ==, !=는 오버라이드 할 수 없다.
<pre><code>
    final def == (that: Any): Boolean
    final def !=(that: Any): Boolean
    def equals(that: Any): Boolean
    def ##: Int
    def hashCode: Int
    def toString: String
</code></pre>

* AnyVal 
  * 값 클래스의 부모 클래스. Byte, Short, Char, Int, Long, Float, Double, Boolean, Unit 값 클래스들은 new를 사용해 인스턴스화 할 수 없다. 
  * 값 클래스는 서로 상속 관계가 없어서 암시적 변환을 제공한다. (예. min, max등 RichInt에 있는 메소드를 Int값에 호출하면 암시적 변환 적용)

* AnyRef
  * 참조 클래스의 부모 클래스. String, List, Seq 등 스칼라 객체는 ScalaObject라는 스칼라 객체 표시를 위한 트레이트를 상속한다.

## 11.2 여러 기본 클래스를 어떻게 구현했는가?

## 11.3 바닥에 있는 타입
* Null 클래스 : null 참조의 타입으로 모든 참조 타입의 서브클래스이며 값 타입과는 호환성이 없다.
* Nothing 타입 : 모든 타입의 서브타입으로 값이 존재하지 않는다.(예 error 메소드의 반환 타입)


# __12장. 트레이트__
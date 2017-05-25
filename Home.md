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

<br/><br/>
# __12장. 트레이트__
* 코드 재사용의 근간을 이루는 단위로 캡슐화하면 트레이트를 조합한 클래스에서 메소드나 필드를 재사용할 수 있고, 하나의 부모 클래스만 갖는 상속과는 달리 몇 개라도 조합해서 믹스인 할 수 있다.

## 12.1 트레이트의 동작 원리
* 트레이트 정의는 trait 키워드를 사용한다는 점을 제외하면 클래스 정의와 같다.
<pre><code>
class Animal
trait HasLegs 

trait Philosophical {
    def philosophize() {
        println("I consume memory, therefor I am!")
    }
}

// extends나 with 키워드를 사용해 '믹스인'을 한다.
class Frog extends Philosophical {
    override def toString = "green"
}

// with를 이용한 믹스인
class Frog extends Animal with Philosophical {
    override def toString = "green"
}

// 여러 트레이트의 믹스인
class Frog extends Animal with Philosophical With HasLegs {
    override def toString = "green"
}

object HelloWorld {
    def main(args: Array[String]) {
       val frog = new Frog
       frog.philosophize()
       
       val phil: Philosophical = frog    // phil 변수를 Philosophical 트레이트를 믹스인한 어떤 객체로도 초기화 할 수 있다.
       phil.philosophize()
    }
}

<b>[결과]
I consume memory, therefor I am!
I consume memory, therefor I am!</b>

class Frog2 extends Animal with Philosophical with HasLegs {
    override def toString = "Pink"
    override def philosophize() {
        println("It ain't easy being " + toString + "!")
    }
}

object HelloWorld {
    def main(args: Array[String]) {
       val phrog: Philosophical = new Frog2
       phrog.philosophize()
    }
}

<b>[결과]
It ain't easy being Pink!</b>
</code></pre>

* 트레이트와 클래스의 차이
  * **파라미터를 가질 수 없다.** 생성자에 전달할 파라미터를 트레이트 정의에 넣을 수 없다.
  * super호출을 동적으로 바인딩한다. 호출한 메소드 구현은 트레이트를 클래스 구현에 믹스인 할 때 마다 새로 정해진다. 그래서 **stackable modification을 가능**하게 만든다.

## 12.2 간결한 인터페이스와 풍부한 인터페이스
* 간결한 인터페이스를 풍부한 인터페이스로 만들 때 사용할 수 있다.

## 12.4 Ordered 트레이트
* 하나의 비교 연산자만 작성하면 모든 비교 연산자 구현을 대신할 수 있다.
  * Ordered 트레이트를 믹스인한다. <u>(Ordered는 타입 파라미터를 명시해야 한다.)</u>
  * 두 객체를 비교하는 compare 메소드를 정의한다.
<pre><code>
class Rational(n: Int, d: Int) extends Ordered[Rational] {
  private val g = gcd(n.abs, d.abs)
  val numer = n / g
  val denom = d / g
  def this(n: Int) = this(n, 1)
  
  private def gcd(a: Int, b: Int): Int = if (b == 0) a else gcd(b, a%b)
  
  def compare(that: Rational) = (this.numer * that.denom) - (that.numer * this.denom)
}

val half = new Rational(1, 2)
val third = new Rational(1, 3)
println("half <  third : ", half < third)
println("half >  third : ", half > third)

<b>[결과]
(half <  third : ,false)
(half >  third : ,true) </b>
</code></pre>

## 12.5 트레이트를 이용해 변경 쌓아올리기

<pre><code>
abstract class IntQueue {
  def get() : Int
  def put(x: Int)
}

import scala.collection.mutable.ArrayBuffer
class BasicIntQueue extends IntQueue {
    private val buf = new ArrayBuffer[Int]
    def get() = buf.remove(0)     
    def put(x: Int) { 
      println("BasicIntQueue Put") 
      buf += x }
}

trait Doubling extends IntQueue {
    abstract override def put(x: Int) { 
      println("Doubling Put")
      super.put( 2 * x) }
}

class MyQueue extends BasicIntQueue with Doubling

val queue = new MyQueue
queue.put(10)
println("get : " + queue.get())
       
val queue2 = new BasicIntQueue with Doubling
queue2.put(10)
println("get : " + queue2.get())

<b>[결과]
Doubling Put
BasicIntQueue Put
get : 20
Doubling Put
BasicIntQueue Put
get : 20
</b>

trait Incrementing extends IntQueue {
    abstract override def put(x: Int) { super.put(x+1) }
}

trait Filtering extends IntQueue {
    abstract override def put(x: Int) {if ( x >= 0) super.put(x)}
}

val queue3 = (new BasicIntQueue with Incrementing with Filtering)
queue3.put(-1)
queue3.put(0)
queue3.put(1)
println("get : " + queue3.get())
println("get : " + queue3.get())

<b>[결과]
get : 1
get : 2
</b>
</code></pre>
* 가장 오른쪽에 있는 트레이트의 효과를 먼저 적용

## 12.6 왜 다중 상속은 안 되는가?
* 트레이트를 사용할 때는 특정 클래스에 믹스인한 클래스와 트레이트를 선형화해서 어떤 메소드를 호출할지 결정한다.

<br/><br/>
# __13장. 패키지와 임포트__
## 13.1 패키지 안에 코드 작성하기
<pre><code>
// Navigator 계층은 세가지 방식 모두 동일함 bobsrockets.navigation 패키지 안쪽
package bobsrockets.navigation
class Navigator

package bobsrockets.navigation {
    class Navigator
}

package bobsrockets {
    package navigation {
        class Navigator
        package tests {
            class NavigatorSuite  // bobsrockets.navigation.tests 패키지 안쪽
        }
    }
}
</code></pre>

## 13.2 관련 코드에 간결하게 접근하기
* 어떤 클래스가 속한 패키지 안에서는 아무 접두사가 없어도 해당 클래스에 접근 가능
* 패키지를 포함하는 부모 패키지는 그 자식 패키지에 어떤 접두어를 붙이지 않고 접근 가능
* 중괄호 패키징 문법을 사용하면 그 패키징 스코프 밖에서 접근 가능한 모든 이름을 그 패키징 안에서도 쓸 수 있다.
* _root_ 패키지 : 사용자가 작성한 모든 패키지 외부에 존재, 모든 최상위 패키지를 _root_패키지의 멤버로 취급

## 13.3 임포트
import 절을 통해 패키지와 그 멤버를 불러올 수 있다.
<pre><code>
<b>자바와 유사한 방식</b>
* 자바의 싱글 타입 임포트           
    import bobsdelights.Fruit
* 주문식 임포트, 자바 별표와 동일   
    import bobsdelifhts._
* 정적 클래스 필드를 불러오는 자바 임포트에 해당
    import bobsdelights.Friuits._

<b>자바와 다른 특징</b>
* 어느 곳에서나 나타날 수 있다. 
* 패키지 뿐만 아니라 (싱글톤 또는 일반)객체도 참조할 수 있다.
* 임포트 셀렉터를 사용하여 불러온 멤버 이름 중 일부를 숨기거나 다른 이름을 지정할 수 있다.

import Fruits.{Apple => McIntosh, Orange}   // Apple을 McIntosh로 지정하고, Orange를 불러옴
import Fruits.{Pear => _, _}                // Pear를 숨기고, 다른 모든 멤버를 불러옴
</code></pre>

## 13.4 암시적 임포트
* 모든 프로그램에 항상 임포트 하는 것
<pre><code>
import java.lang._
import scala._
import Predef._
</code></pre>

## 13.5 접근 수식자
* 비공개 멤버
  * private가 앞에 붙은 멤버는 오직 그 정의를 포함한 클래스나 객체 내부에서만 접근 가능
  * 클래스 외부에서 접근 시 java와 다르게 오류가 발생
* 보호 멤버
  * protected가 앞에 붙은 멤버는 서브클래스에서만 접근 가능 (그 클래스와 같은 패키지 안에 있는 다른 클래스 접근 불가)
* 공개 멤버 
  * 어디서나 접근 가능
* 보호 스코프
  * 접근 수식자의 의미를 지정자로 확장 가능하며 패키지나 클래스 또는 싱글톤 객체를 세밀하게 접근 제어 가능
  * private[X], protected[X]
* 가시성과 동반객체
  * 동반 객체와 클래스는 비공개 또는 보호 접근에 대해 동일한 권리를 가진다.

## 13.6 패키지 객체
* object 키워드를 패키지 이름 앞에 선언하며 패키지 객체 내부에 있는 모든 정의를 패키지 자체에 속한 멤버로 취급
* 패키지 객체 내에 선언된 메소드는 패키지에 속한 클래스를 임포트 하는 것처럼 임포트 가능
* 패키지 객체는 package.class라는 이름의 클래스 파일로 컴파일되며 파일은 패키지 클래스와 대응하는 디렉토리에 들어간다.

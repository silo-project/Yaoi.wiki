# Object
## `Object.new (self: T, o: any): T`
매개변수 `self`로 지정한 객체의 인스턴스를 생성합니다. 만약 매개변수 `o`가 `nil`이 아닌 경우, `o`는 `self` 객체를 상속합니다.

## `Object.super (self: T, o: any): T`
매개변수 `self`의 상위 생성자를 호출합니다. 만약 매개변수 `o`가 `nil`이 아닌 경우, `o`는 `self`를 상속하고 상속 체인을 따라 초기화됩니다.

## `Object.static (self: T): T`
객체에 생성자를 기본 생성자로 재정의합니다. 이미 생성자를 정의한 경우, 재정의하지 않습니다.

## `Object.instanceof (self: T, that: table): boolean`
`self`가 `that`의 인스턴스인지 검사합니다. 이 메서드는 자기 자신이 인스턴스인지 확인하는데도 유용하게 사용할 수 있습니다. 예를 들어, `o:instanceof(o)`를 실행하는 것은 인스턴스일 때 true, 그렇지 않으면 false 값을 반환합니다.

## `Object.final (self: Object)`
인스턴스의 소멸자입니다. 인스턴스가 가비지 컬렉터에 의해 수거되면 이 메서드가 상속 체인을 따라 호출됩니다.
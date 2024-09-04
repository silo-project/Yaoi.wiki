# Object (legacy)
## `Object.new: fun(self: T, o: any): T`
매개변수 `self`로 지정한 객체의 인스턴스를 생성합니다. 만약 매개변수 `o`가 `nil`이 아닌 경우, `o`는 `self` 객체를 상속합니다.

## `Object.super: fun(self: T, o: any): T`
매개변수 `self`의 상위 생성자를 호출합니다. 만약 매개변수 `o`가 `nil`이 아닌 경우, `o`는 `self`를 상속하고 상속 체인을 따라 초기화됩니다.

## `Object.sealed: fun(self: T): T`
객체를 더이상 파생할 수 없도록 봉인합니다.

## `Object.final: fun(self: Object)`
인스턴스의 소멸자입니다. 인스턴스가 가비지 컬렉터에 의해 수거되면 이 메서드가 상속 체인을 따라 호출됩니다.

## `Object.typeof: fun(self: Object, that: any): boolean`
`self`가 `that`으로부터 파생된 타입인지 검사합니다. `self`는 반드시 타입이여야 합니다.



# Yaoi
## `Yaoi.base: fun(self: T, o: any): T`

## `Yaoi.cache: fun(self: self, that: any)`

## `Yaoi.def: fun(self: T, o: any): T`

## `Yaoi.final?: fun(self: Yaoi)`

## `Yaoi.new: fun(self: T, o: new): T`

## `Yaoi.typeof: fun(self: Yaoi, that: any): boolean | nil`

# 기본 타입

- `string`
- `number`
- `boolean`

##  array
- array 안의 요소 타입 정의
  ```ts
  let students: string[] = ['Tom', 'Jerry']
  ```
- array 안에 여러 개의 타입 (유니온 사용)
  ```ts
    let arr: (string | number)[] = ['Tom', 25];
  ```
# 함수
- 기본
  ```ts
  function sum(a: number. b: number): number {
    return a + b;
  }
  ```
- 옵셔널 파라미터 `?`
  - 파라미터가 있어도 되고, 없어도 됨 -> 옵션
  ```ts
  function print(x?: string) { }
  ```

# 유틸리티 타입(Utility Types)
TypeScript는 일반적인 타입 변환을 쉽게 하기 위해서 몇 가지 유틸리티 타입을 제공합니다. 이러한 유틸리티는 전역으로 사용 가능합니다.

## `Partial<Type>`
Type 집합의 모든 프로퍼티를 선택적으로 타입을 생성합니다. 이 유틸리티는 주어진 타입의 모든 하위 타입 집합을 나타내는 타입을 반환합니다.

```ts
interface Todo {
  title: string;
  description: string;
}
 
function updateTodo(todo: Todo, fieldsToUpdate: Partial<Todo>) {
  return { ...todo, ...fieldsToUpdate };
}
 
const todo1 = {
  title: "organize desk",
  description: "clear clutter",
};
 
const todo2 = updateTodo(todo1, {
  description: "throw out trash",
});
```

## `Required<Type>`
Type 집합의 모든 프로퍼티를 필수로 설정한 타입을 생성합니다. Partial의 반대입니다.

```ts
interface Props {
  a?: number;
  b?: string;
}
 
const obj: Props = { a: 5 };
 
const obj2: Required<Props> = { a: 5 };
// Property 'b' is missing in type '{ a: number; }' but required in type 'Required<Props>'.
```

## `Readonly<Type>`
Type 집합의 모든 프로퍼티읽기 전용(readonly)으로 설정한 타입을 생성합니다, 즉 생성된 타입의 프로퍼티는 재할당될 수 없습니다.

```ts
interface Todo {
  title: string;
}
 
const todo: Readonly<Todo> = {
  title: "Delete inactive users",
};
 
todo.title = "Hello";
//Cannot assign to 'title' because it is a read-only property.
```

이 유틸리티는 런타임에 실패할 할당 표현식을 표현할 때 유용합니다(예. [frozen 객체](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) 의 프로퍼티에 재할당하려고 하는 경우).

```ts
function freeze<Type>(obj: Type): Readonly<Type>;
```

## `Record<Keys,Type>`
타입 Type의 프로퍼티 키의 집합으로 타입을 생성합니다. 이 유틸리티는 타입의 프로퍼티를 다른 타입에 매핑 시키는데 사용될 수 있습니다.

```ts
interface PageInfo {
  title: string;
}
 
type Page = "home" | "about" | "contact";
 
const nav: Record<Page, PageInfo> = {
  about: { title: "about" },
  contact: { title: "contact" },
  home: { title: "home" },
};
 
nav.about;
// const nav: Record<Page, PageInfo>
```

## `Pick<Type, Keys>`
Type에서 프로퍼티 Keys의 집합을 선택해 타입을 생성합니다.

```ts
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}
 
type TodoPreview = Pick<Todo, "title" | "completed">;
 
const todo: TodoPreview = {
  title: "Clean room",
  completed: false,
};
 
todo;
// const todo: TodoPreview
```

## `Omit<Type, Keys>`
Type에서 모든 프로퍼티를 선택하고 키를 제거한 타입을 생성합니다.

```ts
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}
 
type TodoPreview = Omit<Todo, "description">;
 
const todo: TodoPreview = {
  title: "Clean room",
  completed: false,
};
 
todo;
// const todo: TodoPreview
```

## `Exclude<Type, ExcludedUnion>`
`ExcludedUnion`에 할당할 수 있는 모든 유니온 멤버를 `Type`에서 제외하여 타입을 생성합니다.

```ts
type T0 = Exclude<"a" | "b" | "c", "a">;
// type T0 = "b" | "c"

type T1 = Exclude<"a" | "b" | "c", "a" | "b">;     
// type T1 = "c"

type T2 = Exclude<string | number | (() => void), Function>;
// type T2 = string | number
```

## `Extract<Type, Union>`
`Union`에 할당할 수 있는 모든 유니온 멤버를 `Type`에서 가져와서 타입을 생성합니다.

```ts
type T0 = Extract<"a" | "b" | "c", "a" | "f">;
// type T0 = "a"

type T1 = Extract<string | number | (() => void), Function>;
// type T1 = () => void
```

## `NonNullable<Type>`
`Type`에서 `null`과 `undefined`를 제외하고 타입을 생성합니다.

```ts
type T0 = NonNullable<string | number | undefined>;
// type T0 = string | number

type T1 = NonNullable<string[] | null | undefined>;
// type T1 = string[]
```

## `Parameters<Type>`
함수 타입 `Type`의 매개변수에 사용된 타입에서 튜플 타입을 생성합니다.

```ts
declare function f1(arg: { a: number; b: string }): void;
 
type T0 = Parameters<() => string>;
// type T0 = []

type T1 = Parameters<(s: string) => void>;
// type T1 = [s: string]

type T2 = Parameters<<T>(arg: T) => T>;
// type T2 = [arg: unknown]

type T3 = Parameters<typeof f1>;
// type T3 = [arg: {
//     a: number;
//     b: string;
// }]

type T4 = Parameters<any>;
// type T4 = unknown[]

type T5 = Parameters<never>;
// type T5 = never

type T6 = Parameters<string>;
// Type 'string' does not satisfy the constraint '(...args: any) => any'.
// type T6 = never

type T7 = Parameters<Function>;
// Type 'Function' does not satisfy the constraint '(...args: any) => any'.
// Type 'Function' provides no match for the signature '(...args: any): any'.
// type T7 = never
```

## `ConstructorParameters<Type>`
생성자 함수 타입의 타입에서 튜플 또는 배열 타입을 생성합니다. 모든 매개변수 타입을 가지는 튜플 타입(또는 `Type`이 함수가 아닌 경우 타입 `never`)을 생성합니다.

```ts
type T0 = ConstructorParameters<ErrorConstructor>;
// type T0 = [message?: string]

type T1 = ConstructorParameters<FunctionConstructor>;  
// type T1 = string[]

type T2 = ConstructorParameters<RegExpConstructor>;
// type T2 = [pattern: string | RegExp, flags?: string]

type T3 = ConstructorParameters<any>;
// type T3 = unknown[]

type T4 = ConstructorParameters<Function>;
// Type 'Function' does not satisfy the constraint 'abstract new (...args: any) => any'.
// Type 'Function' provides no match for the signature 'new (...args: any): any'.
// type T4 = never
```

## `ReturnType<Type>`
함수 `Type`의 반환 타입으로 구성된 타입을 생성합니다.

```ts
declare function f1(): { a: number; b: string };
 
type T0 = ReturnType<() => string>;
// type T0 = string

type T1 = ReturnType<(s: string) => void>;
// type T1 = void

type T2 = ReturnType<<T>() => T>;
// type T2 = unknown

type T3 = ReturnType<<T extends U, U extends number[]>() => T>;
// type T3 = number[]

type T4 = ReturnType<typeof f1>;
// type T4 = {
//     a: number;
//     b: string;
// }

type T5 = ReturnType<any>;
// type T5 = any

type T6 = ReturnType<never>;
// type T6 = never

type T7 = ReturnType<string>;
// Type 'string' does not satisfy the constraint '(...args: any) => any'.
// type T7 = any

type T8 = ReturnType<Function>;
// Type 'Function' does not satisfy the constraint '(...args: any) => any'.
// Type 'Function' provides no match for the signature '(...args: any): any'.
// type T8 = any
```

## `InstanceType<Type>`

`Type`의 생성자 함수의 인스턴스 타입으로 구성된 타입을 생성합니다.
```ts
class C {
  x = 0;
  y = 0;
}
 
type T0 = InstanceType<typeof C>;
// type T0 = C

type T1 = InstanceType<any>;
// type T1 = any

type T2 = InstanceType<never>;
// type T2 = never

type T3 = InstanceType<string>;
// Type 'string' does not satisfy the constraint 'abstract new (...args: any) => any'.
// type T3 = any

type T4 = InstanceType<Function>;
// Type 'Function' does not satisfy the constraint 'abstract new (...args: any) => any'.
// Type 'Function' provides no match for the signature 'new (...args: any): any'.
// type T4 = any
```

## `ThisParameterType<Type>`
함수 타입의 `this` 매개변수의 타입, 또는 함수 타입에 `this` 매개변수가 없을 경우 `unknown` 을 추출합니다.

```ts
function toHex(this: Number) {
  return this.toString(16);
}
 
function numberToString(n: ThisParameterType<typeof toHex>) {
  return toHex.apply(n);
}
```

## `OmitThisParameter<Type>`
`Type`에서 `this` 매개변수를 제거합니다. `Type`에 명시적으로 선언된 `this` 매개변수가 없는 경우에, 단순히 `Type`입니다. 반면에, `this` 매개변수가 없는 새로운 함수 타입은 `Type`에서 생성됩니다. 제네릭은 사라지고 마지막 오버로드 시그니처만 새로운 함수 타입으로 전파됩니다.

```ts
function toHex(this: Number) {
  return this.toString(16);
}
 
const fiveToHex: OmitThisParameter<typeof toHex> = toHex.bind(5);
 
console.log(fiveToHex()); // 5
```

## 내장 문자열 조작 타입
- `Uppercase<StringType>`
- `Lowercase<StringType>`
- `Capitalize<StringType>`
- `Uncapitalize<StringType>`

템플릿 문자열 리터럴에서의 문자열 조작을 돕기 위해, TypeScript는 타입 시스템 내에서 문자열 조작에 사용할 수 있는 타입 집합이 포함되어 있습니다. 이 링크에서 예제를 확인하세요.

# type alias & interface
## type alias (타입 별칭)

```ts
type Person = {
  name: string,
  age: number,
}
```
- intersection 키워드인 `&`을 사용하는 방식으로도 타입 확장이 가능하다.
  - VSCode에서 타입을 지정한 부분에 마우스 오버를 하면 해당 타입에 대한 툴팁을 조회할 수 있다.
- VSCode 상에서 프리뷰 기능을 통해 해당 타입 내의 속성 정보 조회가 가능하다. (인터페이스는 인터페이스명만 조회 가능)
- 재정의 불가능

## interface
```ts
interface Person {
  name: string;
  age: number;
}
```
- 동일한 이름으로 재선언 가능 (선언 병합)
- 선언 이후의 타입 확장에도 용이하다.
- extends 키워드를 사용하여 확장된 타입 선언 가능

> Typescript 공식 문서에서는 type alias 대신 interface 키워드를 사용하여 타입을 선언할 것을 권장하고 있다.

### 변수의 타입을 인터페이스로 지정
```ts
interface Menu {
  name: string;
  price: number;
  onsale: boolean;
}
const americano: Menu = {
  name: '아메리카노',
  price: 4000,
  onsale: truem
}
```
- 옵션 속성
  - `onsale`속성을 가지고 있지 않아도 에러가 발생하지 않는다.
    ```ts
    interface Menu {
      name: string;
      price: number;
      onsale?: boolean;
    }
    const lemonade: Menu = {
      name: '아메리카노',
      price: 4000,
    }
    ```


### 함수의 구조를 인터페이스로 지정
```ts
interface OperationInterface {
  (x: number, y: number): number;
}
let add: OperationInterface;
let sub: OperationInterface;
let mul: OperationInterface;
let div: OperationInterface;

add = (x: number, y: number): number => x + y;
sub = (x: number, y: number): number => x - y;
mul = (x: number, y: number): number => x * y;
div = (x: number, y: number): number => x / y;
```
### 클래스에서 인터페이스 사용
```ts
interface PersonInterface {
  name: string;
  age: number;
}
class Person implements PersonInterface {
  name: string;
  age: number;

  constructor(name: string, age: number){
    this.name = name;
    this.age = age;
  }
}
```
### 인터페이스 상속
```ts
interface Menu {
  name: string;
  price: number;
  onsale: boolean;
}

interface SetMenu {
  name: string;
  price: number;
  onsale: boolean;
  option: string;
}
```
> 아래 코드와 동일

```ts
interface Menu {
  name: string;
  price: number;
  onsale: boolean;
}

interface SetMenu extends Menu{
  option: string;
}
```

# 타입 확정하기 (타입 좁히기 & 타입 단언)

## 타입 좁히기 (Type Narrowing)
여러 경우의 수를 가진, 보다 넓은 타입을 더 좁은(더 적은 경우의 수를 갖는) 타입으로 재정의하는 행위

### typeof 연산자
- `string`
- `number`
- `bigint`
- `boolean`
- `symbol`
- `undefined`
- `object`
- `function`

```ts
function printAll(strs: string | string[] | null) {
  if (strs && typeof strs === "object") {
    for (const s of strs) {
      console.log(s);
    }
  } else if (typeof strs === "string") {
    console.log(strs);
  }
}
```

```ts
const getWelcomeMsg = (userName?: string) => {
  if (typeof userName === 'undefined'){
    return '로그인이 필요합니다.';
  }
  return `안녕하세요, ${userName} 님!`;
}
```
`typeof null` 을 사용하였을 때는 반환값이 object 가 되므로, null 값을 체크할 때는

`if (userName === null)`
다음과 같이 체크하는 것이 좋습니다. (strictNullChecks) 😀



### in 연산자

```ts
interface Bird {
  head: 1;
  body: 1;
  wing: 2;
  leg: 2;
}
interface Person {
  head: 1;
  body: 1;
  leg: 2,
  arm: 2,
}

const getIsAnimal = (target: Cat | Bird | Person) => {
  if ('tail' in target) {
    // Cat | Bird | Person
    return true;
  }
  else if ('wing' in target){
    // Bird | Person
    return true;
  }
  else{
    // Person
    return false;
  }
}
```
`속성 in 객체명` 구문으로, 해당 속성이 객체에 존재하면 `true` 를 반환해 주는 `in` 연산자로도 타입 체크가 가능합니다. 
자바스크립트 기본 제공 문법입니다.

- 출처 [[TypeScript] Type Narrowing(타입 좁히기)](https://velog.io/@kimbangul/TypeScript-Type-Narrowing%ED%83%80%EC%9E%85-%EC%A2%81%ED%9E%88%EA%B8%B0)

### Type Predicates (타입 명제)
Type Predicates (타입 명제)를 사용하려면 함수(user-defined type guard(사용자정의 타입 가드))를 만들어야 한다. 
이 함수는 리턴타입이 `boolean`이어야 하는데 `boolean` 대신 `: person is Admin` 과 같이 is 키워드를 넣어서 정의해야 합니다!

```ts
interface User {
    type: 'user';
    name: string;
    age: number;
    occupation: string;
}

interface Admin {
    type: 'admin';
    name: string;
    age: number;
    role: string;
}

export type Person = User | Admin;

export function isAdmin(person: Person): person is Admin {
    return person.type === 'admin';
}

export function isUser(person: Person): person is User {
    return person.type === 'user';
}
```

## 타입 단언 (Type Assertion)
- 프로그래머가 컴파일러에게 내가 너보다 타입에 더 잘 알고 있고, 나의 주장에 대해 의심하지 말라고 하는 것과 같다.
- 타입 단언은 해롭다고 간주됨

### as-syntax (권장)
```ts
let someValue: unknown = "this is a string";
let strLength: number = (someValue as string).length;
```

### <>문법
```ts
let someValue: unknown = "this is a string";
let strLength: number = (<string>someValue).length;
```


# [함수 오버로딩](https://lakelouise.tistory.com/194)

# React + TS

## JSX 타입
```ts
const 박스: JSX.Element = <div></div>;
const 버튼: JSX.Element = <button></button>;
```

# React Hooks + TS

## useState
```tsx
const [count, setCount] = useState<number>(0)
```

- 유니온 타입과 사용
```tsx
const [count, setCount] = useState<number | null>(null)
```

- 인터페이스와 사용
```tsx
interface User {
  id: number,
  name: string
}

const [users, setUsers] = useState<User[] | null>(null)
```

## useRef 
```ts
const inputRef = useRef<HTMLInputElement>(null)
```
```ts
<input ref={inputRef} type="text" />
```

# 이벤트

## 클릭 이벤트
```ts
e: MouseEvent<HTMLButtonElement>
```

## 키보드 이벤트
```ts
e: KeyboardEvent<HTMLButtonElement>
```

# styled-components + TS

## styled-components 에서 props
```ts
// styled-components에 1개 props 타입지정
// const Container = styled.div< {프롭스명 : 타입지정} >`
const ImgaeListWrapper = styled.div<{ height: string }>`
  margin-top: 20px;
  width: 860px;
  height: ${props => props.height};
`;
```

# d.ts 파일 
- `declare`
- 타입만 저장하는 파일
- 자바스크립트로 컴파일되지 않음
```ts
declare module "*.png"
declare module "*.otf"
declare module "*.wav"
declare module "*.css"
declare module "*.json"

declare global {
    interface Window {
        kakao: any;
    }
}
export {};
```
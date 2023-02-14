# React Hooks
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

# TS + React + styled-components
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

# Type Narrowing
여러 경우의 수를 가진, 보다 넓은 타입을 더 좁은(더 적은 경우의 수를 갖는) 타입으로 재정의하는 행위

## typeof 연산자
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



## in 연산자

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
````
`속성 in 객체명` 구문으로, 해당 속성이 객체에 존재하면 `true` 를 반환해 주는 `in` 연산자로도 타입 체크가 가능합니다. 
자바스크립트 기본 제공 문법입니다.

- 출처 [[TypeScript] Type Narrowing(타입 좁히기)](https://velog.io/@kimbangul/TypeScript-Type-Narrowing%ED%83%80%EC%9E%85-%EC%A2%81%ED%9E%88%EA%B8%B0)

## Type Predicates (타입 명제)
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
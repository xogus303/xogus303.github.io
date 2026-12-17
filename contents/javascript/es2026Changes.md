---
startDate: '2026-12-17'
date: '2026-12-17'
series: ''
title: '2026년 JavaScript 변경사항: ES2026에서 달라진 것들'
categories: ['Javascript']
tags: ['자바스크립트', 'ES2026', 'ECMAScript']
thumbnail: '../../static/postThumbnails/postThumbnail_261217_es2026Changes.png'
summary: 'ES2026에 추가된 기능 7가지를 기존 코드와 비교해 정리했습니다'
---

> 2026년 6월 30일, ECMAScript 2026(ES2026, JavaScript의 표준 사양 17번째 판)이 승인되었습니다. 이 글은 ES2026에 추가된 7가지 기능을 기존 코드와 비교해 기록한 글입니다.

### 1. Map.getOrInsert: 없으면 넣고 가져오기

`Map`은 키와 값을 쌍으로 저장하고 넣은 순서를 기억하는 객체입니다. 일반 객체와 달리 함수나 객체도 키로 쓸 수 있고, `size`로 개수를 바로 알 수 있습니다.

```js
// 기존
if (!map.has(key)) map.set(key, []);
map.get(key).push(item);

// ES2026
map.getOrInsert(key, []).push(item);
```

키가 이미 있으면 저장된 값을 그대로 돌려줍니다. 값이 `undefined`여도 덮어쓰지 않습니다.

기본값을 만드는 비용이 크다면 `getOrInsertComputed`를 씁니다. 전달한 함수는 키가 없을 때만 실행됩니다.

```js
map.getOrInsertComputed(key, () => createExpensiveValue());
```

`WeakMap`(객체를 키로 쓰며, 키 객체가 더 이상 참조되지 않으면 항목도 정리될 수 있는 컬렉션)에도 같은 메서드가 추가되었습니다.

### 2. Array.fromAsync: 비동기 값을 배열로 모으기

```js
// 기존
const items = [];
for await (const item of fetchPages()) {
  items.push(item);
}

// ES2026
const items = await Array.fromAsync(fetchPages());
```

`Promise.all`을 대신하는 기능은 아닙니다. `Array.fromAsync`는 값을 순서대로 하나씩 기다리고, `Promise.all`은 여러 작업을 동시에 기다립니다.

### 3. Iterator.concat: 이터러블 이어 붙이기

이터러블은 배열, Set처럼 값을 차례로 꺼낼 수 있는 객체입니다. 기존에는 제너레이터(값을 하나씩 내보내는 함수)를 만들어 이어 붙였습니다.

```js
// 기존: yield*는 다른 이터러블의 값을 차례로 모두 내보냅니다
function* chain() {
  yield* a;
  yield* b;
}
const iterator = chain();

// ES2026
const iterator = Iterator.concat(a, b);
```

`[...a, ...b]`는 새 배열을 한 번에 만들지만, `Iterator.concat`은 값이 필요할 때 하나씩 꺼냅니다.

### 4. Math.sumPrecise: 오차를 줄인 합계

JavaScript의 숫자는 64비트 부동소수점(정해진 칸에 부호, 크기, 자릿수를 나눠 담는 방식)입니다. 담을 수 있는 유효숫자가 10진수로 약 15~17자리라서, 아주 큰 수에 작은 수를 더하면 작은 수가 사라질 수 있습니다.

```js
const numbers = [1e20, 0.1, -1e20]; // 1e20은 1 뒤에 0이 20개인 수

numbers.reduce((sum, n) => sum + n, 0); // 0
Math.sumPrecise(numbers);               // 0.1
```

`reduce`는 더할 때마다 반올림합니다. `Math.sumPrecise`는 정확히 더한 것과 같은 결과를 내도록 마지막에 한 번만 반올림합니다.

저장할 때부터 생긴 오차는 없애지 못합니다. `0.1`과 `0.2`는 2진수로 정확히 저장할 수 없어서 결과가 그대로입니다.

```js
Math.sumPrecise([0.1, 0.2]); // 0.30000000000000004
```

### 5. Error.isError: 진짜 에러인지 확인하기

`catch`에는 문자열 등 어떤 값이든 올 수 있어서, 에러 객체인지 확인할 때가 있습니다. 기존에는 `instanceof`를 썼습니다.

```js
try {
  doSomething();
} catch (e) {
  if (e instanceof Error) console.log(e.message); // 기존
  if (Error.isError(e)) console.log(e.message);   // ES2026
}
```

`instanceof`는 프로토타입 체인(객체의 상속 연결고리)에 `Error.prototype`이 있는지 확인합니다. 그래서 두 경우에 원하는 결과가 나오지 않습니다.

iframe은 별도의 실행 환경(realm)이라 자기만의 `Error`를 가집니다. iframe에서 만든 에러의 체인에는 메인 페이지의 `Error.prototype`이 없어 `false`가 됩니다.

반대로 에러가 아닌 객체도 체인만 연결하면 통과합니다.

```js
const fake = Object.create(Error.prototype);

fake instanceof Error; // true
Error.isError(fake);   // false
```

`Error.isError`는 체인 대신, 에러 생성자가 객체에 남긴 내부 표식을 확인합니다.

### 6. Uint8Array의 Base64·Hex 변환

`Uint8Array`는 0~255 사이의 숫자(바이트)를 담는 배열로, 파일 같은 이진 데이터를 다룰 때 씁니다. Base64는 이런 데이터를 64개의 문자로 바꿔 적는 방식이고, Hex는 16진수로 적는 방식입니다.

```js
const bytes = new Uint8Array([72, 105]); // "Hi"

// 기존
const base64 = btoa(String.fromCharCode(...bytes));
const decoded = Uint8Array.from(atob(base64), (c) => c.charCodeAt(0));

// ES2026
const base64 = bytes.toBase64();               // "SGk="
const decoded = Uint8Array.fromBase64(base64);
bytes.toHex();                                 // "4869"
```

기존에는 바이트를 문자열로 바꾼 뒤(`String.fromCharCode`) `btoa`로 인코딩했습니다. `...`는 배열 요소를 낱개 인자로 펼치는 문법이라, 배열이 아주 크면 에러가 날 수 있습니다.

파일을 JSON에 담아 보내거나, 해시값을 문자열로 표시할 때 쓸 수 있습니다.

```js
// 파일을 JSON 본문에 담기
const fileBytes = new Uint8Array(await file.arrayBuffer());
const body = JSON.stringify({ data: fileBytes.toBase64() });

// SHA-256 해시를 16진수 문자열로
const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(text));
const hex = new Uint8Array(hash).toHex();
```

Base64는 용량이 약 33% 늘어나므로 큰 파일은 `FormData` 업로드가 유리합니다.

### 7. JSON 원본 텍스트 접근과 JSON.rawJSON

JavaScript의 `Number`가 정확히 표현할 수 있는 정수에는 한계(`9007199254740991`)가 있습니다. 이보다 큰 ID를 JSON으로 받으면 값이 틀어질 수 있습니다.

`JSON.parse`의 두 번째 인자인 reviver(값을 하나씩 가공하는 함수)는 원래 있던 기능입니다. ES2026에서는 reviver에 세 번째 인자 `context`가 추가되어, 변환 전 원본 글자를 볼 수 있습니다.

```js
const text = '{"id":9007199254740993}';

// 기존
JSON.parse(text).id; // 9007199254740992

// ES2026
const data = JSON.parse(text, (key, value, context) =>
  key === 'id' ? BigInt(context.source) : value
);
data.id; // 9007199254740993n (BigInt: 큰 정수를 위한 타입)
```

`JSON.rawJSON`은 `JSON.stringify`가 문자열을 따옴표 없이 그대로 쓰게 합니다.

```js
const big = 9007199254740993n;

JSON.stringify({ id: big });                       // TypeError
JSON.stringify({ id: String(big) });               // {"id":"9007199254740993"}
JSON.stringify({ id: JSON.rawJSON(String(big)) }); // {"id":9007199254740993}
```

받는 쪽이 원본 텍스트를 읽지 않고 파싱하면 값이 다시 틀어지므로, 서버와 형식을 맞춰야 합니다.

### 지원 버전

| 기능 | Chrome | Firefox | Safari | Node.js |
|---|---|---|---|---|
| getOrInsert | 145 | 144 | 26.2 | 26.0 |
| Array.fromAsync | 121 | 115 | 16.4 | 22.0 |
| Iterator.concat | 146 | 147 | 26.4 | 26.0 |
| Math.sumPrecise | 147 | 137 | 26.2 | 미지원 |
| Error.isError | 134 | 138 | 18.4 (부분) | 24.3 |
| Base64·Hex | 140 | 133 | 18.2 | 25.0 |
| JSON 원본 접근·rawJSON | 114 | 135 | 18.4 | 21.0 |

2026년 12월 MDN 호환성 데이터 기준입니다. Safari의 `Error.isError`는 `DOMException`(브라우저 API가 던지는 에러 객체)에 `false`를 돌려주는 제한이 있습니다.

### ES2027로 넘어간 기능: Temporal과 using

올해 완성 단계(Stage 4)에 도달했지만 ES2026에는 담기지 않고 ES2027에 포함될 예정인 기능도 있습니다.

**Temporal**은 `Date`를 대신할 날짜·시간 API입니다. `Date`는 값을 직접 바꾸지만, Temporal 객체는 바뀌지 않고 새 객체를 돌려줍니다.

```js
// Date: 원본이 바뀝니다
const date = new Date(2026, 11, 17);
date.setDate(date.getDate() + 30);

// Temporal: 원본은 그대로입니다
const today = Temporal.PlainDate.from('2026-12-17');
const later = today.add({ days: 30 }); // 2027-01-16
```

**using**은 블록을 벗어날 때 자원을 자동으로 정리하는 선언입니다. 정리 방법은 `[Symbol.dispose]()` 메서드에 적습니다.

```js
// 기존
const connection = openConnection();
try {
  connection.send('hello');
} finally {
  connection.close();
}

// using: openConnection()이 [Symbol.dispose]를 가진 객체를 돌려줄 때
{
  using connection = openConnection();
  connection.send('hello');
} // 여기서 자동으로 정리됩니다
```

두 기능 모두 Chrome, Firefox, Node.js 26에서는 쓸 수 있지만 Safari 정식 버전에서는 아직 지원되지 않습니다.

## 참고자료

- [Ecma International: 새 표준 승인 발표](https://ecma-international.org/news/ecma-international-approves-new-standards-14/)
- [TC39 Finished Proposals](https://github.com/tc39/proposals/blob/main/finished-proposals.md)
- [TC39: Upsert](https://github.com/tc39/proposal-upsert)
- [TC39: Array.fromAsync](https://github.com/tc39/proposal-array-from-async)
- [MDN: Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN: Iterator.concat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/concat)
- [MDN: Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
- [TC39: Math.sumPrecise](https://github.com/tc39/proposal-math-sum)
- [MDN: Error.isError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/isError)
- [TC39: Uint8Array Base64](https://github.com/tc39/proposal-arraybuffer-base64)
- [TC39: JSON.parse source text access](https://github.com/tc39/proposal-json-parse-with-source)
- [TC39: Temporal](https://github.com/tc39/proposal-temporal)
- [MDN: using](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/using)

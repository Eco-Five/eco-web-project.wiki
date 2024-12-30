## **1. 콜백(Callback)**
콜백 함수는 다른 함수의 파라미터에서 호출되는 함수입니다. 순차적 실행이나 작업 흐름 제어에 사용됩니다.
- 동기적 콜백 : 즉시 호출되는 콜백으로, 주로 일반적인 함수 호출이나 배열 메서드(`forEach, map, filter`) 등에서 사용됩니다.
- 비동기적 콜백 : 타이머, 네트워크 요청, 이벤트 처리 등에서 동작하며, `Event Loop`에 의해 **`Callback Queue`**에 추가되고, **`Call Stack`**이 비었을 때 실행됩니다.
- 비동기 작업은 언제 끝날지 모르기 때문에, 결과를 처리할 함수를 미리 파라미터에 전달하고, 작업이 끝나면 호출되게 합니다. 
- 그 사이에 메인 코드의 흐름은 계속 실행됩니다!

```javascript
// 여기서 function() 부분이 콜백함수 입니다.
document.querySelector('.button').addEventListener('click', function() {
});

// 콜백지옥~!
setTimeout(funciton (
   function (
      function () {

      }) {
   }) {
}, 1000);
```

<br />

## **2. 프로미스(Promise)**
- 콜백함수를 사용하면 함수가 중첩되고 복잡성이 증가합니다.
- `Promise`는 이런 단점을 개선하여 코드 가독성을 향상시키고, 에러 처리를 가능하게 했습니다.
- 그리고 `Promise`는 상태값을 가지고 있습니다. [상태값: 대기(pending), 이행(fulfilled), 거절(rejected)]
- 보통 API 요청할 때 사용하는 fetch() 함수가 `Promise` 객체를 반환하며, `.then`을 사용할 수 있습니다. 
```javascript
// 아래 코드는 프로미스 함수를 생성하는 코드입니다.
// 프로미스 함수안에 인자로 콜백함수가 들어가 있는 것을 볼 수 있습니다.
const myPromise = new Promise((resolve, reject) => {
     // 이 안에서 비동기 작업을 처리합니다.
})

// 생성된 프로미스 함수를 호출하는 코드입니다.
// 메서드를 연속적으로 호출할 수 있는데, 이를 Promise chaining이라고 부릅니다.
// 이 방법으로 콜백중첩(콜백지옥)으로 인한 코드 가독성을 완화시킬 수 있습니다.
myPromise
   .then((결과값) => { return 결과값1 })
   .then((결과값1) => { return 결과값2 })
   .catch((에러값) => {})
   .finally((실행값) => {})
```

<br />

## **3. async/await**
- `async/await`은 `Promise`를 기반으로 비동기 코드를 동기식 코드처럼 작성할 수 있게 도와줍니다.
- `Promise`를 기반이므로 반환객체는 Promise의 resolve, reject와 같은 콜백함수가 처리됩니다.
- `async`는 비동기 작업을 처리할 함수를 선언합니다.
- `await`은 `async` 함수 내에서 비동기 작업 결과를 기다리며, 작업이 완료되면 결과값을 반환합니다.

```javascript
async function runAsyncAwait() {
   const user = await getUser(1);
   if (user) {
      console.log('user: ', user)
   } else {
      console.log('유저가 없어요!')
   }
}

// 비동기 함수 호출 시, await을 붙이는 이유는 Promise의 결과를 반환받기 위해서 입니다.
const runAsync = await runAsyncAwait()
```
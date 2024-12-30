## **1. 콜백(Callback)**
- 간단히 말하면 함수 안에 파라미터로 들어가는 함수를 의미하며, 함수를 순차적으로 실행하고 싶을 때 사용합니다.
- 콜백함수는 일반적인 함수 호출이나, 배열 메서드(`forEach, map, filter`)에서는 동기적으로 진행되고,
- 타이머, 네트워크 요청, 이벤트 처리 등의 작업은 비동기적으로 처리됩니다. (Callback Queue -> Call Stack)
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
- 프로미스 기반으로 비동기 코드를 동기식 코드처럼 작성할 수 있게 합니다.
- await은 프로미스가 해결될 때까지 대기합니다.

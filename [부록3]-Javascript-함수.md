### `function() {}`와 `() => {}` 함수에서의 this 특징
> 화살표 함수는 자기 자신만의 this를 갖지 않고, 상위 스코프의 this를 따라갑니다. 이는 화살표 함수가 일반 함수와 달리 this 바인딩 방식을 고정하기 때문입니다.

```javascript
// 일반함수(function)는 "누가 호출했느냐"에 따라 this가 결정됨(동적)
// 아래에서 this는 ogj 객체를 가리킵니다.
const obj = {
   name: 'MyObject',
   showName: function() {
      console.log(this.name);
   }
}
obj.showName();  // MyObject


// 화살표 함수는 상위 스코프의 this를 따라감
// obj 내부가 아니라 전역 스코프를 따라가므로 this.name이 없음
const obj = {
    name: 'MyObject',
    showName: () => {
        console.log(this.name); // 여기서 this는 obj가 아닌 상위 스코프의 this를 가리킴
    },
};

obj.showName(); // undefined (브라우저에서는 window.name)
```


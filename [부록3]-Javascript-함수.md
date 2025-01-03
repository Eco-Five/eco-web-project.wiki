### `function() {}`와 `() => {}` 함수에서의 this 특징
> 화살표 함수는 자기 자신만의 this를 갖지 않고, 상위 스코프의 this를 따라갑니다. 이는 화살표 함수가 일반 함수와 달리 this 바인딩 방식을 고정하기 때문입니다.

```javascript
// 아래 예시의 numf2 함수를 화살표 함수로 바꿔 비교해보면 이해에 도움이 되실 것 같습니다.
const numbers1 = {
    num1 : [1,2],

    numf1 : function() { 
        console.log(this)    
        const numbers2 = {
            num2: [5, 6],

            numf2 : function() {
                console.log(this)
        }}

        numbers2.numf2()
}}

numbers1.numf1()
```


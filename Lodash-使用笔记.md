## Lodash 使用笔记

- [_.isNil(value)](https://lodash.com/docs/4.17.4#isNil ( lodash/lodash#1364))

    判断是否是 undefined 或 null
- [_.isEmpty(value)](https://lodash.com/docs/4.17.5#isEmpty)

    判断object ? {} , array? []

- [_.toString(value)](https://lodash.com/docs/4.17.4#toString)

    任意对象转化为字符串
- [_.assign(object, [value])](https://lodash.com/docs/4.17.4#assign)

    把源对象(sources)的属性分配到目标对象(object)，源对象会从左往右地调用，后面对象的属性会覆盖前面的
- [_.times(n, () => {}](https://lodash.com/docs/4.17.4#times)

    循环，N为次数

- [_.concat(n, () => {}](https://lodash.com/docs/4.17.5#concat)

    创建一个新的连接数组
```javascript
var array = [1];
var other = _.concat(array, 2, [3], [[4]]);
 
console.log(other);
// => [1, 2, 3, [4]]
 
console.log(array);
// => [1]
```

### 过滤相关的方法，find & filter & includes区别

- [_.find(object,  {key:value} )](https://lodash.com/docs/4.17.4#find)
   _.find(object, () => { return  ...});
   _.find(object, 'key/value');

   Returns注意！find 只返回#第一个#找到的值！找不到返回undefined.
- [_.filter(object,  {key:value} )](https://lodash.com/docs/4.17.4#filter)
   用法与find一致!Returns 返回的是全部找到的值！
- [_.includes(object,  {key:value} )](https://lodash.com/docs/4.17.4#includes)
   用法与find一致! Return 返回的是布尔值 true , false
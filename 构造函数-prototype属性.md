ES5：javascript中不是基于‘类的'，而是通过构造函数（constructor）和原型链（prototype chains）实现的。
ES6：class可以看作只是一个语法糖，它的绝大部分功能，ES5都可以做到，新的class写法只是让原型对象的写法更加清晰、更像面向对象编程的语法而已。

1.构造函数的简单介绍
构造函数的特点有：
　　　　a：构造函数的函数名首字母必须大写。
　　　　b：内部使用this对象，来指向将要生成的对象实例。
　　　　c：使用new操作符来调用构造函数，并返回对象实例。
　　看一个最简单的一个例子。
```
function Person(){
 this.name = 'keith';
} 
 var boy = new Person();
console.log(boy.name); //'keith'
```
ES5：javascript中不是基于‘类的'，而是通过构造函数（constructor）和原型链（prototype chains）实现的。
ES6：class可以看作只是一个语法糖，它的绝大部分功能，ES5都可以做到，新的class写法只是让原型对象的写法更加清晰、更像面向对象编程的语法而已。

1.构造函数的简单介绍,看一个最简单的一个例子。
构造函数的特点有：
- 构造函数的函数名首字母必须大写。
- 内部使用this对象，来指向将要生成的对象实例。
- 使用new操作符来调用构造函数，并返回对象实例。

```
function Person(){
 this.name = 'keith';
} 
 var boy = new Person();
console.log(boy.name); //'keith'
```

2.构造函数的缺点
所有的实例对象都可以继承构造函数中的属性和方法。但是，同一个对象实例之间，无法共享属性
```
function Person(name,height){
 this.name=name;
 this.height=height;
 this.hobby=function(){
 return 'watching movies';
}
 } 
var boy=new Person('keith',180);
 var girl=new Person('rascal',153); 
 console.log(boy.name); //'keith'
 console.log(girl.name); //'rascal'
 console.log(boy.hobby===girl.hobby); //false
```
3.prototype属性的作用
为了解决构造函数的对象实例之间无法共享属性的缺点，js提供了prototype属性。

```
function Person(name,height){
this.name=name;
this.height=height;
} 
Person.prototype.hobby=function(){
return 'watching movies';
}
var boy=new Person('keith',180);
var girl=new Person('rascal',153); 
console.log(boy.name); //'keith'
console.log(girl.name); //'rascal'
console.log(boy.hobby===girl.hobby); //true
```
原型对象的作用，就是定义所有对象实例所共享的属性和方法。prototype，对于构造函数来说，它是一个属性；对于对象实例来说，它是一个原型对象。

4.ES5-》ES6
```
//ES6

class User {
  constructor(firstName, lastName) {
    this.firstName = firstName
    this.lastName = lastName
  }

  fullName() {
    return `${this.firstName} ${this.lastName}`
  }
}

let user = new User('David', 'Chen')
user.fullName()  // David Chen

```
以上的类定义语法非常直观，它跟以下的 ES5 语法是一个意思：

```
\\ES5
function User(firstName, lastName) {
  this.firstName = firstName
  this.lastName = lastName
}

User.prototype.fullName = function() {
  return '' + this.firstName + this.lastName
}

```
## Router()

```javascript
//适配任何路由规则请传递给这个路由器。  
router.use(function(req,res,next){  
   // ... 一些中间的逻辑操作，就像其他的中间件。  
   next();  
});  
//当处理任何以"/events"结束的请求  
//取决于路由器在哪里被使用。  
router.get('/events',function(req,res,next){  
    //....  
});  
```

顺序将会是非常重要的，它们是被顺序调用的，因此这将定义中间件的优先级。
例如通常”express.logger()”是您想最先调用的中间件，来记录所有的请求。
```javascript
router.use(logger())；  
router.use(express.static(__dirname + '/public'));  
router.use(function(req,res){  
    res.send('Hello');  
}); 


```

下面是一个最简单server例子
```
import express from "express";//引入express

const app = express();//定义一个application


app.use(express.static('../public'));
app.get('/', (req, res) => {//请求server时，response。‘/’是路由，require，response
    res.send('Hello World');
 })

const server = app.listen(8523);//定义server 端口
console.log("Please open http://localhost:8523" );

```
## 全局对象

- global 在浏览器 JavaScript 中，通常 window 是全局对象， 而 Node.js 中的全局对象是 global，所有全局变量（除了 global 本身以外）都是 global 对象的属性。
- __filename "__filename" 表示当前正在执行的脚本的文件名。
- __dirname "__dirname" 表示当前正在执行的脚本的文件名。
- setTimeout(cb, ms) setTimeout() 只执行一次指定函数 ,clearTimeout(t)停止一个之前通过 setTimeout() 创建的定时器
- setInterval(cb, ms) setInterval() 方法会不停地调用函数，直到 clearInterval() 被调用或窗口被关闭。
- Process 属性 http://www.runoob.com/nodejs/nodejs-global-object.html
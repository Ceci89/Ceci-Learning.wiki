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
1 router.use(logger())；  
2 router.use(express.static(__dirname + '/public'));  
3 router.use(function(req,res){  
4     res.send('Hello');  
5 }); 


```
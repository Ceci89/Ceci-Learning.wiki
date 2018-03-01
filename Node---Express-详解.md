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
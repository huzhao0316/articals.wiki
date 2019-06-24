### Call的作用

> call方法使用一个指定的this及单独给出的一个或多个参数来调用一个方法。
举个例子：
> 
    var obj={
       value:"123"
    };
    function testFun(){
      console.log(this.value);
    }
    testFun.call(a);//123

注意：
1.call改变了this的指向，调用后this指向了obj对象；
2、obj执行了方法testFun。

### 模拟实现第一步
> 
     var obj={
       value:"123"，
       testFun:function(){
         console.log(this.value);
       }
    };
    obj.testFun();//123

把testFun变成obj的一个方法，并且this指向了obj，得出的结果跟上面一样。顺着这个思路可以这样：
> 
    obj.fn=testFun;//把testFun变成obj的一个方法
    obj.fn();      //执行方法
    delete obj.fn; //执行后删除，不影响原有对象

### 开始实现
> 
     Function.prototype.mycall=function(context){
         context.fn=this;
         context.fn();
         delete context.fn;
     }

测试一下：
> 
    var obj={
       value:"123"
    };
    function testFun(){
       console.log(this.value);
    }
    testFun.mycall(obj);//123

### 模拟实现第二步
函数通常有自己的参数，上述方法不支持参数的传递。
>     
    Function.prototype.mycall=function(context){
      var args=Array.prototype.slice.call(arguments,1);
       context=context||window
       context.fn=this;
       var result=context.fn(...args)
       delete context.fn;
       return result;
     }

    var obj={
       value:"123"
    };
    function testFun(name,age){
      console.log(this.value);//123
      console.log(name);//"hello"
    }
    testFun.mycall(obj,"hello",32);

### Apply
> Apply方法是调用一个给定指定this的函数，该函数以一个数组或者类数组作为参数。Apply与Call的区别就在于call提供的参数列表，而Apply提供的是一个数组参数。

根据上述描述就很清楚的知道，apply的实现仅仅需要在参数上做下处理
> 
     Function.prototype.myApply=function(context){
        context=context||window
        context.fn=this;
        let result;
        if(arguments[1]){
           result=context.fn(...arguments[1]);
        }else{
           result=context.fn();
        }
        delete context.fn;
        return result;
    }


    var obj={
       value:"123"
    };
    function testFun(name,age){
       console.log(this.value);
       console.log(name)
    }
    testFun.myApply(obj,["hello","123"]);

### Bind
> Bind方法会返回一个新的方法，在调用时设置this为指定的参数，并在调用新函数时，将给定的参数列表作为原函数的参数列表的前若干项。

    var a = {
    b: function() {
      var func = function() {
        console.log(this.c);
      }
      func();
    },
    c: 'hello'
   }
   
   a.b(); // undefined 这里的this指向的是全局作用域
   console.log(a.c); // hello

要在func中访问c值，不使用bind我们一般会这样处理，在函数外层临时存储this：
> 
      var a = {
       b: function() {
         var _this = this; // 通过赋值的方式将this赋值给_this
         var func = function() {
           console.log(_this.c);
         }
         func();
       },
       c: 'hello'
     }

      a.b(); // hello
      console.log(a.c); // hello

使用bind方法后：
> 
    var a = {
       b: function() {
         var func = function() {
           console.log(this.c);
         }.bind(this);//绑定外层this
         func();
       },
       c: 'hello'
     }

     a.b(); // hello
     console.log(a.c); // hello

### 原生js实现bind
> 
    Function.prototype.myBind=function(context){
     var self=this;//保存原函数引用
     var args=Array.prototype.slice.call(arguments,1);//原函数参数
     return function(){
       var tempArgs=Array.prototype.slice.call(arguments);//返回函数的参数
       var newArgs=args.concat(tempArgs);
       self.apply(context,newArgs);//修改this指向context
     }
    }

    var obj={
       value:"123",
       getValue:function(name,age,adrress){
         console.log(this.value)
         console.log(name)
         console.log(age)
         console.log(adrress)
       }
    }

    var obj2={
      value:"456"
    }
obj.getValue.myBind(obj2,"hello",2)("wuhan")
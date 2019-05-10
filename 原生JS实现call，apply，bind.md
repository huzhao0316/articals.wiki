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




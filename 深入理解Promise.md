ES6中Promise使用的概率还是非常高的，面试中也会经常遇到，那么Promise究竟是什么，如何使用，其原理又是什么呢？

### Promise是什么？
> Promise对象用于表示一个**异步操作**的**最终状态**（完成或失败），以及该异步操作的**结果值**。

### 语法
new Promise( function(resolve, reject) {...} /* executor */  );

**参数：executor**

executor是一个带有resolve和reject参数的函数，Promise构造函数创建时会立即调用executor函数，执行executor函数时resolve和reject这两个函数会以参数的方式传递进去。resolve函数会将promise状态设置为fullfilled，reject函数会将状态设置为rejected。executor函数内部通常会执行一些异步操作，异步操作结束后（成功或失败）要么调用resove将状态修改为fullfilled，要么调用reject将状态修改为rejected。

### Promise状态

一个Promise有三种状态：

1、pending：初始状态；

2、fullfilled：成功状态；

3、rejected：失败状态

![](https://mdn.mozillademos.org/files/8633/promises.png)

### 方法

> Promise.all(iterable)

Promise.all方法用于将多个 Promise 实例，包装成一个新的 Promise 实例。

Promise.all的参数是一个包含promise实例的数组，如果数组中有元素不是promise实例，会调用Promise.resolve方法，将参数转为 Promise 实例，再进一步处理。如下：

const p = Promise.all([p1, p2, p3]);

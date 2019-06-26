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

Promise.all(iterable) 方法返回一个 Promise 实例，此实例在 iterable 参数内所有的 promise 都“完成（resolved）”或参数中不包含 promise 时回调完成（resolve）；如果参数中  promise 有一个失败（rejected），此实例回调失败（reject），失败原因的是第一个失败 promise 的结果。如下：

> 
    var p1 = Promise.resolve(3);
    var p2 = 1337;
    var p3 = new Promise((resolve, reject) => {
       setTimeout(resolve, 100, 'foo');
    }); 

    Promise.all([p1, p2, p3]).then(values => { 
      console.log(values); // [3, 1337, "foo"] 
    });

如果参数中包含非 promise 值，这些值将被忽略，但仍然会被放在返回数组中。

> Promise.race(iterable)

Promise.race(iterable) 方法返回一个 promise，一旦迭代器中的某个promise解决或拒绝，返回的 promise就会解决或拒绝。
通俗的解释就是谁先返回就用谁，管它是成功还是失败。

> Promise.reject(reason)

Promise.reject(reason)方法返回一个带有拒绝原因reason参数的Promise对象。

> 
    Promise.reject("Testing static reject").then(function(reason) {
      // 未被调用
    }, function(reason) {
      console.log(reason); // "Testing static reject"
    });

> Promise.resolve(value)

Promise.resolve(value)方法返回一个以给定值解析后的Promise 对象。但如果这个值是个thenable（即带有then方法），返回的promise会“跟随”这个thenable的对象，采用它的最终状态（指resolved/rejected/pending/settled）；如果传入的value本身就是promise对象，则该对象作为Promise.resolve方法的返回值返回；否则以该值为成功状态返回promise对象。

> 
    Promise.resolve("Success").then(function(value) {
      console.log(value); // "Success"
    }, function(value) {
      // 不会被调用
    });
    
    var p = Promise.resolve([1,2,3]);
    p.then(function(v) {
     console.log(v[0]); // 1
    });

> Promise.prototype.catch()

catch() 方法返回一个Promise，并且处理拒绝的情况。

> Promise.prototype.finally()

finally() 方法返回一个Promise。在promise结束时，无论结果是fulfilled或者是rejected，都会执行指定的回调函数。这为在Promise是否成功完成后都需要执行的代码提供了一种方式。
这避免了同样的语句需要在then()和catch()中各写一次的情况。
> 
    let isLoading = true;

    fetch(myRequest).then(function(response) {
       
    })
     .then(function(json) { /* process your JSON further */ })
     .catch(function(error) { console.log(error); })
     .finally(function() { isLoading = false; });

> Promise.prototype.then()

then() 方法返回一个新的Promise 。它最多需要有两个参数：Promise 的成功和失败情况的回调函数。

> 
    p.then(onFulfilled, onRejected);

    p.then(function(value) {
       // fulfillment
    }, function(reason) {
     // rejection
    });

**onFulfilled**

当Promise变成接受状态（fulfillment）时，该参数作为回调函数被调用。该函数有一个参数，即接受的最终结果（the fulfillment  value）。如果传入的 onFulfilled 参数类型不是函数，则会在内部被替换为(x) => x ，即原样返回 promise 最终结果的函数。

**onRejected**

当Promise变成拒绝状态（rejection ）时，该参数作为回调函数被调用。该函数有一个参数,，即拒绝的原因（the rejection reason）。

### 延伸的几个问题
1、Promise在任务队列中属于macrotask还是microtask？
先看一段代码：
> 
      setTimeout(function () {
        console.log('setTimeout');
      }, 0);

      Promise.resolve().then(function () {
          console.log('promise1');
      }).then(function () {
          console.log('promise2');
      });
面试官似乎很喜欢考这种问题，这段代码的结果是：promise1，promise2,setTimeout。为什么？。在执行任务队列时，JS 引擎会将所有任务按照类别分到两个队列中，首先在 macrotask 的队列（也叫 task queue）中取出第一个任务，执行完毕后取出 microtask 队列中的所有任务顺序执行；之后再取 macrotask 任务，周而复始，直至两个队列的任务都取完。Promise属于microtask，setTimeout属于macrotask，所以先执行的promise。




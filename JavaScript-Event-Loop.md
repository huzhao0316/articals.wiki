最近看到Event Loop这个词出现的频率有点高，于是查阅各方资料在此记录一下。

先不说概念，我们来看段代码：

> 
 console.log('script start');

setTimeout(function() {
  console.log('setTimeout');
}, 0);

Promise.resolve().then(function() {
  console.log('promise1');
}).then(function() {
  console.log('promise2');
});

console.log('script end');


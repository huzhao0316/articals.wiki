### 什么的JWT
 Json web token（JWT）是为了网络应用环境间传递声明而执行的一种基于JSON的开发标准（RFC 7519），该token被设计为紧凑且安全的，特别适用于分布式站点的单点登陆（SSO）场景。JWT的声明一般被用来在身份提供者和服务提供者间传递被认证的用户身份信息，以便于从资源服务器获取资源，也可以增加一些额外的其它业务逻辑所必须的声明信息，该token也可直接被用于认证，也可被加密。

### 为什么用JWT
我们知道http协议是无状态的，通常我们为了进行用户认证，流程大概如下：

1. 客户端发送用户名和密码给服务器；
2. 服务器接验证通过后，会将当前会话（session）中保存用户信息；
3. 服务器向客户端发送一个session_id作为会话凭证，并写入cookie；
4. 用户每次请求从cookie中获取session_id并发送给服务器；
5. 服务器验证session_id，查询用户信息；

**session认证的缺点：**

* 难以拓展

用户认证之后，服务端做认证记录，如果认证的记录被保存在内存的话，这意味着用户下次请求还必须要请求在这台服务器上，这样才能拿到授权的资源，这样在分布式的应用上，响应的限制了负载均衡器的能力，也意味着限制了应用的扩展性。

* CSRF
因为是基于cookie来进行用户识别的，cookie如果被截获，用户就会很容易受到跨站请求伪造的攻击。

### JWT原理
基于token的鉴权机制类似于http协议也是无状态的，它不需要在服务端去保留用户的认证信息或会话信息。这也就意味着机遇tokent认证机制的应用不需要去考虑用户在哪一台服务器登陆了，这就为应用的扩展提供了便利。
1. 用户使用账户和密码请求服务器；
2. 服务器验证用户信息；
3. 服务器验证通过后返回唯一token给客户端；
4. 客户端保存token，并每次请求带上；
5. 服务器验证token，并返回数据；

这个token必须要在每次请求时发送给服务器，它应该保存在请求头中，另外，服务器要支持CORS（跨来源资源共享）策略，一般我们在服务端这么做就可以了 Access-Control-Allow-Origin：*

### JWT的构成
JWT是由三部分构成，将这三段信息文本用链接构成了JWT字符串。就像这样
> 
    eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.
    eyJVc2VySWQiOjEyMywiVXNlck5hbWUiOiJhZG1pbiJ9.
    Qjw1epD5P6p4Yy2yju3-fkq28PddznqRj3ESfALQy_U

第一部分我们称它为头部（header）第二部分我们称其为载荷（payload，类似于飞机上承载的物品），第三部分是签证（signature）

![](https://www.wangbase.com/blogimg/asset/201807/bg2018072303.jpg)

> ### Header
JWT的头部承载的两部分信息：

* 声明类型，这里是jwt
* 声明加密的算法，通常直接使用HMAC SHA256

> 
    {
     'typ':'JWT',
     'alg':'HS256'  
    }

然后将头部进行base64加密（该加密是可以对称解密的），构成了第一部分

`eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9`

> ### plyload

Payload 部分也是一个 JSON 对象，用来存放实际需要传递的数据。JWT 规定了7个官方字段，供选用。

* iss (issuer)：签发人
* exp (expiration time)：过期时间
* sub (subject)：主题
* aud (audience)：受众
* nbf (Not Before)：生效时间
* iat (Issued At)：签发时间
* jti (JWT ID)：编号

> ### Signature

Signature 部分是对前两部分的签名，防止数据篡改。

首先，需要指定一个密钥（secret）。这个密钥只有服务器才知道，不能泄露给用户。然后，使用 Header 里面指定的签名算法（默认是 HMAC SHA256），按照下面的公式产生签名。

>  
    HMACSHA256(
    base64UrlEncode(header) + "." +
    base64UrlEncode(payload),
    secret)    

>  注意：secret是保存在服务器端的，jwt的签发也是在服务端的，secret就是用来进行jwt的签发和jwt的验证，所以它就是你服务端的私钥，在任何场景都不应该流露出去，一旦客户端得知这个secret，那就意味着客户端可以自我签发jwt了

一般是在请求头里加入Authorization，并加上Bearer标注：

>     fetch('api/user/1', {
        headers: {
          'Authorization': 'Bearer ' + token
        }
      })

![](https://images2017.cnblogs.com/blog/1147658/201711/1147658-20171118202151718-1630139158.png)

### 总结
* 因为json的通用性，所以JWT是可以跨语言支持的，像C#，JavaScript，NodeJS，PHP等许多语言都可以使用
* 因为由了payload部分，所以JWT可以在自身存储一些其它业务逻辑所必要的非敏感信息
* 便于传输，jwt的构成非常简单，字节占用很小，所以它是非常便于传输的
* 它不需要在服务端保存会话信息，所以它易于应用的扩展
* 不应该在jwt的payload部分存储敏感信息，因为该部分是客户端可解密的部分
* 保护好secret私钥。该私钥非常重要
* 如果可以，请使用https协议
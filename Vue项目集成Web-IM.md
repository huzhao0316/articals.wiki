IM是环信的一个即时通讯服务，很多客户端也会集成，因为业务关系需要在web中开发即时聊天并与客户端同步消息，于是需要将web IM服务集成到网页中。IM也提供了基础的web版服务，具体可见：[http://docs-im.easemob.com/im/web/intro/start](http://docs-im.easemob.com/im/web/intro/start)

官方DEMO是react开发的，功能强大，官网有开发文档，但是实际开发过程中还是遇到不少问题。

**安装：**
> 
    npm install easemob-websdk --save

> 注意：只需要下载这个就行了，网上有些文章需要下载strophe.js，可能是老文章老版本，实际上并不需要。

**配置文件**

参考官网demo，需要config文件夹中的WebIM.js和WebIMConfig.js这2个文件，其他文件是否需要看业务需求，我这里只需要实现文本通讯，所以其他文件不需要。

WebIMconfig.js可以完整的复制到你的项目中，但是webIM.js需要修改，因为我只需要文本聊天，所以去掉了其他几个依赖，会导致发送消息的时候new WebIM.message报错。而message方法是在easemob-websdk中，只需要在webIM.js中添加：
> 
    let WebIM = window.WebIM || {}
    WebIM.config = config;
    WebIM.message=websdk.message;//这是添加的

**登录**
> 
    sendLogin(userName, pwd, callback) {
      WebIM.conn.open({
         apiUrl: WebIM.config.apiURL,
         user: userName,
         pwd: pwd,
         appKey: WebIM.config.appkey,
         success(token) {
          callback(token);
         },
         error: e => {
          console.log(e);
         }
     });
    },
    loginBytoken(username, token) {
       WebIM.conn.open({
        apiUrl: WebIM.config.apiURL,
        user: username.trim().toLowerCase(),
        pwd: token,
        accessToken: token,
        appKey: WebIM.config.appkey
        // there is no success callback when login by token
        // success(token) {
        // }
      })
    }

**获取好友列表**

> 
    WebIM.conn.listen({
      onOpened: msg => {
       //获取环信好友列表
        WebIM.conn.getRoster({
          success: function (res) {
            if (res) {
              console.log(res)
              callback();
            }
          },
          error: function (e) {
            console.log(e);
          }
        });
      },
      //监听文本消息
      onTextMessage: msg => {
       
      }
    });

**发送文本消息**

> 
    sendPrivateText() {
      var self = this;
      var id = WebIM.conn.getUniqueId(); // 生成本地消息id
      var msg = new WebIM.message("txt", id); // 创建文本消息
      msg.set({
        msg: this.chatForm.content, // 消息内容
        to: this.currenChater.name, // 接收消息对象（用户id）
        roomType: false,
        success: function(id, serverMsgId) {
          //发送成功后***
        },
        fail: function(e) {
          console.log("发送消息失败");
        }
      });
      WebIM.conn.send(msg.body);
    }

**历史消息记录**

IM是即时通讯，刷新页面获取切换好友的时候消息就没了，参考官方demo，采用indexDB浏览器本地数据库实现聊天记录的保存和获取。用到了dexie.js，一款强大的操作indexDB插件，非常好用。[https://www.npmjs.com/package/dexie](https://www.npmjs.com/package/dexie)

> 
    import Dexie from "dexie";
    const TABLE_NAME = "webim_history";
    const DB_VERSION = "2";
    const TABLE_INDEX_KEYS = ["id", "from", "to", "type"];
    const PAGE_NUM = 10;

    const indexDB = {
      db: null,
      init: function (username) {
      if (this.db) {
        return
      }
      const db = new Dexie(username);
      db.version(DB_VERSION).stores({
       [TABLE_NAME]: TABLE_INDEX_KEYS.join(",")
      })
      this.db = db;
      this.$_TABLE = db.table(TABLE_NAME);
    },
    exec(cb1, cb2) {
      return new Promise(function (resolve, reject) {
        cb1(resolve)
      })
    },
    //向数据库中添加数据
    addMessage(message) {
      const $_TABLE = this.$_TABLE;
      message.type = "chat";
      if (!message.error) {
        return this.exec(resolve => {
          $_TABLE.where("id").equals(message.id).count().then(res => {
            if (res === 0) {
              $_TABLE.add(message)
                .then(res => resolve(res))
                .catch(e => console.log("add messaga:", e))
          }
        })

      })
      }
    },
     //读取数据库
      fetchMessage(username,offset = 0, limit = PAGE_NUM) {
        const $_TABLE = this.$_TABLE
        return this.exec(resolve => {
         $_TABLE.where("type")
         .equals("chat")
         .filter(item => {
           if (item.error) {
             return false
           }
           return item.from == username || item.to == username;
         })
        .reverse()
        .offset(offset)
        .limit(limit)
        .sortBy("time")
        .then(res => {
          resolve(res.reverse())
        })
       })
      }
    };
    export default indexDB;


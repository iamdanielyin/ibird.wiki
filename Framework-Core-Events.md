> 框架内核在运行的过程中，会将不同的应用状态通过事件的方式发布出来，我们可以通过订阅这些事件来做不同的个性化处理，所有事件的订阅方式都是`app.on('xxx', fn)`。

内核事件列表如下：

1.  `ibird:app:config:pre`
    * 事件描述：应用配置加载前事件
    * 参数列表：
        * `app` - 应用实例
        * `opts` - 应用配置

1. `ibird:app:config:post`
    * 事件描述：应用配置加载后事件
    * 参数列表：
        * `app` - 应用实例

1.  `ibird:app:use`
    * 事件描述：中间件挂载事件
    * 参数列表：
        * `app` - 应用实例
        * `fn` - 中间件

1.  `ibird:app:useDir`
    * 事件描述：中间件目录挂载事件
    * 参数列表：
        * `app` - 应用实例
        * `dir` - 中间件目录

1.  `ibird:app:mount`
    * 事件描述：路由组函数挂载事件
    * 参数列表：
        * `app` - 应用实例
        * `fn` - 路由组函数

1. `ibird:app:mountDir`
    * 事件描述：路由组函数目录挂载事件
    * 参数列表：
        * `app` - 应用实例
        * `dir` - 路由组函数目录

1. `ibird:app:import:pre`
    * 事件描述：插件引用前事件
    * 参数列表：
        * `app` - 应用实例
        * `addon` - 插件实例
        * `options` - 引用选项

1. `ibird:app:import:post`
    * 事件描述：插件引用后事件
    * 参数列表：
        * `app` - 应用实例
        * `addon` - 插件实例
    * `options` - 引用选项

1. `ibird:app:play:pre`
    * 事件描述：应用启动前事件
    * 参数列表：
        * `app` - 应用实例
        * `port` - 启动时传递的端口
        * `callback` - 启动时传递的回调函数

1. `ibird:app:listen`
    * 事件描述：应用监听事件，当应用端口不为空时才触发
    * 参数列表：
        * `app` - 应用实例
        * `port` - 启动时传递的端口
        * `callback` - 启动时传递的回调函数
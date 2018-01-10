> 在`ibird`的设计中，框架核心只提供相对基础的`Web`功能和插件整合能力，其余功能皆通过插件来实现。`ibird`的插件叫`addon`，原因是想将插件定位为是核心模块的扩展功能或附加程序。插件在设计上并不支持单独运行，插件的存在即是为了扩展核心功能。

## 开发插件

插件模块本质上是一个`Node`项目或文件，它的入口文件需要导出一个对象，其中支持的参数如下所示：

* `namespace` - 插件命名空间，字符串类型，必填参数，一般直接为项目名或者`npm`包名，该参数需要保证全局唯一。
* `onload` - 加载回调函数，该函数接收两个参数：应用实例（`app`）和挂载选项（`options`），其中`options`由用户在调用`app.import`时指定。
* `locales` - 插件国际化配置，对象结构，`key`为语言标记，`value`为语言配置内容，该配置会在插件被引用时合并到应用实例的全局国际化配置中。
* `api` - 需要挂载的模块API，对象结构，该参数指定的所有API都会被挂载到项目实例上。
* `routes` - 需要挂载的路由，对象结构。
* `middleware` - 需要挂载的中间件，对象结构。
* `onplay` - 启动回调函数，该函数接收一个应用实例的参数，在应用`app.play`时触发调用。

插件内可使用国际化`API`和日志`API`：

```javascript
// 国际化API：
app.getLocaleString(key, params, localeOrName);
// 示例：
app.getLocaleString('create_error', { model: '用户' }, 'zh_CN')
app.getLocaleString('remove_error', null, 'zh_CN')


// 日志API：
app[.level](msg); // level可选值为：info、error、warn、verbose、debug、silly
// 示例：
app.info('普通日志输出');
app.error('异常日志输出');
```

详见[国际化插件](https://github.com/yinfxs/ibird-i18n)和[日志插件](https://github.com/yinfxs/ibird-logger)文档说明。

## 引用插件

引用插件的方式很简单，首先导入插件模块，然后通过调用项目实例的`import`函数即可引用插件，例如：

```javascript
const loggerAddon = require('ibird-logger');
const app = require('ibird').newApp();
app.import(loggerAddon, { dir: __dirname + '/logs' })
```

上述例子中，`dir`参数所在的对象即为传递个插件`onload`函数的第二个参数。该对象拥有几个默认参数：
* `autoMountRoutes` - 是否自动挂载插件路由，布尔类型，默认为`true`
* `autoUseMiddleware` - 是否自动挂载插件中间件，布尔类型，默认为`true`
* `apiAlias` - 插件的`api`别名设置，对象结构。因为所有插件导出的`api`都会被挂载到应用实例上，那么当引用插件变多时，其实不同插件中是有可能会出现同名`api`声明的情况，那么这时候，后加载的插件会覆盖掉先加载插件的同名`api`，这时候通过指定`api`别名即可改变插件原有的`api`声明，进一步避免同名`api`被覆盖的情况。

别名设置如下所示：
```javascript
app.import(loggerAddon, { 
    apiAlias: {
        abc: 'def',
        ping: 'pong'
    }
})
```

## 插件事件

插件既可以订阅框架核心或者其他模块的插件，也能发布新的事件供其他模块调用。

### 事件订阅

订阅事件的函数为`app.on`，例如：
```javascript
app.on('ibird:app:initialize:pre', (app, opts) => {
    console.log(app.name);
});

app.on('ibird:app:listen', (app) => {
    console.log(`Listen and serve on 0.0.0.0:${app.c().port}`);
});
app.on('ibird:app:play:post', (app) => {
    console.log(`${app.name} 启动成功！`);
});
```

### 事件发布

发布事件的函数为`app.emit`，为了规范事件命名，我们统一约定事件名的命名规则为：`命名空间:xxx[:xxx][:xxx]`，例如：
```javascript
app.emit(`${namespace}:model:pre`, obj);
app.emit(`${namespace}:model:post`, obj);
app.emit(`${namespace}:modelDir`);
```

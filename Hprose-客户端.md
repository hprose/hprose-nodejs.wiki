# 概述

Hprose 2.0 for Node.js 支持多种底层网络协议绑定的客户端，比如：http 客户端，Socket 客户端和 WebSocket 客户端。

其中 http 客户端支持跟 http、https 绑定的 hprose 服务器通讯。

Socket 客户端支持跟 tcp、unix socket 绑定的 hprose 服务器通讯，并且支持全双工和半双工两种模式。

WebSocket 客户端支持跟 ws、wss 绑定的 hprose 服务器通讯。

尽管支持这么多不同的底层网络协议，但除了在对涉及到底层网络协议的参数设置上有所不同以外，其它的用法都完全相同。因此，我们在下面介绍 Hprose 客户端的功能时，若未涉及到底层网络协议的区别，就以 http 客户端为例来进行说明。

# 创建客户端

创建客户端有两种方式，一种是直接使用构造器函数，另一种是使用工厂方法 `create`。

`hprose.Client` 是一个抽象类，因此它不能作为构造器函数直接使用。如果你想创建一个具体的底层网络协议绑定的客户端，你可以将它作为父类，至于如何实现一个具体的底层网络协议绑定的客户端，这已经超出了本手册的内容范围，这里不做具体介绍，有兴趣的读者可以参考 `hprose.HttpClient`、`hprose.SocketClient` 和 `hprose.WebSocketClient` 这几个底层网络协议绑定客户端的实现源码。

`hprose.HttpClient`、`hprose.SocketClient` 和 `hprose.WebSocketClient` 这三个函数是可以直接使用的构造器函数。它们分别对应 http 客户端、Socket 客户端和 WebSocket 客户端。

```javascript
new hprose.HttpClient([uri[, functions]]);
new hprose.SocketClient([uri[, functions]]);
new hprose.WebSocketClient([uri[, functions]]);
```

这三个构造器的参数格式是相同的。开头的关键字 new 也可以省略，但最好不要省略。

构造器中包含了 2 个参数，这两个参数都可以省略。

当两个参数都省略时，创建的客户端是未初始化的，后面需要使用 `useService` 方法进行初始化，这是后话，暂且不表。

第一个参数 `uri` 是服务器地址，该服务器地址可以是单个的 `uri` 字符串，也可以是由多个 `uri` 字符串组成的数组。当该参数为多个 `uri` 字符串组成的数组时，客户端会从这些地址当中随机选择一个作为服务地址。因此需要保证这些地址发布的都是完全相同的服务。

第二个参数 `functions` 是远程函数名集合。它可以是单个函数名的字符串表示，也可以是多个函数名的字符串数组，还可以是一个对象。

例如：

```javascript
var client = new hprose.HttpClient(uri, 'hello');
```

创建的 `client` 对象上，就有一个叫 `hello` 的远程方法。可以直接：

```javascript
var result = client.hello('world');
```

这样调用。

```javascript
var client = new hprose.HttpClient(uri, ['hello', 'sum']);
```

这样创建的 `client` 对象上，就有两个远程方法，他们分别是 `hello` 和 `sum`。

```javascript
var client = new hprose.HttpClient(uri, {
    user: ['add', 'update', 'del', 'get']
});
```

这样创建的 `client` 对象上，就有一个叫 `user` 的对象，在这个 `user` 对象上有 4 个方法，他们分别是 `add`, `update`, `del`, `get`。

可以这样调用：

```javascript
var result = client.user.get(id);
```

注意：这里的 `user.add`、`user.update`、`user.del` 和`user.get` 分别对应服务器端发布的别名为：`user_add`, `user_update`, `user_del` 和 `user_get` 方法。

服务器端的别名可以通过 `_` 分隔成好几段，每一段都可以转换为 `.` 调用的方式。

另外，对象和数组方式还可以组合使用，例如下面这个复杂一点的例子：

```javascript

var functions = {
    user: ['add', 'update', 'del', 'get'],
    order: [ 'add', 'update', 'del', 'get', {
        today: [ 'add', 'udate', 'del', 'get' ],
        yesterday: [ 'add', 'udate', 'del', 'get' ],
        tomorrow: [ 'add', 'udate', 'del', 'get' ]
    }]
};

var client = new hprose.HttpClient(uri, functions);
```

在上面的例子中：`client.order.add` 方法对应服务器端的 `order_add` 方法，而 `client.order.today.add` 方法则对应服务器端的 `order_today_add` 方法。
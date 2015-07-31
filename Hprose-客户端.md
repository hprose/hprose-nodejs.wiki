# 概述

Hprose 2.0 for Node.js 支持多种底层网络协议绑定的客户端，比如：http 客户端，Socket 客户端和 WebSocket 客户端。

其中 http 客户端支持跟 http、https 绑定的 hprose 服务器通讯。

Socket 客户端支持跟 tcp、unix socket 绑定的 hprose 服务器通讯，并且支持全双工和半双工两种模式。

WebSocket 客户端支持跟 ws、wss 绑定的 hprose 服务器通讯。

尽管支持这么多不同的底层网络协议，但除了在对涉及到底层网络协议的参数设置上有所不同以外，其它的用法都完全相同。因此，我们在下面介绍 Hprose 客户端的功能时，若未涉及到底层网络协议的区别，就以 http 客户端为例来进行说明。

# 创建客户端

创建客户端有两种方式，一种是直接使用构造器函数。

`hprose.Client` 是一个抽象类，因此它不能作为构造器函数直接使用。如果你想创建一个具体的底层网络协议绑定的客户端，你可以将它作为父类，至于如何实现一个具体的底层网络协议绑定的客户端，这已经超出了本手册的内容范围，这里不做具体介绍，有兴趣的读者可以参考 `hprose.HttpClient`、`hprose.SocketClient` 和 `hprose.WebSocketClient` 这几个底层网络协议绑定客户端的实现源码。

`hprose.HttpClient`、`hprose.SocketClient` 和 `hprose.WebSocketClient` 这三个函数是可以直接使用的构造器函数。它们分别对应 http 客户端、Socket 客户端和 WebSocket 客户端。

```javascript
new hprose.HttpClient([url[, functions]]);
new hprose.SocketClient([url[, functions]]);
new hprose.WebSocketClient([url[, functions]]);
```

这三个构造器的参数格式是相同的。开头的关键字 new 也可以省略，但最好不要省略。

构造器中包含了 2 个参数，这两个参数都可以省略。

当两个参数都省略时，创建的客户端是未初始化的，后面需要使用 `useService` 方法进行初始化，这是后话，暂且不表。

第一个参数是服务器地址，该服务器地址可以是单个的 uri 字符串，也可以是由多个 uri 字符串组成的数组。当该参数为多个 uri 字符串组成的数组时，客户端会从这些地址当中随机选择一个作为服务地址。因此需要保证这些地址发布的都是完全相同的服务。


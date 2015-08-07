# Hprose 的 HTTP 客户端

## `setHeader` 方法

```
client.setHeader(name, value);
```

这个方法专门用于设置 HTTP 的头信息。

## `setOption` 方法

```
client.setOption(option, value);
```

这个方法我们之前讲过，这里只是说一下在 HTTP 协议下都有哪些选项可以设置，在 Node.js 的 http 模块下，`http.request` 的第一个参数的设置跟这里的设置是一样的，但是大部分设置已经自动完成了，所以不需要去做，可以通过 `setOption` 方法单独设置的选项有：

* auth
* agent
* keepAlive
* keepAliveMsecs

在 HTTPS 协议下，还可以设置以下选项：

* pfx
* key
* passphrase
* cert
* ca
* ciphers
* rejectUnauthorized
* secureProtocol

关于以上设置的具体含义和用法，请参考 Node.js 手册的 http 和 https 模块。

# Hprose 的 WebSocket 客户端

## `setOption` 方法

```
client.setOption(option, value);
```

在 hprose 的 WebSocket 客户端下，该方法可以设置以下选项：

* protocol
* agent
* headers
* protocolVersion
* origin
* pfx
* key
* passphrase
* cert
* ca
* ciphers
* rejectUnauthorized

这些选项值的含义与 [ws.WebSocket](https://github.com/websockets/ws/blob/master/doc/ws.md#new-wswebsocketaddress-protocols-options) 模块中的选项值含义相同。
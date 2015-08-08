# Hprose 服务器事件

Hprose 服务器端提供了几个事件，它们分别是：

* `onBeforeInvoke` (`beforeInvoke`)
* `onAfterInvoke` (`afterInvoke`)
* `onSendError` (`sendError`)

这三个事件所有的 Hprose 服务器都支持。

* `onSendHeader` (`sendHeader`)

这个事件仅 HTTP 服务器支持。

* `onAccept` (`accept`)
* `onClose` (`close`)

这两个事件 Socket 和 WebSocket 服务器支持。

这些事件，括号外面的是以属性方式提供的，只需要将事件函数赋值给这些属性即可。括号里面的是以 on() 方法定义的。

例如：

```javascript
server.onBeforeInvoke = function(name, args, byref, context) {
    console.log(name, args, byref);
}
```

与

```javascript
server.on('beforeInvoke', function(name, args, byref, context) {
    console.log(name, args, byref);
});
```

都是可以的。

# Hprose 的 HTTP 服务器

## crossDomain 属性

该属性用于设置是否允许浏览器客户端跨域调用本服务。默认值为 `false`。当设置为 `true` 时，自动开启 CORS 跨域支持。当配合 `addAccessControlAllowOrigin` 和 `removeAccessControlAllowOrigin` 这两个方法时，还可以做细粒度的跨域设置。

## p3p 属性

该属性用于设置是否允许 IE 浏览器跨域设置 Cookie。默认为 `false`。如果你需要跨域设置 Cookie 的功能。可以把该属性设置为 `true`。

## get 属性

该属性用于设置是否接受 GET 请求。默认为 `true`。如果你不希望用户使用浏览器直接浏览器服务器函数列表，你可以将该属性设置为 `false`。

## crossDomainXmlFile 属性

用于设置跨域使用的 xml 文件。该文件是为 Flash 客户端跨域使用的。

## crossDomainXmlContent 属性

跟 `crossDomainXmlFile` 属性类似，`crossDomainXmlFile` 设置的是文件地址，而 `crossDomainXmlContent` 是直接设置文件内容。这两个属性只需要设置其中之一就可以。不需要两个都设置。

## clientAccessPolicyXmlFile 属性

用于设置跨域使用的 xml 文件。该文件是为 SilverLight 客户端跨域使用的。

## clientAccessPolicyXmlContent 属性

跟 `clientAccessPolicyXmlFile` 属性类似，`clientAccessPolicyXmlFile` 设置的是文件地址，而 `clientAccessPolicyXmlContent` 是直接设置文件内容。这两个属性只需要设置其中之一就可以。不需要两个都设置。

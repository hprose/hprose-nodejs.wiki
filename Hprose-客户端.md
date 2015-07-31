# 概述

Hprose 2.0 for Node.js 支持多种底层网络协议绑定的客户端，比如：http 客户端，Socket 客户端和 WebSocket 客户端。

其中 http 客户端支持跟 http、https 绑定的 hprose 服务器通讯。

Socket 客户端支持跟 tcp、unix socket 绑定的 hprose 服务器通讯，并且支持全双工和半双工两种模式。

WebSocket 客户端支持跟 ws、wss 绑定的 hprose 服务器通讯。

尽管支持这么多不同的底层网络协议，但除了在对涉及到底层网络协议的参数设置上有所不同以外，其它的用法都完全相同。因此，我们在下面介绍 Hprose 客户端的功能时，先以 http 客户端为例来进行说明。


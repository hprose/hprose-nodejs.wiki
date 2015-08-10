# 简介

Hprose Filter 的功能虽然比较强大，可以将 Hprose 的功能进行扩展。但是有些功能使用它仍然难以实现，比如缓存。

为此，Hprose 2.0 引入了更加强大的中间件功能。Hprose 中间件不仅可以对输入输出的数据进行操作，它还可以对调用本身的参数和结果进行操作，甚至你可以跳过中间的执行步骤，或者完全由你来接管中间数据的处理。

Hprose 中间件跟普通的 HTTP 服务器中间件有些类似，但又有所不同。

Hprose 中间件分为客户端和服务器端两类。

Hprose 客户端中间件分为三种：

* 调用中间件
* 批处理调用中间件
* 输入输出中间件

Hprose 服务器端中间件分为两种：

* 调用中间件
* 输入输出中间件

即客户端比服务器端多了一个批处理调用中间件。

另外，输入输出中间件又可以细分为 `beforeFilter` 和 `afterFilter` 两种，但它们本质上没有什么区别，只是在执行顺序上有所区别。

# 执行顺序

Hprose 中间件的顺序执行是按照添加的前后顺序执行的，假设添加的中间件处理器分别为：`handler1`, `handler2` ... `handlerN`，那么执行顺序就是 `handler1`, `handler2` ... `handlerN`。

不同类型的 Hprose 中间件和 Hprose 其它过程的执行流程如下图所示：

```
+------------------------------------------------------------------+
|                 +-----------------batch invoke----------------+  |
|       +------+  | +-----+   +------+       +------+   +-----+ |  |
|       |invoke|  | |begin|   |invoke|  ...  |invoke|   | end | |  |
|       +------+  | +-----+   +------+       +------+   +-----+ |  |
|           ^     +---------------------------------------------+  |
|           |                            ^                         |
|           |                            |                         |
|           v                            v                         |
| +-------------------+        +------------------+                |
| | invoke middleware |        | batch middleware |                |
| +-------------------+        +------------------+                |
|           ^                            ^                         |
|           |     +---------------+      |                         |
|           +---->| encode/decode |<-----+                         |
|                 +---------------+                                |
|                         ^                                        |
|                         |                                        |
|                         v                                        |
|           +--------------------------+                           |
|           | before filter middleware |                           |
|           +--------------------------+                           |
|                         ^                                        |
|                         |       _  _ ___  ____ ____ ____ ____    |
|                         v       |__| |__] |__/ |  | [__  |___    |
|                    +--------+   |  | |    |  \ |__| ___] |___    |
|                    | filter |                                    |
|                    +--------+     ____ _    _ ____ _  _ ___      |
|                         ^         |    |    | |___ |\ |  |       |
|                         |         |___ |___ | |___ | \|  |       |
|                         v                                        |
|            +-------------------------+                           |
|            | after filter middleware |                           |
|            +-------------------------+                           |
+------------------------------------------------------------------+
                                  ^                                 
                                  |                                 
                                  |                                 
                                  v                                 
+------------------------------------------------------------------+
|           +--------------------------+                           |
|           | before filter middleware |                           |
|           +--------------------------+                           |
|                         ^                                        |
|                         |        _  _ ___  ____ ____ ____ ____   |
|                         v        |__| |__] |__/ |  | [__  |___   |
|                    +--------+    |  | |    |  \ |__| ___] |___   |
|                    | filter |                                    |
|                    +--------+    ____ ____ ____ _  _ ____ ____   |
|                         ^        [__  |___ |__/ |  | |___ |__/   |
|                         |        ___] |___ |  \  \/  |___ |  \   |
|                         v                                        |
|            +-------------------------+                           |
|            | after filter middleware |                           |
|            +-------------------------+                           |
|                         ^                                        |
|                         |                                        |
|                         v                                        |
|                 +---------------+                                |
|    +----------->| encode/decode |<---------------------+         |
|    |            +---------------+                      |         |
|    |                    |                              |         |
|    |                    |                              |         |
|    |                    v                              |         |
|    |            +---------------+                      |         |
|    |            | before invoke |-------------+        |         |
|    |            +---------------+             |        |         |
|    |                    |                     |        |         |
|    |                    |                     |        |         |
|    |                    v                     v        |         |
|    |          +-------------------+    +------------+  |         |
|    |          | invoke middleware |--->| send error |--+         |
|    |          +-------------------+    +------------+            |
|    |                    |                     ^                  |
|    |                    |                     |                  |
|    |                    v                     |                  |
|    |            +--------------+              |                  |
|    |            | after invoke |--------------+                  |
|    |            +--------------+                                 |
|    |                    |                                        |
|    |                    |                                        |
|    +--------------------+                                        |
+------------------------------------------------------------------+
```

# 调用中间件

调用中间件的形式为：

```javascript
function(name, args, context, next) {
    ...
    var result = next(name, args, context);
    ...
    return result;
}
```

`name` 是调用的远程函数/方法名。

`args` 是调用参数。

`context` 是调用上下文对象。

`next` 表示下一个中间件。通过调用 `next` 将各个中间件串联起来。

在调用 `next` 之前的操作在调用发生前执行，在调用 `next` 之后的操作在调用发生后执行，如果你不想修改返回结果，你应该将 `next` 的返回值作为该中间件的返回值返回。

## 跟踪调试

我们来看一个例子：

**loghandler.js**
```javascript
module.exports = function(name, args, context, next) {
    console.log("before invoke:", name, args);
    var result = next(name, args, context);
    console.log("after invoke:", name, args, result);
    return result;
};
```

**client.js**
```javascript
var hprose = require("hprose");
var loghandler = require("./loghandler.js");
var client = hprose.Client.create("http://127.0.0.1:8080/", ['hello']);
client.use(loghandler);
client.hello("world", function(result) {
    console.log(result);
});
```

**server.js**
```javascript
var hprose = require("hprose");
var loghandler = require("./loghandler.js");
function hello(name) {
    return "Hello " + name + "!";
}
var server = hprose.Server.create("http://0.0.0.0:8080");
server.use(loghandler);
server.add(hello);
server.start();
```

然后分别启动服务器和客户端，就会看到如下输出：

**服务器输出**

>
```
before invoke: hello [ 'world' ]
after invoke: hello [ 'world' ] Hello world!
```
>

**客户端输出**

>
```
before invoke: hello [ 'world' ]
after invoke: hello [ 'world' ] { state: 'pending' }
Hello world!
```
>

服务器端的输出是预料之中的，客户端的输出我们会发现结果是个 `promise` 对象，而且在我们输出的时候，这个结果还没准备好。原因是 hprose 的 Node.js 客户端是异步的，因此，结果用 `promise` 对象表示。虽然这里服务器端的 result 是一个字符串，但是我们知道服务端的服务方法也可以返回 `promise` 对象（发布异步服务时，实际上也是返回一个 `promise` 对象）。

因此，对于客户端的调用中间件，返回值必须是一个 `promise` 对象。而服务器端的调用中间件，返回值可以是任意值。这是客户端和服务器端调用中间件的一个区别。

## 缓存调用

我们再来看一个实现缓存调用的例子，在这个例子中我们也使用了上面的日志中间件，用来观察我们的缓存是否真的有效。

**cachehandler.js**
```javascript
var cache = {};
module.exports = function(name, args, context, next) {
    if (context.userdata.cache) {
        var key = JSON.stringify(args);
        if (name in cache) {
            if (key in cache[name]) {
                return cache[name][key];
            }
        }
        else {
            cache[name] = {};
        }
        var result = next(name, args, context);
        cache[name][key] = result;
        return result;
    }
    return next(name, args, context);
};
```

**client.js**
```javascript
var hprose = require("hprose");
var loghandler = require("./loghandler.js");
var cachehandler = require("./cachehandler.js");
var client = hprose.Client.create("http://127.0.0.1:8080/", ['hello']);
client.use(cachehandler)
      .use(loghandler);
client.hello("cache world", function(result) {
    console.log(result);
}, { userdata: { cache: true } });
client.hello("cache world", function(result) {
    console.log(result);
}, { userdata: { cache: true } });
client.hello("no cache world", function(result) {
    console.log(result);
});
client.hello("no cache world", function(result) {
    console.log(result);
});
```

我们的服务器仍然使用上面例子中的服务器。在确保服务器已启动的情况下，我们运行客户端，可以看到它们分别输出以下结果：

**服务器输出**
>
```
before invoke: hello [ 'cache world' ]
after invoke: hello [ 'cache world' ] Hello cache world!
before invoke: hello [ 'no cache world' ]
after invoke: hello [ 'no cache world' ] Hello no cache world!
before invoke: hello [ 'no cache world' ]
after invoke: hello [ 'no cache world' ] Hello no cache world!
```
>

**客户端输出**
>
```
before invoke: hello [ 'cache world' ]
after invoke: hello [ 'cache world' ] { state: 'pending' }
before invoke: hello [ 'no cache world' ]
after invoke: hello [ 'no cache world' ] { state: 'pending' }
before invoke: hello [ 'no cache world' ]
after invoke: hello [ 'no cache world' ] { state: 'pending' }
Hello cache world!
Hello cache world!
Hello no cache world!
Hello no cache world!
```
>

我们看到输出结果中 `'cache world'` 的日志只被打印了一次，而 `'no cache world'` 的日志被打印了两次。这说明 `'cache world'` 确实被缓存了。

在这个例子中，我们用到了 `userdata` 设置项和 `context.userdata`，通过 `userdata` 配合 Hprose 中间件，我们就可以实现自定义选项功能了。

另外，我们在这个例子中可以看到，`use` 方法可以链式调用。

# 批处理调用中间件

上面的调用中间件对于批处理调用是不起作用的，因为批处理调用是单独处理的。

批处理调用中间件的形式为：

```javascript
function(batches, context, next) {
    ...
    var result = next(batches, context);
    ...
    return result;
}
```

`batches` 是个数组。它的每个元素都是一个对象，该对象表示一个单独的调用，它包含有以下属性：

* `name` 是调用的远程函数/方法名。
* `args` 是调用的参数。
* `context` 是调用的上下文对象。
* `resolve` 用于返回成功结果的回调函数。
* `reject` 用于返回失败结果（异常）的回调函数。

`context` 是批处理调用的上下文对象。

`next` 表示下一个中间件。通过调用 `next` 将各个中间件串联起来。

在调用 `next` 之前的操作在批处理调用发生前执行，在调用 `next` 之后的操作在批处理调用发生后执行，如果你不想修改返回结果，你应该将 `next` 的返回值作为该中间件的返回值返回。

## 批处理跟踪调试

**batchloghandler.js**
```javascript
module.exports = function(batches, context, next) {
    console.log("before invoke:", batches);
    var result = next(batches, context);
    console.log("after invoke:", batches, result);
    return result;
};
```

**client.js**
```javascript
var hprose = require("hprose");
var batchloghandler = require("./batchloghandler.js");
var log = hprose.Future.wrap(console.log, console);
var client = hprose.Client.create("http://127.0.0.1:8080/", ['hello']);
client.batch.use(batchloghandler);
client.batch.begin();
var r1 = client.hello("world 1");
var r2 = client.hello("world 2");
var r3 = client.hello("world 3");
client.batch.end();
log(r1, r2, r3);
```

服务器端我们不修改，还用上面那个例子中的服务器。启动客户端之后，我们会看到客户端输出如下内容：

>
```
before invoke: [ { args: [ 'world 1' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] },
  { args: [ 'world 2' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] },
  { args: [ 'world 3' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] } ]
after invoke: [ { args: [ 'world 1' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] },
  { args: [ 'world 2' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] },
  { args: [ 'world 3' ],
    name: 'hello',
    context: 
     { mode: 0,
       byref: false,
       simple: false,
       onsuccess: undefined,
       onerror: undefined,
       useHarmonyMap: false,
       client: [Object],
       userdata: {} },
    resolve: [Function],
    reject: [Function] } ] { state: 'pending' }
Hello world 1! Hello world 2! Hello world 3!
```
>

这段输出比较长，这里就不需要解释了。

这里有一点要注意，那就是批处理调用中间件使用：`client.batch.use` 方法来添加，该方法也支持链式调用，链式调用方式为：

```javascript
client.batch.use(handler1)
            .use(handler2)
            .use(handler3);
```


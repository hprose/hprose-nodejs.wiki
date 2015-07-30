# 概述

Hprose 提供了一套自己的[序列化格式](https://github.com/hprose/hprose/blob/master/spec_zh_CN.mediawiki#序列化格式)用来实现高效的跨语言跨平台的数据存储和交换。该序列化格式，在 Node.js 中被实现为以下几个对象：

* hprose.Tags
* hprose.ClassManager
* hprose.Writer
* hprose.Reader
* hprose.Formatter

其中 `hprose.Tags` 对象中包含了所有的 Hprose 序列化和 RPC 标记定义。Hprose 的使用者通常不需要关心该对象，因此这里不对该对象做详细介绍。

`hprose.ClassManager` 用于管理自定义类型与其它语言之间的映射关系。

`hprose.Writer` 用于进行细粒度的 Hprose 序列化操作。

`hprose.Reader` 用于进行细粒度的 Hprose 反序列化操作。

`hprose.Formatter` 用于进行粗粒度的 Hprose 序列化和反序列化操作。

另外，`hprose` 对象上也提供了三个帮助方法，用于注册自定义类型（`register`），序列化（`serialize`）和反序列化（`unserialize`）数据。下面我们将对这几个对象和方法进行详细的介绍。

# hprose.ClassManager

## register 方法

```javascript
hprose.ClassManager.register(class, alias);
```

在 javascript 中，是没有类的概念的，这里的类是指对象的构造器函数。

当 hprose 序列化对象时，需要知道对象的类名，但有时候，对象的构造器函数可能是个匿名函数，并没有函数名。或者我们在不同的语言中定义的类名可能不同，但结构相同或相近，我们希望这些定义不同的类的对象可以相互传递。那么就需要使用该方法来进行注册，注册成统一的别名之后，就可以相互传递了。

其中 `class` 表示要注册的类（对象的构造器函数），`alias` 表示注册的别名。例如：

```javascript
var User = function() {
    this.name = 'Tom';
    this.age = 18;
}

hprose.ClassManager.register(User, 'User');
```

在有些语言中，类名是有名称空间（NameSpace）的，例如在 java 中，可能有这样一个类：my.package.User，我们希望它能跟这里的 User 进行交互，那我们应该这样做：

```javascript
hprose.ClassManager.register(User, 'my_package_User');
```

注意上面的别名中，不是使用 `.` 做分隔符的，而是使用 `_`，hprose 之所以这样做是因为有些语言不支持名称空间（NameSpace），还有些语言的名称空间（NameSpace）和类名之间不是使用 `.` 分隔符的，因此这里统一成 `_`，这样既可以支持没有名称空间（NameSpace）的语言，也可以支持具有名称空间（NameSpace）的语言。

因为该方法比较常用，所以 hprose 还提供了一个简单的写法：

```javascript
hprose.register(User, 'my_package_User');
```

## getClassAlias 方法

```javascript
hprose.ClassManager.getClassAlias(class);
```

通过类来查找别名，例如：

```javascript
hprose.register(User, 'my_package_User');
console.log(hprose.ClassManager.getClassAlias(User));
```

输出结果为：

>
```
my_package_User
```
>

## getClass 方法

```javascript
hprose.ClassManager.getClass(alias);
```

通过别名来查找注册的类。例如：

```javascript
var User = hprose.ClassManager.getClass('my_package_User');
```
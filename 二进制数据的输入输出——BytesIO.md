# 概述

JavaScript 中提供了 `ArrayBuffer` 和 `Uint8Array` 等 `TypedArray` 可以对二进制数据进行操作。而 Node.js 中还提供了一个 `Buffer` 类用于二进制数据的操作。但这些对象没有自动伸缩性，不方便流式操作，相互转换也比较麻烦。

为方便操作二进制数据，hprose 提供了一个 `BytesIO` 对象。`BytesIO` 是一个可自动伸缩的，可流式读写数据的工具类。

该工具类还可以对 String、ArrayBuffer、Uint8Array、Buffer 进行快速的相互转换。

# 创建 BytesIO 对象

```javascript
new BytesIO();
new BytesIO(data);
new BytesIO(data[, byteOffset[, length]]);
```

不带参数的构造器创建一个空的 `BytesIO` 对象。空的 `BytesIO` 对象可以进行写操作。

带 1 个参数的构造器，其中 `data` 参数可以是 `String`, `BytesIO`, `Uint8Array`, `ArrayBuffer`, `Buffer`，其它 `TypedArray` 类型的对象或是元素是纯整数且数字范围是 0-255 的普通数组。

带 2-3 个参数的构造器，其中 `data` 参数为 `ArrayBuffer` 类型的对象，`byteOffset` 为起始偏移量，`length` 为数据长度。

# 方法

## toString 方法

```javascript
BytesIO.toString(data);
```

该方法的功能是将 `data` 转换为字符串返回，`data` 本身不会被修改。

其中，`data` 参数可以为：`String`、`Buffer`、`BytesIO`、`ArrayBuffer`、`Uint8Array` 类型的对象或保存有 charcode 的数字数组。

如果是 `String` 类型的对象，则直接返回该对象。

如果是 `Buffer`、`BytesIO`、`ArrayBuffer`、`Uint8Array` 类型的对象，则按照 UTF-8 编码对其中的二进制数据进行解析并返回解析后的 `String` 对象。

如果是保存有 charcode 的数字数组，则按照 UTF-16 编码进行解析，并返回解析后的 `String` 对象。

## toBuffer 方法

```javascript
BytesIO.toBuffer(data);
```

该方法的功能是将 `data` 转换为 `Buffer` 类型的对象返回，`data` 本身不会被修改。

其中，`data` 参数可以为：`Buffer`、`String`、`BytesIO`、`ArrayBuffer`、`Uint8Array` 类型的对象，或是元素是纯整数且数字范围是 0-255 的普通数组。

如果是 `Buffer` 类型的对象，则直接返回该对象。

如果是 `String` 类型的对象，则返回 UTF-8 编码的 `Buffer` 对象。

如果是 `BytesIO`、`ArrayBuffer`、`Uint8Array` 类型的对象，或是元素是纯整数且数字范围是 0-255 的普通数组，则将其中的二进制数据转换为 `Buffer` 对象返回。

# BytesIO.prototype 上的属性

下面我们用 `bytesIO` 这个变量名来指代 `BytesIO` 的实例对象。

## length 属性

```javascript
bytesIO.length;
```

只读属性，返回当前 `bytesIO` 对象的长度。

## capacity 属性

```javascript
bytesIO.capacity;
```

只读属性，返回当前 `bytesIO` 对象的容量，当写入数据超过该容量时，`bytesIO` 对象会自动扩容，`capacity` 的数值也会相应改变。

## position 属性

```javascript
bytesIO.position;
```

只读属性，该属性表示在对 `bytesIO` 对象进行读取操作时的当前位置。当 `position` 为 0 时，表示位于数据的开头，当 `position` 与 `length` 相同时，表示已没有可读取的数据。

## bytes 属性

```javascript
bytesIO.bytes;
```

只读属性，该属性返回 `bytesIO` 对象内部二进制数据的一个 `Uint8Array` 的共享视图。因为没有数据复制操作，所以返回该属性非常快速。注意对该属性所返回的数据进行写操作是不安全的，它会连同 `bytesIO` 对象内部的数据一起修改。

# BytesIO.prototype 上的方法

下面我们同样用 `bytesIO` 这个变量名来指代 `BytesIO` 的实例对象。

## mark 方法

## reset 方法

## clear 方法

## writeByte 方法

## writeInt32BE 方法

## writeUInt32BE 方法

## write 方法

## writeAsciiString 方法

## writeString 方法

## readByte 方法

## readInt32BE 方法

## readUInt32BE 方法

## read 方法

## skip 方法

## readBytes 方法

## readUntil 方法

## readAsciiString 方法

## readString 方法

## takeBytes 方法

## toBytes 方法

## toBuffer 方法

## toString 方法

## clone 方法

## trunc 方法

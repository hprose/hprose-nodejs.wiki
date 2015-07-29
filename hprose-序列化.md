# 概述

为了提供更好的跨语言跨平台远程过程调用（RPC），Hprose 提供了一套自己的[序列化格式](https://github.com/hprose/hprose/blob/master/spec_zh_CN.mediawiki#序列化格式)。该序列化格式，在 Node.js 中被实现为以下几个对象：

* hprose.Tags
* hprose.ClassManager
* hprose.Writer
* hprose.Reader
* hprose.Formatter

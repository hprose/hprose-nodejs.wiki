Hprose 2.0 for Node.js 新增了许多特征：

1. 增加了数据推送的支持。
2. oneway 调用支持。
3. 增加了对幂等性（idempotent）调用自动重试的支持。
4. 客户端增加了负载均衡，故障切换的支持。
5. 对客户端调用和服务器发布的 API 进行了优化，将多余的位置参数改为命名参数。
6. 增加了新的中间件处理器支持，可以实现更强大的 AOP 编程。
7. 新的 Future 实现，不但完全实现了 [Promises/A+ 规范](https://promisesaplus.com/)，而且提供了许多功能强大，使用方便的 API。另外，还提供了对 ECMAScript 6 中 Promise 对象的模拟实现。
#  Core Data编程指南
## 开始第一步
### 什么是Core Data?
Core Data是一个你用来管理你的应用程序中模型层对象的框架。它对于一些和对象生命周期和对象图管理联系、甚至持久性的普通任务，提供泛用的、自动化的解决方案。

Core Data一般能减少你为支持模型层所写的50%到70%的代码量。这基本上是因为下面所述的性质使得你不必去补充、测试或者优化：

* 改变了跟踪和内置的撤销和恢复管理，超越基本的文本编辑。
* 维护变化的传递，包括保持对象之间关系的一致性。
* 延迟加载对象，限制对象图的大小，并且写时拷贝数据共享以减少开销。
* 自动验证属性值。受控的对象扩展了标准的密钥值编码验证方法，以确保每个值都位于可接受的范围内，从而使值的组合有意义。
* Schema迁移工具简化了Schema改变并允许你在本地迁移模式中执行效率更高。
* 可选的与应用程序的控制器层相集成，以支持用户界面同步。
* 分组、过滤和结构化内存和用户界面中的数据。
* 自动支持在外部数据仓库中存贮对象。
* 复杂查询编译。不需要编写SQL语句，你可以通过把Nspredicate对象读取请求创建复杂的查询。
* 版本跟踪和乐观锁支持自动解决multiwriter冲突。
* 与OS X和IOS工具链的有效集成。

> 
NOTE

This document uses an employees database-style example for expediency and clarity. It represents a rich but easily understood problem domain. However, the Core Data framework is not restricted to database-style applications, nor is there an expectation of client-server behavior. The framework is equally as useful as the basis of a vector graphics application such as Sketch or a presentation application such as Keynote.
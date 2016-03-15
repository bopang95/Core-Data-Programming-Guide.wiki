#  Core Data编程指南
## 开始第一步
### 什么是Core Data?
Core Data是一个你用来管理你的应用程序中模型层对象的框架。它对于一些和对象生命周期和对象图管理联系、甚至持久性的普通任务，提供泛用的、自动化的解决方案。

Core Data一般能减少你为支持模型层所写的50%到70%的代码量。这基本上是因为下面所述的性质使得你不必去补充、测试或者优化：

Change tracking and built-in management of undo and redo beyond basic text editing.
Maintenance of change propagation, including maintaining the consistency of relationships among objects.
Lazy loading of objects, partially materialized futures (faulting), and copy-on-write data sharing to reduce overhead.
Automatic validation of property values. Managed objects extend the standard key-value coding validation methods to ensure that individual values lie within acceptable ranges, so that combinations of values make sense.
Schema migration tools that simplify schema changes and allow you to perform efficient in-place schema migration.
Optional integration with the application’s controller layer to support user interface synchronization.
Grouping, filtering, and organizing data in memory and in the user interface.
Automatic support for storing objects in external data repositories.
Sophisticated query compilation. Instead of writing SQL, you can create complex queries by associating an NSPredicate object with a fetch request.
Version tracking and optimistic locking to support automatic multiwriter conflict resolution.
Effective integration with the OS X and iOS tool chains.
NOTE

This document uses an employees database-style example for expediency and clarity. It represents a rich but easily understood problem domain. However, the Core Data framework is not restricted to database-style applications, nor is there an expectation of client-server behavior. The framework is equally as useful as the basis of a vector graphics application such as Sketch or a presentation application such as Keynote.
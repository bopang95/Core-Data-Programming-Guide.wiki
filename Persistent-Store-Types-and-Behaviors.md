核心数据提供了一个在内存的持久存储和三个基于磁盘的持久存储，如表16-1所述。二进制存储（NSBinaryStoreType）是一个原子商店，如XML存储（NSXMLStoreType）。你还可以创建自定义存储类型，原子和增量。参见Atomic Store Programming Topics和Incremental Store Programming Guide。
>注
>IOS中不支持xml格式



>重要
>虽然核心数据支持SQLite作为存储类型，但像其他本土核心数据存储的存储格式是私有的。你不能使用本地SQLite API创建一个SQLite数据库，再直接使用它的核心数据，你也不应该利用本地SQLite API操纵现有的核心数据存储。如果你有一个现有的SQLite数据库，你需要把它导入核心数据存储。

由于核心数据提供抽象，通常在整个开发过程中不需要使用同一个存储。以下是常见的情况，如在项目生命周期中使用XML存储，因为它易被人理解，你可以检查一个文件以确定它是否包含了你所期望的数据。在已部署的应用程序中，若使用了大量的数据，通常使用SQLite存储，因为它高性能，不需要将整个对象图驻留在内存中。如果你想存储写入是原子的，可以使用二进制存储存储。

####持久存储安全的限制

核心数据不对来自不受信任来源的持久性存储安全（相对于存储内部产生的）作保证，不能检测文件是否被恶意修改。SQLite存储提供了比XML和二进制存储有更好的安全性，但它不应该被认为就是安全的。请注意，它可能是数据存档在元数据中被篡改的独立存储数据。为了确保数据的安全性，使用一些技术，如加密的磁盘图像。

####获取谓词和排序描述符

获取根据存储类型是不一样的。在XML，二进制，和内存，谓词的值与排序描述符在Objective-C中访问所有Cocoa功能，包括NSString比较的方法。

SQLite存储，另一方面，编译SQL谓词和排序描述符，并和数据库本身的结果对比。这主要是为了表现，但这意味着评估发生在一个非Cocoa的环境中，所以排序描述符（或谓词）要是依赖于Cocoa则不能工作。SQLite支持的排序选择器是compare: and caseInsensitiveCompare:, localizedCompare:,。后者是搜索时喜欢的排序，大多数人应该大部分时间使用它。此外，你不能在SQLite存储排序中使用transient属性。

你可以在SQLite存储的谓词附加约束：
* 你不能把任意SQL查询转换成谓词。
* 在谓词中的一个键路径中，只有一个对多元素。例如，toone.tomany.tomany，或tomany.toone.tomany型结构是不行的。因此，任何发送给SQL存储的谓词，可能只有一个all、any或in操作符（和它的实例）之一。

CoreData支持noindex：可用于通过SQLite查询的丢弃下标。这主要是性能原因：SQLite使用有限数量的下标，每个查询，和noindex：允许用户优先指定哪些下标不用。参见关于函数表达式NSPredicate文档。

####SQLite支持的文件系统

SQLite存储支持从驻留在任何类型的文件系统中读取数据。然而，SQLite存储一般不支持直接写未实现字节范围锁的文件。DOS文件系统和一些NFS文件系统的实现，不支持字节范围锁，SQLite使用< DBFile >.lock锁，对应SMB文件系统采用群风格（文件级）锁。

总结：字节范围锁的文件系统有最佳的并行读写的支持；这些包括HFS+，AFP和NFS。具有简单的文件锁的文件系统也支持，但不允许多个进程的并发读/写访问。简单的文件锁定系统包括SMB和DOS。SQLite存储不支持写入WebDAV文件系统。

####SQLite文件大小和删除记录

简单地从一个SQLite存储删除记录并不一定导致该文件的大小减少。如果一个页面中的数据库文件有足够多的项目被释放，SQLite的数据库自动会减小文件尺寸为它重新排列数据删除页面。同样，如果删除一个占据多个页面（如缩略图）的项目，则会减少文件大小的大小。
	
SQLite文件被组织成一个页面的集合。在这些页面中的数据是通过B树组织的，而不是简单的固定长度的记录。这种格式让寻找更有效、存储更全面，因为它允许SQLite优化如何存储数据和索引在一个单一的文件中。这种格式也是SQLite的数据完整性的基础（事务日志）机制。然而，代价是一些删除操作可能会留下漏洞和影响读写性能。如果你删除一些数据和添加其他数据，删除数据的漏洞可以通过添加的数据填充，或压缩文件，SQLite认为最合适的是基于你正在做的操作。

####配置一个SQLite存储节约行为
	
当核心数据保存一个SQLite存储，SQLite更新只是存储文件的一部分。丢失部分更新将是灾难性的，所以在应用程序继续之前，请确保该文件被正确写入。不幸的是，部分文件的更新意味着在某些情况下，保存一小部分变化到SQLite存储可以是相当长的时间，如XML存储。例如，保存到XML文件可能需要不到一百分之一秒，保存到一个SQLite存储可能需要几乎半秒。此数据丢失风险不是XML或二进制存储的问题。因为写入这些存储通常是原子的，所以数据丢失不太可能涉及到文件的损坏，而旧的文件不会删除直到新的数据被成功写入。

>重要
>在OS X的fsync命令并不保证写是按字节的，所以f_fullfsync请求会被发送到内核来确保写入字节到驱动盘。此请求导致内核刷新驱动器的所有缓冲区，并导致驱动器刷新他们的轨道缓存。如果没有这个，有一个显着大的时间窗口内，数据将驻留在易失性存储器。如果系统发生故障，您的风险数据损坏。

####改变存储的类型和位置
	
你可以将存储从一个类型或位置迁移另一个（例如，用于保存操作），使用 NSPersistentStoreCoordinator的 migratePersistentStore:toURL:options:withType:error:方法。在调用此方法后，原始存储将从协调器中移除；因此，持久存储不再是一个有用的引用。在下面的代码片段中说明该方法，它展示了如何将一个存储从一个位置迁移到另一个位置。如果旧的存储类型是XML，那么实例仍将存储转变为SQLite。
```
Objective-C
NSPersistentStoreCoordinator *psc = [[self managedObjectContext] persistentStoreCoordinator];
NSURL *oldURL = <#URL identifying the location of the current store#>;
NSURL *newURL = <#URL identifying the location of the new store#>;
NSError *error = nil;
NSPersistentStore *xmlStore = [psc persistentStoreForURL:oldURL];
NSPersistentStore *sqLiteStore = [psc migratePersistentStore:xmlStore
    toURL:newURL
    options:nil
    withType:NSSQLiteStoreType
    error:&error];
Swift
guard let psc = managedObjectContext.persistentStoreCoordinator else {
    fatalError("Failed to load persistent store")
}
let oldURL = NSURL(fileURLWithPath: "oldURL")
let newURL = NSURL(fileURLWithPath: "newURL")
guard let xmlStore = psc.persistentStoreForURL(oldURL) else {
    fatalError("Failed to reference old store")
}
do {
    try psc.migratePersistentStore(xmlStore, toURL: newURL, options:nil, withType:NSSQLiteStoreType)
} catch {
    fatalError("Failed to migrate store: \(error)")
}
```
要迁移一个存储，核心数据：
1. 创建一个临时持久堆栈
2. 装载旧的和新的存储
3. 加载旧存储中的所有对象
4. 迁移到新的存储对象。
5. 对象有临时的标识，然后分配到新的存储。新的存储然后保存新分配的对象（将它们提交到外部存储库）。
6. 通知其他的堆栈，该对象的标识已更改（从旧的到新的存储），从而保持迁移后的堆栈运行。
7. 卸载旧的商店。
8. 返回新商店。

可能发生错误：
* 您为该方法提供了无效的参数。
* 核心数据无法添加新存储。
* 核心数据不能删除旧存储。

在后两种情况下，你如果直接调用addPersistentStore:或removePersistentStore: 会得到同样的错误。如果在添加或删除存储时发生错误，则将此视为异常，因为持久性堆栈很可能处于不一致状态。
	
如果在迁移过程中发生故障，而不是一个错误，您将得到一个异常。在这种情况下，核心数据释放干净，没有必要做修补工作。你可以检查异常的描述来确定什么是错的--可能的误差范围广泛，从“磁盘已满”和“权限问题”到“SQLite存储损坏”和“核心数据不支持跨存储关系”。

####将元数据与存储关联

一个存储的元数据提供了关于不与存储中的任何实体直接关联的存储的附加信息。
	
元数据用字典表示。核心数据自动设置键-值对表示存储类型及其UUID。你可以为你的应用创建额外的自定义键，或提供一套标准的键，如kmditemkeywords支持Spotlight索引（如果你写了一个正确的导入器）。

小心放进元数据的信息。Spotlight限制了元数据的大小，并在元数据中复制一个完整的文档可能是没有用的。但是如果你创建一个URL来识别一个特定的存储的对象（使用urirepresentation），URL可以用于元数据。

#####获取元数据

有两种方法来获取存储的元数据：
* 给定一个持久存储的实例，用 NSPersistentStoreCoordinator实例的方法NSPersistentStoreCoordinator来得到元数据：。
* 用NSPersistentStoreCoordinator类方法 metadataForPersistentStoreOfType:URL:error:
检索一个没有用的栈的开销存储元数据。

这些方法有一个重要的区别。实例方法，metadataforpersistentstore：返回元数据，因为它目前是在你的程序中，包括可能已经从存储保存最后所做的任何更改。类方法，metadataforpersistentstoreoftype：URL：error：返回元数据，因为它目前代表存储自身。如果存储有挂起的更改，则返回的值可能是不同步的。

#####设置元数据

有两种方法可以为存储的元数据设置：
* 给定一个持久存储的实例，用 NSPersistentStoreCoordinator实例的方setMetadata:forPersistentStore:设置。
* 用NSPersistentStoreCoordinator类方法 setMetadata:forPersistentStoreOfType:URL:error:设置没有创建持久栈的元数据。

如果你使用NSPersistentDocument在OS X上，这些方法又有一个重要的区别。当你工作的持久性存储（即同时有未保存的更改），然后当你保存文件，你会看到一个警告，“这个文件的文件被改变的另一个应用程序从您打开或保存它。”为了避免这种情况，你应该使用setmetadata：forpersistentstore：。要找到文件的持久存储，你通常都会问一些持久存储协调员其持久存储（persistentstores），并在返回的数组来使用第一项设置元数据。当你使用setmetadata：forpersistentstoreoftype：URL：error：，视为你的核心数据栈发生了变化。
	
因为核心数据在相同的元数据管理nsstoretypekey和nsstoreuuidkey值，在设置自己的键值时让任何现有的元数据可复制，如下面的代码片段所示：
```

Objective-C
NSURL *url = [NSURL fileURLWithPath:@"url to store"];
NSPersistentStore *store = [self.managedObjectContext.persistentStoreCoordinator persistentStoreForURL:url];
NSMutableDictionary *metadata = [[store metadata] mutableCopy];
metadata[@"MyKeyWord"] = @"MyStoredValue";
[store setMetadata:metadata];
Swift
let url = NSURL(fileURLWithPath: "url to store")
guard let store = managedObjectContext.persistentStoreCoordinator?.persistentStoreForURL(url) else {
    fatalError("Failed to retrieve store from \(url)")
}
var metadata = store.metadata
metadata["MyKeyWord"] = "MyStoredValue"
store.metadata = metadata
```
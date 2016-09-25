并发性是指可以同时与多个队列中的数据一起工作的能力。如果选择使用核心数据的并发性，就需要考虑应用程序环境。对于大部分，APPKit和UIKit不是线程安全的。尤其在OS X中，Cocoa绑定和控制器不是线程安全的--如果你使用这些技术，多线程可能会很复杂。

####核心数据，多线程和主线程

在核心数据中，管理对象上下文可以用两个并发模式，通过NSMainQueueConcurrencyType和NSPrivateQueueConcurrencyType定义。

NSMainQueueConcurrencyType是专门用于应用程序接口，只能用在一个应用程序的主队列。
	
NSPrivateQueueConcurrencyType配置中依靠初始化创建自己的队列，并只能用于那个队列。因为队列是私有的，在NSManagedObjectContext实例内部，它只能通过 performBlock:和performBlockAndWait：方法访问。

在这两种情况下，NSManagedObjectContext实例的初始化是一样的。
```
Objective-C
NSManagedObjectContext *moc = [[NSManagedObjectContext alloc] initWithConcurrencyType:<#type#>];
Swift
let moc = NSManagedObjectContext(concurrencyType:<#type#>)
```
参数被作为初始化的一部分传递，将确定返回什么类型的NSManagedObjectContext。

####使用私有队列来支持并发

在一般情况下，避免在不与用户相关的主队列上进行数据处理。数据处理消耗大量CPU资源，如果是在主队列中进行的，会导致用户界面反应迟钝。如果你的应用程序将处理的数据，如输入从JSON输入数据到核心数据，要创建一个私有队列上下文并执行导入。下面的示例演示如何完成：
```
Objective-C
NSArray *jsonArray = …; //JSON data to be imported into Core Data
NSManagedObjectContext *moc = …; //Our primary context on the main queue
 
NSManagedObjectContext *private = [[NSManagedObjectContext alloc] initWithConcurrencyType:NSPrivateQueueConcurrencyType];
[private setParentContext:moc];
 
[private performBlock:^{
    for (NSDictionary *jsonObject in jsonArray) {
        NSManagedObject *mo = …; //Managed object that matches the incoming JSON structure
        //update MO with data from the dictionary
    }
    NSError *error = nil;
    if (![private save:&error]) {
        NSLog(@"Error saving context: %@\n%@", [error localizedDescription], [error userInfo]);
        abort();
    }
    [moc performBlockAndWait:^{
        NSError *error = nil;
        if (![moc save:&error]) {
            NSLog(@"Error saving context: %@\n%@", [error localizedDescription], [error userInfo]);
            abort();
        }
    }];
}];
Swift
let jsonArray = … //JSON data to be imported into Core Data
let moc = … //Our primary context on the main queue
 
let privateMOC = NSManagedObjectContext(concurrencyType: .PrivateQueueConcurrencyType)
privateMOC.parentContext = moc
 
privateMOC.performBlock {
    for jsonObject in jsonArray {
        let mo = … //Managed object that matches the incoming JSON structure
        //update MO with data from the dictionary
    }
    do {
        try privateMOC.save()
        moc.performBlockAndWait {
            do {
                try moc.save()
            } catch {
                fatalError("Failure to save context: \(error)")
            }
        }
    } catch {
        fatalError("Failure to save context: \(error)")
    }
}
```
在这个例子中，数组数据原本已经收到一个JSON有效负载。然后创建一个新的在私有队列中定义的NSManagedObjectContext。在运行应用程序的主队列上下文的子上下文中设置这个新的上下文。并调用performBlock：在传给performBolock:块中做实际NSManagedObject创建工作。一旦所有的数据都变成NSManagedObject实例，调用并保存在私有上下文中，使所有的变化发生在与主队列上下文但不阻塞要队列。

####在队列之间传引用

NSManagedObject实例不在队列之间传递。这样做会导致数据的损坏和终止应用程序。当有必要把托管对象的引用从一个传到另一个，它必须通过 NSManagedObjectID实例进行。

你用NSManagedObjectID的objectID方法检索一个管理对象的实例。
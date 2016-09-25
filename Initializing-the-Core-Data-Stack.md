核心数据栈是一个集合的框架对象，用来初始化核心数据，并在您的应用程序和外部数据存储的对象之间进行数据交互。核心数据栈处理所有与外部数据存储区的交互，以便您的应用程序可以集中于它的业务逻辑。它有三个主要任务：管理对象上下文（NSManagedObjectContext），协调持久性存储（NSPersistentStoreCoordinator），和管理对象模型（NSManagedObjectModel），将会在本章的后面讨论这些。 

在访问应用程序数据之前，要先将核心数据栈初始化。堆栈的初始化过程会准备用来请求的核心数据和数据的创建。下面是一个创建核心数据栈的例子。 

**Listing 3-1核心数据栈创建示例 
```swift
@interface MyDataController : NSObject
@property (strong) NSManagedObjectContext *managedObjectContext;
- (void)initializeCoreData;
@end

@implementation MyDataController
 
- (id)init
{
    self = [super init];
    if (!self) return nil;
 
    [self initializeCoreData];
 
    return self;
}
 
- (void)initializeCoreData
{
    NSURL *modelURL = [[NSBundle mainBundle] URLForResource:@"DataModel" withExtension:@"momd"];
    NSManagedObjectModel *mom = [[NSManagedObjectModel alloc] initWithContentsOfURL:modelURL];
    NSAssert(mom != nil, @"Error initializing Managed Object Model");
 
    NSPersistentStoreCoordinator *psc = [[NSPersistentStoreCoordinator alloc] initWithManagedObjectModel:mom];
    NSManagedObjectContext *moc = [[NSManagedObjectContext alloc] initWithConcurrencyType:NSMainQueueConcurrencyType];
    [moc setPersistentStoreCoordinator:psc];
    [self setManagedObjectContext:moc];
    NSFileManager *fileManager = [NSFileManager defaultManager];
    NSURL *documentsURL = [[fileManager URLsForDirectory:NSDocumentDirectory inDomains:NSUserDomainMask] lastObject];
    NSURL *storeURL = [documentsURL URLByAppendingPathComponent:@"DataModel.sqlite"];
 
    dispatch_async(dispatch_get_global_queue( DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^(void) {
        NSError *error = nil;
        NSPersistentStoreCoordinator *psc = [[self managedObjectContext] persistentStoreCoordinator];
        NSPersistentStore *store = [psc addPersistentStoreWithType:NSSQLiteStoreType configuration:nil URL:storeURL options:options error:&error];
        NSAssert(store != nil, @"Error initializing PSC: %@\n%@", [error localizedDescription], [error userInfo]);
    });
}
SWIFT

import UIKit
import CoreData
class DataController: NSObject {
    var managedObjectContext: NSManagedObjectContext
    init() {
        // This resource is the same name as your xcdatamodeld contained in your project.
        guard let modelURL = NSBundle.mainBundle().URLForResource("DataModel", withExtension:"momd") else {
            fatalError("Error loading model from bundle")
        }
        // The managed object model for the application. It is a fatal error for the application not to be able to find and load its model.
        guard let mom = NSManagedObjectModel(contentsOfURL: modelURL) else {
            fatalError("Error initializing mom from: \(modelURL)")
        }
        let psc = NSPersistentStoreCoordinator(managedObjectModel: mom)
        managedObjectContext = NSManagedObjectContext(concurrencyType: .MainQueueConcurrencyType)
        managedObjectContext.persistentStoreCoordinator = psc
        dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_BACKGROUND, 0)) {
            let urls = NSFileManager.defaultManager().URLsForDirectory(.DocumentDirectory, inDomains: .UserDomainMask)
            let docURL = urls[urls.endIndex-1]
            /* The directory the application uses to store the Core Data store file.
               This code uses a file named "DataModel.sqlite" in the application's documents directory.
            */
            let storeURL = docURL.URLByAppendingPathComponent("DataModel.sqlite")
            do {
                try psc.addPersistentStoreWithType(NSSQLiteStoreType, configuration: nil, URL: storeURL, options: nil)
            } catch {
                fatalError("Error migrating store: \(error)")
            }
        }
    }
}
```
这个例子创建了一个控制器对象，用于表示应用程序的持久层。该控制器采用默认的init初始化。作为这个init调用的一部分，initializeCoreData 方法被调用，并进而创建核心数据栈。 

#### NSManagedObjectModel
NSManagedObjectModel实例描述了数据将由核心数据堆栈的访问。在创建核心数据栈的过程中，NSManagedObjectModel（通常称为母类）被加载到内存。上面的示例代码在一个已知文件名（在本例中是DataModel.momd）的主程序包解决NSURL。一旦NSManagedObjectModel对象初始化完毕，NSPersistentStoreCoordinator对象就构建好了。 

#### NSPersistentStoreCoordinator
NSPersistentStoreCoordinator是的数据栈的核心。它负责实例化模型中定义的实体，并从NSPersistentStore中找到已定义的实体。持久存储一般在磁盘或内存。由NSPersistentStoreCoordinator去协调超过一个持久性存储取决于应用程序的结构，它是可实现的，但极少见。 

尽管NSManagedObjectModel定义数据的结构，NSPersistentStoreCoordinator实现了持久存储的对象，并将这些对象传给发出请求的NSManagedObjectContext。NSPersistentStoreCoordinator也检查数据是否和NSManagedObjectModel中定义的一致。

#### NSManagedObjectContext
受管理对象上下文（nNSManagedObjectContext）是你的应用程序将与之互动最多的对象，因此，它暴露在你的应用程序的某部分。把它想象为一个智能平板。当你从一个持久化存储中取出对象时，你会把临时副本带到平板上，在那里构出一个对象图（或一个对象图的集合）。你可以随意修改这些对象。只要你不提交这些更改，那在持久存储中就保持不变。 

所有受管理对象必须注册一个受管理对象上下文。你使用上下文来向对象图中添加对象，然后从对象图中移除对象。上下文跟踪您所做的更改，无论是单个对象的属性和对象之间的关系。通过跟踪更改，上下文可以为您提供撤消和重做支持。它还确保如果你改变了对象之间的关系，对象图的完整性仍能得到保持。 

如果您选择保存您所做的更改，上下文确保您的对象处于有效状态。如果是的话，这些更改被写入持久存储，新的记录将被添加到您创建的对象中，并记录被删除的对象。 

没有Core Data，你必须自己写方法去支持归档和解档数据，保存对象，并与撤消管理器互动以支持撤消。在Core Data框架中，大部分功能都已提供给你，主要是通过受管理对象上下文（managed object context）。 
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


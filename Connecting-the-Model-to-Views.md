在OS X中，Core Dara被设计为与用户界面通过Cocoa绑定来工作。然而，Cocoa绑定不是iOS用户界面的一部分。在iOS中，你使用 NSFetchedResultsController连接数据模型（Core Data）和视图（storboards）。 NSFetchedResultsController提供Core Data和UITableView对象之间的接口。因为表格视图在iOS中是显示数据的最常见的方式，几乎所有的大容量数据显示都用UITableView处理。 

#### 创建一个获取结果控制器

通常，一个NSFetchedResultsController实例将由UITableViewController实例初始化并使用。可以在viewDidLoad或viewWillAppear方法中完成，或在视图控制器的生命周期的另一个逻辑起点去做。这个例子展示了NSFetchedResultsController的初始化。

```
@property (nonatomic, strong) NSFetchedResultsController *fetchedResultsController;

- (void)initializeFetchedResultsController
{
    NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Person"];
 
    NSSortDescriptor *lastNameSort = [NSSortDescriptor sortDescriptorWithKey:@"lastName" ascending:YES];
 
    [request setSortDescriptors:@[lastNameSort]];
 
    NSManagedObjectContext *moc = …; //Retrieve the main queue NSManagedObjectContext
 
    [self setFetchedResultsController:[[NSFetchedResultsController alloc] initWithFetchRequest:request managedObjectContext:moc sectionNameKeyPath:nil cacheName:nil]];
    [[self fetchedResultsController] setDelegate:self];
 
    NSError *error = nil;
    if (![[self fetchedResultsController] performFetch:&error]) {
        NSLog(@"Failed to initialize FetchedResultsController: %@\n%@", [error localizedDescription], [error userInfo]);
        abort();
    }
}
SWIFT

var fetchedResultsController: NSFetchedResultsController!
 
func initializeFetchedResultsController() {
    let request = NSFetchRequest(entityName: "Person")
    let departmentSort = NSSortDescriptor(key: "department.name", ascending: true)
    let lastNameSort = NSSortDescriptor(key: "lastName", ascending: true)
    request.sortDescriptors = [departmentSort, lastNameSort]
    
    let moc = self.dataController.managedObjectContext
    fetchedResultsController = NSFetchedResultsController(fetchRequest: request, managedObjectContext: moc, sectionNameKeyPath: "department.name", cacheName: "rootCache")
    fetchedResultsController.delegate = self
    
    do {
        try fetchedResultsController.performFetch()
    } catch {
        fatalError("Failed to initialize FetchedResultsController: \(error)")
    }
}
```

initializeFetchedResultsController方法中展示了要控制UITableViewController实例，首先构建一个读取请求（NSFetchRequest），这是NSFetchedResultsController的核心。注意，读取请求含有一种描述符（(NSSortDescriptor）。 NSFetchedResultsController至少需要一种描述符来控制显示的数据的顺序。 一旦被取的结果控制器被初始化，你给它分配一个delegate。当底层数据结构发生任何变化时，该delegate将通知视图控制器。通常情况下，表格视图控制器也是获取结果控制器的delegate，以便接收回调方法当底层数据变更时。 接着，你通过调用performFetch方法运行NSFetchedResultsController：。这个调用将检索初始的数据显示，并使NSFetchedResultsController实例启动监控管理对象上下文的变化。 

#### 将获取的结果与表视图数据源相结合
将初始化的数据放到表视图中，然后你需要将所获取的结果与表视图数据源相整合来准备数据的显示 

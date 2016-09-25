* * 在OS X中，Core Dara被设计为与用户界面通过Cocoa绑定来工作。然而，Cocoa绑定不是iOS用户界面的一部分。在iOS中，你使用 NSFetchedResultsController连接数据模型（Core Data）和视图（storboards）。 NSFetchedResultsController提供Core Data和UITableView对象之间的接口。因为表格视图在iOS中是显示数据的最常见的方式，几乎所有的大容量数据显示都用UITableView处理。 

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

```
#pragma mark - UITableViewDataSource

- (void)configureCell:(id)cell atIndexPath:(NSIndexPath*)indexPath
{
    id object = [[self fetchedResultsController] objectAtIndexPath:indexPath];
 
    // Populate cell from the NSManagedObject instance
}
 
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    id cell = [tableView dequeueReusableCellWithIdentifier:CellReuseIdentifier];
    // Set up the cell
    [self configureCell:cell atIndexPath:indexPath];
    return cell;
}
 
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
    return [[[self fetchedResultsController] sections] count];
}
 
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    id< NSFetchedResultsSectionInfo> sectionInfo = [[self fetchedResultsController] sections][section];
    return [sectionInfo numberOfObjects];
}
SWIFT

func configureCell(cell: UITableViewCell, indexPath: NSIndexPath) {
    let employee = fetchedResultsController.objectAtIndexPath(indexPath) as! AAAEmployeeMO
    // Populate cell from the NSManagedObject instance
    print("Object for configuration: \(object)")
}
 
override func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCellWithIdentifier("cellIdentifier", forIndexPath: indexPath) as! UITableViewCell
    // Set up the cell
    configureCell(cell, indexPath: indexPath)
    return cell
}
 
override func numberOfSectionsInTableView(tableView: UITableView) -> Int {
    return fetchedResultsController.sections!.count
}
 
override func tableView(tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    let sections = fetchedResultsController.sections as! [NSFetchedResultsSectionInfo]
    let sectionInfo = sections[section]
    return sectionInfo.numberOfObjects
}
```
如上代码的每个UITableViewDataSource方法所示，与获取结果控制器的集成是减少到一个的方法调用，是专门用来与表格视图数据源整合的 

####将数据更改告知Table View

除了使它整合核心数据表视图的数据源更容易，NSFetchedResultsController还处理与UITableViewController实例数据更改的通信。为了实现这一目标，实现NSFetchedResultsControllerDelegate协议： 

```
#pragma mark - NSFetchedResultsControllerDelegate
- (void)controllerWillChangeContent:(NSFetchedResultsController *)controller
{
    [[self tableView] beginUpdates];
}
- (void)controller:(NSFetchedResultsController *)controller didChangeSection:(id <NSFetchedResultsSectionInfo>)sectionInfo atIndex:(NSUInteger)sectionIndex forChangeType:(NSFetchedResultsChangeType)type
{
    switch(type) {
        case NSFetchedResultsChangeInsert:
            [[self tableView] insertSections:[NSIndexSet indexSetWithIndex:sectionIndex] withRowAnimation:UITableViewRowAnimationFade];
            break;
        case NSFetchedResultsChangeDelete:
            [[self tableView] deleteSections:[NSIndexSet indexSetWithIndex:sectionIndex] withRowAnimation:UITableViewRowAnimationFade];
            break;
        case NSFetchedResultsChangeMove:
        case NSFetchedResultsChangeUpdate:
            break;
    }
}
- (void)controller:(NSFetchedResultsController *)controller didChangeObject:(id)anObject atIndexPath:(NSIndexPath *)indexPath forChangeType:(NSFetchedResultsChangeType)type newIndexPath:(NSIndexPath *)newIndexPath
{
    switch(type) {
        case NSFetchedResultsChangeInsert:
            [[self tableView] insertRowsAtIndexPaths:@[newIndexPath] withRowAnimation:UITableViewRowAnimationFade];
            break;
        case NSFetchedResultsChangeDelete:
            [[self tableView] deleteRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationFade];
            break;
        case NSFetchedResultsChangeUpdate:
            [self configureCell:[[self tableView] cellForRowAtIndexPath:indexPath] atIndexPath:indexPath];
            break;
        case NSFetchedResultsChangeMove:
            [[self tableView] deleteRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationFade];
            [[self tableView] insertRowsAtIndexPaths:@[newIndexPath] withRowAnimation:UITableViewRowAnimationFade];
            break;
    }
}
- (void)controllerDidChangeContent:(NSFetchedResultsController *)controller
{
    [[self tableView] endUpdates];
}
SWIFT

func controllerWillChangeContent(controller: NSFetchedResultsController) {
    tableView.beginUpdates()
}
 
func controller(controller: NSFetchedResultsController, didChangeSection sectionInfo: NSFetchedResultsSectionInfo, atIndex sectionIndex: Int, forChangeType type: NSFetchedResultsChangeType) {
    switch type {
    case .Insert:
        tableView.insertSections(NSIndexSet(index: sectionIndex), withRowAnimation: .Fade)
    case .Delete:
        tableView.deleteSections(NSIndexSet(index: sectionIndex), withRowAnimation: .Fade)
    case .Move:
        break
    case .Update:
        break
    }
}
 
func controller(controller: NSFetchedResultsController, didChangeObject anObject: NSManagedObject, atIndexPath indexPath: NSIndexPath?, forChangeType type: NSFetchedResultsChangeType, newIndexPath: NSIndexPath?) {
    switch type {
    case .Insert:
        tableView.insertRowsAtIndexPaths([newIndexPath!], withRowAnimation: .Fade)
    case .Delete:
        tableView.deleteRowsAtIndexPaths([indexPath!], withRowAnimation: .Fade)
    case .Update:
        configureCell(self.tableView.cellForRowAtIndexPath(indexPath!)!, indexPath: indexPath!)
    case .Move:
        tableView.deleteRowsAtIndexPaths([indexPath!], withRowAnimation: .Fade)
        tableView.insertRowsAtIndexPaths([indexPath!], withRowAnimation: .Fade)
    }
}
 
func controllerDidChangeContent(controller: NSFetchedResultsController) {
    tableView.endUpdates()
}
```
实施协议的四个方法如上所示，它们提供了当底层数据的变化时与相联系的UITableView的自动更新 

####附

到目前为止，你一直工作在的表格视图，它只有一个部分，它代表了所有的需要显示在表视图的数据。如果你正在使用大量的雇员对象，则很容易将表视图分为多个部分。把员工按部门分组，更易管理。没有Core Data，多个部分的表视图将涉及一系列数组，或者更复杂的数据结构。有了Core Data，你只要对获取结果控制器的构造方法做一个简单的更改。 

```
- (void)initializeFetchedResultsController
{
    NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Person"];
    NSSortDescriptor *departmentSort = [NSSortDescriptor sortDescriptorWithKey:@"department.name" ascending:YES];
    NSSortDescriptor *lastNameSort = [NSSortDescriptor sortDescriptorWithKey:@"lastName" ascending:YES];
    [request setSortDescriptors:@[departmentSort, lastNameSort]];
    NSManagedObjectContext *moc = [[self dataController] managedObjectContext];
    [self setFetchedResultsController:[[NSFetchedResultsController alloc] initWithFetchRequest:request managedObjectContext:moc sectionNameKeyPath:@"department.name" cacheName:nil]];
    [[self fetchedResultsController] setDelegate:self];
SWIFT

func initializeFetchedResultsController() {
    let request = NSFetchRequest(entityName: "Person")
    let departmentSort = NSSortDescriptor(key: "department.name", ascending: true)
    let lastNameSort = NSSortDescriptor(key: "lastName", ascending: true)
    request.sortDescriptors = [departmentSort, lastNameSort]
    let moc = dataController.managedObjectContext
    fetchedResultsController = NSFetchedResultsController(fetchRequest: request, managedObjectContext: moc, sectionNameKeyPath: "department.name", cacheName: nil)
    fetchedResultsController.delegate = self
    do {
        try fetchedResultsController.performFetch()
    } catch {
        fatalError("Failed to initialize FetchedResultsController: \(error)")
    }
}
```
在这个例子中你增加一个NSSortDescriptor实例给NSFetchRequest实例。你从一个新排序描述符的相同键值sectionNameKeyPath来初始化NSFetchedResultsController。获取一个结果控制器，用这个初始排序控制器将数据分为多个部分，每个部分的键值一样。 这种改变导致结果控制器把原本返回的Person实例分成多个小部分，每部分是部门的名称和及关联的Person实例。使用此功能的唯一条件是： 
 *sectionNameKeyPath属性必须也是一个NSSortDescriptor实例
 *NSSortDescriptor必须是传给获取请求的数组的第一个描述符 


####为性能良好而增加缓存

在许多情况下，表视图将代表一个相对静态的数据类型。在创建表视图控制器时，定义了一个获取请求，并且它在应用程序的整个生命期里从未更改。在这种情况下，给NSFetchedResultsControllerr实例增加一个缓存，以便在应用程序再次启动时的数据没有变化，表格视图将非常快的初始化。缓存在显示异常大的数据集时是特别有用。
```
[self setFetchedResultsController:[[NSFetchedResultsController alloc] initWithFetchRequest:request managedObjectContext:moc sectionNameKeyPath:@"department.name" cacheName:@"rootCache"]];
SWIFT

fetchedResultsController = NSFetchedResultsController(fetchRequest: request, managedObjectContext: moc, sectionNameKeyPath: "department.name", cacheName: "rootCache")
```
如上所示，该cacheName属性设置时，NSFetchedResultsController实例初始化，读取的结果自动缓存。随后加载的数据将几乎是瞬时的。

> 注
> 如果获取请求所对应的获取结果控制器需要更改，那么你需要无效之前对获取结果控制器的缓存。你通过调用deleteCacheWithName:使缓存失效，这是在NSFetchedResultsController里一个类属方法。
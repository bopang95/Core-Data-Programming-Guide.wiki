核心数据是一个丰富的和复杂的对象图管理框架，能够处理大量的数据。SQLite存储可以扩展到千兆字节大小，有数十亿行、表和列。除非你的实体本身有非常大的属性或大量的属性，10000个对象被认为是一个相当小的数据集。使用二进制大型对象时，参见Binary Large Data Objects (BLOBs)。

####核心数据中开销与功能

####NSManaged对象存储机制

####获取管理对象

每一次访问持久存储（每次取）都会带来一个开销，无论是访问该存储，还是合并返回的对象到持久堆栈。你可以不将它们组合成一个单一的请求，将返回您所需要的所有对象，避免执行多个请求。你也可以减少你在内存中的对象的数量。

#####获取谓词

你如何使用谓词会显著地影响你的应用程序的性能。如果读取请求需要一个复合谓词，你可以确保最严格的谓词是第一位来让获取更高效，特别是如果谓词涉及文本匹配（contains, endsWith, like和matches）。正确的Unicode搜索是缓慢的。如果谓词结合文本和非文本的比较，那么很可能指定非文本谓词是第一位会更高效，例如，（工资＞5000000）和（姓“Quincey”）比（姓“Quincey”）和（工资> 5000000）。有关创建谓词的更多，参见Predicate Programming Guide。

#####获取限制
	
你可以用setFetchLimit:方法设置一个返回时对象的数量，如下面的示例：
```
Objective-C
NSFetchRequest *request = [[NSFetchRequest alloc] init];
[request setFetchLimit:100];
Swift
let request = NSFetchRequest()
request.fetchLimit = 100
```	
如果你使用SQLite存储，你可以使用一个获取限制最小内存管理对象的工作集，从而提高应用程序的性能。

如果你需要检索的对象很多，你可以让你的应用对多个获取检测。在第一个获取中，你检索了一个相对较小的对象数目，例如100。你再通过fetchOffset执行后续的读取查询获得完整结果

####减少故障的开销
	
当你执行一个获取，核心数据只获取您所指定的实体实例。在某些情况下（见Faulting Limits the Size of the Object Graph），一个关系的目标由一个故障表示。当您在故障中访问数据时，核心数据自动解决故障。这种懒惰加载相关的对象为了更好的内存使用，更快的获取很少使用（或非常大）的对象。然而，它也可以导致，核心数据执行多个单独的获取请求的单个对象，这会带来一个比较高的开销。例如，考虑这个模型：
![](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreData/Art/relationship_cardinality_2x.png)
你可能会获取多个员工，并询问他们每个的部门名称，如在下面的代码片段所示。
```

Objective-C
NSFetchRequest * employeesFetch = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];
// The request should include a predicate -- if you don't have a predicate here,
// you should probably just fetch all the Departments.
NSArray *fetchedEmployees = [moc executeFetchRequest:employeesFetch error:&error];
if (fetchedEmployees == nil) {
    NSLog(@"Error fetching: %@\n%@", [error localizedDescription], [error userInfo]);
    abort();
}
for (Employee *employee in fetchedEmployees) {
    NSLog(@"%@ -> %@ department", employee.name, employee.department.name);
}
Swift
let employeesFetch = NSFetchRequest(entityName: "Employee")
employeesFetch.relationshipKeyPathsForPrefetching = ["department"]
// The request should include a predicate -- if you don't have a predicate here,
// you should probably just fetch all the Departments.
do {
    let fetchedEmployees = try moc.executeFetchRequest(employeeFetch) as! [AAAEmployeeMO]
    for employee in fetchedEmployees {
        print("\(employee.name) -> \(employee.department.name)")
    }
} catch {
    fatalError("Failed to fetch employees: \(error)")
}
```

代码遵循如下的行为
Jack -> Sales [fault fires]
Jill -> Marketing [fault fires]
Benjy -> Sales
Gillian -> Sales
Hector -> Engineering [fault fires]
Michelle -> Marketing

在这里，有四个循环的持久存储（一个为原始获取的员工，和三个个别部门）。这些顶部的最低两次访问代表了一个相当大的开销。

有两种技术可以减轻这种影响--batch faulting and prefetching。

#####Batch Faulting

可以通过执行一个使用IN谓词的提取请求来处理对象集合，如下面的示例。（在一个谓词中，self表示被评价的对象--见Predicate Format String Syntax）
```
Objective-C
NSArray *array = @[fault1, fault2, ...];
NSPredicate *predicate = [NSPredicate predicateWithFormat:@"self IN %@", array];
Swift
let array = [fault1, fault2, ...]
let predicate = NSPredicate(format:"self in %@", array)
```
当你创建一个读取请求可以使用nsfetchrequest的方法setreturnsobjectsasfaults：来确保管理对象不返回错误。

#####Prefetching

预取是一个特殊的情况下批处理故障，会立即进行另一次取。预取背后的想法是预估对未来的需求。当你获取一些对象，有时你知道不久后，你也需要相关的对象。避免个别排除故障导致效率低下，你可以预取目标对象。
	
你可以使用nsfetchrequest的方法setrelationshipkeypathsforprefetching：指定关系的关键路径，来预取和请求的实体数组。例如，给一个员工实体与一个部门实体的关系：如果你取所有的员工，为每个员工打印出员工的姓名和部门的名称。你可以通过预取部门关系为每个部门实例避免错误。这是在下面的代码片段中说明的：
```
Objective-C
NSManagedObjectContext *moc = …;
NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];
[request setRelationshipKeyPathsForPrefetching:@[@"department"]];
Swift
let moc = …
let request = NSFetchRequest(entityName:"Employee")
fetchRequest.relationshipKeyPathsForPrefetching = ["department"]
```

如果你知道一些关于数据如何被访问或呈现的事情，你可以进一步细化提取的谓词以减少被抓取的对象的数量。请注意虽然这种技术可以是随时可取消的--如果应用程序改变并需要一组不同的数据，那么你可以结束预取错误的对象。
	
更多关于 faulting，特别是isFault返回值的含义，参见Faulting and Uniquing。

####Reducing Memory Overhead



####Binary Large Data Objects (BLOBs)

如果你的应用程序使用二进制大对象（BLOB）如图像和声音数据，你需要注意减少开销。一个对象是否被认为是小的或大的取决于应用程序的使用。一般的规则是，对象小于兆是小型或中型的，大于兆算大型的。一些开发商已经实现了很好的性能和10MB的BLOBs在数据库。另一方面，如果申请表中的行数以百万计，甚至可能是128字节CLOB（字符大对象），需要被归一化到一个单独的表。
	
一般来说，如果你需要存储BLOBs在持久性存储，使用SQLite存储。其他的存储要求整个对象图驻留在内存中，而存储写入是原子（见 Persistent Store Types and Behaviors），这意味着它们没有有效地处理大数据对象。SQLite可以处理非常大的数据库。正确使用SQLite数据，即使库高达100GB，单行可容纳1GB（当然数据到内存中读取1GB是一个巨大的操作，不管如何高效的存储库）性能也良好。
	
一BLOB往往代表一个实体的一个属性，例如，一张照片可能是一个员工的实体属性。小的BLOB（和CLOB），创建一个数据分离的实体，建立一个关系的属性名。例如你可以创建员工和照片实体，与他们之间的一对一的关系，其中从员工到照片的关系取代员工的照片属性。这种模式对对象faulting有很大的好处（见Faulting and Uniquing）。对于任何给定的照片，只有它必要时才检索。

但是如果你能够存储BLOB作为文件系统上的资源，并保持联系（如URL或路径）这些资源是更好的，然后你就可以必要时加载一个blob.

####Analyzing Fetch Behavior with SQLite

您可以使用用户的默认com.apple.coredata.sqldebug登录到stderr送到SQLite的实际SQL。（请注意用户的默认名称是区分大小写的）例如，可以通过以下作为应用程序的一个参数：
	
-com.apple.coredata.sqldebug 1
	
更高级别的调试数字产生更多的信息，虽然这很可能低效。
输出提供的信息可能是有用的调试性能问题，特别是它可能会告诉你当核心数据进行大量的小型获取。输出随你执行的获取其你去而不一样，并且获取自动去实现faults。

####Analyzing Application Behavior with Instruments



####Additional Performance Information

像所有技术一样，核心数据会被滥用。你还需要考虑基本的Cocoa模式，如内存管理。还考虑如何从一个持久存储中提取数据。考虑到没有直接关系到核心数据等因素，如整体内存占用空间，对象分配，使用和滥用如键值对技术的API，等等。如果你发现你的应用程序没按预期执行，使用分析工具如调试器以确定问题所在。参见Mac 开发者文库的Performance。
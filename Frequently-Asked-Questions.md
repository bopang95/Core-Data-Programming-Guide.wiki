####托管对象上下文在哪里创建？

在一个托管对象上下文来自完全依赖于应用程序。在一个基于Cocoa文档应用使用NSPersistentDocument，持久化文档创建上下文，并给你访问它的managedObjectContext方法。

在单窗口应用程序，如果使用标准的项目助理创建项目，应用程序代理（NSApplicationDelegate类的实例）再次创造上下文，并给你访问它的managedObjectContext方法。然而在这种情况下，创建上下文的代码（和核心数据栈的其余部分）是显式的。它是自动生成的模板的一部分。
	
不使用NSController子类的实例来执行读取。例如，不要创建NSArrayController实例来执行读取。控制器是用于管理模型对象和应用程序接口之间的交互关系的。在模型对象的曾次，使用一个管理对象上下文执行直接获取。

####如何用默认数据初始化一个存储？

这里有两个方案：创建数据，并确保数据只导入一次。

有几种方法来创建数据:
* 创建一个包含默认数据的单独的持久存储区，并将该存储区作为应用程序资源。当您想使用它时，要么将整个存储复制到一个合适的位置，要么将默认存储的对象复制到现有的存储中。
* 对于小的数据集，可以直接在代码中创建托管对象。
* 创建一个基于数据的属性列表或基于文件的，并将其存储为应用程序资源。当想使用它时，打开文件并解析来创建托管对象。
>注
>不要在iOS中使用这种技术，只有在OS X的解析，并且解析来创建一个存储会导致不必要的开销。更好地方案是创建一个离线核心数据存储，并直接在应用程序中使用。
	
也有几种方法可确保默认值只输入一次：
* 如果你使用的是iOS或OS X，创建的不是基于文档的应用程序，可以添加应用程序一个启动检查以确定是否在应用程序中指定的位置存在一个文件。如果没有，你需要导入数据。
* 如果你正在用NSPersistentDocument创建一个基于文档的应用程序，在initWithType:error:初始化。
	
如果会发生存储可能被创建，但没有导入的数据，那么可以添加一个元数据标志到存储。你可以检查元数据（用metadataForPersistentStoreWithURL:error:）更有效的获取（它不需要硬编码任何默认值）。

####我如何使用现有的SQLite数据库的核心数据？

你不这样做，除非你将现有的SQLite数据库导入核心数据存储。虽然核心数据支持SQLite作为它的一个持久性存储类型，但数据库格式是私有的。您不能使用本地SQLite API创建一个SQLite数据库并直接使用它的核心数据。如果你有一个现有的SQLite数据库，你需要导入到核心数据存储。此外，不用本地SQLite API操纵现有的核心数据存储。

####我有一个从实体A到实体B的关系。我如何获取与给定实体A相对应的实体B的实例？

不需要显式获取目标实体，你只需调用相应的键值编码或访问器方法对实体A的实例。如果关系称为控件，那么如果你有类似命名的访问器方法的实现的自定义的类，你只需要写：
```
Objective-C
NSSet *asWidgets = [instanceA widgets];
Swift
let asWidets = instanceA.widgets
```
或者使用键值对编码
```
Objective-C
NSMutableSet *asWidgets = [instanceA mutableSetValueForKey:@"widgets"];
Swift
let asWidgets = instanceA.mutableSetValueForKey("widgets")
```

####如何以创建对象的顺序获取它们？
	
在持久性存储中对象是无序的。通常情况下，你应该在控制器或视图层上基于创建日期等属性加上顺序。如果在你的数据中有固有的顺序，你需要显式模型。

####如何将托管对象从一个上下文复制到另一个上下文？
	
首先请注意，在严格意义上，你复制的不是对象。而在概念上为持久存储中的相同的基础数据创建一个额外的引用。
	
要从一个上下文复制管理对象到另一个上下文，可以使用该对象的对象标识，如下面的示例。
```
Objective-C
NSManagedObjectID *objectID = [managedObject objectID];
NSManagedObject *copy = [context2 objectWithID:objectID];
Swift
let objectID = managedObject.objectID
let copy = context2.objectWithID(objectID)
```

####我有一个键，它的值是依赖相关的实体的属性，我如何确保它的值是最新的当依赖属性的值被改变？

有许多情况下，一个属性的值取决于另一个实体中的一个或多个其他属性的值。如果一个属性值变化，派生属性的值也应标记为改变。你如何确保键值观察通知取决于哪个版本的OS X你使用和关系的基数。

#####OS X v10.5和后来的对一的关系
	
如果有对一关系的相关实体，然后你要么重写 keyPathsForValuesAffectingValueForKey:或者实现一个合适的方法符合keyPathsForValuesAffectingValueForKey:为注册依赖键定义的模式，来自动触发通知。

例如，你可以重写keyPathsForValuesAffectingValueForKey:如下：
```
Objective-C
+ (NSSet *)keyPathsForValuesAffectingValueForKey:(NSString *)key {
    NSSet *keyPaths = [super keyPathsForValuesAffectingValueForKey:key];
    if ([key isEqualToString:@"fullNameAndDepartment"]) {
        NSSet *affectingKeys = [NSSet setWithObjects:@"lastName", @"firstName",
                                                     @"department.deptName", nil];
        keyPaths = [keyPaths setByAddingObjectsFromSet:affectingKeys];
    }
    return keyPaths;
}
Swift
class override func keyPathsForValuesAffectingValueForKey(key: String) -> Set<String> {
    var keyPaths = super.keyPathsForValuesAffectingValueForKey(key)
    if key == "fullNameAndDepartment" {
        let affectingKeys: Set = ["lastName", "firstName", "department.deptName"]
        keyPaths = keyPaths.union(affectingKeys)
    }
    return keyPaths
}
```
或者你可以实现keyPathsForValuesAffectingFullNameAndDepartment来达到同样的效果，如下面的示例：
```
Objective-C
+ (NSSet *)keyPathsForValuesAffectingFullNameAndDepartment {
 
    return [NSSet setWithObjects:@"lastName", @"firstName",
                                 @"department.deptName", nil];
}
Swift
class func keyPathsForValuesAffectingFullNameAndDepartment() -> Set<String> {
    return ["lastName", "firstName", "department.deptName"]
}
```

#####一对多的关系

 keyPathsForValuesAffectingValueForKey: 方法不允许关键字路径包含一对多的关系。例如，假设你有一个部门实体包含到员工的一对多的关系，并且员工有一个工资属性。你可能需要部门实体有一个总薪水属性，依赖于所有员工的工资。你不能这样做，例如keyPathsForValuesAffectingTotalSalary：返回employees.salary作为键值。

有两种解决方案：
	
* 使用键值对观察来注册parent（在这个例子中是部门）作为相关属性的所有children（在这个例子中是员工）的一个观察者。你必须添加或删除parent作为一个观察者当child对象从关系中被添加或删除（见 Registering for Key-Value Observing）。在observeValueForKeyPath:ofObject:change:context:方法中你更新依赖值来响应变更，如下面的代码片段所示：
```
Objective-C
- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object change:(NSDictionary *)change context:(void *)context {
 
    if (context != totalSalaryContext) {
        return [super observeValueForKeyPath:keyPath ofObject:object change:change context:context];
    }
    if ([keyPath isEqualToString:@"totalSalary"]) {
        [self setTotalSalary:[self valueForKeyPath:@"employees.@sum.salary"]];
    }
    // Deal with other observations and/or invoke super...
}
Swift
override func observeValueForKeyPath(keyPath: String?, ofObject object: AnyObject?, change: [NSObject : AnyObject]?, context: UnsafeMutablePointer<Void>) {
    guard let keyPath = keyPath else {
        super.observeValueForKeyPath(keyPath, ofObject: object, change: change, context: context)
        return
    }
    switch (keyPath, context) {
    case("totalSalary", &totalSalaryContext):
        totalSalary = valueForKeyPath("employees.@sum.salary") as? NSNumber
    default:
        print("Unexpected key: \(keyPath)")
    }
}
```
* 你可以注册一个parent作为与应用程序的通知中心作为其托管对象上下文的观察者。parent应响应children发布的有关更改通知的方式，遵守相同的键值对观察方式。

####在Xcode的谓词builder中，为什么我没有看到获取属性谓词？
	
如果你想在Xcode中的谓词Builder中创建一个获取属性，但没有看到任何属性，你可能没有定义获取属性的目标实体。

####核心数据有高效？
	
在整个核心数据的开发过程中，工程团队比较了一个通用的核心数据应用程序与一个类似的但没有使用核心数据的应用程序运行时性能。在一般情况下，核心数据的执行效果更好。不过，有可能进一步优化，开发团队继续追求极致。关于如何确保可以尽可能高效地使用核心数据的讨论，请参见Performance。


####OS X

这些问题只涉及到在OS X中用核心数据。

#####如何在GUI去验证用户输入的数据？

核心数据当一个受管理对象发送一个save：消息时，验证管理对象上下文。在一个基于核心数据文件的应用程序中，这个消息是当用户保存文档时发送的。为了让用户界面在输入的数据中验证数据，选择一个在界面生成器绑定检查值绑定的验证选项。如果你建立的绑定编程逻辑，要给绑定选项字典中 NSValidatesImmediatelyBindingOption.值为YES（作为一个NSNumber对象）。参见绑定选项。
	
有关如何编写自定义的验证方法，参见NSManagedObject。

#####当我从一个数组控制器管理的一个明细表视图中删除对象时，为什么它们没有被从对象图中删除？

如果一个数组控制器管理到目标对象的关系集合，那么默认的删除方法只是从关系中移除当前的选择。如果你想从对象图删除对象，那么你需要启用删除对象中与界面Builder绑定的contentSet中的Deletes Objects On Remove选项。

#####我要如何撤消/重做免费我非文档的应用程序？

在一个基于核心数据文件的应用程序，标准的撤销NSDocuments撤消管理被文档管理对象上下文取代。在OS X的非文件应用，你窗口的委托可以用使用windowwillreturnundomanager：委托方法来提供托管对象上下文的撤消管理委托。如果你的窗口代表为管理对象上下文的访问器方法（像你用的核心数据应用模板），如下来实现 windowWillReturnUndoManager:
```
Objective-C
- (NSUndoManager *)windowWillReturnUndoManager:(NSWindow *)sender {
    return [[self managedObjectContext] undoManager];
}
Swift
func windowWillReturnUndoManager(window: NSWindow) -> NSUndoManager? {
    return managedObjectContext!.undoManager
}
```
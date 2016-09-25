核心数据建立在由Cocoa的其他部分提供的功能上。诊断问题时使用核心数据构建的应用程序，要注意区分核心数据的问题和其他框架或架构相关问题。性能差，例如可能就不是一个核心数据的问题，而是由于一个基于Cocoa技术的内存管理或资源保护的观察标准失败。如果用户界面不被正确更新，这可能是由于你Cocoa绑定的配置发生错误。

####对象生命周期问题

#####MERGE错误
	
问题：你看到的错误消息“Could not merge change”。
	
两个不同的被管理的对象上下文试图改变相同的数据。这导致乐观锁失效
	
补救：上下文中设置合并策略，或手动编码解决这个错误。你可以采用committedvaluesforkeys：访问现有的对象值，可以使用refreshobject：mergechanges：来refault的对象，所以当下一次获取时得到同步。

#####将被管理的对象分配给不同的存储

问题：看到一个与此示例类似的异常。
<NSInvalidArgumentException> [<MyMO 0x3036b0>_assignObject:toPersistentStore:]:
Can’t reassign an object to a different store once it has been saved.
	
原因：你试图分配到一个存储的对象已经被分配和保存到一个不同的存储。

补救：要将一个对象从一个存储转到另一个，必须创建一个新实例，从旧对象复制信息，将其保存到新的存储，然后删除旧实例。

#####Fault cannot be fulfilled



#####管理对象无效

问题：您看到一个异常，该异常与此示例类似：
<NSObjectInaccessibleException> [<MyMO 0x3036b0>_assignObject:toPersistentStore:]:
The NSManagedObject with ID:#### has been invalidated.
	
原因：要么你已删除了引发的故障的存储，或托管对象的上下文已被发送一个充值消息。
	
补救方法：通过删除它的所有引用删除此对象。如果再次添加该存储，可以尝试重新获取该对象。

#####类不是键值对编码兼容的
	
问题：您看到一个异常，看起来类似于下面的示例。
<NSUnknownKeyException> [<MyMO 0x3036b0> valueForUndefinedKey:]:
this class is not key value coding-compliant for the key randomKey.

原因：使用了错误的键值，或者你用init初始化你的管理对象而不是initWithEntity:insertIntoManagedObjectContext:。

补救方法：使用有效的键值（仔细检查拼写和案例--也参考 Key-Value Coding Programming Guide检测关键值编码规则南）。确保你使用指定初始化NSManagedObject（参见 initWithEntity:insertIntoManagedObjectContext:）。

#####实体类不响应的定制方法
	
问题：你定义了一个实体，使用一个自定义的类代码NSManagedObject，然后你创建实体的实例并调用一个自定义的方法，在该代码片段所示：
```
Objective-C
NSManagedObject *entityInstance =
    [NSEntityDescription insertNewObjectForEntityForName:@"MyEntity"
            inManagedObjectContext:managedObjectContext];
[entityInstance setAttribute: newValue];
Swift
let entityInstance = NSEntityDescription.insertNewObjectForEntityForName("myEntity", inManagedObjectContext: moc)
entityInstance.attribute = newValue
```

你可能得到这样一个运行时错误
"2005-05-05 15:44:51.233 MyApp[1234] ***
    -[NSManagedObject setNameOfEntity:]: selector not recognized [self = 0x30e340]

原因：在模型中，你拼错的自定义类实体的名称。

补救方案：确保模型中的自定义类名称的拼写与实现的自定义类的拼写相匹配。

#####Custom accessor methods are not invoked, and key dependencies are not obeyed
	
问题：你定义一个特定的实体和实现自定义NSManagedObject访问器方法（也许依赖的关键）。在运行时，访问器方法不被调用，依赖的键没更新。
	
原因：在模型中，没有为实体指定自定义类。

补救措施：确保模型指定的实体而不是NSManagedObject自定义类的名字。

####Problems with Fetching

#####SQLite存储不排序

问题：你创建一个类定义的描述符使用NSString的比较方法，如下：
```
Objective-C
NSSortDescriptor *mySortDescriptor = [[NSSortDescriptor alloc]
        initWithKey:@"lastName" ascending:YES
        selector:@selector(localizedCaseInsensitiveCompare:)];
Swift
let mySortDescriptor = NSSortDescriptor(key: "lastName", ascending: true)
```
然后，可以使用此描述符与获取请求或作为数组控制器的排序描述符之一。在运行时，您看到一个错误消息，看起来类似以下：

NSRunLoop ignoring exception 'unsupported NSSortDescriptor selector:
        localizedCaseInsensitiveCompare:' that raised during posting of
        delayed perform with target 3e2e42 and selector 'invokeWithTarget:'

原因：如何执行取请求完全取决于存储，参见 Fetching Objects。

####Problems with Saving

#####无法保存文档因为实体是空
	
问题：有一个基于核心数据文档的应用程序，它无法保存。当尝试保存文档时，得到一个异常：
Exception raised during posting of notification.  Ignored.  exception: Cannot perform operation since entity with name 'Wxyz' cannot be found
	
原因：此错误是由nsobjectcontroller实例发出（或它的一个子类），是实体模式设定的，但不能访问托管对象模型与界面中指定的实体名称关联的实体描述。总之，你有一个在实体模式的控制器但没有效的实体名称。

补救方法：在界面生成器依次选择你的每一个控制器，并按command-1呼出检查器。对于每个控制器，确保在“实体名称”字段中的“检查”的顶部有一个有效的实体名称。

#####Exception generated in retainedDataForObjectID:withContext



####Debugging Fetching



####管理对象模型

#####你的应用程序产生的信息“+ entityforname： could not locate an NSManagedObjectModel”

问题：错误状态已说明了问题--实体描述无法找到一个管理对象模型，从该模型访问实体信息。
	
原因：该模型可能不包含在应用程序资源中。可能试图访问该模型之前，它已被加载。上下文的引用可能是nil。
	
补救措施：确保模型是包含在应用程序资源，相应的项目目标在Xcode中被选择。

调用的类方法需要一个实体名称和一个托管对象上下文，并且它是通过实体获取模型的上下文来进行的。基本上，核心数据堆栈看起来像：
	
管理对象上下文--- >持久存储协调器--- >管理对象模型
	
如果找不到托管对象模型，请确保以下几点：	
* 所管理的对象上下文不是nil。如果你在.nib文件设置的参考语境，确保适当的出口或绑定设置正确。	
* 如果管理的是你自己的核心数据堆栈，确保管理对象上下文有关联的协调器（调用setpersistentstorecoordinator：后）。
* 持久化存储协调器有一个有效的模型。

####Bindings Integration
	
许多关于绑定的问题与特定的核心数据无关，并在Troubleshooting Cocoa Bindings已讨论了。本节介绍了一些额外的问题，可能是由核心数据和绑定一起引起的。

#####在nib被加载后对象控制器无法访问内容

问题：在.nib文件被加载后，你想对一个对象的控制器的内容进行操作（一个nsobjectcontroller，NSArrayController或nstreecontroller实例），但控制器的内容是nil。
	
原因：控制器的取是其管理对象上下文设置后延迟执行（由nib加载）--取因此发生awakefromnib和windowcontrollerdidloadnib：后。
	
补救措施：用fetchWithRequest:merge:error:手动执行FETCH。参见 Using Core Data with Cocoa Bindings。

#####不能用数组控制器创建新对象
	
问题：不能使用NSArrayController创建新的对象。例如，当单击指定的添加按钮的按钮时，得到一个类似于以下的错误：
2005-05-05 12:00:)).000 MyApp[1234] *** NSRunLoop
ignoring exception 'Failed to create new object' that raised
during posting of delayed perform with target 123456
and selector 'invokeWithTarget:'

原因：在托管对象模型中，可能已经为实体指定了一个自定义类，但还没有实现该类。

补救措施：实现自定义类，或指定实体为NSManagedObject。

#####绑定到一个数组控制器的表视图不显示关系的内容

问题：你想在一个表视图中显示一个绑定到一个数组控制器的关系的内容，但没有显示任何东西，你得到一个类似以下的错误：
2005-05-27 14:13:39.077 MyApp[1234] *** NSRunLoop ignoring exception
'Cannot create NSArray from object <_NSFaultingMutableSet: 0x3818f0> ()
of class _NSFaultingMutableSet - consider using contentSet
binding instead of contentArray binding' that raised during posting of
delayed perform with target 385350 and selector 'invokeWithTarget:'
	
原因：你将contentArray绑定到一个关系。关系以集合的形式表示。

补救方法：将控制器的contentset绑定到关系。

#####在表视图中当前选择的对象的关系中无法添加一个新对象
	
问题：有一个表视图显示一个实体实例的集合。实体之间存在关系，其中的实例在第二个表视图中显示。每个表视图由一个数组控制器管理。当添加第二个实体的新实例时，它们不会添加到当前选定的第一个实例的关系中。
	
原因：两个数组控制器不相关。没有告诉第二个阵列控制器第一个的情况的东西。

补救方法：将第二数组控制器的contentset绑定到指定在第一阵列控制器的选择关系的关键路径。例如，如果第一个数组控制器管理的部门实体，第二个数组控制器管理员工的实体，然后第二个数组控制器的contentset应绑定[Department Controller].selection.employees。

#####表格视图或大纲视图内容当绑定到一个nstreecontroller或NSArrayController对象时不更新
	
问题：有一个表视图或大纲视图显示一个实体的实例集合。当实体的新实例被添加和删除时，表视图不保持同步。
	
原因：如果控制器的内容是一个只管理自身的数组，那么可能没办法以KVO兼容修改数组。

如果控制器的内容是自动获取的，那么你可能没有设置控制器“Automatically prepare content”。

另外，控制器没正确配置。

补救措施：如果控制器的内容是一个管理自身的集合，那么确保你修改集合的方式是KVO兼容。参见Troubleshooting Cocoa Bindings。
	
如果控制器的内容自动获取，将界面编辑器汇总的属性检查器中设置“Automatically prepares content”（见automaticallyPreparesContent）。这样做意味着控制器将跟踪其实体的托管对象上下文的插入和删除。
	
再检查是否正确配置了控制器（例如是否正确设置实体）。
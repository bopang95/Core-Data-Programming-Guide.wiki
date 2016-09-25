>注
>IOS中Cocoa绑定不可用。

Core Data框架重在对象模型，而 Cocoa绑定的重在用户界面。 Cocoa绑定更容易保持用户界面同步和提供一个模型，控制器和用户界面（在MVC中的视图）之间的集成。Core Data架构设计无缝互操作，提高Cocoa绑定的效用。预了解更多信息，见Cocoa绑定参考。 
在一般情况下，Cocoa绑定与Core Data管理对象的方式一样。Core Data使用相同的谓词对象和类型的描述，你将使用不由核心数据管理的数据-例如，在表格视图中的数据。核心数据和Cocoa绑定之间的这些相似性，让你在整个应用程序中使用一个统一的编程接口。 
Core Data和Cocoa绑定在配置和操作上有些不同，本章将会进行探讨。还可以看到Core Data的故障排除，那些问题可能会导致Cocoa绑定和核心数据之间的交互问题： 
* 一个nib加载后不能获取一个对象控制器的内容
* 当绑定到一个对象到NSArrayController或NSArrayController时，表格视图或大纲视图内容不保持更新
有了这些例外，所有的讨论和描述在Cocoa绑定适用于基于Core Data的应用。不管你是否使用了Core Data，都可以使用相同的方法来配置和调试绑定。

#### Core Data在控制器的额外功能
核心数据给Cocoa绑定的添加功能主要在控制器对象如 NSObjectController和NSArrayController的配置中。Core Data 为这些类添加了以下功能： 
* 一个管理对象上下文的引用，是用于所有读取、插入和删除。如果一个控制器的内容是一个托管对象或集合管理对象，你必须绑定或设置该控制器的托管对象上下文。
* 一个用来代替内容对象类去创建新对象的实体名。
* 一个获取谓词的引用，如果内容不直接设置，约束什么是获取到的设置内容。
* 一种内容绑定选项（在接口中删除的对象），如果该内容被绑定到一个关系，则指定从控制器中删除的对象除了删除关系之外，自身是否被删除。

#### 自动准备内容标识
如果automaticallyPreparesContent标识（例如，setAutomaticallyPreparesContent:）设置（例如，在Interface Builder）为控制器，该控制器的初始内容取自其管理对象的上下文中，即控制器当前获取到的谓词。如果没有设置该标志，则不会从管理对象上下文获得到数据直至prepareContent被调用。的AutomaticallyPreparesContent标识在NSObjectController或NSArrayController中都可以用，不管是否使用核心数据。 

需要注意的是，控制器的获取是作为一个控制器的管理对象上下文设置好后延迟操作的（通过nib加载）。因此，获取发生在awakeFromNib和windowControllerDidLoadNib:被调用后。如果你想在任意一个方法中执行一个关于对象控制器的内容的操作，操作的顺序会导致一个问题，因为控制器的内容是空。你可以通过手动执行fetchWithRequest:merge:error:获取。在下面的代码片段中，你可以将nil作为获取请求的参数传递给默认的请求： 
```
- (void)windowControllerDidLoadNib:(NSWindowController *)windowController
{
    [super windowControllerDidLoadNib:windowController];
 
    NSArrayController *arrayController = [self arrayController];
    NSError *error = nil;
    BOOL ok = [arrayController fetchWithRequest:nil merge:NO error:&error];
    if (ok == NO) {
        NSLog(@"Failed to perform fetch: %@", error);
        abort();
    }
}
SWIFT

override func windowControllerDidLoadNib(windowController: NSWindowController) {
    super.windowControllerDidLoadNib(windowController)
    
    do {
        try arrayController.fetchWithRequest(nil, merge: false)
    } catch {
        fatalError("Failed to perform fetch: \(error)")
    }
}
```

#### 实体继承

如果你指定了一个父实体作为Core Data获取请求中的实体，返回那些匹配的实体和子实体的实例（见 获取对象）。那么可推出，如果你指定一个父实体对象作为Core Data后台控制器的实体，将返回那些匹配的实体和子实体的实例。如果你指定的是一个抽象父实体，Core Data后台控制器会去找可匹配到的具体的子实体的实例。 

#### 一对多关系的过滤谓词

有时候，你可能想为一个搜索域设置一个过滤谓词，该搜索域允许用户根据一个对多关系来筛选数组控制器的内容。如果你想寻找一个一对多关系，你需要使用谓词中的ANY或ALL操作符。例如，如果你想得到一个至少有一个姓Matthew的雇员的部门，你可以使用ANY操作符，如下例所示： 
```
NSPredicate *predicate = [NSPredicate predicateWithFormat:
    @"ANY employees.firstName like 'Matthew'"];
SWIFT

let predicate = NSPredicate(format: "ANY employees.firstName like 'Matthew'", argumentArray: nil)
```
在搜索字段的谓词绑定中使用相同的语法： 
```
ANY employees.firstName like $value
```
然而更复杂的是，如果你想匹配如前缀或后缀，你想找有关部门中有以Matt, Matthew, Mattie或任何以Matt开始的姓的员工。那基本上你只需要添加通配符匹配：
```
NSPredicate *predicate = [NSPredicate predicateWithFormat:
    @"ANY employees.firstName like 'Matt*'"];
SWIFT

let predicate = NSPredicate(format: "ANY employees.firstName like 'Matt*'", argumentArray: nil)
``` 
这里在搜索字段的谓词绑定中，不能使用相同的语法： 
``` 
// does not work
ANY employees.firstName like '$value*'
``` 
谓词编程指南中描述了这一原因，在谓词格式中的引用可以防止变量替换发生。相反，在搜索领域的谓词绑定时，你必须先替换任何通配符，如下例： 
``` 
NSString *value = @"Matt";
NSString *wildcardedString = [NSString stringWithFormat:@"%@*", value];
[[NSPredicate predicateWithFormat:@"ANY employees.firstName like %@", wildcardedString];
SWIFT

let value = "Matt"
let wildcardedString = "\(value)*"
let predicate = NSPredicate(format: "ANY employees.firstName like %@", wildcardedString)
``` 
你必须写一些代码作为补充来支持通配符匹配。 
>注
>你可能会发现搜索领域谓词绑定过滤结果不符合通配符。这是由于在NSArrayController有个bug。解决方法是创建NSArrayController的子类并重写arrangeObjects:方法–简单地调用父类的实现。
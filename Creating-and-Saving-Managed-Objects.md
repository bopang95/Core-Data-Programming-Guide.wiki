一旦您已经定义了您的托管对象模型，并在您的应用程序中初始化了核心数据堆栈，您就可以开始创建用于存储数据的对象了。 

#####创建受管理对象

一个NSManagedObject实例实现了对象数据模型所需的基本行为。它有两个要素：一个实体的描述（NSEntityDescription实例）和一个受管理对象上下文（NSManagedObjectContext实例）。实体描述包括对象表示的实体的名称和它的属性和关系。托管对象上下文表示你创建托管对象的scratch pad。上下文跟踪对象之间的关系和改变。 

如本例所示，NSEntityDescription 类有一个类方法，可以接受一个实体名的字符串和一个参考的NSManagedObjectContext的引用。该示例定义了返回一个AAAEmployeeMO对象。

```swift
AAAEmployeeMO *employee = [NSEntityDescription insertNewObjectForEntityForName:@“Employee” inManagedObjectContext:[self managedObjectContext]; 
let employee = NSEntityDescription.insertNewObjectForEntityForName(“Employee”, inManagedObjectContext: self.managedObjectContext) as! AAAEmployeeMO 
```

#####创建NSManagedObject子类

默认情况下，核心数据将返回NSManagedObject实例给你的应用程序。然而，为每个模型中的实体类定义一个NSManagedObject的子类很有用。尤其是你创建一个NSManagedObject子类，您可以定义实体属性并添加方法。 

要创建一个子类，在Xcode的核心数据模型编辑器，选择实体，并在数据模型的检验实体栏中，在类名的字段中输入名称，然后就能创建一个子类（aaaemployeemo）。 

```swift
#import <CoreData/CoreData.h>
 
@interface AAAEmployeeMO : NSManagedObject
 
@property (nonatomic, strong) NSString *name;
 
@end

@implementation AAAEmployeeMO
 
@dynamic name;
 
@end

SWIFT

import UIKit
import CoreData
import Foundation
 
class AAAEmployeeMO: NSManagedObject {
    
    @NSManaged var name: String?
    
}
```

@动态标记通知编译器，该变量将在运行时解析。 
一旦在你的数据模型定义好子类并添加到项目，你可以直接在你的应用程序中引用它，并提高应用程序代码的可读性。 

#####保存NSManagedObject实例

创建的NSManagedObject实例并不保证其持久性。一旦你在管理对象上下文中创建了一个 NSManagedObject实例，必须显式地保存那些改变你的持久性存储的内容。 

```swift
NSError *error = nil;
if ([[self managedObjectContext] save:&error] == NO) {
    NSAssert(NO, @"Error saving context: %@\n%@", [error localizedDescription], [error userInfo]);
}
SWIFT

do {
    try managedObjectContext.save()
} catch {
    fatalError("Failure to save context: \(error)")
}
```

调用NSManagedObjectContext去保存时，它接受一个NSError变量并总是返回一个成功或失败。如果保存失败，一定要显示错误情况，以便它可以被纠正。错误情况可以简单地输出到控制台，或将错误信息告知用户。如果保存方法返回成功，则错误变量不需要进行处理。 
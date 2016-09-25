正如前面所讨论的，受管理对象是NSManagedObject类或其子类的实例。NSManagedObject是个泛型类，实现了一个受管理对象包含的方法。如果你不需要实现一个给定的实体的任何自定义逻辑，就不必为该实体创建自定义类。不然你就需要实现一个自定义的类，去完成一些功能，例如，提供自定义访问或验证的方法，使用非标准的属性，指定相关的密钥，计算得出的值，或执行其他自定义逻辑。 

####创建一个自定义受管理对象的子类

Objective-C中，你可以在接口文件的模块属性中声明属性，但不能声明实例变量： 
```
@interface MyManagedObject : NSManagedObject
 
@property (nonatomic, strong) NSString *title;
@property (nonatomic, strong) NSDate *date;
 
@end
```
注意，属性声明是功能强大。出于性能原因，Core Data通常不会复制对象的值，即是值对象采用NSCopying协议。 
Objective-C的实现文件中要将属性指定为动态： 
```
@implementation MyManagedObject
@dynamic title;
@dynamic date;
@end
```
Swift中，你用@NSManaged关键词声明属性： 
```
class MyManagedObject: NSManagedObject {
    @NSManaged var title: String?
    @NSManaged var date: NSDate?
}
```
}
Core Data自动生成public和默认的get和set这些属性访问器方法。 

####重写方法
NSManagedObject本身自定义的性质使受管理对象NSObject可以正确地集成到Core Data。Core Data依赖NSManagedObject实现的下列方法，你不能重写： 
* primitiveValueForKey:
* setPrimitiveValue:forKey:
* isEqual:
* hash
* superclass
* class
* self
* zone
* isProxy
* isKindOfClass:
* isMemberOfClass:
* conformsToProtocol:
* respondsToSelector:
* managedObjectContext
* entity
* objectID
* isInserted
* isUpdated
* isDeleted
* isFault
你不应该复写initWithEntity:insertIntoManagedObjectContext: 和描述。如果描述导致你在调试过程中出现故障，结果可能是不可预测的。你通常不应该复写键值对的编码方法如valueforkey：和setValue：forkeypath：。 此外，在复写awakeFromInsert、awakeFromFetch、验证方法如validateForUpdate，调用父类的实现。复写的存取方法时要小心。 

#### 定义属性和数据存贮

在某些方面，一个受管理对象的表现得像一个dictionary，它是一个通用的容器对象，有效地通过其关联的NSEntityDescription对象定义的属性提供存储。NSManagedObject支持一系列的属性值，常见类型包括字符串、日期和数量（详情请参阅NSAttributeDescription）。因此，你通常不需要在子类中定义实例变量。然而，如果你需要实现非标准属性或保存时区，你可能需要这么做。此外，也有一些性能方面的考虑，可以通过使用二进制大数据对象减轻子类负担–参见二进制大数据对象（BLOBs）。 

##### 使用非标准属性

默认情况下，NSManagedObject在一个内部结构中把属性当成对象存贮，并且通常情况下的Core Dara进行自我存贮控制比用自定义实例变量会更高效。 有时你需要使用不直接支持的类型，例如颜色和C的结构。例如，在一个图形应用程序，你可能想定义一个矩形实体，具有颜色属性和范围，分别对应NSDolor实例和NSRect结构。这种情况需要你创建NSManagedObject类。 

##### 日期、时间和时区

NSManagedObject表示日期属性的是NSDate对象，和在内部作为一个基于GMT时区的NSTimeInterval值存贮。时区不会显式存储–你始终需要一个GMT的Core Data属性，以便能在数据库中搜素所到。如果你需要保存时区信息，你需要在你的模型中存储一个时区属性，这需要去创建一个NSManagedObject的子类。 

#### 自定义的初始化及析构

核心数据控制管理对象的生命周期。因为有撤销与重做，你不能对一个管理对象的生命周期假设和一个标准的Objective-C对象的管理对象一样，可以被实例化，销毁，和重新创建。 当一个托管对象被创建时，它就被在托管对象模型中给出的默认值初始化。在许多情况下，在模型中设置的默认值是足够的。然而，有时，您可能希望使用动态值（如当前日期和时间）来执行额外的初始化，这就不能在模型中表示。 在一个典型的Objective-C类中，通常你重写指定的初始化程序（通常是init方法）。在NSManagedObject类的子类中，有三种不同的方法你可以自定义初始化-通过重写initwithentity：insertintomanagedobjectcontext：，awakefrominsert，或awakefromfetch。不要重写init，且不要覆盖initwithentity：insertintomanagedobjectcontext：，因为用这种方法形成的状态改变不可能正确集成的撤消和重做。其他两种方法，awakeFromInsert和awakeFromFetch，允许你在两种不同的情形下使用： 

awakeFromInsert只能调用一次对象的生命周期时–当它是第一次被创建。 awakeFromInsert调用后立即调用initwithentity：insertintomanagedobjectcontext：或insertnewobjectforentityforname：inmanagedobjectcontext：。你可以使用awakeFromInsert去初始化特殊的默认属性值，如对象的创建日期，如下例所示。 
```
- (void)awakeFromInsert
{
    [super awakeFromInsert];
    [self setCreationDate:[NSDate date]];
}
SWIFT
override func awakeFromInsert() {
    super.awakeFromInsert()
    creationDate = NSDate()
}
```

awakeFromFetch在一个对象被重初始化时从永久存储中被获取到。 你可以重写awakeFromFetch来建立transient值或其他形式的缓存。改变处理是transient明确禁止，这样你可以很方便地使用公共set访问器方法而不影响对象和其上下文。这种禁止修改的意思是，你不应该改变关系，因为改变不会被正确地传播到目标对象或对象。你可以重写awakeFromInsert或用任何的执行序列相关的方法如performSelector:withObject:afterDelay:替代复写awakeFromFetch。 

避免重写dealloc去清除transient属性和其他变量。相反，复写didTurnIntoFault。didTurnIntoFault在一个对象转变为错误并立即在实际释放时被Core Data自动调用。你可以把一个受管理对象变为错误来减少内存开销（见Reducing Memory Overhead），所以用didTurnIntoFault能确保你正确地执行清除操作。 
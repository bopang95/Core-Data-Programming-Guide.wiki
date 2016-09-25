一个应用程序的生命周期的开始在iOS和OS X中有微妙的不同。 
当一个OS X的应用程序需要一个非常长的时间来启动并变得反应迟钝，操作系统会改变光标图标来指示这个状态。用户可以决定等待应用程序完成启动或关闭应用程序。 
在iOS中，没有这样的概念。如果一个应用程序在有限时间内不启动，操作系统终止应用程序。因此，一个应用程序尽快完成启动过程是非常重要的。 
另一方面，你希望你的应用程序能够访问数据的内部核心数据尽可能快，这通常意味着初始化核心数据作为一个在应用程序的生命周期的第一步。虽然不常见，Core Data偶尔需要更长的时间完成它的初始化。 
因此，建议一个iOS应用程序的启动分成两个阶段，来避免被终止掉： 
1. 表示应用程序正在启动的最小启动
2. 一旦核心数据完成了初始化，应用程序用户界面的也完整加载

####在IOS中初始化Core Data

第一步是改变application:didFinishLaunchingWithOptions：方法的实现。在application:didFinishLaunchingWithOptions:中，考虑初始化核心数据和做少量工作。如果你使用storyboard，你可以继续在这个方法中显示启动图像。 作为Core Data的初始化部分，将增加持久性存储任务（NSPersistentStore）分配到持久存储协调器（NSPersistentStoreCoordinator）成为一个后台队列。这耗时未知，在主队列执行可能阻塞用户界面的加载，导致应用程序终止。 一旦持久性存储被添加到持久存储协调器，则可以回调主队列并请求将用户界面加载完成并显示给用户。

####从Application Delegate中分离Core Data

此前在iOS中，Core Data堆栈初始化应用程序的典型代表。然而，这样做会导致大量的代码把应用程序生命周期搞得混乱。 建议在其自己的顶级控制器对象中创建Core Data堆栈，application delegate初始化该控制器对象并对其进行引用。这一行动将促进Core Data代码与它自己的控制器整合，并保持application delegate相对干净。这个孤立的控制器设计方法在Core Data堆栈初始化一节中已详细说明。 下面给application delegate添加一个属性并在applicationDidFinishLaunching这个应用程序生命周期方法中初始化控制器： 
```
@interface AppDelegate : UIResponder <UIApplicationDelegate>
 
@property (strong, nonatomic) UIWindow *window;
@property (strong, nonatomic) DataController *dataController;
 
@end
 
@implementation AppDelegate
 
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [self setDataController:[[DataController alloc] init];
    // Basic User Interface initialization
    return YES;
}
 
@end
SWIFT

class AppDelegate: UIResponder, UIApplicationDelegate {
    
    var window: UIWindow?
    var dataController: DataController!
    
    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        dataController = DataController()
        // Basic User Interface initialization
        return true
}
```
通过用一个完全块初始化一个分离控制器对象，你可以将Core Data堆栈移出application delegate，但你仍可以会掉application delegate以便用户接口知道何时开始查询数据。 
Core Data集成Xcode的Storyboards特性，你可以用它来建立你的UI。这种集成使你能够利用依赖注入模式。依赖注入是一种控制的反转，它允许一个框架的调用方通过引用被调用对象来控制流。依赖注入是用Cocoa开发尤其是IOS Cocoa开发的首选模式之一。 

#### Integrating Core Data with a Storyboard Segue

Core Data和storyboards的一个复杂的集成点是表视图中有大量的数据对象和子视图控制器，对这些东西之间的转变。不使用storyboard，你可以重写UITableViewDelegate的方法：tableView:didSelectRowAtIndexPath:。然而用storyboard的话，这种方法不应该被使用，转变应在prepareForSegue:sender:方法中处理。 下面的例子向你演示如何将核心数据与storboead连接，展示的主视图控制器是一个员工名单表视图。当这些员工中有一个被选中时，你会想详细地查看该员工的详细信息。假定在各种视图控制器有一个属性来接收选定的NSManagedObject。 

```
@interface DetailViewController : UIViewController
 
@property (weak) AAAEmployeeMO *employee;
 
@end
SWIFT

class DetailViewController: UIViewController {
    
    weak var employee: AAAEmployeeMO?
    
}
```
下一步你实现prepareForSegue:sender:这个在主视图控制器的方法，通过适当的NSManagedObject实例连接。 
```
OBJECTIVE-C

#define CellDetailIdentifier @"CellDetailIdentifier"
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
    id destination = [segue destinationViewController];
    if ([[segue identifier] isEqualToString:CellDetailIdentifier]) {
        NSIndexPath *indexPath = [[self tableView] indexPathForSelectedRow];
        id selectedObject = [[self fetchedResultsController] objectAtIndexPath:indexPath];
        [destination setEmployee:selectedObject];
        return;
    }
}
SWIFT

let CellDetailIdentifier = "CellDetailIdentifier"
override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
    switch segue.identifier! {
    case CellDetailIdentifier:
        let destination = segue.destinationViewController as! DetailViewController
        let indexPath = tableView.indexPathForSelectedRow!
        let selectedObject = fetchedResultsController.objectAtIndexPath(indexPath) as! AAAEmployeeMO
        destination.employee = selectedObject
    default:
        print("Unknown segue: \(segue.identifier)")
    }
}
```
一旦它的标识符（这需要是一个storyboard里唯一的一个segue）是从各种检索，你可以任意地假设无论何种类的目标视图控制器，都通过所选择的员工实例传递引用给目标视图控制器。目标视图控制器将在其生命周期的加载部分中提供参考，并显示与之相关联的数据。这是依赖注入的父视图控制器控制应用程序的流程–通过决定将哪个雇员实例交给目标视图控制器。 
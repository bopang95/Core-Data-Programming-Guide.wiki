现在，数据存储在Core Data中，你可用NSFetchRequest来访问它们。从核心数据中获取对象是这个框架中最强大的功能之一。 

##### 获取NSManagedObject对象的实例 
在这个例子中你先要创建一个NSFetchRequest用来描述你要返回的数据。下面的例子不对返回的数据以外的其他类型的数据做任何处理。接着会有executeFetchRequest:error:on the NSManagedObjectContext，你需要向这个错误传入一个包含参数的指针。 

```
NSManagedObjectContext *moc = …;
NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];
 
NSError *error = nil;
NSArray *results = [moc executeFetchRequest:request error:&error];
if (!results) {
    DLog(@"Error fetching Employee objects: %@\n%@", [error localizedDescription], [error userInfo]);
    abort();
}
SWIFT

let moc = managedObjectContext
let employeesFetch = NSFetchRequest(entityName: "Employee")
 
do {
    let fetchedEmployees = try moc.executeFetchRequest(employeesFetch) as! [AAAEmployeeMO]
} catch {
    fatalError("Failed to fetch employees: \(error)")
}
```
executeFetchRequest:error:方法有两种可能的返回值。它将返回零个或多个对象的一个NSArray对象，或者nil。如果返回的是nil，你就会收到一个来自Core Data的错误，并需要做异常处理。如果返回的是NSArray，其中保存的即是结果，尽管这个NSArray可能是空的，那说明没找到任何记录。 

#####筛选结果

请求方式使得你可以灵活地获取对象。首先，你可以给请求添加一个 NSPredicate对象来减少返回的对象个数。例如，如果你只想要一个姓Trevor的员工对象，你直接给NSFetchRequest添加谓语： 
```
NSString *firstName = @"Trevor";
[fetchRequest setPredicate:[NSPredicate predicateWithFormat:@"firstName == %@", firstName]];
SWIFT

let firstName = "Trevor"
fetchRequest.predicate = NSPredicate(format: "firstName == %@", firstName)
```
此外，还可以配置来指明这些对象如何返回。例如，您可以指示Core Data返回NSDictionary实例代替自动生成的NSManagedObject实例。你也可以配置NSFetchRequest去让NSDictionary实例只包含在员工实体的部分属性。 

关于NSFetchRequest的更多信息，请参见类文档。 
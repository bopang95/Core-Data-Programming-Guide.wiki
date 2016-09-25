Cocoa为模型值验证提供了一个基本的框架。然而，它需要你为想申请的所有约束写代码。另一方面，核心数据允许你将验证逻辑放在托管对象模型中，并在代码中指定最常见的约束，而不是在代码中编写验证逻辑。可为字符串属性的数字和日期属性、最大值和最小长度指定最大值和最小值，以及必须匹配正则表达式的字符串。你还可以指定关系的约束，像让它们或无法超过一定数量的。

如果你想自定义个人性质的属性，用被 NSKeyValueCoding协议定义且像 Implementing Custom Property-Level Validation那样的标准的验证方法。为了验证组合的值（如数组）和关系，参见 Implementing Custom Interproperty Validation。

####验证如何在Core Data中工作

模型如何验证、何时验证是用户界面或是系统级的抉择。例如，一个文本字段的值为可能有它的“立即验证”选项可启用。此外，在不同的时间点，管理对象和对象图可能有不一致。

在内存中的对象可暂时不一致的。只在保存操作或提交请求时，验证的约束被应用到Core Data（你也可以在任何时候调用激活验证方法）。有时验证到改变并报告错误是很有用的。其他情况等验证完成再进行下一步也很有必要。如果受管理对象被要求一直处于有效状态，将迫使让用户开一个特定的工作流。这种在受管理对象不在有效状态时运作的能力。。。

####执行自定义属性级验证

NSKeyValueCoding协议指定validateValue:forKey:error:方法去提供在一个与 valueForKey: 类似的方式来支持访问器方法。

NSManagedObject提供实现的属性值一致的hook值。如果你想除了约束你的管理对象模型提供的实现逻辑，不要复写validateValue:forKey:error:，相反去实现表单validate<Key>:error:。如果实现了自定义的验证方法，就不应该直接调用它们，而去用合适的值调用validateValue:forKey:error:。这确保了在托管对象模型中定义的任何约束也被用到。如果要调用validate<Key>: error: ，约束就可能不被应用。
	
方法实现时，你检查所提出的新值，如果它不合你的约束，你返回NO。如果误差参数不为null，你也创造了一个NSError对象，如下面的示例。它验证了该年龄值大于零。如果不是，会返回一个错误。

```
Objective-C
- (BOOL)validateAge:(id*)ioValue error:(NSError**)outError
{
    if (*ioValue == nil) {
        return YES;
    }
    if ([*ioValue floatValue] <= 0.0) {
        if (outError == NULL) {
            return NO;
        }
        NSString *errorStr = NSLocalizedStringFromTable(@"Age must be greater than zero", @"Employee", @"validation: zero age error");
        NSDictionary *userInfoDict = @{NSLocalizedDescriptionKey: errorStr};
        NSError *error = [[NSError alloc] initWithDomain:EMPLOYEE_ERROR_DOMAIN code:PERSON_INVALID_AGE_CODE userInfo:userInfoDict];
        *outError = error;
        return NO;
    } else {
        return YES;
    }
}
Swift
func validateAge(value: AutoreleasingUnsafeMutablePointer<AnyObject?>) throws {
    if value == nil {
        return
    }
    
    let valueNumber = value.memory as! NSNumber
    if valueNumber.floatValue > 0.0 {
        return
    }
    let errorStr = NSLocalizedString("Age must be greater than zero", tableName: "Employee", comment: "validation: zero age error")
    let userInfoDict = [NSLocalizedDescriptionKey: errorStr]
    let error = NSError(domain: "EMPLOYEE_ERROR_DOMAIN", code: 1123, userInfo: userInfoDict)
    throw error
}
```
输入值是一个指向对象引用的指针。这意味着原则上你可以改变输入值。然而，这样做是强烈不推荐，因为有潜在的内存管理问题（见Key-Value Validation in Key-Value Coding Programming Guide)。此外，不要在自定义属性验证方法内调用validateValue:forKey:error: 。如果你这样做，你将创造一个死循环的时候，当validateValue:forKey:error: 在运行时调用。

不要在validate<Key>:error:方法内改变输入值，除非值无效或强制的。原因是，因为对象和背景都变了，核心数据可能之后再验证密钥。如果你继续在验证方法中强制执行，它会产生一个四循环。同样也要注意，如果你实现的验证和willSave方法产生副作用--核心数据将验证这些变化，直到达到稳定的状态。

####实现自定义内部完整性验证

一个对象的所有的私有属性的值是有效的，但组合的值是无效的是可能的。例如，一个应用程序存储人的年龄，他们是个有驾驶执照。对一个Person对象，12可能是一个age的属性的有效值，YES是一个hasDrivingLicense 属性的有效值，但（在至少大多数国家）这个值的组合是无效的。
	
NSManagedObject提供额外的验证-更新、插入和删除的机会--通过validateFor…等如 validateForUpdate:方法。如果你实现自定义内部完整性验证方法，你需要调用父类的实现来首先确保私有属性的验证方法也被调用了。如果父类实现失败（即，如果有一个无效的属性值），那么你可以做以下选择之一：
	* 返回NO和父类实现的错误。
	* 继续，寻找不一样的值组合。

如果继续执行验证，请确保在逻辑中使用的任何值都不会因自己代码逻辑而无效。例如，假设您使用的值是0并被作为计算因子，但需要有一个属性值大于0。此外，如果你在之前的错误上发现了更多的验证错误，则必须将它们与现有的错误相结合并返回，见下一节“合并值错误”。

下面的示例展示了一个Person实体，有两个属birthday和hasDrivingLicense。约束是一个人如果小于16岁则不能有驾驶执照。这个约束是在validateForInsert:和 validateForUpdate:中得到检测。所以验证逻辑本身是也是一个单独的方法。
```

Objective-C
- (BOOL)validateForInsert:(NSError **)error
{
    BOOL propertiesValid = [super validateForInsert:error];
    // could stop here if invalid
    BOOL consistencyValid = [self validateConsistency:error];
    return (propertiesValid && consistencyValid);
}
- (BOOL)validateForUpdate:(NSError **)error
{
    BOOL propertiesValid = [super validateForUpdate:error];
    // could stop here if invalid
    BOOL consistencyValid = [self validateConsistency:error];
    return (propertiesValid && consistencyValid);
}
- (BOOL)validateConsistency:(NSError **)error
{
    static NSCalendar *gregorianCalendar;
    NSDate *myBirthday = [self birthday];
    if (myBirthday == nil) {
        return YES;
    }
    if ([[self hasDrivingLicense] boolValue] == NO) {
        return YES;
    }
    if (gregorianCalendar == nil) {
        gregorianCalendar = [[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierGregorian];
    }
    NSDateComponents *components = [gregorianCalendar components:NSCalendarUnitYear fromDate:myBirthday toDate:[NSDate date] options:0];
    NSInteger years = [components year];
    if (years >= 16) {
        return YES;
    }
    if (error == NULL) {
        //don't create an error if none was requested
        return NO;
    }
    NSBundle *myBundle = [NSBundle bundleForClass:[self class]];
    NSString *drivingAgeErrorString = [myBundle localizedStringForKey:@"TooYoungToDriveError" value:@"Person is too young to have a driving license." table:@"PersonErrorStrings"];
    NSMutableDictionary *userInfo = [NSMutableDictionary dictionary];
    [userInfo setObject:drivingAgeErrorString forKey:NSLocalizedFailureReasonErrorKey];
    [userInfo setObject:self forKey:NSValidationObjectErrorKey];
    NSError *drivingAgeError = [NSError errorWithDomain:EMPLOYEE_ERROR_DOMAIN code:NSManagedObjectValidationError userInfo:userInfo];
    if (*error == nil) { // if there was no previous error, return the new error
        *error = drivingAgeError;
    } else { // if there was a previous error, combine it with the existing one
        *error = [self errorFromOriginalError:*error error:drivingAgeError];
    }
    return NO;
}
Swift
override func validateForInsert() throws {
    try super.validateForInsert()
    try validateConsistency()
}
override func validateForUpdate() throws {
    try super.validateForUpdate()
    try validateConsistency()
}
func validateConsistency() throws {
    guard let myBirthday = birthday else {
        return
    }
    if !hasDrivingLicense {
        return
    }
    
    let gregorianCalendar = NSCalendar(calendarIdentifier: NSCalendarIdentifierGregorian)!
    
    let components = gregorianCalendar.components(.Year, fromDate: myBirthday, toDate: NSDate(), options:.WrapComponents)
    if components.year >= 16 {
        return
    }
    
    let errString = "Person is too young to have a driving license."
    let userInfo = [NSLocalizedFailureReasonErrorKey: errString, NSValidationObjectErrorKey: self]
    let error = NSError(domain: "EMPLOYEE_ERROR_DOMAIN", code: 1123, userInfo: userInfo)
    throw error
}
```

####合并值错误

如果一个操作中有多个验证失败，你用 NSValidationMultipleErrorsError创建并返回一个 NSError对象。你把个别错误放入数组并添加该数组--用关键字NSDetailedErrorsKey--到用户信息词典字典添加数组。这种模式也适用于由父类的验证方法返回的错误。这取决于有多少组测试。我们可以方便的定义一个方法，用一个新的和返回一个新的有多个错误的错误，给现有的NSError对象（它本身可以是有多个错误的错误）。
	
下面的示例显示了用一个简单的方法来将两个错误合并到一个单一的多错误的错误。如何组合取决于是否原来的错误本身是一个多错误的错误。如果原始错误已经是，那么第二个错误要添加到它。否则，这两个错误结合在一起来构建。

>注
>在swift中暂时不可用

```

- (NSError *)errorFromOriginalError:(NSError *)originalError error:(NSError*)secondError
{
    NSMutableDictionary *userInfo = [NSMutableDictionary dictionary];
    NSMutableArray *errors = [NSMutableArray arrayWithObject:secondError];
    if ([originalError code] == NSValidationMultipleErrorsError) {
        [userInfo addEntriesFromDictionary:[originalError userInfo]];
        [errors addObjectsFromArray:[userInfo objectForKey:NSDetailedErrorsKey]];
    } else {
        [errors addObject:originalError];
    }
    [userInfo setObject:errors forKey:NSDetailedErrorsKey];
    return [NSError errorWithDomain:NSCocoaErrorDomain code:NSValidationMultipleErrorsError userInfo:userInfo];
}
```
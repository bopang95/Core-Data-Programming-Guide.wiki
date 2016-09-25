Faulting通过在持久性存储存占位符对象（故障）来降低应用程序的内存。一个相关的功能称为uniquing，保证在一个给定的管理对象上下文，你永远不会有一个或以上的管理对象来表示一条给定的记录。

####Faulting限制对象图的大小
一个fault在内存里就是一个对象的占位符，这个占位符代表的对象并没有完全取到内存里。分为两种：
* 一个managed object的fault就是相关类的对象，但是对象的持久化存储的属性没有被初始化
* 一个relationship 的fault表示对应的集合的实例。

这样的占位符的方式降低了内存使用，也不需要把fault对象相关的对象再取到内存里。 

例如，取出如图的一个employee，那么员工的manager,department,reports默认都是fault来表示的。

![](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreData/Art/department_fault_2x.png)

####Firing Faults

故障处理是透明的--你不必执行一个抓取来发现故障。如果在某个阶段访问故障对象的一个持久属性，核心数据会自动检索对象的数据并初始化它。这个过程通常被称为故障排除。如果你发送一条消息给部门对象，告诉它的名字，然后排除故障--在这种情况下，核心数据执行一个获取，为您检索所有对象的属性。（见 NSManagedObject 方法列表中的不引起故障的）
	
核心数据自动排除故障当一个故障的持续属性（如firstName）被访问。然而，单独排除故障可能是低效的，有从持久性存储获取数据的更好策略（见 Decreasing Fault Overhead）。要有效处理故障和关系，见Fetching Managed Objects and Preventing a Fault from Firing。
	
当一个故障被发射时，如果数据在其缓存中可用，核心数据不回到存储。在缓存中找到，转换故障成为实现管理对象非常快--基本上是作为一个管理对象的实例化一样。如果缓存中找不到，核心数据将自动执行故障对象的获取；这将导致一次访问持久存储区的数据，并再次将数据缓存在内存中。

是否一个对象是一个故障只是意味着是否一个给定的托管对象有其所有的持久属性，并随时可用。如果你需要确定一个对象是否是一个错误，发送isFault消息。如果返回NO，则必须将数据放内存中，因此该对象不是故障。否则，这并不意味着数据不在内存中。这些数据可能是在内存中，也可能不在，这取决于许多影响缓存的因素。

虽然标准描述方法不会引起故障，如果你实现了一个访问对象的持久属性的自定义描述方法，又会有故障。你最好不要以这种方式重写描述。

在此基础上，无法加载托管对象的单个属性，并避免实现（检索整个对象的所有属性值）整个对象。处理大属性的模式，见 Binary Large Data Objects (BLOBs)。

####将对象转为故障

将一个已实现的对象转换成一个故障可以用于修剪对象图，以及确保属性值是当前的。将被管理的对象变成一个故障释放不必要的内存，并将其在内存中的属性值设置为nil。（参见 Reducing Memory Overhead and Ensuring Data Is Up to Date）

可用refreshObject:mergeChanges:方法来完成。如果你给mergeChanges传NO这个参数，则必须确保没有更改对象的关系。如果有，要保存上下文，并会在持久存储中产生引用完整性问题。
	
当一个对象变成一个fault，会发送一个didTurnIntoFault消息。你可以实现一个执行各种管理功能的自定义didTurnIntoFault方法。（例见Ensuring Data Is Up to Date）

>注
>核心数据避免unfaulting因为它易乱。没有“unfaulting”虚拟内存页故障。页故障被触发，引起或碰到。当然，你可以释放内存回内核（用函数vm_deallocate，munmap，或sbrk）。核心数据将此描述为“将一个对象变成一个故障”。

####Faults and KVO Notifications

当核心数据将一个对象转换成一个故障，键值对观察（KVO）更改通知并被发送给对象的属性。如果你注意一个对象的属性，该对象被变成一个故障，并且该故障随后被实现，您接收到的属性的更改通知，其值没有事实上改变。见Key-Value Observing Programming Guide。

虽然从你的角度来看，值并没有改变，但在内存中的字节数正在改变，因为对象是物化的。键值对的观察机制在根据指针得知值变化时，需要核心数据发出通知。KVO需要这些通知来跟踪值和依赖对象的变化。

####Uniquing Ensures a Single Managed Object per Record per Context	

核心数据确保在一个给定的管理对象上下文中，持久存储中的条目与一个管理对象关联。该技术被称为uniquing。没有uniquing，你可能得到一个上下文，它保持一个以上的代表的给定记录的对象。

例如，看下图13-2的情况；两名员工已取到一个管理对象的上下文。每个都有一个关系对应一个部门，但部门目前是一个故障。
![](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreData/Art/independent_faults_2x.png)

似乎每个员工都有一个单独的部门，如果你打电话给每个员工所在的部门--把部门的故障转换成常规的对象--你在内存中会有两个独立的部门对象。然而，如果两个员工都属于同一个部门（例如，Marketing），那么核心数据会确保（在一个给定的管理对象上下文）只有一个对象来代表Marketing。如果员工属于同一个部门，其部门的关系都会因此引发相同的故障，如图13-3所示。
![](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreData/Art/uniqued_faults_2x.png)

没有uniquing，如果你一次获取所有员工和部门--由此firing相应的fault--每一次一个新的部门对象将被创建。这将导致在一个数量的对象，每个代表相同的部门，可以包含不同的和相互冲突的数据。当保存上下文时，将不知道什么才是正确的数据去提交到存储。

更一般地说，在一个给定的上下文中的所有受管理对象，哪些Marketing部门的相同实例--他们有一个单一Marketing的数据视图--即使Marketing部门的对象是一个故障。

>注
>这个讨论集中在一个单一的管理对象上下文。每个管理对象上下文表示数据的不同视图。如果相同的雇员被提取到第二个上下文中，那么他们和相应的部门对象都是用在内存中的不同对象表示的。在不同的上下文中的对象可能有不同的和相互冲突的数据。它正是核心数据架构的作用，检测和解决这些冲突并节省时间。
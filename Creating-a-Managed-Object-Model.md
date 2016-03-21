### Creating a Managed Object Model
大部分Core Data的功能取决于你用来描述你的应用程序的实体，它们的属性，以及它们之间的关系所创建的架构。Core Data使用的架构称作受管理对象模型，一个NSManagedObjectModel类的实例。一般来说，模型越丰富，Core Data越能支持你的应用。

一个受管理对象模型可以将Core Data映射到一个持久化存储中的记录，以管理你在应用程序中使用的对象。该模型是一个集实体描述对象的集合（NSEntityDescription的实例）。一个实体描述根据它的名字描述一个实体（类似于数据库中的一张表），这个类的名字用来表示你的应用程序中的实体，以及它拥有的属性（属性和关系）。

#### Creating an Entity and Its Properties
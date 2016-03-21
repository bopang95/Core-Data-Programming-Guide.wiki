### 创建一个受管理对象模型
大部分Core Data的功能取决于你用来描述你的应用程序的实体，它们的属性，以及它们之间的关系所创建的架构。Core Data使用的架构称作受管理对象模型，一个NSManagedObjectModel类的实例。一般来说，模型越丰富，Core Data越能支持你的应用。

一个受管理对象模型可以将Core Data映射到一个持久化存储中的记录，以管理你在应用程序中使用的对象。该模型是一个集实体描述对象的集合（NSEntityDescription的实例）。一个实体描述根据它的名字描述一个实体（类似于数据库中的一张表），这个类的名字用来表示你的应用程序中的实体，以及它拥有的属性（属性和关系）。

#### 创建一个实体和它的属性
当你在Xcode中开始一个新项目，并且打开模板选择对话框时，选中使用Core Data复选框。模板将会自动创建一个Core Data模型的源文件。源文件将有.xcdatamodeld拓展名。在导航区中选择该文件以显示Core Data模型编辑器。
#####创建一个实体
1. Click Add Entity.
A new untitled entity will appear in the Entities list in the navigator area.
2. Select the new untitled entity.
3. In the Entity pane of the Data Model inspector, enter the name of the entity, and press Return.
#####To create attributes and relationships for the entity
1. With the new entity selected, click the plus(+) sign at the bottom of the appropriate section.
A new untitled attribute or relationship (generically referred to as properties) is added under the Attributes or Relationships section of the editor area.
2. Select the new untitled property.
The property settings are displayed in the Relationships or Attributes pane of the Data Model inspector.
3. Give the property a name and press Return.
The attribute or relationship information appears in the editor area.
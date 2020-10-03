##### Overview

Baggage API 包括：Baggage元素本身以及上下文中函数与Baggage的交互。

##### Baggage

Baggage被用于注释遥测，添加上下文和信息到metrics，traces和logs中。它是一种抽象的数据类型，由一组描述用户定义属性的键值对（name/value）表示。Baggage中的每一个name必须关联一个value。

##### Get all

return Baggage中的键值对，键值对的顺序不重要。根据语言规范，返回值可以是一个不可变集合，也可以是Baggage中键值对的不可变迭代器。

可选参数：

Context 包含要从中获取随行数据的Baggage的上下文。

##### Get baggage

为了通过先前的event来访问键值对，Baggage API应该提供一个函数，该函数接受context和name作为输入，并且返回一个value。返回的是与给定name关联的value，如果不给定value，那么返回null。

必需参数：

Name 指定要返回的value的name。

可选参数：

Context 包含要从中获取随行数据的Baggage的上下文。

##### Set baggage

为了记录键值对的值，Baggage API应该提供一个函数，该函数接受context，name，value作为输入。return新的Context，它包含一个带有新的value的Baggage。

必需参数：

Name  要为其设置value的name 

Value 要设置的value

可选参数：

Context 包含要在其中设置随行数据entry的上下文。

##### Remove baggage

要删除名称/值对，Baggage API应该提供一个函数，该函数接受context和name作为输入。return一个不再包含所选name的新上下文。

必需参数：

Name 指定要删除的name。

可选参数：

Context 包含要从中删除随行数据entry的Baggage的上下文。

##### Clear

为了避免向不受信任的进程发送任何键值对，Baggage API应该提供一个函数来从上下文中删除所有随行数据的entry。return一个没有Baggage的新上下文。

可选参数：

Context 包含要从中删除所有随行数据的Baggage的上下文。

##### Baggage Propagation

由于各种原因，Baggage可以跨流程边界或跨任意边界传播。

API层可以包括以下传播器：

TextMapPropagator 实现了实现W3C Baggage规范。

##### Conflict Resolution

如果添加了新的键值对，并且其name与现有name相同，则新键值对必须优先。value被添加的value替换（无论它是本地生成的还是从远程对等点接收的）。
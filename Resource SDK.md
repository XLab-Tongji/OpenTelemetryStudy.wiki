Resource是产生遥测的实体的不变表示。例如，在Kubernetes上的容器中运行的一个生成遥测的进程有一个Pod名称，它在一个名称空间中，可能是部署的一部分，部署也有一个名称。这三个属性都可以包含在Resource中。

Resource作为SDK中的一级概念的主要用途是将资源信息的发现与导出程序解耦。这允许独立开发和为需要与封闭源环境集成的用户进行简单定制。SDK必须允许创建资源并将其与遥测技术相关联。

当与分布式tracing一起使用时，可以在创建TracerProvider时将resource与TracerProvider关联。这种联系以后是不能改变的。当与TracerProvider关联时，由该provider的任何Tracer生成的所有span都必须与此Resource关联。

与分布式tracing类似，当与metrics一起使用时，resource可以与一个MeterProvider关联。当与一个MeterProvider相关联时，来自该provider的任何Meter生成的所有metrics都将与这个resource相关联。

#### Resource creation

SDK必须支持两种实例化新resource的方法。这些都是：

##### Create

接口必须提供一种从属性创建新resource的方法。示例包括工厂方法或资源对象的构造函数。建议使用工厂方法启用对缓存对象的支持。

必需参数：

- Attributes

##### Merge

接口必须提供将主resource和辅助resource合并为新resource的方法。

注意：这用于合并属性来自不同来源的资源，例如环境变量或从主机或容器提取的元数据。

结果资源必须具有两个输入资源中的任何一个的所有属性。冲突（即在主资源和辅助资源上都存在属性的键）必须按以下方式处理：

- 如果主资源上的值是空字符串，则结果具有辅助资源的值。
- 否则，使用主资源的值。

应该使用属性键命名空间来防止不同资源检测步骤之间的冲突。

必需参数：

- 属性优先的主资源。
- 将被合并其属性的辅助资源。

##### The empty resource

建议（但不是必需的）提供一种快速创建空资源的方法。

请注意，OpenTelement项目记录了某些具有指定语义的“标准属性”。

##### Detecting resource information from the environment

与通用平台(如Docker、Kubernetes)或供应商特定环境(如EKS、AKS、GKE)相关的自定义资源检测器必须作为与SDK分离的包实现。

资源检测器包必须提供返回资源的方法。然后，可以将其与上述TracerProvider或MeterProvider实例相关联。

资源检测器包可以检测来自多个可能来源的资源信息，并使用上面描述的合并操作合并结果。

资源检测逻辑需要快速完成，因为此代码将在应用程序初始化期间运行。错误应该按照错误处理原则中指定的方式处理。注意，检测资源信息的失败不能被认为是错误，而在尝试检测资源信息时发生的错误应该被认为是错误。

##### Specifying resource information via an environment variable

SDK必须从OTEL_RESOURCE_ATTRIBUTES环境变量中提取信息，并将其作为辅助资源与用户提供的任何资源信息合并，即用户提供的资源信息具有更高的优先级。

OTEL_RESOURCE_ATTRIBUTES环境变量将包含一组键值对，这些键值对预计将以与W3C关联上下文匹配的格式表示，但不支持其他分号分隔的元数据，即：key1=value1,key2=value2。所有属性值都必须被视为字符串。

#### Resource operations

资源是不可变的。因此，除了资源创建之外，只应提供下列操作：

##### Retrieve attributes

SDK应该提供一种方法来检索与资源关联的只读属性集合。属性应该由名称和值组成，两者都应该是字符串。

不需要保证属性的顺序。

检索属性时最常见的操作是枚举它们。因此，建议优化结果集合以实现快速枚举，而不是考虑其他因素，比如快速检索具有特定键的属性值的方法。
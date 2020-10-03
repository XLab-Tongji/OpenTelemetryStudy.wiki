### Overview

横切关注点（cross-cutting concern）使用传播器（Propagator）将它们的状态发送到下一个进程，Propagator被定义为对象，用于从应用程序交换的消息中读写上下文数据。每个关注点为每种受支持的传播器类型创建一组Propagators。

Propagator利用上下文为每个横切关注点注入（inject）和提取（extract）数据，比如traces和Baggage。

传播通常是通过特定库的请求拦截器和传播器的合作实现的，其中拦截器检测传入和传出的请求，并分别使用传播器的extract和inject操作。编写instrumentation library的用户预期会利用Propagators API 。

### Propagator Types

传播器类型定义了被特定的传输施加的限制，并绑定到数据类型，以便跨进程边界传播带内上下文数据。

Propagators API目前定义了一种传播器类型：

TextMapPropagator  是一种类型，它以字符串键值对的形式向载体（Carrier）注入值并从Carrier中提取值。

一个二进制类型的Propagator将在今后添加。

#### Carrier

Carrier是Propagator用来读取和写入值的媒介。每个特定传播器类型定义其预期的载体类型，例如字符串映射或字节数组。

inject时使用的载体应该是可变的。

#### Operations

Propagator必须定义inject和extract操作，以便分别向载体（carrier）写入值和从载体读取值。每个传播器类型必须定义特定的载体类型，并且可以定义额外的参数。

##### Inject

将值注入carrier。例如，放入HTTP请求的头部。

必需参数：

- Context： Propagator必须首先从上下文检索适当的值，例如SpanContext、Baggage或另一个横切关注点上下文。
- Carrier： 它持有传播字段（propagation fields）。例如，一条传出消息或HTTP请求。

##### Extract

从传入请求提取值。例如，来自HTTP请求的头部。

如果一个值不能从横切关注点的carrier中解析出来，那么实施中就不能抛出异常，也不能在上下文中存储新值，为了保存以前存在的有效值。

必需参数：

- Context

- Carrier：持有传播字段（propagation fields）。例如，一条传入消息或HTTP响应。

return一个从作为参数传递的上下文派生出的新上下文，包含extract的值，该值可以是SpanContext、Baggage或另一个横切关注点上下文。

### TextMap Propagator

TextMapPropagator将横切关注点的值作为字符串键值对注入和提取到跨进程边界带内传输的carrier中。

在客户端(injector)和服务器端(extractor)上传播数据的载体通常是一个HTTP请求。

为了增加兼容性，根据RFC 7230，键值对必须只由US-ASCII字符组成，这些字符构成了有效的HTTP头字段。

Getter和Setter是可选的辅助组件，分别用于提取和注入，它们被定义为与carrier分离的对象，以避免运行时分配，通过消除了包裹carrier以访问其内容的附加接口实现对象（interface-implementing-objects）的需要。

Getter和Setter必须是无状态的，并且允许保存为常量，以便有效地避免运行时分配。

#### Fields

预定义的传播字段。如果carrier被重用，应该在调用inject之前删除这里的字段。

字段定义为字符串键，用于标识carrier中特定格式的组件。

例如，如果carrier是一个使用单一或不可变的请求对象，不需要清除字段，因为它们以前不能被设置。如果它是一个可变的、可重试的对象，连续的调用应该首先清除这些字段。

这个的用例是：

- 允许预分配字段，特别是在像gRPC元数据这样的系统中

- 允许迭代器的单次传递

return TextMapPropagator将使用的字段列表。

注意，除了返回值之外，一些 Propagators还可以用变量名定义其他字段。要获取特定载体对象的完整字段列表，请使用Keys操作。

#### Inject

将value注入载体。所需的参数与基本注入操作定义的参数相同。

可选参数：

Setter  为每个传播键调用以添加或删除。这是一个额外的参数，语言可以自由地定义它来帮助将数据注入到载体中。

##### Setter argument

Setter是Inject中的一个参数，用于将值设置到给定字段中。

Setter允许TextMapPropagator将传播的字段设置为载体。

实现它的方法之一是使用Set方法的Setter类，如下所述。

###### Set

用给定的值替换传播的字段。

必需参数：

- carrier 持有传播字段的载体。例如，传出消息或HTTP请求。
- 字段的键。
- 字段的值。

如果使用的协议大小写不敏感，实现应该保留大小写(例如不应该将Content-Type转换为content-type)，否则的话则必须保留大小写。

#### Extract

从传入请求提取值。所需的参数与基本提取操作定义的参数相同。

可选参数：

Getter 为要获取的每个传播键调用。这是一个额外的参数，语言可以自由地定义它来帮助从载体提取数据。

return从作为参数传递的上下文中派生出的新上下文。

##### Getter argument

Getter是Extract中的一个参数，它从给定字段中获取值。

Getter允许TextMapPropagator从载体读取传播的字段。

实现它的方法之一是下面描述的带有Get和Keys方法的Getter类。语言可以选择其他实现，并以委托或其他方式公开相应的方法。

###### Keys

Keys函数必须返回载体中所有键的列表。

必需参数：

carrier  传播字段的载体，例如HTTP请求。

Keys函数可以由使用变量键名的Propagator调用，以便遍历指定载体中的所有键。

例如，它可以用来检测遵循uberctx-{user-defined-key}模式的所有键，正如Jaeger传播格式所定义的那样。

###### Get

Get函数必须返回给定传播键的第一个值，如果该键不存在，则返回null。

必需参数：

- carrier  传播字段的载体，例如HTTP请求。
- 字段的键。

Get函数负责处理大小写敏感性。如果getter用于处理HTTP请求对象，则该getter必须不区分大小写。

### Injectors and Extractors as Separate Interfaces

语言可以选择将传播器类型实现为公开注入和提取方法的单个对象，也可以选择将职责进一步划分为单个注入器和提取器。传播器可以通过组合单个注入器和抽取器来实现。

### Composite Propagator

实现必须提供一种工具，将来自不同横切关注点的多个传播器分组，以便将它们作为单个实体加以利用。

Composite Propagator可以从传播器列表或注入器和提取器列表构建。生成的复合传播器将按照指定的顺序调用传播器、注入器或提取器。

每个Composite Propagator都将实现特定的传播器类型，比如TextMapPropagator，因为不同的传播器类型可能操作不同的数据类型。

必须有函数来完成以下操作：

- 创建Composite Propagator
- 从Composite Propagator中提取
- 注入到Composite Propagator中

#### Create a Composite Propagator

必需参数：

list  传播器列表或注入器和提取器列表。

return具有指定传播器的新的Composite Propagator。

#### Extract

必需参数：

- context
- carrier 持有传播字段的载体。
- Getter实例  为要获取的每个传播键调用的Getter实例。

#### Inject

必需参数：

- context
- carrier 持有传播字段的载体。
- Setter  为每个传播键调用以添加或删除的Setter。

### Global Propagators

OpenTelemetry API必须提供一种方法，为每种受支持的传播器类型获取传播器。工具库（Instrumentation libraries）应该在所有远程调用中调用传播器来提取和注入上下文。传播器(取决于语言)可以使用各种依赖注入技术设置，也可以作为全局访问器使用。

注意：这是一种不受鼓励的做法，但是某些插装库可能使用专有的上下文传播协议，或者被硬编码以使用特定的协议。在这种情况下，Instrumentation libraries可能选择不使用API提供的传播器，而是硬编码上下文抽取和注入逻辑。

OpenTelemetry API必须使用no-op传播器，除非另有显式配置。上下文传播可用于各种遥测信号—— traces、 metrics、logging等等。因此，可以为它们中的任何一个单独启用上下文传播。例如，尽管配置了跟踪上下文传播以丰富 logs或metrics，但是可以不配置span导出器。

平台，比如ASP.NET可以预先配置开箱即用的传播器。如果预先配置，传播器应该默认为包含W3C跟踪上下文传播器（W3C Trace Context Propagator）和在Baggage API中指定的随行数据传播器的复合传播器。这些平台还必须允许禁用或覆盖预配置的传播器。

#### Get Global Propagator

对于每种受支持的传播器类型，都必须存在此方法。

返回一个全局传播器（Global Propagator）。这通常是复合实例。

#### Set Global Propagator

对于每种受支持的传播器类型，都必须存在此方法。

设置Global Propagator实例。

必需参数：

Propagator  这通常是一个复合实例。

### Propagators Distribution

OpenTelemetry组织必须维护的、必须作为OpenTelemetry扩展包发布的官方传播器列表：

- B3
- Jaeger

#### B3 Requirements

B3有单头和多头编码。为了最大化实现它们之间的兼容性，在OpenTelemetry中为B3传播建立了以下指导原则。

##### Extract

传播器必须尝试提取使用单头和多头格式编码的B3。在提取时，单标头变体优先于多标头版本。

##### Inject

注入B3时，传播体：

- 必须默认注入B3使用单头格式
- 必须提供配置，以改变默认注入格式为B3多头（multi-header）

#### Vendor-specific propagators

鼓励实现特定供应商的协议(如AWS X-Ray跟踪头协议)的其他传播器由各自的供应商维护和分发。
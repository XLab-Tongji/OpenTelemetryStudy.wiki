Tracing API由以下主要类组成：

- TracerProvider  是API的入口点。它提供了找到Tracers的途径。
- Tracer  是负责创建Spans的类。
- Span  是跟踪操作的API。

### Data types

尽管语言和平台有不同的数据表示方式，本节定义了这个API的一些通用需求。

#### Time

OpenTelemetry可以对时间值进行操作，精度最高可达纳秒（ns）。这些值的表示是特定于语言的。

##### Timestamp

时间戳是自Unix时代以来经过的时间。

- 最小的精度是毫秒。

- 最大的精度是纳秒。

##### Duration

持续时间是两个事件之间经过的时间。

- 最小的精度是毫秒。

- 最大的精度是纳秒。

### TracerProvider

Tracers可以使用TracerProvider访问。

在API的实现中，TracerProvider应该是保存任意配置的有状态对象。

通常，需要从一个中心位置访问TracerProvider。因此，API应该提供一种设置（set）/注册（register）和访问全局默认TracerProvider的方法。

尽管有全局TracerProvider，但有些应用程序可能希望或必须使用多个TracerProvider实例，例如为每个实例（以及由此获得的Tracers）配置不同的配置（比如SpanProcessors），或者因为使用依赖注入框架更容易。因此，TracerProvider的实现应该允许创建任意数量的TracerProvider实例。

#### TracerProvider operations

TracerProvider必须提供以下功能：

- 得到一个Tracer

该API必须接受以下参数：

- name（必需）：这个name必须识别instrumentation library（例如io.opentelemetry.contrib.mongodb），而不是instrumented library。如果指定了无效的名称（null或空字符串），则返回正在工作的默认的Tracer作为回退，而不是返回null或引发异常。一个实现OpenTelemetry API的库，如果它不支持“命名”功能（例如，一个实现甚至与可观察性无关），那么它也可以忽略这个名称，并为所有调用返回一个默认实例。如果应用程序所有者配置SDK以禁止由这个库生成的遥测，那么TracerProvider也可以返回一个无操作的Tracer。

- version（可选）：指定instrumentation library的版本（例如1.0.0）。

未详细说明此函数是否能够或在何种条件下返回相同或不同的Tracer实例。

实现时，一定不能要求用户去重复获得具有相同name+version的跟踪程序来获取配置更改。这可以通过允许使用过时的配置或确保新配置也适用于以前返回的Tracers来实现。

注意：例如，这可以通过在TracerProvider中存储任何可变配置，并让Tracer实现对象具有对获取它们的TracerProvider的引用来实现。如果配置必须存储per-tracer（比如禁用某个tracer），例如，做一个查找name+version的地图TracerProvider，或者TracerProvider维持一个注册表返回的所有路径，如果它改变，积极更新他们的配置。

### Tracing Context Utilities

跟踪上下文工具（Tracing Context Utilities）包含跟踪中修改上下文的所有操作。

由于这些工具仅对上下文API进行操作，因此可以将它们公开为跟踪模块上的静态方法，而不是类。

Tracing Context Utilities必须提供以下功能：

- 获取当前活跃的span

- 设置当前活跃的span

上面的方法必须等同于上下文管理系统的一个参数化方法调用。

### Tracer

Tracer负责创建Span。

注意，Tracer通常不应该负责配置。这应该由TracerProvider负责。

#### Tracer operations

Tracer必须提供以下功能：

- 创建一个新的Span（参见关于Span的部分）

Tracer可以提供以下功能：

- 获取当前活跃的span

- 设置当前活跃的span

这些函数必须委托给Tracing Context Utilities。

### SpanContext

SpanContext表示必须序列化并沿着分布式上下文传播的部分Span。SpanContexts是不可变的。

OpenTelemetry SpanContext表示符合W3C Trace Context specification。它包含两个标识符：TraceId和SpanId，以及一组公共TraceFlags和系统特定的TraceState值。

TraceId  有效的跟踪标识符是至少有一个非零字节的16字节数组。

SpanId  有效的span标识符是一个8字节数组，其中至少有一个非零字节。

TraceFlags  包含关于trace的详细信息。与TraceState值不同，TraceFlags出现在所有trace中。该规范的当前版本只支持一个称为取样的标志。

TraceState  携带以键值对列表表示的特定于供应商的跟踪标识数据。TraceState允许多个跟踪系统参与同一trace。在 W3C Trace Context specification中有完整的描述。

API必须实现创建SpanContext的方法。这些方法应该是创建SpanContext的唯一方法。这个功能必须在API中完全实现，不应该被覆盖。

#### Retrieving the TraceId and SpanId

API必须允许用以下形式检索TraceId和SpanId：

- 十六进制--返回十六进制编码的小写TraceId（结果必须是32个十六进制字符的小写字符串）或SpanId（结果必须是16个十六进制字符的小写字符串）。

- 二进制--返回TraceId的二进制表示（结果必须是16字节数组）SpanId（结果必须是8字节数组）。

API不应该公开它们如何在内部存储的细节。

#### IsValid

必须提供一个名为IsValid的API，该API返回一个布尔值，如果SpanContext有一个非零的TraceID和一个非零的SpanID，则该值为true。

#### IsRemote

必须提供一个名为IsRemote的API，该API返回一个布尔值（如果SpanContext是从远程父节点传播的，则该值为true）。当通过Propagators API提取SpanContext时，IsRemote必须返回true，而对于任何子span的SpanContext，它必须返回false。

#### TraceState

TraceState是SpanContext的一部分，它由一个不可变的字符串键值对列表表示，并由W3C Trace Context specification正式定义。跟踪API必须在TraceState上至少提供以下操作：

- 获取给定键的值

- 添加一个新的键值对

- 更新给定键的现有值

- 删除键值对

这些操作必须遵循W3C Trace Context specification中描述的规则。所有变化操作都必须返回一个带有已应用的修改的新TraceState。根据W3C Trace Context specification中指定的规则，TraceState必须始终有效。每个突变操作都必须验证输入参数。如果传递了无效值，操作必须不能返回包含无效数据的TraceState，并且必须遵循一般的错误处理准则（例如，它通常不能返回null或抛出异常）。

请注意，由于SpanContext是不可变的，所以不可能用新的TraceState更新SpanContext。这样的更改只有在跨上下文传播或遥测数据导出之前才有意义。在这两种情况下，Propagators和SpanExporters都可以在将其序列化到连接之前创建修改后的TraceState副本。

### Span

Span表示trace中的单个操作。可以嵌套span以形成跟踪树。每个trace都包含一个根span，它通常描述整个操作，以及用于其子操作的一个或多个子span（可选）。

Spans 封装：

- span的名字

- 唯一标识Span的不可变SpanContext

- 以span、SpanContext或null形式出现的父span

- 一个SpanKind

- 一个开始时间戳

- 一个结束时间戳

- Attributes

- 到其他Spans的Links列表

- 带有时间戳的Events列表

- 一个Status

span名称简明地标识由span表示的工作，例如，RPC方法名称、函数名称或更大计算中的子任务或阶段的名称。span名称应该是标识一个（统计上）有趣的span类的最通用字符串，而不是仍然人类可读的单个span实例。也就是说，“get_user”是一个合理的名称，而“get_user/314159”（其中“314159”是一个用户ID）并不是一个好名称，因为它具有很高的基数。通用性应该优先于人的可读性。

例如，下面是获取假设帐户信息的终端的潜在span名称：

| Span Name               | Guidance                                |
| ----------------------- | --------------------------------------- |
| get                     | 过于笼统                                |
| get_account/42          | 过于具体                                |
| get_account             | 很好，account_id=42是一个很好的Span属性 |
| get_account/{accountId} | 也很好（使用”HTTP route“）              |

Span的开始和结束时间戳反映了操作运行的实时时间。

例如，如果一个span表示一个请求-响应周期（例如HTTP或RPC），那么该span应该有一个与第一个子操作的开始时间相对应的开始时间，以及一个与最后一个子操作完成的结束时间相对应的结束时间。这包括：

- 接收来自request的数据

- 解析数据（例如从二进制或json格式）
- 任何中间件或其他处理逻辑
- 业务逻辑
- response的构造
- response的发送

可以创建子span（在某些情况下是events）来表示需要更详细的可观察性的子操作。子span应该度量各个子操作的时间，并且可以添加额外的属性。

一个Span的开始时间应该设置为创建Span时的当前时间。在创建Span之后，应该可以更改它的名称、设置它的属性并添加Link和Event。在设置了Span的结束时间之后，不能更改它们。

span并不意味着用于传播进程中的信息。为了防止误用，实现时不应该提供对Span属性的访问，除了它的SpanContext。

供应商可以实现Span接口来实现特定供应商的逻辑。但是，其他实现必须不能允许调用者直接创建span。所有的span都必须通过Tracer创建。

#### Span creation

除了使用Tracer之外，不能有任何用于创建Span的API。

默认情况下，Span创建不能将新创建的Span设置为当前活动的Span，但是可以将此功能作为单独的操作提供。

API必须接受以下参数：

- span的名字。这是必需的参数。
- 父context或新Span应该是根Span的一个指示。API还可以选择隐式地使用当前上下文作为父内容，作为默认行为。此API不能接受Span或SpanContext作为父上下文，只能接受完整上下文。
- SpanKind，如果没有指定，默认为SpanKind.Internal。
- Attributes，此外，这些属性可用于作出抽样决策，如抽样描述中所述。如果未指定，则假定集合为空。

只要可能，用户应该在创建span时设置任何已知的属性，而不是在以后调用SetAttribute。

- Links ，如果未指定，则假定列表为空。
- Start timestamp，默认为当前时间。这个参数只应该在span创建时间已经过去的情况下设置。如果API是在Span逻辑启动时调用的，API用户不能显式设置此参数。

每个span有零个或一个父span和零个或多个子span，它们表示因果相关的操作。相关spans的树包括一条trace。如果一个span没有父span，那么它被称为根span。每个trace都包括一个root span，它是trace中所有其他span的共享祖先。实现必须提供一个选项来创建一个Span作为根Span，并且必须为创建的每个根Span生成一个新的TraceId。对于具有父节点的Span， TraceId必须与父节点相同。另外，默认情况下，子span必须继承父span的所有TraceState值。

如果一个Span是在另一个进程中创建的Span的子节点，那么它就被称为具有一个远程父节点。每个propagators的反序列化必须在父SpanContext上将IsRemote设置为true，这样Span创建就知道父线程是否远程。

##### Determining the Parent Span from a Context

当从上下文创建新的Span时，该上下文可能包含表示当前活动实例的Span，并将用作父Span。如果上下文中没有Span，那么新创建的Span将是一个根Span。

不能在上下文中直接将SpanContext设置为活跃的，而是通过使用Propagated Span包装它。例如，执行上下文提取的Propagator可能需要这样做。

##### Add Links

在Span创建期间，用户必须能够记录到其他Span的Links。链接的span可以来自相同的trace，也可以来自不同的trace。

在创建Span之后不能添加Links。

一个Link被定义为以下属性：

- （必需）要链接到的Span的SpanContext。
- （可选）一个或多个属性。

Link应该是不可变类型。

Span creation API必须提供：

- 记录单个Link的API，其中Link属性作为参数传递。这可以称为AddLink。

Link应该保持设置它们的顺序。

#### Span operations

除了用于检索Span的SpanContext和记录状态的函数外，在Span完成后，以下所有函数都<u>不能</u>调用。

##### Get Context

Span接口必须提供：

- 返回给定Span的SpanContext的API。即使在Span完成之后，也可以使用返回值。在整个Span生命周期内，返回值必须相同。这个可以叫做GetContext。

##### IsRecording

如果此Span正在用AddEvent操作记录事件、用SetAttributes记录属性、用SetStatus记录状态等信息，则返回true。

##### Set Attributes

Span必须能够设置与其关联的属性。

Span接口必须提供：

- 用于设置单个属性的API，其中属性属性作为参数传递。这可以称为SetAttribute。为了避免额外的分配，一些实现可能为每种可能的值类型提供单独的API。

用与现有属性相同的键设置属性应该覆盖现有属性的值。

##### Add Events

Span必须能够添加事件。Events有一个时间与它们被添加到Span的时刻相关联。

Events由以下属性定义：

- 事件名称。
- 事件的时间戳。添加事件的时间或用户提供的自定义时间戳。
- 属性，进一步描述事件。

事件应该是不可变类型。

Span接口必须提供：

- 记录单个Event的API，其中Event属性作为参数传递。这可以称为AddEvent。此API接受事件名称、可选属性和可选时间戳，可用于指定Event发生的时间。如果用户没有提供自定义时间戳，则实现会自动设置在Event上调用此API的时间。

事件应该保持它们被记录的顺序。这通常会匹配事件时间戳的顺序，但是使用自定义时间戳可能会无序地记录事件

##### Set Status

设置Span的状态。如果使用的话，它将覆盖默认的Span状态。

只有最后一次调用的值将被记录，可以自由地忽略以前的调用。

Span接口必须提供：

- 用于设置Status的API，其中新Status是唯一参数。这应该叫做SetStatus。

##### UpdateName

更新Span的名字。根据这个更新，任何基于Span名称的采样行为都将取决于实现。

注意，采样器只能考虑在创建span期间已经出现的信息。以后所做的任何更改，包括更新的span名称，都不能改变他们的决策。

名称更新的替代方法可能是后期Span创建，此时用过去的显式时间戳启动Span，此处最终的Span名称是已知的，或者使用所需的名称作为子Span来报告一个Span。

必需参数：

- 新的span名称，它取代启动span时传入的内容

##### End

完成Span。这个调用将采用当前时间戳来设置为Span的结束时间。必须忽略所有对End的后续调用（当Tracer是流事件并且没有与Span相关联的可变状态时，可能会有异常）。

对Span结束的调用不能对子Span有任何影响。这些可能还在运行，以后可以结束。

参数：

- （可选）显式设置结束时间戳

这个API必须是非阻塞的。

##### Record Exception

为了便于记录异常，如果语言使用异常，则应该提供一个RecordException方法。这是AddEvent的一个特殊变体，因此对于这里没有指定的任何东西，应用与AddEvent相同的要求。

如果提供了RecordException，该方法必须接受一个可选参数来提供任何额外的事件属性（这应该与AddEvent方法的方式相同）。如果方法已经生成了具有相同名称的属性，则其他属性优先。

注意：RecordException可以看作是AddEvent的一个变体，它带有额外的异常特定参数，并且所有其他参数都是可选的（因为它们有默认的异常语义约定）。

#### Span lifetime

Span lifetime表示将开始和结束时间戳记录到Span对象的过程：

- 在创建Span时记录开始时间。
- 当操作结束时，需要记录结束时间。

在调用相应API时，必须记录开始和结束时间以及事件的时间戳。

#### Propagated Span creation

API必须提供一个操作包装SpanContext来实现跨Span接口的对象。这样做是为了在诸如进程内Span传播等操作中将SpanContext公开为一个Span。

如果需要一个新类型来支持此操作，则应该将其命名为PropagatedSpan。

行为定义如下：

- GetContext() 必须返回包装好的SpanContext。
- IsRecording 必须返回false来表示事件、属性和其他元素没有被记录，即它们被删除了。

Span的其余功能必须定义为无操作操作。

这个功能必须在API中完全实现，不应该被覆盖。

### Status

tatus接口表示已完成Span的状态。它由一个规范代码和一个可选的描述性消息组成。

#### StatusCanonicalCode

StatusCanonicalCode表示完成Span的规范状态代码集。

- Unset  默认状态
- Error 操作包含错误
- Ok 操作已被应用程序开发人员或操作人员验证为已成功完成

#### Status creation

API必须提供一种创建新状态的方法。

必需参数：

- 此状态的StatusCanonicalCode。

可选参数：

- 这个状态的描述

#### GetCanonicalCode

返回此状态的StatusCanonicalCode。

#### GetDescription

返回此状态的描述。如果没有给出描述，语言应该按照它们通常的约定来决定是返回null还是空字符串。

### SpanKind

SpanKind在Trace中描述了Span、父节点和子节点之间的关系。SpanKind描述了在分析过程中有利于tracing system的两个独立属性。

由SpanKind描述的第一个属性反映Span是远程子节点还是父节点。具有远程父节点的Spans很有趣，因为它们是外部负载的来源。带有远程子节点的Spans很有趣，因为它们反映了非本地系统依赖关系。

由SpanKind描述的第二个属性反映子Span是否表示同步调用。当子Span是同步的，在一般情况下父Span会等待它完成。了解此属性对于tracing system很有用，因为同步Spans可能会导致总体trace延迟。异步场景可以是远程的，也可以是本地的。

为了使SpanKind具有意义，调用者应该安排单个Span不用于一种以上的目的。例如，服务器端span不应该直接用作另一个远程span的父span。作为一个简单的指南，应该在创建一个新的span之前提取和序列化span context，为了远程调用。

以下是可能的SpanKinds：

- SERVER  表示Span涵盖同步RPC或其他远程请求的服务器端处理。此Span是期望等待响应的远程CLIENT Span的子Span。
- CLIENT  表示Span描述对某个远程服务的同步请求。此Span是远程SERVER Span的父Span，并等待其响应。
- PRODUCER 表示Span描述异步请求的父请求。这个父Span预期在对应的子CONSUMER Span之前结束，甚至可能在子Span开始之前结束。在批处理的消息传递场景中，跟踪单个消息需要为每个消息创建一个新的生PRODUCER Span。
- CONSUMER  表示Span描述异步PRODUCER请求的子请求。
- INTERNAL   默认值。表示Span表示应用程序中的内部操作，而不是远程父操作或子操作。

总结：

|          |      |      |          |          |
| -------- | ---- | ---- | -------- | -------- |
| SpanKind | 同步 | 异步 | 远程输入 | 远程输出 |
| CLIENT   | yes  |      |          | yes      |
| SERVER   | yes  |      | yes      |          |
| PRODUCER |      | yes  |          | maybe    |
| CONSUMER |      | yes  | maybe    |          |
| INTERNAL |      |      |          |          |

### Concurrency

对于支持并发执行的语言，Tracing APIs提供了特定的保证和安全性。并不是所有的API函数都可以安全并发调用。

TracerProvider——所有方法都可以安全并发调用。

Tracer——所有方法都可以安全并发调用。

Span——Span的所有方法都可以安全并发调用。

 Event—— Events 是不可变的，并且可以安全并发使用。

 Link—— Links是不可变的，并且可以安全并发使用。

### Included Propagators

API层可以包括以下Propagators：

- 实现 W3C TraceContext Specification的TextMapPropagator。

在没有安装SDK的情况下API的行为：

通常，在没有安装SDK的情况下，Trace API 是“无操作”API。这意味着在跟Tracer或Spans上的操作应该没有副作用，也不会执行任何操作。然而，在一般规则之外有一个重要的例外，这是有关SpanContext的传播： API必须创建一个传播周期的SpanContext在父上下文中（是否明确或隐含的流），或者如果父母是Propagated Span （通常总是这样，如果没有SDK)，它可能返回相同的父Propagated Span实例的创建方法。如果父上下文不包含Span，则必须返回一个空Propagated Span（例如，具有一个Span和Trace IDs为零的SpanContext，空的Tracestate和未采样的TraceFlags）。这意味着由配置的Propagator提供的SpanContext将被传播到任何子span并最终注入，但不会创建新的SpanContext。
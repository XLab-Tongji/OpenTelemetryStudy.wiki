### Sampling

采样是一种机制，通过减少采样和发送到后端的采样数量来控制由OpenTelemetry引入的噪声和开销。

采样可以在trace收集的不同阶段实现。最早的采样可能发生在trace实际创建之前，而最新的采样可能发生在进程之外的收集器上。

OpenTelemetry API有两个负责数据收集的属性：

- IsRecording  ：一个Span的字段。如果为false，则当前Span将丢弃所有tracing数据（属性、事件、状态等）。用户可以使用此属性来确定是否可以避免收集昂贵的跟踪数据。Span处理器必须只接收那些将该字段设置为true的Span。但是，除非也设置了采样标志，否则Span导出器（Exporter ）不应该接收它们。

- Sampled  ：在TraceFlags中使用SpanContext中的标记。此标志通过SpanContext传播到子span。此标志表示已对Span进行采样并导出。Span导出程序必须接收已将采样标志设置为true的Span，而不应该接收未设置为true的Span。

标志的组合 SampledFlag == false和 IsRecording == true意味着当前Span记录了信息，但很可能子Span不记录。

标志的组合 SampledFlag == true和 IsRecording == false可能会在分布式trace中造成间隙，因此OpenTelemetry API不能允许这种组合。

下表总结了IsRecording和SampledFlag每个组合的预期行为。

| IsRecording | Sampled Flag | Span Processor receives Span? | Span Exporter receives Span? |
| ----------- | ------------ | ----------------------------- | ---------------------------- |
| true        | true         | true                          | true                         |
| true        | false        | true                          | false                        |
| false       | true         | 不允许                        | 不允许                       |
| false       | false        | false                         | false                        |

SDK定义了接口采样器和一组内置采样器，并将一个采样器与每个TracerProvider关联起来。

当被要求创建一个Span，SDK之前必须查询采样器的ShouldSample方法创建Span，并采取相应行动：见下面的描述ShouldSample的返回值如何设置IsRecording和采样Span，和上面的表格是否通过SpanProcessors的Span。

#### Sampler

Sampler接口允许用户创建定制的采样器，它将根据创建Span之前通常可用的信息返回一个采样的SamplingResult。

##### ShouldSample

return要创建的Span的采样决策。

必需参数：

- 父SpanContext。表示根span可能无效。
- 要创建的Span的TraceId。如果父SpanContext包含有效的TraceId，则它们必须始终匹配。
- 要创建的Span的名称。
- 要创建的Span的SpanKind。
- 要创建的Span的初始属性集。
- 将与要创建的Span相关联的Links的集合。通常用于批处理操作。

返回值：

它产生一个叫做SamplingResult的输出。

##### GetDescription

返回带有配置的采样器名称或简短描述。这可能会显示在调试页面或日志中。示例：“TraceIdRatioBased{0.000100}”。

描述不能随时间而改变，调用者可以缓存返回值。

#### Built-in samplers

OpenTelemetry支持许多内置的采样器供选择。默认的采样器是ParentBased（root=AlwaysOn）。

##### AlwaysOn

- 返回RECORD_AND_SAMPLE。
- 描述必须AlwaysOnSampler。

##### AlwaysOff

- 返回DROP
- 描述必须AlwaysOnSampler

##### TraceIdRatioBased

- TraceIdRatioBased必须忽略父SampledFlag。为了尊重父SampledFlag，应该使用TraceIdRatioBased作为下面指定的基于父采样器的委托。
- 描述必须是TraceIdRatioBased{0.000100}。

待办事项：添加关于如何将traceidratiobupon实现为TraceID的函数的细节。

##### ParentBased

这是一个复合取样器。ParentBased有助于区分以下情况：

- 没有父级（根Span）。
- 远程父级（SpanContext.IsRemote()== true）与SampledFlag = true
- 远程父级（SpanContext.IsRemote() == true）与SampledFlag = false
- 本地父级（SpanContext.IsRemote() == false）， SampledFlag = true
- 本地父级（SpanContext.IsRemote()== false）， SampledFlag = false

必需参数：

- root(Sampler)  ：采样器调用没有父级(根Span)

可选参数：

- remoteParentSampled(Sampler)  (默认: AlwaysOn)
- remoteParentNotSampled(Sampler) (默认: AlwaysOff)
- localParentSampled(Sampler)  (默认: AlwaysOn)
- localParentNotSampled(Sampler)  (默认: AlwaysOff)

| Parent  | parent.isRemote() | parent.IsSampled() | Invoke sampler           |
| ------- | ----------------- | ------------------ | ------------------------ |
| absent  | n/a               | n/a                | root()                   |
| present | true              | true               | remoteParentSampled()    |
| present | true              | false              | remoteParentNotSampled() |
| present | false             | true               | localParentSampled()     |
| present | false             | false              | localParentNotSampled()  |

### Tracer Creation

新的Tracer实例总是通过TracerProvider创建的。提供给TracerProvider的名称和版本参数必须用于创建存储在已创建的Tracer上的InstrumentationLibrary实例。

配置（例如，Span处理器和采样器）必须由TracerProvider单独管理，它必须提供一些配置它们的方法，至少在创建或初始化时是这样。

TracerProvider可以提供更新配置的方法。如果配置被更新（例如，添加一个SpanProcessor），更新后的配置也必须适用于所有已经返回的Tracer（即，Tracer是在配置更改之前还是之后从TracerProvider获得的无关紧要）。注意：就实现而言，这可能意味着Tracer实例具有对其TracerProvider的引用，并且仅通过该引用访问配置。

### Additional Span Interfaces

Span接口的api级定义只定义对Span的只写访问。这很好，因为工具和应用程序并不打算将存储在一个span中的数据用于应用程序逻辑。但是，SDK最终需要在某些位置读取数据。因此，SDK规范中定义了一组Span参数的可能要求：

- 可读的Span

接收此参数的函数必须能够访问添加到span中的所有信息，特别是，它还必须能够访问与span关联的InstrumentationLibrary和资源信息(隐式)。它还必须能够可靠地确定Span是否已经结束(一些语言可能通过使用结束时间戳为null来实现这一点，其他语言可能使用显式的hasEnded 布尔型)。

接收此参数的函数可能无法修改Span。

注意：通常这将通过一个新的接口或(不可变的)值类型来实现。在某些语言中，SpanProcessor可能与exporters具有不同的可读span类型（例如，SpanData类型可能包含一个不可变的快照，而ReadableSpan接口可能直接从span接口操作的相同底层数据结构读取信息）。

- 读/写Span

接收此参数的函数必须能够访问为span的接口定义的API级别中的完整span API，此外还必须能够检索添加到span的所有信息(与可读span一样)。

它是可能的，函数被称为这个以某种方式获得相同的Span实例和Span创建API返回(或将返回)用户的类型(例如，Span等可能是其中的一个参数传递给一个函数，或者一个getter可以提供)。

### Span Processor

Span processor是一个接口，它允许对Span start和end方法调用使用hook。只有当IsRecording为真时，才会调用span处理器。

内置的span处理器负责批处理和将span转换为可导出的表示，并将批处理传递给exporters。

可以直接在SDK TracerProvider上注册Span处理器，并且按照注册时的顺序调用它们。

在TracerProvider上注册的每个处理器都是由Span处理器和可选导出器组成的管道的开始。SDK必须允许结束每个管道与个别exporters。

SDK必须允许用户实现和配置定制处理器，并为高级场景(如标记或过滤)装饰内置处理器。

下面的图表显示了SpanProcessor与SDK中其他组件的关系：

<img src="https://ftp.bmp.ovh/imgs/2020/10/253059061351c047.png" style="zoom:80%;" />

#### Interface definition

##### OnStart

启动span时调用OnStart。此方法在启动span的线程上同步调用，因此它不应该阻塞或抛出异常。

##### OnEnd(Span)

在span结束后（即结束时间戳已经设置）调用OnEnd。这个方法必须在Span.End() API中同步调用，因此它不应该阻塞或抛出异常。

##### Shutdown()

关闭处理器。当SDK关闭时调用。这是处理程序执行所需清理的机会。

对于每个SpanProcessor实例，Shutdown应该只调用一次。在调用Shutdown之后，不允许后续调用OnStart、OnEnd或ForceFlush。如果可能的话，sdk应该优雅地忽略这些调用。

Shutdown应该提供一种方法，让调用者知道关机是成功、失败还是超时。

Shutdown必须包括ForceFlush的影响。

##### ForceFlush()

导出尚未导出到配置的导出器的所有span。

ForceFlush应该提供一种方法让调用者知道它是成功、失败还是超时。

只有在绝对必要的情况下才应该调用ForceFlush，比如在使用某些FaaS提供程序时，这些提供程序可能会在调用之后挂起进程，但在处理器导出完成的Span之前。

#### Built-in span processors

标准OpenTelemetry SDK必须实现简单处理器和批处理处理器。在OpenTelemetry Collector中实现out-of-process 时，应该首先考虑其他常见的处理场景。

##### Simple processor

这是SpanProcessor的一个实现，它将传递完成的span并在完成时将友好导出的span数据表示传递给配置的SpanExporter。

##### Configurable parameters

- exporter ： Span被推出的exporters

##### Batching processor

这是SpanProcessor的一个实现，它创建成批完成的span，并将友好导出的span数据表示传递给配置的SpanExporter。

##### Configurable parameters

- exporter：Span被推出的exporters
- maxQueueSize：最大队列大小。达到尺寸后，跨度将下降。默认值是2048。
- scheduledDelayMillis：两个连续导出之间的延迟间隔(以毫秒为单位)。默认值是5000。
- exportTimeoutMillis：导出在被取消之前可以运行多久。默认值是30000。
- maxExportBatchSize：每个出口的最大批大小。它必须小于或等于maxQueueSize。默认值是512。

### Span Exporter

Span导出器定义了特定于协议的导出器必须实现的接口，这样它们就可以插入到OpenTelemetry SDK并支持发送遥测数据。

该接口的目标是将依赖协议的遥测exporters的实现负担降到最低。协议exporter预计将主要是一个简单的遥测数据编码器和发射机。

#### Interface Definition

导出器必须支持两个功能：导出（Export）和关闭（Shutdown）。在强类型语言中，通常会有两个独立的导出接口，一个接受span (spanExporter)，另一个接受metrics(MetricsExporter)。

##### Export(batch)

导出一批可读的Spans。将实现此功能的协议导出程序通常需要序列化数据并将其传输到目的地。

对于相同的Export实例，永远不会并发地调用Export()。只有在当前调用返回后才能再次调用Export()。

Export()不能无限期地阻塞，必须有一个合理的上限，超过这个上限后，调用必须超时并产生错误结果(失败)。

##### Shutdown()

关闭Exporter。当SDK关闭时调用。这是Exporter做任何清理需要的机会。

#### Further Language Specialization

基于上面列出的通用接口定义，库作者必须为特定语言定义确切的接口。

##### Examples

###### Go SpanExporter Interface

```go
type SpanExporter interface {
    Export(batch []ExportableSpan) ExportResult
    Shutdown()
}

type ExportResult struct {
    Code         ExportResultCode
    WrappedError error
}

type ExportResultCode int

const (
    Success ExportResultCode = iota
    Failure
)
```

##### Java SpanExporter Interface

```java
public interface SpanExporter {
 public enum ResultCode {
   Success, Failure
 }

 ResultCode export(Collection<ExportableSpan> batch);
 void shutdown();
}
```
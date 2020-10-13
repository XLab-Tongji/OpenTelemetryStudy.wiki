# Metrics SDK

## 概要

本文档有两个部分。第一部分列出了默认的OpenTelemetry Metric SDK的要求。第二部分以OpenTelemetry-Go Metric SDK为例，描述了模型SDK实现的架构细节。

## SDK 术语

Metrics SDK提供了一个Metrics API的实现，它有一些术语用来指代SDK。

- Meter: 一个提供OpenTelemetry Metric API的接口，与Resources和Instrumentation Library绑定在一起。
- MeterProvider: 用于获取Instrumentation Library中的Meter实例的接口。

我们可以使用 API 级别的术语来描述 SDK 和 API 之间的边界，但从 API 的角度来看，SDK 是不透明和没有结构的。

## 数据流图

从外部来看，Metrics SDK实现了Metrics API中描述的Meter和MeterProvider接口。从内部来看，Metrics SDK封装了一个由四个组件组成的metric data输出管道。

[![Metrics SDK Design Diagram](https://github.com/open-telemetry/opentelemetry-specification/raw/master/specification/metrics/img/metrics-sdk.png)](https://github.com/open-telemetry/opentelemetry-specification/blob/master/specification/metrics/img/metrics-sdk.png)



- Accumulator组件是将metric event并发传递给Aggregator的地方，这个组件对SDK的性能负有最大责任。Accumulator负责组织绑定和未绑定的instruments，更新和同步复制Aggregator状态，调用Observer instruments，以及收集周期。

- Procesor组件是导出管道中最「可定制」的组件。处理器负责通过独立的AggregationSelector接口为特定instrument选择Aggregators，减少维度，并在DELTA和CUMULATIVE数据点表示之间进行转换。处理器接口支持任意的协议无关的数据转换，处理器可以链在一起，形成更复杂的输出管道。

- Exporter组件将处理后的数据转换为特定的协议并输出到某个地方。根据库指南，导出器应包含最小的功能，定制化最好通过处理器来表达。

- Controller组件协调收集、处理和导出度量数据的行动序列，确保对导出管道的访问正确同步。

## 需求

下面列出了OpenTelemetry SDK的主要组件的需求。

上面的数据流图是一个抽象的概念，用于理解本文档中使用的标准组件名称如何映射成数据路径。该图并不是为了规定SDK的整体架构，只是为了命名导出管道的各个阶段，并将它们放在上下文中。SDK需要为这些组件使用标准名称，因为这有助于在OpenTelemetry中建立一致性。每个SDK都应该包括这些「组件」和下面详细介绍的「接口」，尽管每个SDK的实际组织结构可能会根据可用的库和源语言的性能特点而有所不同。

### SDK

封装了OpenTelemetry Metric导出管道，实现了Meter接口，并管理SDK instrument、资源和Instrumentation Library元数据。

#### SDK: Instrument注册

当另一个仪器已经以相同的度量名称注册到同一名称的Meter中时，SDK必须拒绝重复注册。

#### SDK: Collect() function

SDK负责实现调用一个或多个Accumulator的Collect()函数。SDK的Collect()函数必须通过处理器调用来自活动的同步instrument以及所有注册的异步instrument的累积数据。

### Accumulator

下图显示了API和Accumulator之间的关系，详细显示了同步instrument的情况。

[![Metrics SDK Accumulator Detail Diagram](https://github.com/open-telemetry/opentelemetry-specification/raw/master/specification/metrics/img/accumulator-detail.png)](https://github.com/open-telemetry/opentelemetry-specification/blob/master/specification/metrics/img/accumulator-detail.png)

对于同步instrument，累加器将。

1. 将每个活动的 Label Set 映射到一条记录上，该记录由两个相同类型的 Aggregator 实例组成。
2. 在映射中输入新记录，必要时调用AggregationSelector。
3. 更新当前的Aggregator实例，响应并发的API事件。
4. 在当前Aggregator实例上调用Aggregator.SynchronizedMove来。(a) 将其值复制到快照Aggregator实例中，(b) 将当前Aggregator重置为零状态。
5. 调用Processor.Process处理每一个产生的Accumulation（即Instrument、Label Set、Resource和Aggregator快照）。

累计器必须提供「将资源与其产生的累计相关联」的选项。

Accumulator可以使用独占锁来维护同步仪器更新的映射。Accumulator 不应该在调用 Aggregator 时持有独占锁，因为一些 Aggregator 可能有更高的并发性期望。

#### Accumulator: Collect() function

累积器必须实现一个Collect方法，该方法建立并处理活动Instrument的当前累积值。Collect方法必须调用处理器来处理调用前发生的所有度量事件对应的Accumulations。.

## 模型实现

该模型的实现是基于OpenTelemetry-Go SDK的。

实现与用户级Metric API相匹配的SDK级API。

### Accumulator: Meter实现

要构造一个新的Accumulator，需要提供处理器和选项。

```
// NewAccumulator constructs a new Accumulator for the given
// Processor and options.
func NewAccumulator(processor export.Processor, opts ...Option) *Accumulator

// WithResource sets the Resource configuration option of a Config.
func WithResource(res *resource.Resource) Option
```

Accumulator被Controller调用，使用Collect()方法来协调收集。

```
// Collect traverses the list of active instruments and exports
// data.  Collect() may not be called concurrently.
//
// During the collection pass, the Processor will receive
// one Process(Accumulation) call per current aggregation.
//
// Returns the number of accumulations that were exported.
func (m *Accumulator) Collect(ctx context.Context) int
```

#### 实现与用户级Metric API相匹配的SDK级API

这个接口位于SDK和API的边界，有三个核心方法，这些方法涵盖了实现 OpenTelemetry Metric API 的所有必要的入口点。

```
// MeterImpl is the interface an SDK must implement to supply a Meter
// implementation.
type MeterImpl interface {
        // RecordBatch atomically records a batch of measurements.
        RecordBatch(context.Context, []label.KeyValue, ...Measurement)

        // NewSyncInstrument returns a newly constructed
        // synchronous instrument implementation or an error, should
        // one occur.
        NewSyncInstrument(descriptor Descriptor) (SyncImpl, error)

        // NewAsyncInstrument returns a newly constructed
        // asynchronous instrument implementation or an error, should
        // one occur.
        NewAsyncInstrument(
                descriptor Descriptor,
                runner AsyncRunner,
        ) (AsyncImpl, error)
}
```

#### 提供对instrument descriptor的访问

API Descriptor 方法用 API 级别的构造来定义instrument。SDK instrument必须提供对传递给其构造函数的 Descriptor 的访问。

```
// InstrumentImpl is a common interface for synchronous and
// asynchronous instruments.
type InstrumentImpl interface {
        // Descriptor returns a copy of the instrument's Descriptor.
        Descriptor() Descriptor
}
```
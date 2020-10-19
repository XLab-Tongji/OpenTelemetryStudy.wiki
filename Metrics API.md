# Metrics API

## 概述

Metrics API 支持在运行时捕获程序的执行情况。Metrics API 用于处理raw measurements，目的是高效地产生这些measurements的连续摘要。

API通过几种调用约定提供了不同级别的性能。无论调用约定如何，都将metric event定义为「当一个新的measurements值被捕获时」发生的逻辑事件。

OpenTelemetry要求将API与SDK分离，这样就可以在运行时配置不同的SDK。

### 未安装SDK

在没有安装Metrics SDK的情况下，Metrics API必须只包含no-ops。对API的任何调用都不得抛出异常。

### Measurements

捕获的结果取决于配置的SDK，如果没有安装SDK，默认「对捕获的事件不做任何响应」。

- adding instruments：术语adding用于指定一些measurements的特性，意在表示只有总和才被认为是有用的信息。

- Grouping instruments：Grouping measurements在假定值集「具有有用信息」时使用。Grouping measurements值要么是你不会自然地使用算术加法组合起来的measurements值（例如，请求延迟），要么是你会自然地添加的measurements值，其目的是监视值的分布（例如，队列大小）。

Grouping instruments 在语义上比adding instruments 能捕获更多的信息。根据这个定义，Grouping measurements比adding measurements更昂贵。

### Metric Instruments

metric instruments是一种用于采集API中raw measurements值的设备。

instruments是通过调用Meter API来创建和定义的，Meter API是SDK的面向用户的入口点。

instruments有几种分类方式，以区分它们之间的区别。

1. 同步性。同步性的instruments是由用户在分布式Context（即Span context，Baggage）中调用的。异步工具是由SDK在每个收集间隔中调用一次，缺少Context。
2. 添加工具与分组工具。加法工具是记录加法measurements的工具，而不是上述的分组工具。
3. 单调性。单调instruments是一种加法instruments，其中的累进之和是不递减的。单调性仪表对监测速率信息很有用。

### 标签

标签是用来指与metric event相关联的键值属性的术语，类似于追踪API中的Span属性。每个标签对metric event进行分类，允许对事件进行过滤和分组分析。

每一个instruments调用约定都接受一组标签作为参数。标签集被定义为从键到值的唯一映射。通常，标签以 key:value 列表的形式传递给 API。

同步instruments的measurements通常与具有完全相同标签集的其他measurements组合在一起，从而实现显著的优化。

### Meter接口

API 定义了一个 Meter 接口。该接口由一组instruments构造器和一个「以语义原子方式捕获measurements批次」的设施组成。

有一个全局的Meter实例可供使用，方便第三方代码的自动instruments化。使用该实例允许代码静态初始化其度量instruments，而无需显式依赖注入。

### Aggregations

聚合是指在程序执行过程中，估计统计「在某一时间间隔内发生的measurements值」的过程。

添加的工具默认使用Sum聚合。

默认的OpenTelemetry SDK实现了一个Views API (WIP)，它支持在单个instruments的级别上配置非默认的汇总行为。即使OpenTelemetry SDK可以配置成以非标准的方式处理instruments。

### Time

用户不为metric event提供明确的时间戳。不鼓励SDK捕捉每个事件的当前时间戳，除非确实需要对每个事件计算高精度的时间戳。

汇总通常是在一系列事件上计算的，这些事件属于一个连续的时间区域，称为收集间隔，可以在每个「收集间隔」只读取一次时钟的情况下收集汇总的度量数据。默认的SDK采用了这种方法。

用同步instruments产生的metric event发生在时间的一瞬间，因此落入一个收集间隔，在这个间隔中，它们与来自同一instruments和标签集的其他事件聚集在一起。由于事件可能会同时发生，所以「最近的事件」在技术上没有很好的定义。

异步instruments允许SDK通过每个收集区间进行一次观测来评估度量instruments。由于这种与收集的耦合（与同步instruments不同），这些instruments毫不含糊地定义了「最近的事件」。我们将一个instruments和标签集的Last Value定义为在最近的收集时间间隔内measurements的值。

因为metric event是隐含的时间戳，我们可以将一系列metric event称为「时间序列」。

### Metric Event Format

无论instruments的种类如何，Metric events都有相同的逻辑表示。通过任何instruments捕获的Metric events包括

- 时间戳（隐式）
- 文书定义(名称、种类、说明、计量单位)
- 标签集
- 数值之和
- 在启动时与SDK相关联的资源。

同步事件有一个额外的属性，即当时活跃的分布式Context（即Span context，Baggage）。

## Meter provider

可以通过初始化和配置 OpenTelemetry Metrics SDK 获得具体的 MeterProvider 实现。一旦配置完毕，应用程序或库就可以选择是否使用 MeterProvider 接口的全局实例，或者是否使用依赖注入来更好地控制配置提供者。

### 创建Meter

新的Meter实例可以通过MeterProvider及其GetMeter(name, version)方法来创建。MeterProvider通常被期望作为单子使用。实现应该提供一个单一的全局默认MeterProvider。GetMeter方法需要两个字符串参数。

- name（必填）。这个名称必须标识instruments库（如io.opentelemetry.contrib.mongodb），而不是instruments库。如果指定了一个无效的名称（空或空字符串），将返回一个工作的默认 Meter 实现作为后备，而不是返回 null 或抛出异常。如果应用程序所有者配置SDK以抑制该库产生的遥测，MeterProvider也可以在这里返回一个无操作的Meter。
- version（可选）。指定instruments库的版本（例如 1.0.0）。

每个独立命名的Meter为其度量instruments建立了一个单独的命名空间，使得多个instruments库可以用其他库使用的相同instruments名称来报告metrics。

### Global Meter provider

在许多情况下，使用全局实例可能会被视为一种anti-pattern，但在大多数情况下，它是遥测数据的正确模式，以便在不使用依赖注入的情况下将来自相互依赖的库的遥测数据结合起来。出于这个原因，OpenTelemetry 语言 API 应该提供一个全局实例。提供全局实例的语言必须确保在「全局 SDK 首次初始化」之后再初始化 Meter 实例instruments。

#### Get the global MeterProvider

由于全局MeterProvider是一个单例，并且支持一个方法，所以调用者可以使用全局GetMeter调用获得全局Meter。例如，global.GetMeter(name, version)在全局MeterProvider上调用GetMeter并返回一个命名的Meter实例。

#### Set the global MeterProvider

一个全局函数将一个MeterProvider安装为全局SDK。例如，使用 global.SetMeterProvider(MeterProvider)在初始化后安装 SDK。

## Instrument属性

由于API与SDK分离，因此「实现」最终决定了如何处理metric event。这里详细介绍几个属性，以帮助选择instruments。

### Instrument命名要求

metric measurement主要由其名称来定义，名称符合以下语法。

1. 它们是非空字符串
2. 它们不分大小写。
3. 第一个字符必须是非数字、非空格、非标点符号。
4. 后面的字符必须属于字母数字字符'_'、'.'和'-'。

metric measurement名称属于一个命名空间，由相关的 Meter 实例建立。当多个instruments以相同的名称注册时，仪表实现必须返回一个错误。

### 同步异步instruments比较

同步instrument在请求内部被调用，这意味着它们有一个相关联的分布式 Context（即 Span context，Baggage）。在一个给定的收集间隔内，一个同步instrument可能发生多个metric event。

异步instrument由回调报告，每个收集间隔一次，并且缺乏Context。它们在每个周期内只允许报告每个不同标签集的一个值。如果应用程序在一个回调中观察到同一标签集的多个值，则最后一个值是唯一保留的值。

为了确保最后一个值的定义在异步instrument中是一致的，与异步事件相关联的时间戳固定为计算该值的时间间隔结束时的时间戳。

### Adding/grouping instruments比较

adding instruments用于获取关于总和的信息，根据定义，只有总和才有意义。对于这些instruments来说，单个事件被认为是没有意义的，事件计数不被计算。这意味着，例如，两个Counter事件Add(N)和Add(M)相当于一个Counter事件Add(N+M)。之所以如此，是因为Counter是同步的，而同步的adding instruments是用来捕捉和的变化。

异步的adding instruments（如SumObserver）是用来直接捕捉和的。例如，这意味着，在给定instruments和标签集的任何SumObserver观测序列中，Last Value定义了instruments的和。

在同步和异步的情况下，adding instruments都可以廉价地汇总到每个收集间隔的单一数字中，而不会损失信息。

### 单调/非单调instruments比较

单调instruments通常用于捕获一个意在「监测速率和」的信息。「单调」被这个API定义为指一个非递减的总和。非递增的总和在度量API中不被认为是一个功能。

### 函数名称

每个instrument都支持一个单一的函数，命名有助于传达instrument的语义。

同步adding instruments支持一个Add()函数，表示它们对一个总和进行加法，而不是直接捕获一个总和。

同步grouping instruments支持一个Record()函数，表示它们捕获单个事件，而不仅仅是一个总和。

异步instruments都支持一个Observe()函数，表示它们在每个measurements间隔中只捕获一个值。

## The instruments

### Counter

Counter是最常见的同步instrument 。该instrument 支持Add(increment)函数，用于报告总和，并限制为非负增量。默认的聚合方式是Sum。

Counter 的使用示例。

- 计算收到的字节数

### UpDownCounter

UpDownCounter与Counter类似，只是Add(increment)支持负增量。

UpDownCounter的使用示例。

- 通过检测新的和删除的内存来计算使用中的内存。

### ValueRecorder

ValueRecorder是一个同步grouping instrument ，用于记录任何分组数，无论是正数还是负数。Record(value)捕获的数值被视为属于正在汇总的分布的单个事件。

ValueRecorder最常见的用途之一是捕获延迟测量。延迟测量不是加法，因为几乎不需要知道所有处理请求的延迟和，而是对单个事件的平均数、中位数和其他摘要统计感兴趣。

ValueRecorder的默认聚合计算了最小值和最大值、事件值的总和以及事件的计数，允许监控输入值的速率、平均值和范围。

ValueRecorder的用途示例：

- 捕捉MIDI按键的速度。

ValueRecorder的添加用法示例捕获测量值的添加，但我们可能对值的分布感兴趣，而不仅仅是总和。

- 捕获一个请求大小

### SumObserver

SumObserver是与Counter相对应的异步instrument。

SumObserver的使用示例。

- 捕获进程用户/系统CPU秒数

### UpDownSumObserver

UpDownSumObserver是与UpDownCounter相对应的异步instrument。

UpDownSumObserver的使用示例。

- 捕获进程的堆大小

### ValueObserver

ValueObserver是与ValueRecorder相对应的异步instrument。

ValueObserver的使用示例。

- 捕获CPU风扇速度


### Constructors

Meter接口支持创建新注册的metric instrument的功能。instrument构造函数的命名方式是在它所构造的instrument种类上加一个New-前缀。

instrument在SDK的生命周期内被认为是永久的，没有删除它们的方法。

## 标签

从语义上讲，一组标签是字符串键到值的唯一映射。

当标签以key:value的有序列表形式传递时，如果发现有重复的key，则会取列表中任何给定key的最后一个值，以形成唯一的映射。

### Label performance

「标签处理」在整个metric data 的产生过程中是一个重要的成本。

SDK对过程中聚合的支持取决于能否找到仪器、标签集组合对的活动记录。这样就可以进行测量组合。标签处理成本可以通过使用绑定的同步仪器和批量报告功能（RecordBatch，BatchObserver）来降低。

### Option: Ordered labels

API可以支持标签键排序。在这种情况下，用户可以指定一个有序的标签键序列，用于从类似有序的标签值序列中创建一个无序的标签集。但是，传递无序标签（即从键到值的映射）被认为是更安全的选择。

## 同步instrument

以下是对同步仪器的详细规定。

### 同步调用约定

metrics API提供了三种语义等同的方式来使用同步instrument采集测量结果。

- 调用绑定instrument，它有一组预先关联的标签。
- 直接调用instrument，传递相关的标签集。
- 使用一组标签对多台instrument进行批量记录测量。

所有三种方法都会生成等效的度量事件，但提供不同程度的性能和便利性。

metrics API的性能取决于输入一个新的测量值所做的工作，这通常由处理标签的成本所主导。绑定instrument是性能最高的调用约定，因为它们可以在多次使用中摊销处理标签的成本。通过RecordBatch()（另一种调用约定）记录多个测量值，是提高性能的一个好选择，因为处理标签的成本会分摊到多个测量值上。直接调用约定是通过API输入测量值最方便，但性能最低的调用约定。

#### 「Bound instrument」 调用约定

在对性能有要求的情况下，如果一个度量instrument被重复使用，并且使用同一组标签，开发者可以选择使用bound instrument调用约定作为优化。要想让bound instrument成为一种优势，就需要特定的instrument将与特定的标签重复使用。如果一个instrument将与相同的标签多次使用，那么获得与标签相对应的bound instrument就可以确保获得最高的性能。

要bound instrument，请使用Bind(label...)方法返回一个支持相应同步API（即Add()或Record()）的接口。绑定的instrument在没有标签的情况下被调用，相应的度量事件与被绑定到instrument的标签相关联。

由于其性能优势，bound instrument也会消耗 SDK 中的资源。绑定的instrument必须支持一个Unbind()方法，以便用户表示他们已经完成了绑定并释放了相关资源。请注意，Unbind()并不意味着删除一个时序，它只是允许SDK在没有待更新后忘记时序的存在。

#### 「直接工具」调用约定

当方便性比性能更重要时，或者当数值不能提前知道时，用户可以选择直接在metric instruments上操作，即在调用现场提供标签。这种方法能提供最大的方便。

直接调用很方便，因为它不需要分配和存储bound instrument。它们适用于instrument将很少使用或很少使用同一套标签的情况。与bound instrument不同，使用直接调用约定时不会长期消耗SDK资源。

#### 「RecordBatch」调用约定

最后还有一个用于输入测量的API，它和「直接访问」调用约定一样，但支持多个同时测量。使用RecordBatch API支持输入多个测量值，意味着对多个instrument进行语义上的原子更新。对RecordBatch的调用会在多个测量中摊销标签处理的成本。

### 与分布式上下文的关联

同步测量在运行时隐含地与分布式上下文相关联，其中可能包括Span上下文和Baggage条目

#### Baggage into metric labels

在OpenTelemetry中支持baggage，作为标签在分布式计算中从一个进程传播到另一个进程的手段。有时，使用分布式baggage条目作为度量标签来汇总度量数据是很有用的。

必须明确配置Baggage的使用，使用Views API (WIP)来选择应该作为标签应用的特定关键baggage条目。默认的SDK不会在导出管道中自动使用Baggage标签，因为使用Baggage标签是一笔不小的开支。

## 异步instrument

以下是对异步工具的详细规定。

### 异步调用约定

无论是Single-instrument还是批处理，异步instruments都必须只通过「一个回调」来观察。对于空观察器回调，构造函数返回无操作instrument。当为任何异步instrument指定了一个以上的回调时，就会被认为是一个错误。

每个instruments的每个不同的标签集「不得观察一个以上的值」。当一个instruments和标签集观察到一个以上的值时，取最后一个观察到的值，之前的值将被无误地丢弃。

#### Single-instrument observer

一个仪器的回调与一个仪器绑定。它的回调接收一个带有Observe(value, labels...)函数的ObserverResult。
#### Batch observer

BatchObserver回调支持在一个回调中观察多个instrument。它的回调接收一个带有Observe(label, observations...)函数的BatchObserverResult。

通过调用Observation(value)，在异步instrument上返回一个观测值。

### 异步观测值会形成一个当前的集

异步instrument回调允许每个instrument、每个不同标签集、每次回调调用观察一个值。一次回调调用所记录的值集代表了instrument的当前快照；正是这组值定义了instrument的最后值，直到下一个收集间隔。

异步instrument要为它认为是 "当前 "的每个标签集记录一个观测值。这意味着异步回调被期望观察一个值，即使该值自上次回调调用后没有改变。不观察一个标签集意味着一个值不再是当前值。当在收集间隔期间没有观察到Last Value时，Last Value就会变成未定义，因为它不再是当前值。

Last Value 的定义对于异步工具来说是可能的，因为它们的收集是由 SDK 协调的，而且它们被期望报告所有当前值。这个属性的另一种表达方式是，一个SDK可以只在内存中保留一个收集区间的观测值，以查找任何instrument和标签集的当前Last Value。通过这种方式，异步instrument支持使用在单个时间点收集的数据查询当前值，与收集间隔的持续时间无关。

## 并发性

并非所有的API函数都可以安全地被并发调用。

MeterProvider - 所有方法「都可以」安全地被并发调用。

Meter - 所有方法「都可以」安全地被并发调用。

Instrument - 任何 「Instrument 」的所有方法都可以安全地被并发调用。

Bound Instrument - 任何「 Bound Instrument 」的所有方法都可以安全地被同时调用。


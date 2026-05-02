**Kafka 都有哪些特点（5点，性能/集群）？**

1. 高性能、高吞吐量
2. 可缩放的集群 -> <u>可拓展</u>
3. 支持消息持久化
4. <u>容错，允许集群中节点失败</u>
5. <u>高并发</u>



**使用场景（至少3点）？**

实习中遇到的：

1. 异步任务执行：用Kafka队列实现了索引构建任务的异步执行模式。有利于负载均衡、提高系统容错性、提高服务响应速率。
2. 用户活动跟踪：根据消费和投影模式，用Kafka队列作为Event Broker实现了用户数据的采集（Data Ingestion）。web用户或者app用户的各种活动，如浏览网页、搜索、点击等活动，这些活动信息被各个服务器发布到kafka的topic中。然后我们从各种Topic收集数据，并将其转化为适合特定查询或处理需求的视图。
3. 微服务间通信
4. 日志收集与处理



**Kafka设计架构（从生产/服务器/消费者三个角度出发，7个核心概念）？**

Producer：生产者，生产的消息发送到一个或多个partition

Consumer：消费者，可以消费一个或多个partition/topic

Topic：主题

Consumer Group：消费组，一个topic可以有多个consumer group

Broker：实际存放消息的机器，一个broker可能有多个Topic的partition

Partition：同一个主题可以有多个partition，不同的partition存放在不同Broker上。

Offset：指定消费者拉取的消息的位置，消费者消费消息时需要指定offset，一个消息对应一个offset。<u>kafka 的存储文件都是按照 offset.kafka 来命名，用 offset 做名字的好处是方便查找。例如你想找位于 2049 的位置，只要找到 2048.kafka 的文件即可。当然 the first offset 就是 00000000000.kafka。</u>



**Kafka分区的目的（2点）？**

1. 分区对于 Kafka 集群的好处是：实现负载均衡。
2. 分区对于消费者来说，可以提高并发度，提高效率。



**Kafka如何做到消息的有序性的？**

<u>kafka 中的每个 partition 中的消息在写入时都是有序的，而且单独一个 partition 只能由一个消费者去消费，可以在里面保证消息的顺序性。但是分区之间的消息是不保证有序的。</u>





**Kafka Producer 的执行过程？(消息生产-》复制的过程)**

<u>1，Producer生产消息 --> 2，从Zookeeper找到Partition的Leader --> 3，推送消息 --> 4，通过ISR列表通知给Follower --> 5， Follower从Leader拉取消息，并发送ack --> 6，Leader收到所有副本的ack，更新Offset，并向Producer发送ack，表示消息写入成功。</u>



**讲一下你使用 Kafka Consumer 消费消息时的线程模型？**

1. 在美团的时候原来用的是异步处理模型(Asynchronous Processing Model)，也就是使用一个主线程消费数据，将任务交给线程池处理。这样可以充分利用多核资源处理数据密集型的任务，例如索引构建。但是问题在于，我们后来查到主要的性能瓶颈在持久化数据库侧，因此后来改为了单线程模型，同时扩容了持久化数据库的集群。
2. 在字节用的是多线程多消费者模型，每个 Consumer 实例从不同的分区中读取数据，每个分区被一个单独的 Consumer 处理。这样可以提升消费吞吐量和并行度，同时可以实现平衡负载。Consumer 实例的配置和生命周期管理是由Flink做的。
3. 其他线程模型：多线程单消费者、多个消费者池。



**Kafka 数据一致性原理**

1. 副本机制：Kafka 的分区由一个 Leader 和多个 Follower 组成，Leader 负责处理写入请求，Follower 负责从 Leader 复制数据。

2. ISR：Kafka 会维护一个 ISR 列表，其中包含所有同步状态正常的副本。

3. 高水位线high water mark: HWM 只能前进到 ISR 列表中所有副本都已经确认的数据位置。在高水位线以上的消息不允许被消费，以下的消息可以被消费。这样可以限制消费者只能读取到已完全同步的数据，确保了副本间数据的一致性。
4. 截断机制：如果 Leader 宕机，Follower1 被选为新的 Leader，而新 Leader （原 Follower1 ）并没有完全同步之前 Leader 的所有数据（少了一个消息 6），之后，新 Leader 又继续接受了新的数据，此时，原本宕机的 Leader 经修复后重新上线，它将发现新 Leader 中的数据和自己持有的数据不一致，怎么办呢？为了保证一致性，必须有一方妥协，显然旧的 Leader 优先级较低，因此， 它会将自己的数据截断到宕机之前的 HW 位置（HW 之前的数据，与 Leader 一定是相同的），然后同步新 Leader 的数据。这便是所谓的 “截断机制”。



**ISR、OSR、AR 是什么？**

1. ISR：In-sync replicas，所有同步状态正常的副本。
2. OSR：Out-of-Sync Replicas，不同步副本集合。
3. AR：Assigned Replicas，分配副本集合。



**LEO，HWM是什么？**

![image-20241031181721367](../assets/image-20241031181721367.png)



**什么时候ISR的副本被加入到OSR? 什么时候被加回ISR？**

1. 副本从 ISR 移到 OSR 的条件：当 Follower 副本同步数据的延迟超过某个时间阈值时，Kafka 会将该副本移出 ISR 集合，放入 OSR 集合，视为不同步状态。新加入的 Follower 也会先存放在 OSR 中，即有关系式 AR=ISR+OSR。（时间阈值由 `replica.lag.time.max.ms`参数配置）。
2. 副本从OSR移回ISR的条件：当 OSR 中的 Follower 副本重新赶上 Leader 副本的数据偏移量时，并且数据复制延迟在 Kafka 配置的允许范围内（如 `replica.lag.time.max.ms`）

> **关于参数 replica.lag.time.max.ms**
>
> 数据类型为 Long，默认值为 10000，重要性为 High，官方解释如下：
>
> If a follower hasn’t sent any fetch requests or hasn’t consumed up to the leaders log end offset for at least this time, the leader will remove the follower from ISR.



**Kafka 消息生产的可靠性是如何实现的？**

1. ACK 确认机制

- 配置参数：`acks`
- 选项：
    - `acks=0`：生产者发送消息后不等待服务器的确认，立即返回。这种方式延迟低，但可靠性最差，因为可能出现数据丢失的情况。
    - `acks=1`：生产者等待 Leader 副本的确认后继续发送下一条消息。如果 Leader 成功写入，但其他副本未复制完成时发生故障，仍然可能导致数据丢失。
    - `acks=all`：生产者等待所有 ISR（In-Sync Replicas）副本的确认。即只有当所有同步副本完成数据复制后，生产者才会收到成功确认。这种配置提供了最高的可靠性，避免数据丢失。
- 推荐：`acks=all` 是确保消息持久化的可靠性配置，适合对可靠性要求高的场景。

> 由于 ISR 列表是动态变化的，如果 ISR 中的副本因网络延迟等原因被踢出，只剩下 Leader，即便设置参数 `request.required.acks=-1` 也无法保证可靠性。
>
> 鉴于此，需要对 ISR 列表的最小副本数加以约束，即 ISR 列表中的副本数不得小于一个阈值。Kafka 提供了这样一个参数：`min.insync.replicas`，该参数用于设定 ISR 中的最小副本数，默认值为 1，当且仅当 `request.required.acks` 参数设置为 -1 时，此参数才生效。
>
> 当 ISR 中的副本数少于 `min.insync.replicas`配置的数量时，客户端会返回异常.

2. 重试机制

- 配置参数：`retries` 和 `retry.backoff.ms`
- 在启用幂等性时（下述第 4 点），重复发送不会造成重复数据，否则可能会有重复消息的风险。



**Kafka的Leader选举策略？**

1. ISR优先原则：ISR副本拥有原来的 Leader 已经 Commit的所有消息
2. 失败副本降级处理：若所有 ISR 副本都不可用，Kafka 会选择 OSR 中的数据最新副本作为新的 Leader。但是这样可能会造成数据不一致，这个参数`unclean.leader.election.enable=false`开启可以确保只从ISR中选择Leader。



**Kafka中Zookeeper的作用？**

1. 管理和协调 Kafka 集群元数据：Broker注册和状态管理、Topic和分区元信息、ConsumerGroup注册等等）
2. 负载均衡：
    * Producer负载均衡：producer基于Zookeeper的Watcher机制监听 Brokers 注册节点的变化，通过一些负载均衡策略（如轮询）决定发送消息的partition
    * Consumer 负载均衡：consumer基于Zookeeper的Watcher机制监听同一 Group 中 Consumers 的变化，以及 Broker 列表的变化。根据 Consumer 列表，将 Partition 排序后，轮流进行分配。由于这是一个动态过程，相应的负载均衡被称为 Rebalance。
3. 存储消费者偏移量（旧版Kafka）



**Kafka消息是采用Pull模式，还是Push模式？好处和坏处？**

Pull模式

1. 好处：
    * 消费者可以根据自身的处理能力决定拉取数据的频率，从而控制消费速率。
    * 这样一方面可以避免Consumer因消费速度较慢导致消息积压过多。另一方面也可以避免一次只推送较少的消息而造成浪费。
    * 减轻 Broker 复杂性，Broker 只需处理存储和简单的请求响应逻辑，无需考虑消费者的负载和流量控制。
2. 坏处：
    * 如果消费者拉取速度较慢，可能导致数据积压，必须通过监控 Kafka 的 Lag 和延迟来保证消费的平稳性。
    * 没有新数据时，消费者仍会定期拉取数据，可能会增加空轮询的开销，需要在程序中增加判断逻辑来避免资源浪费。



**谈一谈Kafka 的再均衡？**

Kafka 的 再均衡（Rebalance）指的是当消费者组内的消费者发生变化时，Kafka 会重新分配分区给消费者，保证消息的负载均衡。

Rebalance的过程如下：

1. 停止消费：消费者检测到再均衡事件时会暂时停止消费，释放当前分配的分区。
2. 所有成员都向coordinator发送请求，请求入组。
3. 一旦所有成员都发送了请求，coordinator会从中选择一个consumer担任leader的角色，并把组成员信息以及订阅信息发给leader。
4. leader开始分配消费方案，指明具体哪个consumer负责消费哪些topic的哪些partition。一旦完成分配，leader会将这个方案发给coordinator。
5. coordinator接收到分配方案之后会把方案发给各个consumer，这样组内的所有成员就都知道自己应该消费哪些分区了。



**Kafka再均衡可能会导致什么问题？**

1. 消费积压，Partition Lag会增加
2. <u>消息重复消费：再均衡后，分区被重新分配给新的消费者，如果分区的最新偏移量在再均衡过程中未及时提交，可能会重复消费一些已处理的消息。</u>



**有哪些再均衡策略？**

1. Range：连续的分配
2. RoundRobin：轮询
3. Sticky：尽量与上一次相同



**Kafka 高效文件存储设计特点 （4点）？**

1. 顺序写入：避免了随机写入带来的磁盘寻址开销，显著提升写入效率，同时降低磁盘 I/O 成本。
2. 文件分段：一个topic中一个parition大文件分成多个小文件段，便于快速查找和删除过期数据。
3. 索引：Kafka 为每个分区段文件维护了索引文件，能够快速定位特定偏移量或时间的数据。
4. 稀疏索引：仅对部分数据记录建立索引，节省了存储空间，提升了查找效率。换句话说，Kafka 并不会为每一条消息都建立索引，而是按照固定的间隔（如每隔几条消息或每隔一定字节数）记录一个索引条目。当消费者请求特定偏移量或时间的消息时，Kafka 会首先通过稀疏索引找到最接近的索引条目。通过这个条目，Kafka 可以快速定位到所需数据附近的位置，然后从该位置开始顺序扫描，找到准确的消息。



**Kafka 是如何实现高吞吐率的（5点，核心两点）？**

1. 顺序写入
2. 零拷贝
3. 文件分段
4. 消息批量发送
5. 数据压缩



**解释一下零拷贝技术？**

在传统的数据传输方式中，数据从磁盘传输到网络通常要经过多次拷贝：

1. 数据从磁盘读取到内核态的页缓存（Page Cache，也称OS Cache）；
2. 数据从内核态页缓存拷贝到应用程序的用户态缓冲区；
3. 数据从用户态缓冲区拷贝到内核态的 Socket 缓冲区；
4. 数据从内核态 Socket 缓冲区传输到网络适配器（即NIC，网卡）并发送到网络中。

![image-20241031223658133](../assets/image-20241031223658133.png)

零拷贝是通过`sendfile()` 系统调用，直接将数据从磁盘到内核态的页缓存再到网卡：

1. 数据从磁盘读取到内核态的页缓存（Page Cache）；
2. 数据从内核态的 Page Cache到网络适配器（即NIC，网卡）并发送到网络中。

![image-20241031223711218](../assets/image-20241031223711218.png)
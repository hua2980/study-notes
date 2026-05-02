

## 1. HDFS分布式架构

![image-20240903140209151](../assets/image-20240903140209151.png)

- NameNode 负责管理整个**文件系统的元数据**，元数据保存在内存中，维护了保存文件、block、DataNode之间的映射关系。
- DataNode 负责管理用户的**文件数据块**，每一个数据块都可以在多个 DataNode 上存储多个副本，默认为3个。文件内容保存在磁盘中，维护了block id到DataNode本地文件的映射关系。
- Secondary NameNode 用来监控 HDFS 状态的辅助后台程序，每隔一段时间获取 HDFS 元数据的快照。最主要作用是**辅助 NameNode 管理元数据信息**。



## 2. HDFS写数据 

![image-20240903135651636](../assets/image-20240903135651636.png)





## 3. HDFS读数据

![image-20240903140128052](../assets/image-20240903140128052.png)



## 4. 机架感知

### 4.1 网络拓扑

在本地网络中，两个节点被称为“彼此近邻”是什么意思？在海量数据处理中，其主要限制因素是节点之间数据的传输速率——带宽很稀缺。这里的想法是将两个节点间的带宽作为距离的衡量标准。

节点距离：两个节点到达最近的共同祖先的距离总和。

例如，假设有数据中心d1机架r1中的节点n1。该节点可以表示为/d1/r1/n1。利用这种标记，这里给出四种距离描述。

Distance(/d1/r1/n1, /d1/r1/n1)=0（同一节点上的进程）

Distance(/d1/r1/n1, /d1/r1/n2)=2（同一机架上的不同节点）

Distance(/d1/r1/n1, /d1/r3/n2)=4（同一数据中心不同机架上的节点）

Distance(/d1/r1/n1, /d2/r4/n2)=6（不同数据中心的节点）

![image-20240903152003896](../assets/image-20240903152003896.png)

### 4.2 副本节点选择

1. 低版本Hadoop副本节点选择

    * 第一个副本在client所处的节点上。如果客户端在集群外，随机选一个。
    * 第二个副本和第一个副本位于不相同机架的随机节点上。
    * 第三个副本和第二个副本位于相同机架，节点随机。

    ![image-20240903152125889](../assets/image-20240903152125889.png)

2. Hadoop2.7.2 副本节点选择

    * 第一个副本在client所处的节点上。如果客户端在集群外，随机选一个。
    * 第二个副本和第一个副本位于相同机架，随机节点。
    * 第三个副本位于不同机架，随机节点。

    ![image-20240903152213233](../assets/image-20240903152213233.png)

## 5. NameNode工作机制以及元数据管理

### 5.1 namenode 与 datanode 启动

![image-20240903152312832](../assets/image-20240903152312832.png)

- **namenode工作机制**

1. 第一次启动namenode格式化后，创建fsimage和edits文件。如果不是第一次启动，直接加载编辑日志和镜像文件到内存。
2. 客户端对元数据进行增删改的请求。
3. namenode记录操作日志，更新滚动日志。
4. namenode在内存中对数据进行增删改查。

- **secondary namenode**

1. secondary namenode询问 namenode 是否需要 checkpoint。直接带回 namenode 是否检查结果。
2. secondary namenode 请求执行 checkpoint。
3. namenode 滚动正在写的edits日志。
4. 将滚动前的编辑日志和镜像文件拷贝到 secondary namenode。
5. secondary namenode 加载编辑日志和镜像文件到内存，并合并。
6. 生成新的镜像文件 fsimage.chkpoint。
7. 拷贝 fsimage.chkpoint 到 namenode。
8. namenode将 fsimage.chkpoint 重新命名成fsimage。



### 5.2 FSImage与edits详解

所有的元数据信息都保存在了FsImage与Eidts文件当中，这两个文件就记录了所有的数据的元数据信息，元数据信息的保存目录配置在了 **hdfs-site.xml** 当中

```xml
<!--fsimage文件存储的路径-->
        <property>
                <name>dfs.namenode.name.dir</name>
                <value>file:///opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/namenodeDatas</value>
        </property>
        <!-- edits文件存储的路径 -->
        <property>
                <name>dfs.namenode.edits.dir</name>
                <value>file:///opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/dfs/nn/edits</value>
          </property>
```

* 客户端对hdfs进行写文件时会首先被记录在edits文件中。edits修改时元数据也会更新。每次hdfs更新时edits先更新后客户端才会看到最新信息。

* fsimage：是namenode中关于元数据的镜像，一般称为检查点。

* 一般开始时对namenode的操作都放在edits中，为什么不放在fsimage中呢？因为fsimage是namenode的完整的镜像，内容很大，如果每次都加载到内存的话生成树状拓扑结构，这是非常耗内存和CPU。fsimage内容包含了namenode管理下的所有datanode中文件及文件block及block所在的datanode的元数据信息。随着edits内容增大，就需要在一定时间点和fsimage合并。



### 5.3 secondaryNameNode如何辅助管理FSImage与Edits文件

![image-20240903153209029](../assets/image-20240903153209029.png)

1. secnonaryNN通知NameNode切换editlog，即请求namenode停止使用edits，暂时将新写操作放入一个新的文件中（edits.new)。
2. secondaryNN从NameNode中获得FSImage和editlog(通过http方式)。
3. secondaryNN将FSImage载入内存，然后开始合并editlog，合并之后成为新的fsimage。
4. secondaryNN将新的fsimage发回给NameNode。
5. namenode从secondarynamenode获得了fsimage后会把原有的fsimage替换为新的fsimage，把edits.new变成edits。



fsimage与edits的合并时机取决于这几个参数：

- 第一个参数：时间达到一个小时fsimage与edits就会进行合并

```text
dfs.namenode.checkpoint.period     3600
```

- 第二个参数：hdfs操作达到1000000次也会进行合并

```text
dfs.namenode.checkpoint.txns       1000000
```

- 第三个参数：每隔多长时间检查一次hdfs的操作次数

```text
dfs.namenode.checkpoint.check.period   60
```



## 6. DataNode工作机制

- **datanode工作机制**

1. 一个数据块在datanode上以文件形式存储在磁盘上，包括两个文件，一个是数据本身，一个是元数据包括数据块的长度，块数据的checkSum，以及时间戳。

2. DataNode启动后向NameNode注册，通过后，周期性（1小时）的向namenode上报所有的块信息。(dfs.blockreport.intervalMsec)。

3. 心跳是每3秒一次，心跳返回结果带有namenode给该datanode的命令如**复制块数据到另一台机器，或删除某个数据块**。如果超过10分钟没有收到某个datanode的心跳，则认为该节点不可用。

4. 集群运行中可以安全加入和退出一些机器。

- **数据完整性**

1. 当DataNode读取block的时候，它会计算checksum。

2. 如果计算后的checksum，与block创建时值不一样，说明block已经损坏。

    > CheckSum 校验和
    >
    > <u>*通常一个HDFS集群都有好几百台机器以及几千块硬盘，磁盘损坏是很经常的事情，在数据的读写中经常出现数据损坏。*</u>
    >
    > 每一个 chunkserver 都是用 `checksum` 来检查存储数据的完整性。
    >
    > 每个 block 以 64kb 的块进行划分 ，每一个块对应一个 32 位的 `checksum`，存到 DataNode 的内存中，通过记录用户数据来持久化存储 `checksum`。对于读操作，在返回给 client 之前，DataNode 会校验要读取块的 `checksum`。
    >
    > 为什么是 64Kb 呢？我猜测应该是 64Mb/64Kb 好计算吧。
    >
    > HDFS使用的计算checkSum的算法是CRC32（Cyclic Redundancy Check 32-bit），CRC的算法具体可见CS5700作业。

3. client读取其他DataNode上的block。

4. datanode在其文件创建后周期验证checksum。



## 7. 使用HDFS Java API

### 7.1 引入Maven依赖

* org.apache.hadoop.hadoop-common 2.7.4
* org.apache.hadoop.hadoop-hdfs 2.7.4
* org.apache.hadoop.hadoop-client 2.7.4

### 7.2 快速上手

```java
public static void main(String[] args) throws IOException {
    // 初始化配置
    Configuration conf = new Configuration();
    // 设置 HDFS 访问地址
    conf.set("fs.default.name", "hdfs://centos01:9000");
    // 取得 FileSystem 文件系统实例
    FileSystem fs = FileSystem.get(conf);
    List<String> filesUnderFolder = HdfsFileSystem.getFileList(fs, new Path("hdfs:/"));
    filesUnderFolder.forEach(System.out::println);
}
 
public static List<String> getFileList(FileSystem fs, Path folderPath) throws IOException {
    List<String> paths = new ArrayList();
 
    if (fs.exists(folderPath)) {
        FileStatus[] fileStatus = fs.listStatus(folderPath);
 
        for (int i = 0; i < fileStatus.length; i++) {
            FileStatus fileStatu = fileStatus[i];
            paths.add(fileStatu.getPath().toString());
        }
    }
 
    return paths;
}
```

[参考链接](https://developer.aliyun.com/article/1391332#:~:text=使用%20HDFS%20的%20Java%20API%20可以操作%20HDFS%20文件系统中的文件，比如文件的新建、删除、读取等%E3%80%82,引入该依赖后，在%20HDFS%20的%20Java%20API%20中使用%20FileSystem%20工具类，它可以完成我们的操作，下面我们来进行了解%E3%80%82)


## Lambda式和函数式接口

### 1. Functional Interface (函数式接口)定义

* 如果一个接口只有一个抽象方法，那么该接口就是一个函数式接口
* 函数式接口的实例可以通过 lambda 表达式、方法引用或者构造方法引用来创建。
* 如果我们在某个接口上声明了 @FunctionalInterface 注解，那么编译器就会按照函数式接口的定义来要求该接口
* 如果某个接口只有一个抽象方法，但我们并没有给该接口声明 @FunctionalInterface 注解，那么编译器依旧会将该接口看作是函数式接口

```java
@FunctionalInterface
public interface Foo {
    String method(String string);
}
```

```java
public String add(String string, Foo foo) {
    return foo.method(string);
}
```

```java
public static void main(String[] args) {
	String result = useFoo.add("Message ", parameter -> parameter + " from lambda");
}

// 结果输出：
// Message from lambda
```

* 这里我们使用`@FunctionalInterface`修饰了Foo这个接口，用来检查该接口是否为为函数式接口。一个接口中若只包含一个抽象方法，则该接口可以成为函数式接口。

* 我们用lambda式`(parameter)->{// do something}`来实现一个函数式接口。例如这里，我们创建了一个内部匿名类即Foo类，`{do something}`重写了`method`方法。

### 2. 四大函数式接口

**Java8**已经为我们准备了**java.util.function**包，其中有许多非常实用的**函数式接口**，大致可以分为4种

#### Consumer消费型接口

消费型接口典型的代表为**Consumer**，其抽象方法为**accept()**, 该方法仅接受一个参数，并且没有返回值。示例如下：

```java
//打印字符串
public static void main(String[] args) {
    handle("Hello world!", (s) -> System.out.println(s));
}
public static void handle(String s, Consumer<String> con) {
    con.accept(s);
}
```

#### Supplier供给型接口

供给型接口的典型代表为**Supplier**，其抽象方法为**get()**, 该方法不接受参数，但有返回值。示例如下：

```java
public static void main(String[] args) {
    List<Integer> list = getNumList(10, () -> (int)(Math.random() *100));
    for(Integer i:list) {
        System.out.println(i);
    }
}
//产生指定个数的整数，并将其置于集合中
public static List<Integer> getNumList(int num, Supplier<Integer> sup){
    List<Integer> list = new ArrayList<>();
    for(int i = 0; i < num; i++) {
        list.add(sup.get());
    }
    return list;
}

```



#### Function函数型接口

函数型接口中的代表为**Function**，其抽象方法位**apply()**, 接受有一个参数，并且有返回值。示例如下：

```java
//将字符串转化为整型
public static void main(String[] args) {
    System.out.println(convert("100", (e) -> Integer.parseInt(e)));
}
public static Integer convert(String str, Function<String, Integer> fun) {
    return fun.apply(str);
}
```



#### Predicate断言型接口

断言型接口的典型接口为**Predicate**，其抽象方法为**test()**, 接受一个参数，并返回一个布尔值。示例如下：

```java
// 将满足条件的整数放于集合中
public static void main(String[] args) {
    List<Integer> list = Arrays.asList(1, 2, 3, 5, 7, 11, 20, 47);
    List<Integer> myList = filterInt(list, (e) -> e > 3);
    for(Integer i : myList) {
        System.out.println(i);
    }
}

public static List<Integer> filterInt(List<Integer> list, Predicate<Integer> pre ){
    List<Integer> myList = new ArrayList<>();
    for(Integer i : list) {
        if(pre.test(i)) {
            myList.add(i);
        }
    }
    return myList;
}
```

> Comparator 和Comparable都是可以用lambda表达式实现的函数式接口，他们有什么区别？
>
> 1. Comparable 是一个对象本身就<u>**已经支持自比较**</u>所需要实现的接口 
> 2. Comparator被称为外部比较器，是因为如果我们需要对某个类（为了便于理解，我们这里称这个类为类A）进行排序（该类本身不支持排序），我们可以另外定义一个实现了Comparator接口的类（类B），来作为类A的“比较器”。
> 3. Comparable可以直接在需要进行排序的类中实现，重写compateTo（T o）方法；而Comparator需要另外顶一个实现Comparator接口的实现类来作为“比较器”。
>     二者各有优缺点，用Comparable 简单， 只要实现Comparable 接口的对象直接就成为一个可以比较的对象，但是需要修改源代码。 用Comparator 的好处是不需要修改源代码， 而是另外实现一个比较器， 当某个自定义的对象需要作比较的时候，把比较器和对象一起传递过去就可以比大小了， 并且在Comparator 里面用户可以自己实现复杂的可以通用的逻辑，使其可以匹配一些比较简单的对象，那样就可以节省很多重复劳动了。



> Lambda拿不到循环变量是为什么
>
> 因为lambda表达式访问外部变量**有一个非常重要的限制**：变量不可变（不仅是引用不可变，变量本身也是不可变的才行）



## CopyOnWriteList的实现原理

### 1. 基于ReentrantLock()

### 2. 读写分离

写操作在一个复制的数组上进行，读操作还是在原始数组中进行，读写分离，互不影响。

写操作需要加锁，防止并发写入时导致写入数据丢失。

写操作结束之后需要把原始数组指向新的复制数组。

```java
public boolean add(E e) {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        Object[] elements = getArray();
        int len = elements.length;
        Object[] newElements = Arrays.copyOf(elements, len + 1);
        newElements[len] = e;
        setArray(newElements);
        return true;
    } finally {
        lock.unlock();
    }
}
```

```java
public E get(int index) {
    return get(getArray(), index);
}
```

### 3. 适用场景

CopyOnWriteArrayList 在写操作的同时允许读操作，大大提高了读操作的性能，因此很适合读多写少的应用场景。

但是 CopyOnWriteArrayList 有其缺陷：

- 内存占用：在写操作时需要复制一个新的数组，使得内存占用为原来的两倍左右；
- 数据不一致：读操作不能读取实时性的数据，因为部分写操作的数据还未同步到读数组中。

所以 CopyOnWriteArrayList 不适合内存敏感以及对实时性要求很高的场景。

### 4. Transient Volatile 修饰Object[]的作用

```java
private transient volatile Object[] array;
```

>  首先说说“序列化”，把一个对象的表示转化为字节流的过程称为串行化（也称为序列化，serialization），从字节流中把对象重建出来称为反串行化（也称为为反序列化，deserialization）。transient 为不应被串行化的数据提供了一个语言级的标记数据方法。

* **transient**是类型修饰符，只能用来修饰字段。在对象序列化的过程中，标记为transient的变量不会被序列化（或者说不会被持久化！）。
* **volatile**也是变量修饰符，只能用来修饰变量。volatile修饰的成员变量在每次被线程访问时，都强迫从<u>共享内存中重读该成员变量的值</u>。而且，当成员变量发生变化时，强迫线程将变化值回写到共享内存。这样在任何时刻，两个不同的线程总是看到某个成员变量的同一个值。

> 在此解释一下Java的内存机制：
> Java使用一个主内存来保存变量当前值，而每个线程则有其独立的工作内存。线程访问变量的时候会将变量的值拷贝到自己的工作内存中，这样，当线程对自己工作内存中的变量进行操作之后，就造成了工作内存中的变量拷贝的值与主内存中的变量值不同。
>
> Java语言规范中指出：为了获得最佳速度，允许线程保存共享成员变量的私有拷贝，而且只当线程进入或者离开同步代码块时才与共享成员变量的原始值对比。
> 这样当多个线程同时与某个对象交互时，就必须要注意到要让线程及时的得到共享成员变量的变化。
> **而volatile关键字就是提示VM：对于这个成员变量不能保存它的私有拷贝，而应直接与共享成员变量交互。**



## ConcurrentHashMap的底层原理

### 1. Load Factor & Initial Capacity

* 初始容量本质上是HashMap中的bucket数，默认情况下是*16*。在ConcurrentHashMap中，这个Initial Capacity 也是并发量！
* 负载系数是一个阈值，如果当前所有元素与初始容量之比超过该阈值，那么容量将增加，因此HashMap的操作复杂性保持为O(1)，O(1)的操作复杂度的含义是指检索和插入操作需要恒定的时间。

### 2. 存储结构

![img](../assets/a78360215a39442729d9955146edcfdf.png)

```java
// ConcurrentHashMap & HashMap的一个桶都是基于链表实现的
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;
}

// HashMap是一个table
transient Node<K,V>[] table;

// ConcurrentHashMap有一个nextTable
transient volatile Node<K,V>[] table;    
private transient volatile Node<K,V>[] nextTable;

```

**JDK1.8以前：**

ConcurrentHashMap 和 HashMap 实现上类似，最主要的差别是 ConcurrentHashMap 采用了分段锁（Segment），每个分段锁维护着几个桶（HashEntry），多个线程可以同时访问不同分段锁上的桶，从而使其并发度更高（并发度就是 Segment 的个数）。

Segment 继承自 ReentrantLock。

```java
static final class Segment<K,V> extends ReentrantLock implements Serializable {

    private static final long serialVersionUID = 2249069246763182397L;

    static final int MAX_SCAN_RETRIES =
        Runtime.getRuntime().availableProcessors() > 1 ? 64 : 1;

    transient volatile HashEntry<K,V>[] table;

    transient int count;

    transient int modCount;

    transient int threshold;

    final float loadFactor;
}
```

```java
final Segment<K,V>[] segments;
```

默认的并发级别为 16，也就是说默认创建 16 个 Segment。

```java
static final int DEFAULT_CONCURRENCY_LEVEL = 16;
```

### 3. JDK 1.8 的改动

JDK 1.7 使用分段锁机制来实现并发更新操作，核心类为 Segment，它继承自重入锁 ReentrantLock，并发度与 Segment 数量相等。

**JDK 1.8 使用了 CAS 操作来支持更高的并发度，在 CAS 操作失败时使用内置锁 synchronized。**

并且 JDK 1.8 的实现也在链表过长时会转换为红黑树。

**为什么放弃分段锁？**

段Segment继承了重入锁ReentrantLock，有了锁的功能，每个锁控制的是一段，当每个Segment越来越大时，锁的粒度就变得有些大了。

分段锁的优势在于保证在操作不同段 map 的时候可以并发执行，操作同段 map 的时候，进行锁的竞争和等待。这相对于直接对整个map同步synchronized是有优势的。

缺点在于分成很多段时会比较浪费内存空间(不连续，碎片化); 操作map时竞争同一个分段锁的概率非常小时，分段锁反而会造成更新等操作的长时间等待; 当某个段很大时，分段锁的性能会下降。

### 4. Put操作

```java
final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    int binCount = 0;
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh; K fk; V fv;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value)))
                break;                   // no lock when adding to empty bin （用CAS判断，当桶是空的，那么就不需要加锁）
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else if (onlyIfAbsent // check first node without acquiring lock
                 && fh == hash
                 && ((fk = f.key) == key || (fk != null && key.equals(fk)))
                 && (fv = f.val) != null)
            return fv;
        else {
            V oldVal = null;
            synchronized (f) { // 对桶的头节点进行同步！
                if (tabAt(tab, i) == f) {
                    if (fh >= 0) {
                        binCount = 1;
                        for (Node<K,V> e = f;; ++binCount) {
                            K ek;
                            if (e.hash == hash &&
                                ((ek = e.key) == key ||
                                 (ek != null && key.equals(ek)))) {
                                oldVal = e.val;
                                if (!onlyIfAbsent)
                                    e.val = value;
                                break;
                            }
                            Node<K,V> pred = e;
                            if ((e = e.next) == null) {
                                pred.next = new Node<K,V>(hash, key, value);
                                break;
                            }
                        }
                    }
                    else if (f instanceof TreeBin) {
                        Node<K,V> p;
                        binCount = 2;
                        if ((p = ((TreeBin<K,V>)f).putTreeVal(hash, key,
                                                       value)) != null) {
                            oldVal = p.val;
                            if (!onlyIfAbsent)
                                p.val = value;
                        }
                    }
                    else if (f instanceof ReservationNode)
                        throw new IllegalStateException("Recursive update");
                }
            }
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD)
                    treeifyBin(tab, i);
                if (oldVal != null)
                    return oldVal;
                break;
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

把数组中的每个元素看成一个桶。可以看到大部分都是**CAS操作**，加锁的部分是对桶的头节点进行加锁，**锁粒度很小**。

>  为什么不用ReentrantLock而用synchronized ?
>
> 减少内存开销:如果使用ReentrantLock则需要节点继承AQS来获得同步支持，增加内存开销，而1.8中只有头节点需要进行同步。
> 内部优化:synchronized则是JVM直接支持的，JVM能够在运行时作出相应的优化措施：锁粗化、锁消除、锁自旋等等。



## ReadWriteLock

### 如何选择ConcurrentHashMap或ReadWriteLock

* `ReadWriteLock`适用于**读线程远远多于写线程**的情况下，而且一般是有写的情况下读会阻塞——这样下来甚至还不如一般的锁。

* 从简化编程模型来看，应该用 `ConcurrentHashMap`，用它直接生成 `Map` 的实例即可。而使用锁机制，你需要自己管理这些锁的状态。

* 从性能来看，同样应该用 `ConcurrentHashMap`，因为它内部已经对读写操作进行了分块优化，在大多数情况下，读写可以同时进行。你自己很难实现得更加高效。

### ReadLock（读锁）和不加锁的区别

任何锁表面上是互斥，但本质是都是为了避免原子性问题（如果程序没有原子性问题，那只用volatile来避免可见性和有序性问题就可以了，效率更高），读锁自然也是为了避免原子性问题，比如一个long型参数的写操作并不是原子性的，如果允许同时读和写，那读到的数很可能是就是写操作的中间状态，比如刚写完前32位的中间状态。long型数都如此，而实际上一般读的都是复杂的对象，那中间状态的情况就更多了
**所以读锁是防止读到写的中间值**。

### 使用案例

```java
class CachedData {
   Object data;
   volatile boolean cacheValid;
   final ReentrantReadWriteLock rwl = new ReentrantReadWriteLock();

   void processCachedData() {
     rwl.readLock().lock();
     if (!cacheValid) {
       // Must release read lock before acquiring write lock
       rwl.readLock().unlock();
       rwl.writeLock().lock();
       try {
         // Recheck state because another thread might have
         // acquired write lock and changed state before we did.
         if (!cacheValid) {
           data = ...
           cacheValid = true;
         }
         // Downgrade by acquiring read lock before releasing write lock
         rwl.readLock().lock();
       } finally {
         rwl.writeLock().unlock(); // Unlock write, still hold read
       }
     }

     try {
       use(data);
     } finally {
       rwl.readLock().unlock();
     }
   }
 }
```

```java
class RWDictionary {
   private final Map<String, Data> m = new TreeMap<String, Data>();
   private final ReentrantReadWriteLock rwl = new ReentrantReadWriteLock();
   private final Lock r = rwl.readLock();
   private final Lock w = rwl.writeLock();

   public Data get(String key) {
     r.lock();
     try { return m.get(key); }
     finally { r.unlock(); }
   }
   public String[] allKeys() {
     r.lock();
     try { return m.keySet().toArray(); }
     finally { r.unlock(); }
   }
   public Data put(String key, Data value) {
     w.lock();
     try { return m.put(key, value); }
     finally { w.unlock(); }
   }
   public void clear() {
     w.lock();
     try { m.clear(); }
     finally { w.unlock(); }
   }
 }
```

## BlockingQueue

### 实现

包括ArrayBlockingQueue，LinkedBlockingQueue，PriorityBlockingQueue、 SynchronousQueue等实现。它们的区别主要体现在存储结构上或对元素 操作上的不同，但是对于 take 与 put 操作的原理，却是类似的。

### LinkedBlockingQueue 和 ArrayBlockingQueue 的区别

1. 底层实现不同

    LinkedBlockingQueue 底层实现是链表，ArrayBlockingQueue 底层实现是数组

2. 队列容量

    LinkedBlockingQueue 默认的队列长度是 Integer.Max，但是可以指定容量。在入队与出队都高并发的情况下，性能比ArrayBlockingQueue 高很多；

    ArrayBlockingQueue 必须在构造方法中指定队列长度，**不可变**。在<u>只有入队高并发</u>或<u>只有出队高并发</u>的情况下，因为操作数组，且不需要扩容，性能很高。

3. 锁的数量

    LinkedBlockingQueue 有两把锁，可以有两个线程同时进行入队和出队操作，但同时只能有一个线程进行入队或出队操作。

    ```java
    private final ReentrantLock putLock = new ReentrantLock();
    private final Condition notEmpty = takeLock.newCondition();
    private final ReentrantLock takeLock = new ReentrantLock();
    private final Condition notFull = putLock.newCondition();
    ```

    ArrayBlockingQueue 只有一把锁，同时只能有一个线程进行入队和出队操作。

### 使用 BlockingQueue 实现生产者消费者问题

```java
public class ProducerConsumer {

    private static BlockingQueue<String> queue = new ArrayBlockingQueue<>(5);

    private static class Producer extends Thread {
        @Override
        public void run() {
            try {
                queue.put("product");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            System.out.print("produce..");
        }
    }

    private static class Consumer extends Thread {

        @Override
        public void run() {
            try {
                String product = queue.take();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            System.out.print("consume..");
        }
    }
}
```

```java
public static void main(String[] args) {
    for (int i = 0; i < 2; i++) {
        Producer producer = new Producer();
        producer.start();
    }
    for (int i = 0; i < 5; i++) {
        Consumer consumer = new Consumer();
        consumer.start();
    }
    for (int i = 0; i < 3; i++) {
        Producer producer = new Producer();
        producer.start();
    }
}
```

```java
produce..produce..consume..consume..produce..consume..produce..consume..produce..consume.. //注意这里consume两次就转为produce了，因为已经消费完了，队列阻塞了，需要等待生产。同样的，如果生产到上限，队列也会阻塞，等待消费。
```



## 释放锁的时机

#### sleep()不会释放锁，那么其他timed_waiting方法会不会呢？

结论：只有sleep()不会释放锁，sleep结束后不需要争取锁对象，但是wait唤醒后还是需要等待争取到锁对象。释放锁的时机和线程的状态没有关系！

![20201009155748681](../assets/20201009155748681-6821547.png)

#### join()和yield()是否释放锁？

结论：**join()、park()、yield()不会释放当前线程持有的锁！**

1. yield()执行后，线程仍然在runnable状态，不会释放锁。
2. 因为其他线程的join()而进入的waiting状态，也不会释放锁！因为该线程等到上一个线程结束后立刻可以进入runnable状态，不需要争取锁。
3. park()暂时不了解，但是性质和join()应该是一致的，一个是主动的等待，另一个是被动等待。



## Stream 流计算



## 异步回调


## 相关

- `volatile` / 双重校验锁（DCL）的实战用例：[[设计模式 - 单例]]

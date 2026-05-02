# 线程介绍

### 1. 线程相关概念

* 程序（Program)

    是为完成特定任务、用某种语言编写的一组指令的集合（简单说就是写的代码）。

* 进程 (Process)
    ① 进程是指<u>运行中的程序</u>，比如使用的QQ，就启动了一个进程，操作系统回味该进程分配内存空间。当我们使用迅雷，又启动了一个进程，操作系统将会为迅雷分配新的内存空间。

    ② 进程是程序的一次执行过程，或是正在运行的一个程序。是动态过程：有它自身的产生、存在和消亡的过程。

* 什么是线程
    ① 线程是由进程创建的，是进程的一个实体；

    ② 一个进程可以拥有多个线程，就比如迅雷可以同时（包括并发和并行）下载多个文件。

* 其他相关概念
    ① 单线程：同一个时刻，只允许执行一个线程；

    ② 多线程：同一个时刻，可以执行多个线程，比如：一个qq进程，可以同时打开多个聊天窗口，一个迅雷进程，可以同时下载多个文件；

    ③ 并发（cocurrency)：同一个时刻，多个任务交替执行，造成一种“貌似同时”的感觉，简单的说，单核cpu实现的多任务就是并发。
    <img src="assets/image-20230601144300586.png" alt="image-20230601144300586" style="zoom:50%;" />

    ④ 并行 (parallelism)：同一个时刻，多个任务同时执行。多核cpu可以实现并行。并发和并行可能同时存在。

![image-20230601144331255](../assets/image-20230601144331255.png)

* 查看电脑有多少个cpu核
    ```java
    public class CpuNums {
        public static void main(String[] args) {
            Runtime runtime = Runtime.getRuntime();
            //获取当前电脑cpu的数量（核心数）
            int nums = runtime.availableProcessors();
            System.out.println(nums);
        }
    }
    ```



# 线程使用

### 线程的创建

在Java线程创建有两种方式。

![img](../assets/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA5aWI5pav5p2O5YWI55Sf,size_10,color_FFFFFF,t_70,g_se,x_16.png)

#### 1. 继承Thread类，重写run方法

> 任务：
>
> * 编写程序，开启一个线程，该线程每隔一秒，在控制台输出“喵喵，我是小猫咪”。
> * 对上题改进，当输出80次后，结束该进程
> * 使用JConsole监控线程执行情况并画出程序示意图。

```java
public class Thread01 {
    public static void main(String[] args) throws InterruptedException {
 
        //创建Cat对象，可以当做线程使用
        Cat cat = new Cat();
        cat.start();//启动线程-> 最终会执行cat的run方法
 
 
    }
}

// 1. 当一个类继承了Thread类，该类就可以当作线程使用
// 2. 我们会重写run方法，写上自己的业务代码
// 3. run方法： Thread类实现了Runnable接口的run方法
class Cat extends Thread {
 
    int times = 0;
    @Override
    public void run() {//重写run方法，写上自己的业务逻辑
 
        while (true) {
            //该线程每隔1秒。在控制台输出 “喵喵, 我是小猫咪”
            System.out.println("喵喵, 我是小猫咪" + (++times) + " 线程名=" + Thread.currentThread().getName());
            //让该线程休眠1秒 ctrl+alt+t
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            if(times == 80) {
                break;//当times 到80, 退出while, 这时线程也就退出..
            }
        }
    }
}
```

在main里面建立一个循环，此时main内的循环会和main建立的Thread0线程交替执行（并发），进程可以创建线程，线程也可以创建线程。需要注意的是，当主线程执行完毕后，Cat线程执行可能还在继续执行，进程不关闭。直到两个线程都结束后，进程才关闭。

![img](../assets/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA5aWI5pav5p2O5YWI55Sf,size_9,color_FFFFFF,t_70,g_se,x_16.png)

```java
public class Thread01 {
    public static void main(String[] args) throws InterruptedException {
 
        //创建Cat对象，可以当做线程使用
        Cat cat = new Cat();
 
 
 
        cat.start();//启动线程-> 最终会执行cat的run方法
 
      
        System.out.println("主线程继续执行" + Thread.currentThread().getName());//名字main
        for(int i = 0; i < 60; i++) {
            System.out.println("主线程 i=" + i);
            //让主线程休眠
            Thread.sleep(1000);
        }
 
    }
}
 
class Cat extends Thread {
 
    int times = 0;
    @Override
    public void run() {//重写run方法，写上自己的业务逻辑
 
        while (true) {
            //该线程每隔1秒。在控制台输出 “喵喵, 我是小猫咪”
            System.out.println("喵喵, 我是小猫咪" + (++times) + " 线程名=" + Thread.currentThread().getName());
            //让该线程休眠1秒 ctrl+alt+t
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            if(times == 80) {
                break;//当times 到80, 退出while, 这时线程也就退出..
            }
        }
    }
}

```

控制台输出为：

<img src="assets/image-20230601152147103.png" alt="image-20230601152147103" style="zoom:50%;" />



> **问题 为什么调用Start方法，而不是run方法去启动线程？**
>
> ​    run方法就是一个普通的方法, 没有真正的启动一个线程，如果调用cat.run();就会把run方法执行完毕，才向下执行
>
> ​    而调用cat.start();会进行如下的步骤： 
>
> ![img](../assets/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA5aWI5pav5p2O5YWI55Sf,size_20,color_FFFFFF,t_70,g_se,x_16.png)
>
> ```java
>   /*
>     (1)
>     public synchronized void start() {
>         start0();
>     }
>     (2)
>     //start0() 是本地方法，是JVM调用, 底层是c/c++实现
>     //真正实现多线程的效果， 是start0(), 而不是 run🚩
>     private native void start0();
>  */
> ```



#### 2. 实现Runnable接口，重写run方法

Java是单继承的，在某些情况下，一个类可能已经继承了某一个父类，这时候如果想要创建线程只能通过实现接口来创建了。

因为Runable接口当中只有run() 方法，因此不能直接调用start()方法，所以需要一个代理（即新建一个Thread类，将dog当作参数输入）完成该方法的调用。

>  任务：
>
> * 编写程序，该程序每隔1秒，在控制台输出“hi！”，当输出10次后，自动退出
> * 使用Runnable接口的方式实现。
> * Thread02.java
> * P.S: 这里底层使用了设计模式【代理模式】

 因为Runable接口当中只有run() 方法，因此不能直接调用start()方法，所以需要一个代理（即新建一个Thread类，将dog当作参数输入）完成该方法的调用。

```java
public class Thread02 {
    public static void main(String[] args) {
        Dog dog = new Dog();
        //dog.start(); 这里不能调用start
        //创建了Thread对象，把 dog对象(实现Runnable),放入Thread
        Thread thread = new Thread(dog);
        thread.start();
 
    }
}
 
 
class Dog implements Runnable { //通过实现Runnable接口，开发线程
 
    int count = 0;
 
    @Override
    public void run() { //普通方法
        while (true) {
            System.out.println("小狗汪汪叫..hi" + (++count) + Thread.currentThread().getName());
 
            //休眠1秒
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
 
            if (count == 10) {
                break;
            }
        }
    }
}
```

这里使用代码模拟了一下【代理模式】

```java
//线程代理类 , 模拟了一个极简的Thread类
class ThreadProxy implements Runnable {//你可以把Proxy类当做 ThreadProxy
 
    private Runnable target = null;//属性，类型是 Runnable
 
    @Override
    public void run() {
        if (target != null) {
            target.run();//动态绑定（运行类型Tiger）
        }
    }
 
    public ThreadProxy(Runnable target) {
        this.target = target;
    }
 
    public void start() {
        start0();//这个方法时真正实现多线程方法
    }
 
    public void start0() {
        run();
    }
}
```

```java
class Animal {
}
 
class Tiger extends Animal implements Runnable {
 
    @Override
    public void run() {
        System.out.println("老虎嗷嗷叫....");
    }
}
```

```java
public class Thread02 {
    public static void main(String[] args) {
 
        Tiger tiger = new Tiger();//实现了 Runnable
        ThreadProxy threadProxy = new ThreadProxy(tiger);
        threadProxy.start();
 
    }
}
```

> **代理模式**：为其他对象提供一种代理以控制对这个对象的访问。在某些情况下，一个客户不想或者不能直接引用一个对象，此时代理对象可以在客户端和目标对象之间起到中介的作用。

Thread类实现了Runnable接口，同时也接受一个Runnable对象作为参数。这就是一种典型的代理模式，Thread类代理了Runnable接口的实现类。你可以创建一个实现Runnable接口的类，然后把这个类的对象作为参数传递给Thread类的构造函数，Thread类的start方法会调用Runnable接口的run方法。这样做的好处是，你的类不需要直接继承Thread类，可以继承其他类，同时也可以被Thread类所用。

在我们上面的例子中，Tiger就是代理的对象，由于继承了Animal抽象类，他不能直接继承Thread类（我们上面用ThreadProxy来代替Thread类做演示，本质上还是Thread类），Thread是代理。Thread的start方法会调用Tiger的run方法，我们在Tiger的run方法中定义我们自己的任务。这样就实现了代理模式



### 多线程执行

> 任务：编写一个程序，创建两个线程，一个线程每隔1秒输出“hello，world”，输出10次，退出，一个线程每隔1秒输出“hi”，输出5次退出。

```java
public class Thread03 {
    public static void main(String[] args) {
 
        T1 t1 = new T1();
        T2 t2 = new T2();
        Thread thread1 = new Thread(t1);
        Thread thread2 = new Thread(t2);
        thread1.start();//启动第1个线程
        thread2.start();//启动第2个线程
        //...
 
    }
}
 
class T1 implements Runnable {
 
    int count = 0;
 
    @Override
    public void run() {
        while (true) {
            //每隔1秒输出 “hello,world”,输出10次
            System.out.println("hello,world " + (++count));
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            if(count == 60) {
                break;
            }
        }
    }
}
 
class T2 implements Runnable {
 
    int count = 0;
 
    @Override
    public void run() {
        //每隔1秒输出 “hi”,输出5次
        while (true) {
            System.out.println("hi " + (++count));
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            if(count == 50) {
                break;
            }
        }
    }
}
```

<img src="assets/image-20230601162007107.png" alt="image-20230601162007107" style="zoom:50%;" />

注意：线程全部结束，该进程才会结束。



### 继承Thread vs 实现Runnable的区别

（1）从Java的设计来看，通过继承Thread或者实现Runnable接口来创建线程本质上没有区别，因为Thread类本身就实现了Runnable接口；

（2）实现Runnable接口方式更适合多个线程共享一个资源的情况，并且避免了单继承限制。

下图程序当中，线程thread01和thread02就共享了t3。

<img src="assets/image-20230601161453175.png" alt="image-20230601161453175" style="zoom:50%;" />



### 多线程售票问题

> 问题：
>
> 编程模拟三个售票窗口售票100张（SellTicket.java），分别使用继承Thread和实现Runnable方式，并分析有什么问题？

```java
public class SellTicket {
    public static void main(String[] args) {
 
        //测试
//        SellTicket01 sellTicket01 = new SellTicket01();
//        SellTicket01 sellTicket02 = new SellTicket01();
//        SellTicket01 sellTicket03 = new SellTicket01();
//
//        //这里我们会出现超卖..
//        sellTicket01.start();//启动售票线程
//        sellTicket02.start();//启动售票线程
//        sellTicket03.start();//启动售票线程
 
 
        System.out.println("===使用实现接口方式来售票=====");
        SellTicket02 sellTicket02 = new SellTicket02();
 
        new Thread(sellTicket02).start();//第1个线程-窗口
        new Thread(sellTicket02).start();//第2个线程-窗口
        new Thread(sellTicket02).start();//第3个线程-窗口
 
 
    }
}
 
 
//使用Thread方式
 
class SellTicket01 extends Thread {
 
    private static int ticketNum = 100;//让多个线程共享 ticketNum
 
    @Override
    public void run() {
        while (true) {
 
            if (ticketNum <= 0) {
                System.out.println("售票结束...");
                break;
            }
 
            //休眠50毫秒, 模拟
            try {
                Thread.sleep(50);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
 
            System.out.println("窗口 " + Thread.currentThread().getName() + " 售出一张票"
                    + " 剩余票数=" + (--ticketNum));
 
        }
    }
}
 
 
 
//实现接口方式
class SellTicket02 implements Runnable {
    private int ticketNum = 100;//让多个线程共享 ticketNum
 
    @Override
    public void run() {
        while (true) {
 
            if (ticketNum <= 0) {
                System.out.println("售票结束...");
                break;
            }
 
            //休眠50毫秒, 模拟
            try {
                Thread.sleep(50);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
 
            System.out.println("窗口 " + Thread.currentThread().getName() + " 售出一张票"
                    + " 剩余票数=" + (--ticketNum));//1 - 0 - -1  - -2
 
        }
    }
}
```

两种实现方式都可能会出现多售票的情况，因为进程不是同步的。



### 线程终止

#### 1. 基本说明

① 当线程完成任务后，会自动退出；

② 还可以通过使用变量来控制run方法退出的方式停止线程，即通知方式。

#### 2. 应用实例

```java
public class ThreadExit_ {
    public static void main(String[] args) throws InterruptedException {
        T t1 = new T();
        t1.start();
 
        //如果希望main线程去控制t1 线程的终止, 必须可以修改 loop
        //让t1 退出run方法，从而终止 t1线程 -> 通知方式
 
        //让主线程休眠 10 秒，再通知 t1线程退出
        System.out.println("main线程休眠10s...");
        Thread.sleep(10 * 1000);
        t1.setLoop(false);
    }
}
 
class T extends Thread {
    private int count = 0;
    //设置一个控制变量
    private boolean loop = true;
    @Override
    public void run() {
        while (loop) {
 
            try {
                Thread.sleep(50);// 让当前线程休眠50ms
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            System.out.println("T 运行中...." + (++count));
        }
 
    }
 
    public void setLoop(boolean loop) {
        this.loop = loop;
    }
}
```



# 线程方法

### 常用方法第一组

（1）setName //设置线程名称，使其与参数name相同；

（2）getName //返回该线程的名称；

（3）start //使该线程开始执行；Java虚拟机底层调用该线程的start0方法；

（4）run //调用线程对象run方法；

（5）setPriority //更改线程的优先级；

（6）getPriority //获取线程的优先级；

（7）sleep //在指定的毫秒数内让当前正在执行的线程休眠（暂停执行）；

（8）interrupt //中断线程，注意不是终止，如果线程正在休眠，则停止休眠，继续执行。

```java
public class ThreadMethod01 {
    public static void main(String[] args) throws InterruptedException {
        //测试相关的方法
        T t = new T();
        t.setName("老韩");
        t.setPriority(Thread.MIN_PRIORITY);//1
        t.start();//启动子线程
 
 
        //主线程打印5 hi ,然后我就中断 子线程的休眠
        for(int i = 0; i < 5; i++) {
            Thread.sleep(1000);
            System.out.println("hi " + i);
        }
 
        System.out.println(t.getName() + " 线程的优先级 =" + t.getPriority());//1
 
        t.interrupt();//当执行到这里，就会中断 t线程的休眠.
 
 
 
    }
}
 
class T extends Thread { //自定义的线程类
    @Override
    public void run() {
        while (true) {
            for (int i = 0; i < 100; i++) {
                //Thread.currentThread().getName() 获取当前线程的名称
                System.out.println(Thread.currentThread().getName() + "  吃包子~~~~" + i);
            }
            try {
                System.out.println(Thread.currentThread().getName() + " 休眠中~~~");
                Thread.sleep(20000);//20秒
            } catch (InterruptedException e) {
                //当该线程执行到一个interrupt 方法时，就会catch 一个 异常, 可以加入自己的业务代码
                //InterruptedException 是捕获到一个中断异常.
                System.out.println(Thread.currentThread().getName() + "被 interrupt了");
            }
        }
    }
}
```



### 注意事项和细节

1）start底层会创建新的线程，调用run，run就是一个简单的方法调用，不会启动新线程；

（2）线程优先级的范围；

![img](../assets/16926c5a684a4e8a82dbd1401e1bf2fd.png)

（3）interrupt，中断线程，但没有真正的结束线程，所以一般用于中断正在休眠的线程；

（4）sleep：线程的静态方法，使当前线程休眠。



### 常用方法第二组

* yield：线程的礼让
    让出CPU，让其他线程执行，但是礼让的时间不确定，所以不一定礼让成功。

* join：线程的插队
    插队的线程一旦插队成功，则肯定先执行完插入的线程所有的任务。

* 案例
    main线程创建了一个子线程，每隔1s输出hello，输出20次，主线程每隔1s，输出hi，输出20次。要求两个线程同时执行，当主线程输出5次后，就让子线程运行完毕，主线程再继续执行。

```java
public class ThreadMethod02 {
    public static void main(String[] args) throws InterruptedException {
 
        T2 t2 = new T2();
        t2.start();
 
        for(int i = 1; i <= 20; i++) {
            Thread.sleep(1000);
            System.out.println("主线程(小弟) 吃了 " + i  + " 包子");
            if(i == 5) {
                System.out.println("主线程(小弟) 让 子线程(老大) 先吃");
                //join, 线程插队
                //t2.join();// 这里相当于让t2 线程先执行完毕
                Thread.yield();//礼让，不一定成功..
                System.out.println("线程(老大) 吃完了 主线程(小弟) 接着吃..");
            }
 
        }
    }
}
 
class T2 extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 20; i++) {
            try {
                Thread.sleep(1000);//休眠1秒
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            System.out.println("子线程(老大) 吃了 " + i +  " 包子");
        }
    }
}
```



### 课堂练习题



### 用户线程和守护线程



# 线程生命周期



# Synchronized



# 互斥锁



# 死锁


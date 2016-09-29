与Socket及ServerSocket对应，NIO也提供了SocketChannel和ServerSocketChannel两种不同的套接字通道实现。
这两种通道支持阻塞和非阻塞两种模式。

对于高负载，高并发的网络应用，需要使用NIO的非阻塞模式进行开发。

**NIO关键概念**
1：缓冲区buffer
Buffer是一个对象，包含一些要写入或者要读出的数据。 在NIO中，所有的数据都是用缓冲区处理的，读数据时，直接读到缓冲区，写数据时，写入到缓冲区。
缓冲区实质上是个数组，缓冲区提供了对数据的结构化访问以及维护读写位置等信息。最常用的缓冲区是ByteBuffer

2：通道Channel
可以通过通道读取和写入数据，通道和流的主要不同是通道是双向的，流只是在一个方向上移动。通道可以用于读，写，或者同时读写。
实际上，Channel可以分为两大类，用于网络读写的SelectableChannel和处理文件的FileChannel

3：多路复用器Selector
Java NIO编程的基础，多路复用器提供选择已经就绪的任务的能力，Selector会不断的轮询注册在其上的Channel，如果某个Channel上面有新的TCP链接接入，读和写事件，这个Channel就进入就绪状态，会被Selector轮询出来，然后通过SelectionKey可以获取就绪Channel的集合。
一个多路复用Selector可以同时轮询多个Channel，由于JDK使用了epoll代替传统的select实现，所有并没有最大连接句柄1024/2048的限制，意味着只要一个线程负责Selector的轮询，就可以接入上万的客户端。

**AIO**
NIO2.0引入了新的异步通道概念，
通过java.util.concurrent.Future类来表示异步操作的结果
在执行异步操作的时候传入一个java.nio.channels | CompletionHandler接口的实现类作为操作完成的回调。

NIO2.0的异步套接字通道是真正的异步非阻塞I/O， 对应Unix网络编程中的时间驱动I/O(AIO)，它不需要通过多路复用器(Selector)对注册的通道进行轮询既可实现异步读写，从而简化NIO的编程模型。

**Netty**
NioEventLoopGroup: 是个线程组，专门用来处理网络事件。
ServerBootstrap：用于启动NIO服务端的辅助启动类，目的是降低服务端的开发复杂度。
ChannelHandlerAdapter: 用于对网络事件进行读写操作

**分隔符和定长解码器**
TCP以流的方式进行数据传输，上层的应用协议为了对消息进行区分，采用以下4种方式：
1） 消息长度固定 - 累计读取长度总和为Len的报文后，认为读取到了一次完整的信息，计数器置位，重新读取下一报文
2） 将回车符作为消息结束符
3） 将特殊的分隔符作为消息的结束标志
4） 通过在消息头中定义长度字段来标识消息的总长度
Netty提供了4中解码器解决上面的问题
DelimiterBasedFrameDecoder ： 以分隔符做结束标志的消息的解码
FixLengthFrameDecoder： 完成对定长的消息的解码


**编解码技术**
Java序列化仅仅是Java编解码技术的一种，具有种种缺陷，于是衍生出了多种编解码技术和框架，下面介绍如何在Netty

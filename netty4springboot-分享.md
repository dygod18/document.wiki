### 概要

#### 先看看什么是servlet
- servlet 的定义
> Servlet 实际上是定义了一套处理网络请求的规范，所有实现servlet 类，都需要实现它的5个核心方法，其中最主要的是两个生命周期方法 init() 和destory()， 还有一个处理请求的service()方法，

- 那怎么让servlet 运转呢
> servlet必须放到一个servlet 容器内部才能运转

- servlet 规范的核心接口
   - ServletContext：定义了一些可以和Servlet Container交互的方法。
   - Registration：实现Filter和Servlet的动态注册。
   - ServletRequest(HttpServletRequest)：对HTTP请求消息的封装。
   - ServletResponse(HttpServletResponse)：对HTTP响应消息的封装。
   - RequestDispatcher：将当前请求分发给另一个URL，甚至ServletContext以实现进一步的处理。
   - Servlet(HttpServlet)：所有“服务器小程序”要实现了接口，这些“服务器小程序”重写doGet、doPost、doPut、doHead、doDelete、doOption、doTrace等方法(HttpServlet)以实现响应请求的相关逻辑。
   - Filter(FilterChain)：在进入Servlet前以及出Servlet以后添加一些用户自定义的逻辑，以实现一些横切面相关的功能

#### embed tomcat 做了什么事？
- 先介绍几个关键组件
   - Endpoint 用来处理底层的socket 网络连接，即用来实现tcp／ip协议
      - Acceptor 用于监听tcp 连接，并将对应的socket根据状态注册到poller 上
      - Poller 将socket 添加到poller 队列，并且轮询pollers events 队列，将关联的socket交给适当的处理器处理
      - SocketProcessor 等同于一个Worker，用于从socket中读取数据，最后丢给业务代码处理
   - Processor 用于将Endpoint 接收到的socket 封装成request，即用来实现http协议
   - Adaptor 用于将封装好的request交给Container 处理，即将请求适配到Servlet容器进行处理

- 一个浏览器请求进来的处理过程
   - 通过main 函数，启动内置的servlet容器，即tomcat
   - 启动Acceptor 监听tcp 连接，有tcp 连接时，将socket 注册到Poller 的events队列里
   - Poller 会轮训events 队列，当有pollerEvent时，运行pollEvent 的run 方法注册一个OP_READ 事件，（在selector 上注册标记位，标示可读、可写或者有新的连接到来）
   - Poller.processKey 会处理被标记为OP_READ或OP_WRITE的事件，基于给定的状态做不同的处理。实际就是新起一个SocketProcessor处理请求
   - NioEndpoint$SocketProcessor，等同于一个Worker，用于从socket中读取数据，最后丢给业务代码处理。
 ````
            NioEndpoint$Socketprocessor.doRun
                - AbstractProtocol$ConnectionHandler.process
                    - AbstractProcessorLight.process
                        - Http11ProcessorLight.service      // 将
                            - CoyoteAdapter.service
                                - StrandardEngineValve.invoke
                                - ErrorReportValve.invoke
                                - StrandardHostValve.invoke
                                - AuthenticatorBase.invoke
                                - StrandardContextValve.invoke
                                - StrandardWrapperValve.invoke  // 创建一个ApplicationFilterChain 并向其中注入servlet (dispatcherServlet)
                                    - ApplicationFilterChain.doFilter   //Application FilterChain 首先轮询FilterChain 上面的Filter，执行doFilter 方法，然后调用DispatcherServlet.service 交给spring 框架执行接下来的处理逻辑
                                    .
                                    .
                                    .
                                    .
                                        - HttpServlet.service
                                            - FrameworkServlet.service
                                            - FrameworkServlet.doService
                                            - FrameworkServlet.processRequest
                                                - DispatcherServlet.doService
                                                    - ServletServerHttpResponse // 封装了HttpServletResponse，通过AbstractHttpMessageConverter 写入到servletResponse 的outputStream中，
                                                        然后调用flush 方法刷到客户端
            ````
   - 当业务代码处理完以后，获取ServletResponse 的outputstream 将数据写入到buffer 中
   - 调用Outputstream 的flush 方法将数据刷新到socket中
![embed_tomcat启动时序图](http://git.caimi-inc.com/wumu/netty4springboot/uploads/01cd14d27850597724f1874b1691b29b/embed_tomcat启动时序图.png)

#### 基于netty来替换时应该如何做？

- 首先看看netty 能干什么
   - 先看看通常我们基于netty写一个http服务器时，是怎么做的：
      - Netty服务端时序图
![image](http://git.caimi-inc.com/wumu/netty4springboot/uploads/38c959849e29d8e86adc085b1d22ee45/image.png)

        - 1、创建两个NioEventLoopGroup实例，一个用于服务端接口客户端的连接，一个用于进行SocketChannel的网络读写
        - 2、创建ServerBootstrap 对象，它是Netty用于启动NIO服务端的辅助启动类
        - 3、调用ServerBootstrap 的group 方法，将两个NIO线程组当作入参传递到ServerBootstrap中，接着设置创建的channel 为NioServerSocketChannel，它的功能对应于JDK NIO类库中的ServerSocketChannel类。然后配置NioServerSocketChannel类，然后配置NioServerSocketChannel的TCP参数，同时将他的backlog设置为1034（即Accept queue），最后绑定ChildChannelHander用于处理I/O事件
        - 4、调用ServerBootstrap的bind方法绑定监听端口，随后，调用它的同步阻塞方法，sync等待绑定操作完成。完成之后Netty会返回一个ChannelFuture，它的功能类似于JDK中的java.util.concurrent.Future，主要用于异步操作的通知回调。
        - 5、使用f.channel().closeFuture().sync() 方法进行阻塞，等到服务端链路关闭后main函数才退出
        - 6、调用NIO线程组的shutdownGracefully 进行优雅退出，他会释放跟shutdownGracefully 相关联的资源

   - 几个组件
      - EmbeddedNettyFactory // 核心类，实现自spring的EmbeddedServletContainerFactory，用于生产时调用ServletContextInitializer 的onstartup对ServletContext进行初始化配置
      - NettyContainer  // 用于启动netty容器
          - HttpServerCodec  // HttpRequestDecoder 和 HttpResponseEncoder 的组合，实际就是字节数组转化为HttpMessage
          - ServletContentHandler  // 将HttpMessage 封装为 HttpServletRequest 和 HttpServletResponse 方便交给spring 框架做处理
          - RequsetDispatcherHandler // 将封装好的HttpServletRequest 和 HttpServletResponse 分发给对应的servlet 处理，实际就是dispatcherServlet
      - NettyServlettRegistration  // 继承自ServletRegistration.Dynamic 用于向context 中注册servlet mapping，以及动态注入Servlet
      - SimpleFilterChain  // 实现自FilterChain，引用了servlet，在做完filter逻辑后调用servlet.service
      - NettyServletRequest  // 实现HttpServletRequest接口，引入ServletInputStream，servletContext方便用于对输入数据做一些额外处理
      - NettyServletResponse // 实现HttpServletResponse 接口，引入ServletOutputStream，主要用于回写业务处理的结果到ServletOutputStream中
      - NettyResponseOutputStream  // 继承自ServletOutputStream，引入了ChannelHandlerContext，用于将结果回写到ByteBuf 中
      - NettyResponseInputStream // 继承自ServletInputStream，方便对输入流做额外处理

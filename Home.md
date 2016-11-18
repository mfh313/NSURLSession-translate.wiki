Welcome to the -translate wiki!

https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/#//apple_ref/doc/uid/TP40013435-CH1-SW7

NSURLSession这个类和它相关的类提供API接口来下载文档，这些API提供一系列丰富代理方法来支持鉴权或者让你的APP支持在后台下载即使你的app不在运行或者正在挂起。
NSURLSession通过传输层的代理服务器和网关支持数据，文件，ftp，http和https等模式。你也可以用来支持自定义的网络协议和链接模式。
使用NSURLSession的API，你的应用能创建一个或者多个会话，每个会话都对应一组相关的数据传输任务。举个例子，你在写一个网页浏览器，你的app会创建一个会话在一个tab页面或者窗口，或者一个sesson用来交互另外一个用来后台下载。在每个会话中，你的app加入一系列任务，每个任务代表一个URL连接的请求（满足http的重定向如果有必要）。
在一个给定URL的会话中的任务共享一个会话注册的对象，这个对象描述了连接的行为，比如对于一个域名的同时最大的连接数，是否支持通过手机网络连接等等。会话的行为决定了当你创建注册对象时候的方法。

单例sharedSession(没有配置对象)是对应基础请求的。它不如自己创建的会话一样可定制，但是是个好的开始点如果你做很少的要求。你使用sharedSession方法来调用这个会话。
默认的session和sharedSession类似，但是可以用代理获得数据。你能用NSURLSessionConfiguration 的defaultSessionConfiguration方法创建一个默认的会话配置。
Ephemeral sessions（短暂的会话）和默认的会话类似，但是不写缓存，cookies和证书到硬盘，你能用NSURLSessionConfiguration 的ephemeralSessionConfiguration 方法创建一个短暂的会话配置。
Background sessions（后台会话）能够在app不运行的时候在后台上传或者下载文件。你能用NSURLSessionConfiguration 的backgroundSessionConfiguration: 方法创建一个后台的会话配置。
     会话配置对象也包含URL缓存，Cookie存储对象，这些东西会用在发起请求或者处理响应时候根据配置和请求类型用到。
     在一个会话里面的多个任务共享一个代理，这个代理可以让你提供或者获取信息当各种事件发生时。比如当认证失败，当数据从服务器返回，当数据准备缓存等等。对于所有的后台上传或者下载，你必须提供遵循
NSURLSessionDownloadDelegate协议的代理，否则，你不需要使用代理提供的特性，你能使用这些接口设置delegate为nil当创建一个会话的时候。
     重要：
     session对象强引用代理对象直到你的app退出或者明确session无效。如果不使session失效，你的app会内存泄露直到它退出。
在会话内，你可以创建任务可选上传数据到服务器，然后从服务器同步数据，无论是一个文件在在硬盘上或者内存中一个或者多个NSData对象。NSURLSession接口提供三种类型的任务：
   Data tasks 用NSData对象发送和接收数据。Data tasks预期是短的，经常与服务器交互的。
       Upload tasks和data tasks类似，但是他们也发送数据，支持app不运行时在后台上传。
       Download tasks以文件的形式获取数据。支持后台下载文件即使app没有运行。
       和大部分的网络api一样。 NSURLSession的接口是异步的。它返回数据有两种方式取决于调用的方法。
       1.当转移结束后完成的block内执行。
       2.转移结束，当数据到达，session的代理方法被调用。
     此外，为了传递信息给代理。 NSURLSession的api提供状态和进度属性，如果需要做出决策基于当前任务的状态。
URL sessions支持取消，重新开始，恢复和挂起任务同时提供唤醒，挂起，取消的能力。
URL Session的类层次：
NSURLSession的接口包含如下类（嵌套显示子类关系）
NSURLSession 一个会话对象
NSURLSessionConfiguration在session初始化时用的一个注册对象
NSURLSessionTask 一个session中任务的基础类。
     NSURLSessionDataTask 获取一个URL的内容作为NSData的任务。
               NSURLSessionUploadTask 一个任务用于上传任务，然后获取URL里面的内容作为NSData的对象。
  NSURLSessionDownloadTask 一个任务获取URL的任务作为一个临时的文件在硬盘上。
  NSURLSessionStreamTask 一个任务用来建立TCP/IP连接。
此外，NSURLSession的API提供四个协议方法，你的app能实现和提供更细粒度的控制通过session和任务行为。
NSURLSessionDelegate 提供代理方法去处理session层次的事件。
NSURLSessionTaskDelegate   定义代理方法去处理任务层次的事件对于所有的任务类型。
NSURLSessionDataDelegate   定义代理方法去处理任务层次针对NSdata和上传任务。
NSURLSessionDownloadDelegate 定义方法去处理任务层次针对下载任务。
NSURLSessionStreamDelegate—定义代理方法去处理任务针对流事件。

最后，NSURLSession的api提供一些列类普遍用于其他API比如NSURLConnection和NSURLDownload。这些类包含如下：
NSURL   包含网址的一个对象。
NSURLRequest 封装元数据和一个URL请求相关，包含URL，请求方法和其他。
NSURLResponse 封装服务器对于一个请求的响应相关的元数据，比如MIME类型和长度。
     NSHTTPURLResponse   加入额外的数据针对HTTP请求，比如响应头。
NSCachedURLResponse 一个NSURLResponse对象的封装，和服务器响应的实际body数据一直存在，用于缓存的目的。

Using an URL Session
用NSURLSession类去发起请求，
1.创建一个会话配置。对于后台的会话，这个配置必须包含一个独有的标识符。保存这个标识符，用这个标识符重新关联会话，如果你的app崩溃或者终止或者挂起。
2.创建一个会话，指定一个配置对象，代理可选。
3.在会话中创建任务对象，每个表示一个请求资源。这些任务对象是NSURLSessionTask，NSURLSessionDataTask，NSURLSessionUploadTask或者NSURLSessionDownLoadTask的子类，取决于你试图实现的行为。
     每个任务开始时候都是挂起状态，在你调用resume方法后，才开始下载指定的资源。
在你启动一个任务后，会话调用代理方法，
1.如果服务器的初始化握手需要连接级别的认证，比如SSL客户端证书。NSURLSession调用URLSession:task:didReceiveChallenge:completionHandler:或者 URLSession:didReceiveChallenge:completionHandler:
2.如果任务的数据是流，NSURLSession对象调用URLSession:task:needNewBodyStream: 去获得从请求中提供body数据的NSInputStream对象。
3.在上传内容到服务器的初始化过程中，代理定期收到URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:回调报告上传的进度。
4.服务器发送响应。
5.如果响应指示认证是需要的，会话调用代理方法URLSession:task:didReceiveChallenge:completionHandler: 然后返回第二步。
6.如果响应是一个HTTP重定向的响应，会话对象调用URLSession:task:willPerformHTTPRedirection:newRequest:completionHandler: 代理方法调用提供的completion hanger block。或者提供一个NSURLRequest对象，新的NSURLRequest对象重定向到不同的连接，或者空（把重定向的响应body数据作为一个可用的响应，然后返回作为结果）。
          1.如果你决定满足重定向，返回步骤2.
          2.如果代理不实现这个方法，这个重定向随访到最大数量的重定向。
7.对于一个重新下载的任务通过调用downloadTaskWithResumeData: 或者downloadTaskWithResumeData:completionHandler:创建。NSURLSession调用代理方法 URLSession:downloadTask:didResumeAtOffset:expectedTotalBytes: 方法通过一个新的任务对象。
8.对于一个data的任务，NSURLSession对象调用代理方法 URLSession:dataTask:didReceiveResponse:completionHandler: 决定是否去转换data任务到下载任务，然后调用completion的回调去继续下载接收或者下载数据。
     如果你选择去转换data任务到下载任务，NSURLSession调用URLSession:dataTask:didBecomeDownloadTask: 把新的下载任务作为参数。在这个调用之后，代理不再接收从data task的回调，然后开始接收从下载任务的回调。
9.在服务器传输的过程中，代理会周期性的收到任务级别的回调来报告传输的进度。
     对于data task，会话调用代理方法 URLSession:dataTask:didReceiveData: 报告实际接收到的数据块。
     对于下载任务，调用URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite: 和成功写入硬盘的二进制数据。如果用户需要暂停下载，通过调用 cancelByProducingResumeData: 取消任务。
     接着，如果用户需要重启下载，传递已返回的数据恢复调用downloadTaskWithResumeData: 或者 downloadTaskWithResumeData:completionHandler: 去创建一个新的下载去继续下载。（然后进入步骤1）
10.对于data task，NSURLSession对象调用代理方法URLSession:dataTask:willCacheResponse:completionHandler:app端然后决定是否需要去允许缓存，如果你不实现这个方法，默认的行为是用会话配置对象描述的缓存策略。
11.如果响应是多编码的，会话会调用didReceiveResponse 方法，后面会有0个或者多个didReceiveData，如果发生了，调到步骤8。
12.如果下载任务成功完成，session对象调用URLSession:downloadTask:didFinishDownloadingToURL: 方法和一个临时文件的位置。你必须读取响应的数据从这个文件或者移动它到一个永久的地址在代理方法返回之前。
13.当任务结束后，session对象调用代理方法URLSession:task:didCompleteWithError:携带一个错误的对象或者空对象。
          如果下载任务能被恢复，NSError对象的userInfo对象包含以NSURLSessionDownloadTaskResumeData为key的值，你能传递这个值去调用downloadTaskWithResumeData: 或者 downloadTaskWithResumeData:completionHandler: 去创建新的下载任务去继续存在的下载。
          如果任务不能被回复，你必须创建新的下载任务在开始的时候去重启事务。
          在任何情况下。除了服务器的错误，任何传输失败的原因，跳转到步骤3（创建和恢复task对象）
     备注：NSURLSession不会通过错误参数报告服务器错误，你的代理接收到的错误参数是客户端的错误，比如不能解决域名或者连接到域名。
               服务器端的错误是通过 NSHTTPURLResponse对象中的HTTP的状态码报告的。
14.如果你不再需要session。你能让它无效通过调用invalidateAndCancel方法或者finishTasksAndInvalidate，如果你不让它失效，它会自动消失当APP终止。
          在session失效后，当所有的任务被取消或者结束。session调用代理方法URLSession:didBecomeInvalidWithError: ，当代理方法返回后，session解除和代理的强引用。
     如果你的app取消了一个正在下载的任务，NSURLSession调用代理方法URLSession:task:didCompleteWithError: 作为一个错误发生。

后台传输思考
重启app是比较昂贵的，一些特性是不可用的在后台session中。因此，
session必须提供代理用于事件传递。因为app可能退出或者重启当正在传输的时候，completion handler blocks是不支持的。
只支持HTTP和HTTPS协议，其他网络协议是不支持的，包含其他自定义的协议。
只有上传和下载任务是支持的。
重定向总是支持的。
后台并发的传输数量是限制的。
当遇到系统限制时候后台任务可能被取消，这就是说，一个长时间运行的任务不是在一段时间发送或者接收中的，它可能被取消或者恢复，所以，如果可能，让传输是可以恢复的是重要的。
如果后台传输是在app在后台时候初始化的，这个任务被任务是可以只有支配的，换句话说，在会话中的一个任务的，配置对象的discretionary 属性是真。

NSCopying 行为
session和任务对象遵从NSCopying协议如下；
当app复制了一个session对象或者任务对象，你获取的是同样的对象。
当app复制了配置对象，你获取的是新的备份，你能独立修改它。

线程安全
URL session的接口本身是全部线程安全的。你能任意创建会话或者任务在任意线程内容中。当你的代理方法调用提供的completion handler，工作自动在正确的代理队列中执行。


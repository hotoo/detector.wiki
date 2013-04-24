
# Internet Explorer


## 兼容模式

1. 收集客户端环境信息用于统计。
    这种情况下，应该尽量返回真实的客户端信息：IE9 兼容模式下，浏览器应该仍然是 IE9。
2. 判断客户端环境做兼容性处理。
    这种情况下，IE9 应该识别位 IE7 或其 Trident 5 做相应降级。

实际浏览器兼容模式下，会修改 userAgent 信息来宣告浏览器信息，但是只是修改 userAgent
中的浏览器版本信息，内核版本保持不变。

但是实际浏览器是使用不同的渲染引擎，而不是浏览器。



      // IE9
      // http://beamnote.com/2010/site-pinning-of-ie9.html
      //添加到开始菜单：window.external.msAddSiteMode;
      //是否第一次使用Site Pinning：window.external.msIsSiteModeFirstRun;
      //
      //external.menuarguments
      //window.external.msIsSiteMode()
      //external.msSiteModeShowJumpList()
      //external.msSiteModeClearJumpList()
      //external.msSiteModeCreateJumpList()
      //external.msSiteModeAddJumpListItem()

      //IE10
      //http://blogs.msdn.com/b/ie/archive/2012/03/02/web-platform-features-in-windows-consumer-preview.aspx
      //ArrayBuffer
      //http://www.khronos.org/registry/typedarray/specs/latest/
      //http://msdn.microsoft.com/en-us/library/ie/br212485(v=vs.94).aspx
      //https://developer.mozilla.org/en-US/docs/JavaScript/Typed_arrays
      //http://blog.csdn.net/hfahe/article/details/7421203



## 延伸阅读

* [The Internet Explorer 8 User-Agent String (Updated Edition)](http://blogs.msdn.com/b/ie/archive/2009/01/09/the-internet-explorer-8-user-agent-string-updated-edition.aspx)
* [定义文档兼容性](http://msdn.microsoft.com/zh-cn/library/cc288325(VS.85\).aspx)
* [documentMode property](http://msdn.microsoft.com/library/cc196988.aspx)
* [compatMode property](http://msdn.microsoft.com/library/ms533687.aspx)

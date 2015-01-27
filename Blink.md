
# Blink

Chrome 28+ 和 Opera 14+ 会使用 Blink 渲染引擎，但是目前 Chrome 没有在
User-Agent 中修改渲染引擎名称的计划。

## 名称由来

"Blink" is an acronym of "Bruce Lawson in nice knickers".

## 使用情况

直到 Chrome 28.0.1464.0 开发版中还是使用 Webkit。

chrome://version

```
Google Chrome: 28.0.1464.0 (Official Build 192202) canary
           OS: Windows
       Webkit: 537.36 (@147504)
   JavaScript: V8 3.17.15.4
        Flash: 12.7.700.152
   User Agent: Mozilla/5.0 (Windows NT 6.2; WOW64) AppleWebKit/537.36 (KHTML, like Gekco) Chrome 28.0.1464.0 Safari/537.36
```

```
Google Chrome: 28.0.1469.0 (Official Build 192780) canary
           OS: Windows
        Blink: 537.36 (@147749)
   JavaScript: V8 3.17.16
        Flash: 12.7.700.152
   User Agent: Mozilla/5.0 (Windows NT 6.2; WOW64) AppleWebKit/537.36 (KHTML, like Gekco) Chrome 28.0.1469.0 Safari/537.36
```

## 识别方法

```js
window.chrome && "CSS" in window
```

另外，只有 Blink 使用 537.36 版本号，从 Chrome 28，至 Chrome 39，只有 Build 版本有变化。

```
Google Chrome	39.0.2171.95 (正式版本) 
      修订版本	86b48442d063e82f94969f5439badf11c9baeacc-refs/branch-heads/2171@{#461}
      操作系统	Mac OS X 
        Blink	537.36 (@186555)
   JavaScript	V8 3.29.88.17
        Flash	16.0.0.235
      用户代理	Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.95 Safari/537.36
```

## 参考

* [Blink](http://www.chromium.org/blink)
* [Blink: A rendering engine for the Chromium project](http://blog.chromium.org/2013/04/blink-rendering-engine-for-chromium.html)
* [Developer FAQ](http://www.chromium.org/blink/developer-faq)
* [Q&A Video](http://www.youtube.com/watch?v=TlJob8K_OwE#t=22m11s)
* [How to detect Blink in Chrome](http://stackoverflow.com/questions/20655470/how-to-detect-blink-in-chrome)
* [It’s here: Google replaces WebKit version ID with Blink in latest Chrome build](http://thenextweb.com/google/2013/04/08/its-here-google-replaces-webkit-with-blink-in-latest-build-of-chrome/)
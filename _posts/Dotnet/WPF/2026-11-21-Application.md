---
categories: WPF
---

# Application

应用

`ShutdownMode` 

*   `OnLastWindowClose` 默认,最后一个窗口关闭,应用则关闭.
*   `OnMainWindowClose` 主窗口关闭则应用关闭
*   `OnExplicitShutdown` 明确关闭,只有调用关闭方法才关闭.

## 关闭

常规三种.

* `Close()` 关闭当前窗口
* `Application.Current.Shutdown()` 关闭应用,但是无法关闭手动创造的后台线程.
* `Environment.Exit(0)` 强制关闭.所有线程和资源都被清理
 
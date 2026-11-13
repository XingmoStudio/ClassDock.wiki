# 调试事件（手动触发事件）

本页列出 **测试与调试** 页面中「手动触发事件」功能支持的所有事件。

## 使用方法

1. 打开「设置」→「测试与调试」→「手动触发事件」。
2. 在输入框中输入事件名称（如 `app.throw`），或从自动建议中选择。
3. 点击「触发」或按回车。
4. 在二次确认对话框中，确认风险提示后点击「运行」。

事件名称大小写不敏感。未找到的事件会提示前往本页查询。

---

## 事件总览

> [!WARNING]
> 直接运行可能造成意想不到的结果，仅适用于复现测试。


| 分类 | 事件名 | 说明 | 风险 |
|------|--------|------|------|
| app | `app.exit` | 退出 ClassDock | 🔴 危险 |
| app | `app.restart` | 重启 ClassDock | 🔴 危险 |
| app | `app.throw` | 抛出未处理异常，验证崩溃处理逻辑 | - |
| app | `app.gc` | 强制执行一次垃圾回收 | - |
| log | `log.info` | 写入一条信息级别测试日志 | - |
| log | `log.warn` | 写入一条警告级别测试日志 | - |
| log | `log.error` | 写入一条错误级别测试日志 | - |
| log | `log.other` | 写入一条「其他」级别测试日志 | - |
| config | `config.reload` | 从磁盘重新加载配置文件 | - |
| config | `config.save` | 立即将当前设置写入配置文件 | - |
| config | `config.reset` | 删除配置文件并重启，恢复默认值 | 🔴 危险 |
| theme | `theme.apply` | 重新应用当前主题到所有窗口 | - |

---

## app · 应用

### `app.exit`

退出 ClassDock。

- **风险**：🔴 危险
- **效果**：调用 `Environment.Exit(0)`，立即终止当前进程。

### `app.restart`

重启 ClassDock。

- **风险**：🔴 危险
- **效果**：拉起一个新实例（携带 `--crash-restart` 参数以跳过单实例检查），然后退出当前进程。

### `app.throw`

抛出一个未处理异常，用于验证崩溃处理逻辑是否生效。

- **风险**：-
- **效果**：抛出 `InvalidOperationException("由调试事件 app.throw 主动抛出的测试异常。")`。会被应用的全局异常处理器捕获，并按当前「崩溃行为」设置（显示错误 / 静默退出 / 静默重启）处理。

### `app.gc`

强制执行一次垃圾回收。

- **风险**：-
- **效果**：调用 `GC.Collect()` → `GC.WaitForPendingFinalizers()` → `GC.Collect()`，并返回当前托管堆大小（KB）。

---

## log · 日志

以下四个事件均向 `app.log` 写入一条对应级别的测试日志，可在「查看日志」中查看。

### `log.info`

写入一条信息级别（Info）的测试日志。

### `log.warn`

写入一条警告级别（Warning）的测试日志。

### `log.error`

写入一条错误级别（Error）的测试日志。

### `log.other`

写入一条「其他」级别（Other）的测试日志。

---

## config · 配置

### `config.reload`

从磁盘重新加载配置文件，覆盖当前内存中的设置。

- **风险**：-
- **效果**：调用 `AppSettings.Reload()`，重新读取 `data\Config.json`。

### `config.save`

立即把当前内存中的设置写入配置文件。

- **风险**：-
- **效果**：调用 `AppSettings.Save()`，写入 `data\Config.json`。

### `config.reset`

删除配置文件并重启，所有设置恢复默认值。

- **风险**：🔴 危险（不可撤销）
- **效果**：删除 `data\Config.json`，然后重启应用。主题、强调色、批注与实验项设置都会恢复到默认值。

---

## theme · 主题

### `theme.apply`

重新应用当前主题设置到所有窗口。

- **风险**：-
- **效果**：调用 `AppTheme.Reapply()`，重新计算强调色画刷并同步到所有已接入主题服务的窗口（明暗、强调色资源字典）。

---

## 新增事件

事件注册表位于 `DebugEvents.cs`，在 `RegisterBuiltins()` 中调用 `Register(...)` 即可添加：

```csharp
Register(new DebugEventInfo(
    "your.event",          // 事件名称（触发时输入）
    "category",            // 分类标签
    "事件说明",             // 人类可读描述
    _ => {
        // 执行逻辑，返回结果文本
        return Task.FromResult("执行完成。");
    },
    isDangerous: false));  // 是否为高风险操作
```

添加后，事件会自动出现在调试页的可用事件列表和输入框自动建议中，无需修改 UI 代码。
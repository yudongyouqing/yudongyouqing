# 关于我 👋

> 充满鲜花的世界到底在哪里，如果它真的存在那么我一定会去。

[![Blog](https://img.shields.io/badge/Blog-Can%20you%20feel%20my%20world-0f766e?style=flat-square)](https://yudongyouqing.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-yudongyouqing-24292f?style=flat-square&logo=github)](https://github.com/yudongyouqing)
[![Go](https://img.shields.io/badge/Golang-Backend-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)

你好，我是 **clearlove13**。

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=0F766E&vCenter=true&width=420&lines=Go+%E5%90%8E%E7%AB%AF%E5%BC%80%E5%8F%91%3B%E5%BA%95%E5%B1%82%E5%8E%9F%E7%90%86%E7%88%B1%E5%A5%BD%E8%80%85%3BACMer%3Blol%E6%B5%B7%E6%96%97%E5%A4%A7%E7%8E%8B)](https://git.io/typing-svg)


## 开源贡献 🧩

### 已合并

| 项目 | 工作 |
| --- | --- |
| MyGo [#4752](https://github.com/egoist/mygo/pull/4752) / [#4753](https://github.com/egoist/mygo/pull/4753) | 文本选区边缘滚动（`edgeScroll.drag`）：虚拟化容器将 `follow` 延后到 `e.beforeLayout`（配单飞 `waiting` 保护与 `alive`/`on` 校验），修复新滚入行落后一帧及到顶漏选首行（#4363）；新增 `engine.common` 从包裹选区两端的内层容器起按轴向外查找，支持 `Selectable` 内部嵌套滚动容器边缘滚动（#4364）。 |
| [Raven #1489](https://github.com/EverMind-AI/Raven/pull/1489) | 结构化记录单轮结束原因：`LoopOutcome` 新增 `stopped_by`（含 `action_blocked` 等五类提前终止码）与 `failure`（模型错误分类或空回复类型），取最终尝试一次写入并贯通 hook `turn_end`、`session.turn` trace span、轨迹详情与导出页标签；关闭空回复恢复时的无工具空响应统一记为 `error`。 |
| [teamai-cli #996](https://github.com/Tencent/teamai-cli/pull/996) | 代码图谱补上 Scala：采集器白名单 `.scala` 并标记 `Main.scala`/`App.scala` 为关键文件，新增 Scala 抽取器，Java/Scala 混合项目不再产出只含 Java 的图。 |
| [3x-ui #6830](https://github.com/MHSanaei/3x-ui/pull/6830) | `XUI_ENABLE_FAIL2BAN=false` 不再导致客户端 IP 停止记录：env 变量只门控封禁执行，扫描与在线统计照常入库，Windows 路径同样停用。 |
| [FreeSWITCH #3201](https://github.com/signalwire/freeswitch/pull/3201) | partner uuid 读取带 `dup=TRUE`，bridged 通话每个 CNG 帧都把 `signal_bond` 重复分配进 session pool，静默腿（MOH/DTX）按帧率泄漏内存；改 `dup=FALSE` 在 `profile_mutex` 锁内直读。修复方案由维护者整合至 #3311 合入（#3201 随之关闭，未署 Co-author）。 |

### 待合并

| 项目 | 工作 |
| --- | --- |
| [MyGo #4755](https://github.com/egoist/mygo/pull/4755) | 去除 `ui/touch.go` 中 `dragsPress`/`takesVerticalDrag` 的宽高比启发式（#4416），经共享 `fingers.drags` 让未显式声明 `DragAxis`/`DragWhere` 的 `OnPointer` 元素无视形状将触摸拖动让渡给可滚动外层容器；并补全非固定 `Table` 表头（`panX`）与缩放态 `mobile.Zoomable` 的轴声明。 |
| [tailcat #209](https://github.com/tailscale/tailcat/pull/209) | 修复服务端以相同密钥重启后 `tailcat forward` 客户端拨号无法恢复（#159）：空闲期每 30s 周期重注册并给拨号加超时重注册以重建服务端 peer 状态，收到确认后先重跑 WireGuard 握手与端点通告再唤醒拨号器，同时串行化惰性启动与关闭并保留实例 ID 以失效旧直连路径。 |


## 最近文章 ✍️

<!-- BLOG-POST-LIST:START -->
- [Claude 的记忆系统：显著性、做梦，和 MEMORY.md 的前 200 行](https://yudongyouqing.github.io/2026/11/16/claude-memory-takeaways/)
- [GoFrame 数组参数静默绑定失败：比不支持更坑的半吊子支持](https://yudongyouqing.github.io/2026/10/20/goframe-indexed-array-binding/)
- [Go 语言中的 defer：常见用法与避坑指南](https://yudongyouqing.github.io/2026/10/20/go-defer/)
- [一个流水水水水账](https://yudongyouqing.github.io/2026/06/16/yi-ge-liu-shui-shui-shui-zhang/)
- [中文分词-最大匹配算法](https://yudongyouqing.github.io/2026/06/04/%E4%B8%AD%E6%96%87%E5%88%86%E8%AF%8D-%E6%9C%80%E5%A4%A7%E5%8C%B9%E9%85%8D%E7%AE%97%E6%B3%95/)
<!-- BLOG-POST-LIST:END -->


## 活跃度 📈

![](./profile-3d-contrib/profile-season-animate.svg)



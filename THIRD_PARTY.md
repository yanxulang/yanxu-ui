# 第三方与上游依赖

言界 2.0 只直接依赖：

| 包 | 版本与修订 | 许可 | 用途 |
| --- | --- | --- | --- |
| `yanxu-platform` | 2.0.0；`5171c26954dead28471ab9bd06e0ca4bdad5ed3c` | MIT OR Apache-2.0 | 平台原语、文字和绘制 |
| `言据` | 2.0.0；`575a538482c7c664a1ca1836b0cd6749c0488ac6` | MIT | 主题配置、模式和 JSON 转换 |

言界主体为纯言序，不直接链接其他原生库。言台的 Rust 窗口、绘制、字体和图片依赖及安全
例外记录在言台 Release 的 `THIRD_PARTY.md`、`SECURITY.md` 和 `deny.toml` 中；发布制品的
SHA-256 由言台 Release 提供并写入目标平台锁文件。

仓库自身采用 MIT OR Apache-2.0 双许可。GitHub Actions 的 checkout、upload-artifact 和
download-artifact 均固定 40 位提交，不跟随浮动标签。清单、锁、源码包导入、许可证摘要、
工作流引用和自有原生库扫描的机器结果见
[`api/supply-chain-v1.json`](api/supply-chain-v1.json)，策略任务会重新生成并逐字节比较。

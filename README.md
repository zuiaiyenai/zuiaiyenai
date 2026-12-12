# 你好，我是 zuiaiyenai 👋

我做 **Java 后端与 AI 应用开发**。最近在研究一个问题：当模型给不出可靠答案时，业务流程怎么继续？

## 从一笔售后申请看起

假设用户说「耳机左边没声音」，只上传了一张外观照片。照片能看出外壳有没有破损，却无法证明耳机能否正常播放。系统该怎么补问，什么时候该交给人工？

在我参与二次开发的 [电商售后智能客服系统](https://github.com/zuiaiyenai/ecommerce-after-sales-system) 中，Python Agent 检索售后规则、分析凭证并提出建议，Java 服务校验权限和工单状态，决定能否执行。异步审核通过 Outbox 和 Kafka 传递事件。

[看小程序界面](https://github.com/zuiaiyenai/ecommerce-after-sales-system/blob/main/docs/demo/FRONTEND_SHOWCASE.md) · [读系统架构与数据流](https://github.com/zuiaiyenai/ecommerce-after-sales-system/blob/main/docs/architecture/SYSTEM_ARCHITECTURE.md)

## 语音与对话应用

| 项目 | 我关注的问题 | 技术 |
| --- | --- | --- |
| [智韵教声](https://github.com/zuiaiyenai/hdyenai-zhiyunjiaosheng) | 教师如何先校对字幕，再生成换声视频？耗时任务如何查询进度和取消？ | Spring Boot · FunASR · GPT-SoVITS |
| [伴语](https://github.com/zuiaiyenai/emotion-companion) | 如何区分倾诉和知识提问？哪些对话和记忆会发给模型？ | FastAPI · LangGraph · Vue |

如果你也在做 Java 后端，可以看看 [hmdpplus 的验证方案](https://github.com/zuiaiyenai/hmdpplus/blob/main/docs/stage-10-verification.md)，里面记录了如何对比多级缓存的延迟，以及如何在故障恢复后核对订单和库存。

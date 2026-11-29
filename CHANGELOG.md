# Changelog

## 0.2.2

- `newTurn` 生成稳定的 `clientKey` 与初始 `userMsg.createTime`，并在 `replaceRunTurn` / 断线恢复 / 快照合并中保留，避免发送拿到 `runId` 后触发组件重建与时间戳闪动。
- `engine.send` 在推入乐观轮后立即 `notify()`，消除发出消息后的首帧空等。
- 放宽 `ChatMessage.createTime` 类型为 `string | number`，与后端实际返回格式对齐。

## 0.2.1

- 补齐 `ai.run.media.gated` 的 v1 → legacy 事件映射，避免标准事件覆盖后被客户端忽略。
- 显示媒体门控和上下文溢出的时间线摘要。
- 增加对应协议映射与状态机回归测试。

## 0.2.0

- 新增个人文件、知识库（含处理进度 SSE 与知识图谱）、资源/技能三组无 UI 服务。
- 收紧 HTTP 适配器与公开 DTO 类型，移除公共接口中的隐式 `any`。
- Vue 组合式函数支持在组件外安全创建，不再产生生命周期警告。
- 修正 Vue 子路径的安装文档。

## 0.1.1

- Vue 适配层对运行中的 turn/step 生成响应式快照，流式回复无需刷新即可显示。

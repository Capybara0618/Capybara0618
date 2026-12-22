<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./moon-mobile.svg">
  <source media="(max-width: 640px)" srcset="./dawn-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./moon.svg">
  <img width="100%" src="./dawn.svg" alt="黄金椰猪 · Capybara0618 | AI Agent 开发 · AI 全栈 · Java 后端 | 杭州湖畔的水豚">
</picture>

<details>
<summary>我怎么把 AI Agent 用到实际业务里？</summary>

**Agent 怎么排查设备离线？**  
多台设备同时离线时，Agent 通过只读工具查询故障发生时的网络拓扑，找出这些设备共用的上游节点，并给出排查依据。

**从用户提问到售后处理，前后端怎么配合？**  
用户在商城里提出问题，Agent 查询订单和物流，检索售后规则。前端同步展示处理进度，商家可以在审批页核对退款方案。

**谁来决定能不能退款？**  
Agent 提供建议，Java 后端校验授权，必要时转交人工审批。我用 70 个订单、80 条订单明细做了模拟测试，未出现重复退款或超额退款。

</details>

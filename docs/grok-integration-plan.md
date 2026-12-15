# Grok Integration Plan

How we plan to plug Grok into Youyou Studio's agent workflows, and how we will judge whether it actually helps.

呦呦工作室计划把 Grok 接进现有 Agent 工作流的方式，以及我们判断它到底有没有用的标准。

## Use cases / 使用场景

1. **Real-time X-aware research** — track fast-moving AI topics on X, summarize what changed, and flag posts worth replying to.
   实时 X 信息研究：跟踪 AI 热点变化，整理成可直接用的简报，并标出值得回复的帖子。
2. **Content drafting** — first drafts for our weekly AI posts on X, rewritten by a human before publishing.
   内容草稿：为每周的 AI 帖子出初稿，发布前人工改写。
3. **Support automation** — answer common customer questions about AI subscriptions and setup, with a human taking over anything involving payment or account changes.
   客服自动化：回答订阅与开通的常见问题，涉及付款和账号变更的一律转人工。

## Evaluation criteria / 评估标准

- Chinese-language quality: does it sound like a person, not a translation?
  中文质量：像人话，还是翻译腔？
- Latency from Japan and stability during peak hours.
  日本网络访问延迟和高峰时段稳定性。
- Tool-use reliability: how often calls fail, time out, or return unusable output.
  工具调用可靠性：失败、超时、输出不可用的频率。
- Cost per useful result compared with the tools we already use.
  和现有工具相比，每个可用结果的成本。

## Feedback we will share / 我们会反馈什么

- Concrete failure cases in Chinese-language tasks, with prompts and outputs.
  中文任务的具体失败案例，附提示词和输出。
- Latency and access issues from a Japan network.
  日本网络下的延迟与访问问题。
- What made us keep or drop each workflow after real use.
  每个工作流真实使用后保留或放弃的原因。

AI 用得不烧心。

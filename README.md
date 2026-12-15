# 孙绍振文本深度解读方法

供小学、初中、高中语文教师备课和课内外阅读使用。借鉴孙绍振的文本解读思路，从课文里的字句、情节、视角和结构着手，解释这些写法怎样影响阅读感受。答复会写清如何从具体字句和上下文推出解释，也可按需要把有据的发现转成课堂追问。

三个学段共享完整的专业解读。可以直接贴原文提问。想把解读转成课堂问题时，再告诉 AI 所教年级和学生已经读懂了什么。

2026 年 12 月 15 日更新。新增[三学段课文与原著对读索引](sun-shaozhen-text-reading/references/reading-index.md)，可查看[小学](sun-shaozhen-text-reading/references/reading-primary.md)、[初中](sun-shaozhen-text-reading/references/reading-middle.md)、[高中](sun-shaozhen-text-reading/references/reading-senior.md)的原著线索与追问。包括同篇、节选、整本书选读及异篇参照。课文版本影响理解时，建议附相关段落。篇目表用于查找已有材料，表外作品也可直接解读。本次已做资料和文件静态核查，真实模型测试留待试用反馈与修订后开展。

2026 年 12 月 14 日更新。接入[古典诗词专项](sun-shaozhen-text-reading/references/classical-poetry.md)，附[《月迷津渡》案例与出处索引](sun-shaozhen-text-reading/references/poetry-index.md)。从教师的问题和诗句出发，初读后再看全篇，检查有没有能改变解释的细节。涉及作者经历或时代处境时，只在它能帮助判断具体诗句或教师明确询问时查证，用得上的材料随分析交代。小学、初中、高中和课外诗词均可用。

同日补充专项协作规则。主 Skill 先据原问和文本形成解释，专项可补证，也可从文体角度发现初读遗漏。主 Skill 核查哪些发现能增进对原文的理解，再按需要调整方法和结论。

2026 年 12 月 12 日更新。接入古典散文专项，新增十个教材、关联和课外案例。分析古文时，可按具体问题参照孙绍振的同篇解读或相关异篇，说明参照补足了什么，并标明出处。短释义仍可直接回答。

2026 年 12 月 10 日更新。加强关键措辞与人物动机的证据核对，先比较两种读法的依据再判断，收到新材料时回看原解释，并补齐价值还原的理论出处。

2026 年 12 月 6 日更新。补充了五种方法的操作指引和小说分析参考。读人物时，可以对照平常处境与关键事件前后的言行，看变化怎样发生。做比较时，追问差异改变了哪一处理解。各项方法依所问和文本证据调用。

## 在 Codex 等支持 Skills 的 Agent 中使用

把下面这句话连同链接发给你的 Agent。

> 请从 https://github.com/ShishangyouhaiLab/sun-shaozhen-text-reading/tree/main/sun-shaozhen-text-reading 安装 `sun-shaozhen-text-reading` Skill，保留 SKILL.md 和整个 references 目录。装好后告诉我如何在当前客户端调用。

安装后的问法示例

> $sun-shaozhen-text-reading 《慈母情深》里，孩子已经拿到钱了，为什么还要写买罐头和母亲再给钱？请按我贴出的课文解读。

> $sun-shaozhen-text-reading 《祝福》中，短工说祥林嫂是穷死的。这句话解释了什么，又有什么地方需要回到她生前的经历才能说明？

> $sun-shaozhen-text-reading 《夜雨寄北》一定是写给妻子的吗？两次“巴山夜雨”怎样写出了说话人此刻的心情？请区分诗句能说明的部分和需要查证的部分。

> $sun-shaozhen-text-reading 《背影》为什么写到父亲「向左微倾」，紧接着就写「这时」我流泪？我把相关段落贴在下面。请从具体动作和叙述顺序解释。

想接着备课，可以追加「先解读，再给我三个能带学生回到原句的课堂问题」。各客户端的安装目录和调用方式可能不同。也可以下载[仓库 ZIP](https://github.com/ShishangyouhaiLab/sun-shaozhen-text-reading/archive/refs/heads/main.zip)，解压后把同名 Skill 文件夹复制到 Codex 项目的 `.agents/skills/` 目录。

## 在普通 AI 对话中使用

能访问 GitHub 的 AI 可以从[主入口](sun-shaozhen-text-reading/SKILL.md)按题目查阅对应文件。请它说明实际读到了哪些文件，再把相关原文和问题发给它。

也可以打开[可复制的提示词](试用提示词.md)，把整段文字连同课文和问题粘贴到你的 AI 对话里。若你的 AI 能读网页，也可以先请它打开该提示词页面，并以其中的文字指导本次解读。

## 怎么反馈

欢迎通过[本仓库的 Issues](https://github.com/ShishangyouhaiLab/sun-shaozhen-text-reading/issues) 或你看到这份分享的原帖反馈。请告诉我你问了哪篇课文、哪一句解释有帮助，以及哪一句说得太满或证据不足。

## 资料来源

安装和试用所需的文件已随仓库提供。孙绍振著作的书名、章节及理论出处见[理论与出处](sun-shaozhen-text-reading/references/theory.md)。古典散文参考与三类案例见[专项索引](sun-shaozhen-text-reading/references/classical-prose.md)。古典散文专项的十个案例据《孙绍振古典散文解读全编》2021 年版 OCR 校对转录提炼，附固定版本链接，印刷页码和少数疑字仍待核。研究使用的原著全文由研究项目留存。

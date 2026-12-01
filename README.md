# humanizer-zh-editor

中文文章编辑型 humanizer：去 AI 味的同时理顺逻辑、保留作者口吻，发现事实矛盾和需要核对的数据时在末尾标出来。

A Chinese humanizer that works like an editor: removes AI writing patterns, keeps the author's voice, fixes logic and paragraph structure, and flags factual conflicts instead of inventing details.

## 和常见的去 AI 味工具有什么不同

常见的 humanizer 主要改句子：删套话、换说法、打散句式。这个 Skill 按文字编辑改稿的顺序工作：先读懂核心论点、读者、体裁和作者的语气，再理清论证脉络，然后重排段落，让每段只讲一个重点，最后才逐句对照中文 AI 套路清单改写，自检后输出完整全文。

改稿时守住四条边界：

- 不编造。原文没有的经历、数据、引语和来源一律不加；原文信息不够时，只删套话，保持概括。
- 不替作者装真人。全文没有一处犹豫、故事缺细节、用「身体知道答案」代替论证，这些要作者本人补经历才能修好，Skill 只在末尾标出位置，不代写。
- 不动作者的东西。标题、作者起的概念名、习惯用词和行话（例如「拉新」「冷启动」）默认不改。
- 按体裁放宽。短视频文稿允许段段金句，推文不调节奏，学术文章保留引用。

## 处理哪些 AI 套路

完整清单在 [`references/patterns.md`](skills/humanizer-zh-editor/references/patterns.md)，主要有这几类：

- 清嗓子开场（「说白了」「真相是」）、强调拐杖（「划重点」「毫不夸张地说」）、元评论（「本文将」）
- 套词和黑话（赋能、闭环、打通、底层逻辑）、翻译腔（「作为」「进行……」）、固定出现在段首的连接词
- 高密度的「不是……而是……」、否定排比、匀速排比、戏剧化碎句、自问自答
- 替读者说蠢话再纠正、反复套用同一个让步句式、给概念起名字的仪式、预先堵住所有反驳
- 虚假主语（「数据告诉我们」「这背后折射出」）、旁观叙述、强行升维、结尾祝福

## 安装

Claude Code、Codex、Cursor 等支持 Agent Skills 的工具：

```bash
npx -y skills add Frio99/humanizer-zh-editor -g --all
```

也可以手动安装：把 `skills/humanizer-zh-editor` 文件夹复制到 `~/.claude/skills/`。

## 使用

对 Agent 说：

> 用 humanizer-zh-editor 捋顺这篇：（粘贴文章）

说「帮我精修一下这篇」「自然化重写」「去 AI 味」，Agent 通常也会调用它。你拿到的是改好的完整全文；如果它发现事实矛盾、逻辑断层，或者有需要你本人补充的地方，会在末尾用「注：」逐条列出。

## 实测情况

作者拿 6 篇稿子做过对比：每篇分别交给两个互相独立的 Agent，一个用本 Skill，一个用英文 Skill [stop-slop](https://github.com/hardikpandya/stop-slop)，改完再比较。前三轮由作者盲评，最后一轮的 3 篇直接对照。

| 样本 | 结果 |
| --- | --- |
| 中文长帖（真人写的） | 本 Skill 保留了原作者的口吻和犹豫；stop-slop 把句子切得过碎 |
| 中文个人草稿 | 本 Skill 在注里指出了一处前后不一致的事实和一处逻辑断层 |
| 中文 AI 生成的知识笔记 | 两者接近 |
| 英文营销文案 | 两者接近 |
| 英文 AI 文章（2 篇） | 本 Skill 清掉的套话更全，也没有把原文的说法改得更绝对；有些英文套话句式，stop-slop 拆得更彻底 |

样本量小，结论只供参考。英文稿如果只想删套话，stop-slop 这类专门的英文工具可能更合适。

## 致谢

清单里部分深层特征的分类参考了 [dbskill](https://github.com/dontbesilent2025/dbskill) 的 dbs-ai-check，按改写场景用自己的话重新整理；句式清单的分类框架参考了 stop-slop。

## License

MIT

# Humanizer：remove AI writing patterns

能回答什么问题：一段读起来像模型的文字，具体是哪一句、哪个动作让它像。本文只摘与防御性表述相关的条目，节号沿用原文。

来源：GitHub blader/humanizer，MIT，SKILL.md
https://github.com/blader/humanizer
访问日期：2026-12-12

## 要点

### §1 Not X but Y（不是 X，而是 Y）

覆盖 not just / not only / not merely X but Y、it's not X, it's Y、X rather than Y，以及拆成两句的版本。

原文的判断：负面半句指的是没人主张的事，删掉它，正面半句照样成立。保留对比只有一个条件——反面纠正的是读者真实持有的看法，或两半各带信息。

### §5 Arguing with no one（跟没人吵）

最集中的防御式清单：This isn't mainly about…、I'm not saying…、To be clear…、Don't get me wrong…、This is not to say…、Some might say… but…、A tempting approach would be…、One might be tempted to…、You might think… but…、It would be easy to just…

原文的判断：文字在回答一个别处不存在的反对意见，多半是上一稿留下的防御。删掉防御；里面若真有主张，直接把主张说出来。

### §4 Staged run-up（铺垫式开场）

Here's the thing、The thing is、Let's be honest、Honestly?、Look、Let's dive in、the hard part is、the part that matters is。

开场不进入正题，先宣布「我要说了」或表演一次坦诚。删的是整段铺垫，不只是语气词。

### §2 One-line closers（一句话收尾）

That distinction matters. / That is the real win. / Read that again.

单独成段、重复上一段结论，不加事实。

### §23 Knowledge-limit disclaimers（知识边界免责）

as of…、based on available information、not widely documented、in the provided sources，以及「资料未载」之后接的 likely 猜测。

### §25 Writing about the document（写文档本身而不是主题）

交代自己怎么写的：anything we could not confirm is flagged rather than guessed、这份材料由什么汇编而成。改动记录该留在变更日志里，正文只写主题。

### §26 Re-explaining what the reader knows（把读者已知的再讲一遍）

回一位已经知道背景的人，先复述问题、再走一遍诊断、最后才给结论。把决定提到第一句。

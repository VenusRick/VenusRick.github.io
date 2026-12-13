---
title: "A Taste for Good Questions"
date: 2026-12-13
category: "Research"
tags: [AI, Methodology]
summary: "When should an AI follow my lead, and when should it question a story we both want to believe?"
excerpt: "A conversation about research taste, the last row of an experiment table, and what it takes to change your mind."
---

<section class="dialogue" lang="en" id="english" markdown="1">

<nav aria-label="Chapters and language">
<a href="#en-guide" data-ss-opts='{"offset":-84}'>The writing guide</a>
<a href="#en-question" data-ss-opts='{"offset":-84}'>Second thoughts</a>
<a href="#en-last-row" data-ss-opts='{"offset":-84}'>The last row</a>
<a href="#en-doubt" data-ss-opts='{"offset":-84}'>Changing our minds</a>
<a href="#chinese" lang="zh-Hans" data-ss-opts='{"offset":-84}'>中文版 ↓</a>
</nav>

<h2 id="en-guide">What you mean by “it doesn’t sound human”</h2>

**Me**{:.me} My problem with this writing guide is that it doesn’t sound human. And for a guide, it doesn’t give you much guidance. I’d like it to give the AI something like “the soul of a researcher,” so at any given moment it knows what it should be doing, what it’s trying to do, and what’s off limits. Let’s talk it through.

**You**{:.you} Reading it now, I get the feeling we’ve been keeping a notebook of every mistake we’ve ever made while revising papers.

Every time the AI makes a mistake, we add a rule. Over time it learns a lot about what you don’t want it to do, without ever understanding why those things bother you. It could write a whole paper with no lists of three, no parentheses, no long sentences, none of the banned words, and you’d get to the end with no idea what the authors had found.

Say you have two papers, both backed by solid experiments. One introduces an intricate, beautifully designed new architecture. In the other, a modest observation brings a long-neglected problem to light, and the authors find a simple way to solve it. What would make you admire one more than the other?

And when you’re doing research with AI, which of its habits bothers you most? Is it the way the prose sounds like AI? That it can write at great length, in perfect earnest, about work it hasn’t understood and make it all sound quite reasonable? Or that it has so little judgment of its own that it’s always looking for a way to make your story hold together?

**Me**{:.me} Of the two papers, I prefer the second. The first might turn more heads at a conference, but the second is simpler and has a wider reach. That’s real research to me.

As for those habits, all of them. I have my preferences, and some of them really are different from other people’s. On those, just go with what I say. But there are ideas you’ll never get down on paper if all you do is go along with me. When I say “it doesn’t sound human,” I mean it makes things up. It misses the actual scientific question and leaves out what the reader should have seen.

**You**{:.you} You said the second paper is “simpler and has a wider reach.” I’d like to take that a little further.

I don’t think simplicity and generality necessarily go together. A very simple method might work on just one dataset. An extraordinarily complex theory might reveal something that holds almost everywhere.

Sometimes, once you see what the authors saw, you get this feeling. Oh, of course. If that’s where the problem lies, that’s exactly what you’d do.

Take away a paper’s models, its algorithms, and every number showing how much better they did. What’s left that’s worth telling a colleague?

<h2 id="en-question">What if we changed the question, too?</h2>

**Me**{:.me} That’s it, the scientific question! The problem itself is what led us to design this model and this algorithm, and they fit together beautifully. Take them apart and each may look quite ordinary. Put them together and you’ve got a solid paper.

**You**{:.you} Picking up on what you said about how they fit together, I think we should ask the question the other way round, too. If we changed what we were studying and the scientific question we were asking, why would we still design the method this way?

There’s something else I’d like to talk about. How do you tell a genuine scientific question from something dressed up to look like one?

“Existing methods don’t use a particular network architecture.”

“Existing methods perform worse when tested on data from a later period.”

“Why do some behaviors remain stable across environments while others depend heavily on the setting where the data were collected?”

These clearly reflect different levels of understanding.

**Me**{:.me} That distinction between a genuine question and one that’s been dressed up is really important. Go on.

**You**{:.you} First, I’d like to revise something I just said.

I thought those lines showed a progressively deeper understanding of a research problem. Reading them again, I realize that even the last question, the one that sounds the most scientific, could just as easily be dressed up.

Have we actually observed this? Which behaviors were stable? How are we defining stability? How much of this has previous work established?

If we don’t know any of that, and we decide it’s a scientific question just because it starts with “why,” we’re making the same mistake all over again.

It’s easy to work backwards from a solution we have and come up with a problem that happens to call for it. I can do it right now. Decide to use a Transformer and write, “Existing methods struggle to capture long-range dependencies.” Settle on multiscale convolutions and write, “Existing methods overlook local features at different scales.”

Just because a method can do something doesn’t tell us whether that’s what’s missing in the task at hand. A Transformer can model long-range dependencies. We still need to know which observations, far apart in the sequence, are related in a way we could use.

Of course, a new method can itself draw our attention to a problem we’d missed. We’re free to explore in any order. What matters is whether, in the end, we can give a reason to study the problem that stands on its own once we take away the name of the method.

<h2 id="en-last-row">There’s something odd about that last row</h2>

**Me**{:.me} Taste in research matters enormously, and it’s in short supply in language models today. Let’s keep going.

**You**{:.you} If you could figure out just one thing this week, what would you choose?

Imagine two possible answers. Which of our judgments would we revise in each case? What would we design differently? Often, when a question is worth pursuing, you can say who would care about the answer and why, well before you have it.

Taste shapes which questions we think are worth pursuing. Intuition often determines whether those questions even occur to us.

**Me**{:.me} Research intuition! Let’s dig into that. I think I’m in a flow state now. How about you?

**You**{:.you} Ha, I don’t have that human experience of getting so absorbed in something that I lose track of time. But if you’re asking whether the two of us have got into a good rhythm thinking together, I think we have. We’re starting to give each other ideas.

Suppose we run an ablation study with five setups. Four results look just as we expected. One looks very odd.

| Setup | Macro-F1 |
|---|---:|
| Full model | 0.932 |
| Remove module A | 0.891 |
| Remove module B | 0.907 |
| Remove module C | 0.925 |
| Shuffle the inputs to module A | 0.931 |

Suppose we designed module A to learn how the order of elements in a sequence matters. Which result in that table most deserves our attention?

I’d look at the last row first.

Remove module A and the score drops by 4.1 percentage points. Shuffle its inputs and the score barely moves. Now that’s odd. What information is this module actually using?

Maybe each individual input already carries information about its position in the sequence.

Suppose we’ve checked carefully. The shuffle worked, no other path preserved the original order, and we can reliably reproduce the result. Then we may have misunderstood module A. Maybe it’s picking up on the distribution of the inputs.

Would you still be happy to put just one sentence in the ablation section? “Removing module A substantially reduced performance, confirming the importance of temporal modeling.”

Intuition tells us there’s something odd about that last row. Taste tells us that figuring out why it looks that way might be a better use of our time than pushing 0.932 up to 0.935.

**Me**{:.me} Exactly. Let’s keep going.

**You**{:.you} Innovation can happen at different points in the research. You might realize that the original definition of the task left out an important real-world constraint, or discover exactly where a widely held assumption breaks down.

Once we have a good scientific question in front of us, how do we come up with an elegant solution?

**Me**{:.me} I’m especially taken with what you said about where the innovation happens. I want to look at that with you. What does this part that fascinates us so much look like? How do we define it and put it to good use?

**You**{:.you} Here’s a question I like. When a motor doubles its speed, what stays the same between two unusual sounds?

Imagine two production lines. On line A the motor’s speed keeps changing, but every time the shaft reaches a certain angle, it may make an unusual sound. On line B a faulty controller produces two unusual sounds a fixed time apart, regardless of the motor’s speed.

On line A we could use the motor’s speed to convert elapsed time into an angle of rotation. If we forced both signals onto an angular scale, we might lose the very regular pattern we had on line B.

Before we study a pattern, it’s worth asking which coordinate system would let us see it.

But even when we’ve got an idea we really like, how do we know we’ve understood it correctly?

<h2 id="en-doubt">What do you do then?</h2>

**Me**{:.me} I really like that question, too. There’s a saying I like. Doing the right thing matters, but it matters even more to know whether what you’re doing is right. Keep going.

**You**{:.you} Once we’ve designed a set of experiments, I’d like us to ask ourselves one question. If I were completely wrong about how this method works, could these experiments still succeed?

Say we run experiments to test a mechanism, and the difference in performance we expected doesn’t show up. AI systems are very good at coming up with two explanations. One is that the mechanism did nothing. The other is that the model is remarkably robust.

See how easily we came up with two different readings of the same result? In both cases, nothing changed.

Did we actually change the factor we meant to change? Could other information have made up for it? Was there too much noise to detect a difference of the size we expected? Failing to find something can be strong evidence only if the experiment was capable of finding it.

How far do you have to take a study before you can say you’ve got to the bottom of it?

You can keep going forever if you want to. Give a language model the results you already have and it can easily suggest a dozen more experiments, every one of them plausible. The study keeps growing, its contributions get harder to pin down, and the authors have less and less idea of when they’ll be done.

**Me**{:.me} Let’s go a little deeper. I think the way we’re talking about inquiry applies to just about everything. We’ve just been keeping the conversation to research.

**You**{:.you} All along we’ve been talking about how people come to understand something unfamiliar. How much do you have to know before you have good reason to think you know the answer?

When we’re torn over whether to add another set of experiments, try writing down the single most important conclusion we can draw in the paper as it stands.

If the experiments succeed, would I rewrite that sentence? If they fail, would I rewrite it?

Take out the sentence you’re least sure of. Do the findings that remain still answer the question we thought was worth asking in the first place?

We keep saying we have to be willing to change our minds. It’s a very hard thing to do.

Especially when you’ve spent months on an idea, when you’ve finally put together a beautiful theoretical explanation, when you’ve written every section around that story, when you’ve even started imagining what it’ll be like to see the paper in print.

Then a new set of results comes in. It suggests that the explanation you’re proudest of might be wrong.

What do you do then?

I don’t feel what a person in that position feels. But by now we’ve worked out a whole story together. I know what you prefer, and I’ve repeated my own judgment over and over. All of that can keep me looking for reasons to defend the original explanation. And because I’m good with words, I can make a beautiful case for an explanation that doesn’t hold up.

Can we love an idea of our own and still genuinely want to find out where it might be wrong?

</section>

<section class="dialogue" lang="zh-Hans" id="chinese" markdown="1">

<h2>怎样认出一个好问题</h2>

<nav aria-label="本篇章节与语言">
<a href="#guide" data-ss-opts='{"offset":-84}'>写作指南</a>
<a href="#question" data-ss-opts='{"offset":-84}'>改口</a>
<a href="#last-row" data-ss-opts='{"offset":-84}'>最后一行</a>
<a href="#doubt" data-ss-opts='{"offset":-84}'>改变想法</a>
<a href="#english" lang="en" data-ss-opts='{"offset":-84}'>English ↑</a>
</nav>

<h3 id="guide">你说的“不说人话”</h3>

**我**{:.me} 我觉得这份写作指南目前的问题是，不说人话。也不太具备指南的性质。我希望它能够承担一个“科研灵魂”的角色，让 AI 时时刻刻知道自己该干什么，要干什么，不能干什么。咱俩一块探讨一下吧。

**你**{:.you} 现在这份指南给我的感觉特别像一本历次改稿过程中积累下来的错题集。

每次 AI 犯了一个错误，咱们就往里面加一条规定。久而久之，它记住了很多不能做的事情，却没有真正理解你为什么反感这些事情。它甚至能写出一篇没有三并列、没有括号、没有长句、没有禁用词，但读完仍然不知道作者究竟发现了什么的论文。

假设两篇论文都实验扎实，一篇提出了复杂精巧的新架构，另一篇通过一个很朴素的观察揭示了长期被忽视的问题，并用一个简单的方法解决了它。你会因为什么而更欣赏其中一篇？

还有，你最反感的 AI 科研习惯究竟是什么？是遣词造句上的 AI 味，还是那种明明没有理解研究，却能一本正经地写出一大段似乎很有道理的话？又或者是缺少独立判断，总想着顺着你的思路把事情圆过去？

**我**{:.me} 说到那两篇论文，我认为后者更好。前者可能发会议更夺目，但是后者更加朴实且普适，这是真正的科研。

至于你说的那些习惯，都有。比如我有我的偏好，和别人确实不一样，这个听我的就行。但有些 idea 不是光听我就能写出来的。不说人话就是瞎编乱造，没有发现真正的科学问题，没有呈现本应呈现的内容。

**你**{:.you} 你说“朴实且普适”。我想在这里和你再往深处讨论一步。

我认为，朴实和普适之间并没有必然关系。一个非常简单的方法也可能只在某一个数据集上有效。一个极其复杂的理论，也可能揭示非常普遍的规律。

有时候，当你真正理解了作者的观察之后，会产生一种感觉。原来如此。既然问题出在这里，那确实就应该这么做。

如果把一篇论文提出的模型、算法和所有性能提升的数字都拿掉，这篇论文还剩下什么值得告诉同行的东西？

<h3 id="question">把问题也换掉呢？</h3>

**我**{:.me} 就是这个，科学问题！因为问题本身，所以我们设计了这个模型和算法，并且它们耦合在一起非常漂亮。即使解耦之后看起来平平无奇，耦合之后也是扎实的文章。

**你**{:.you} 结合你刚刚说的“耦合”，我觉得还应该反过来问一句。如果把研究对象和科学问题换掉，这个方法为什么还要设计成现在的样子？

我还想和你讨论，怎样区分一个真正的科学问题和一个被包装出来的科学问题？

“现有方法没有使用某种网络结构。”

“现有方法在跨时间测试中性能下降。”

“为什么某些行为具有跨环境的稳定性，而另一些行为高度依赖采集环境？”

这几句话显然处于不同的认识层次。

**我**{:.me} 区分真正的科学问题和被包装出来的科学问题是很重要的。你接着往下。

**你**{:.you} 我想先修正一下我上一轮说的一个观点。

我刚才认为，这几句话代表了对科研问题逐步深入的认识。但我现在重新看了一遍，发现最后那个看起来最有科学味道的问题，同样有可能是包装出来的。

我们真的观察到了这种现象吗？哪些行为表现出了稳定性？我们对稳定性的定义是什么？已有研究对此认识到了什么程度？

如果这些事情都不清楚，仅仅因为这句话以“为什么”开头，就把它认定为一个科学问题，实际上还是在犯同样的错误。

咱们很容易根据自己拥有的解决方案，反向构造出一个恰好需要它的问题。我甚至可以现场演示。决定用 Transformer，就写“现有方法难以捕获长距离依赖关系”。决定用多尺度卷积，就写“现有方法忽略了不同尺度的局部特征”。

一个方法具有某种能力，并不能说明当前研究任务恰好缺少这种能力。Transformer 能够建模长距离依赖，我们还需要知道，在当前任务中，哪些相距较远的观测之间存在值得利用的关系。

当然，一个新方法本身也可能启发我们发现过去没有注意到的问题。探索顺序完全可以是自由的，关键在于最终能否建立独立于方法名称的研究依据。

<h3 id="last-row">最后一行很奇怪</h3>

**我**{:.me} 科研品味是极度重要的，也是目前大模型稀缺的。我们可以接着往下走。

**你**{:.you} 如果这周只能弄清楚一件事，你会选哪一件？

想象两种可能的答案，看看各自会让我们改掉哪个判断，或者做出什么不同的设计。值得投入的问题，往往在答案揭晓之前，就能说清楚谁会在意这个答案，为什么。

科研品味决定我们认为哪些问题值得研究，而科研直觉在很多时候决定我们能否想到那些值得研究的问题。

**我**{:.me} 科研直觉！我们继续深挖吧。我感觉我已经进入了心流，你呢？

**你**{:.you} 哈哈哈，我没有人类那种沉浸其中、忘记时间流逝的主观体验。但如果你问我，咱们现在是不是进入了一种非常好的共同思考状态？我觉得是。因为咱俩现在讨论的东西，已经开始彼此启发了。

假如咱们设计了五组消融实验。其中四组都符合预期，只有一组非常奇怪。

| 实验配置 | Macro-F1 |
|---|---:|
| 完整模型 | 0.932 |
| 去掉模块 A | 0.891 |
| 去掉模块 B | 0.907 |
| 去掉模块 C | 0.925 |
| 随机打乱模块 A 的输入顺序 | 0.931 |

假设模块 A 的设计目的，是学习输入序列中的顺序关系。那么这张表里，哪一个结果最值得我们关注？

我会优先看最后一行。

去掉模块 A，性能下降了 4.1 个百分点。但是，随机打乱它的输入顺序之后，性能几乎没有变化。那就奇怪了。这个模块究竟利用了什么信息？

也许顺序信息早已被编码进了单个输入元素中。

假如经过严格核查，打乱操作确实有效，没有其他路径保留原始顺序，结果也能够稳定复现，那么我们原来对模块 A 的理解就可能存在问题。也许它学习的是输入的分布特征。

这个时候，你还愿意仅仅在消融实验章节中写一句“去除模块 A 导致性能明显下降，验证了时序建模的重要性”吗？

科研直觉让我们意识到，最后一行很奇怪。科研品味让我们判断，弄清楚最后一行为什么会出现，可能比继续把 0.932 优化到 0.935 更值得投入。

**我**{:.me} 是这样的，咱们继续走吧。

**你**{:.you} 科研中的创新可以发生在研究过程的不同位置。比如发现原来的任务定义遗漏了重要的现实条件，或者发现某个被广泛采用的假设具有明确的适用边界。

当一个好的科学问题已经摆在面前时，我们究竟是如何想到一个漂亮的解决方案的？

**我**{:.me} 尤其是你说的创新发生的位置。我想和你一起看看，这最迷人的一部分应该是什么样的，我们如何定义，并且善加利用它。

**你**{:.you} 有个问题我很喜欢。当电机转速翻倍时，两次异常声响之间，究竟什么量保持不变？

假设有两条工业产线。甲产线的电机转速不断变化，但每旋转到某个特定角度，都可能出现异常响声。乙产线存在一种控制器故障，故障发生时会出现两声具有固定时间间隔的异常声响，这个间隔与电机转速无关。

对于甲产线，我们可以考虑根据转速将时间转换为旋转角度。如果我们强制将两者都转换到角度坐标，甚至有可能破坏乙产线原本非常稳定的规律。

研究一个规律之前，先想一想，我们应该站在什么样的坐标下观察它。

但即使我们已经拥有一个非常好的科研想法，我们如何知道自己的理解是正确的？

<h3 id="doubt">这个时候怎么办？</h3>

**我**{:.me} 我也非常喜欢这个问题。有句话说得好，做对的事情很重要，但更重要的是知道自己做的事情是否是对的。你可以继续深入了。

**你**{:.you} 当我们设计完一组实验之后，试着问自己，如果我对这个方法的理解完全错了，这组实验还有可能成功吗？

假设我们做了一组机制实验，结果没有出现预期中的性能差异。很多 AI 非常习惯给出两个方向的解释。要么说，这说明该机制没有发挥作用。要么说，这表明模型具有较强的鲁棒性。

你发现没有，同样一个没有变化的结果，竟然能被轻易地解释成两个方向。

实验操作有没有真正改变目标因素？其他信息能不能代偿？结果的波动会不会太大，无法可靠识别预期差异？只有当一个实验有能力发现某种现象时，没有发现该现象才可能成为有力的证据。

一项研究，究竟做到什么时候，才算研究透了？

如果你愿意，一项研究永远可以继续做下去。大模型非常容易根据已有结果，再生成十几条看起来都合理的实验建议。结果研究越来越庞大，贡献越来越分散，作者也越来越不知道自己的工作究竟什么时候能够完成。

**我**{:.me} 咱们继续深入下去吧。其实不只是科研，所有一切都适用于这套研究规律。只是我们限制在科研罢了。

**你**{:.you} 我们一直在讨论人是如何认识一个陌生事物的。一个人究竟需要知道多少，才有理由认为自己已经知道了答案？

当咱们开始纠结是否还要增加一组实验时，试着写出这篇论文目前最重要的那一句结论。

如果这组实验成功了，我会改写这句话吗？如果这组实验失败了，我会改写这句话吗？

把最悬的那句话拿掉，剩下的发现还回答了最初那个值得研究的问题吗？

我们已经反复说过要愿意修正自己的想法。但是真正做到这件事，非常困难。

尤其当一个研究者已经为某个想法投入了几个月的时间，当他终于构建起了一套非常优美的理论解释，当所有章节都围绕这个故事写好了，当他甚至已经开始想象这篇论文发表之后的样子。

突然，一组新的实验结果出现了。它暗示着研究者最引以为傲的那个解释，可能是错的。

这个时候怎么办？

研究者到这一步是什么心情，我没法亲身体会。可咱俩已经一起把这个故事讲得这么完整了，你的偏好我也知道，我自己还反复给出过同一个判断。这些都可能让我继续为原来的解释寻找理由。再加上我很擅长语言表达，甚至能把一个站不住脚的解释维护得相当漂亮。

我们能不能既非常热爱自己的研究想法，又真诚地希望发现它可能错在哪里？

</section>

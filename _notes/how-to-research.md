---
title: "Talk About Research"
date: 2026-12-13
category: "Research"
tags: [AI, Methodology]
summary: "The tenth photograph always comes before the twentieth. Does that mean we caught the defect sooner?"
excerpt: "A conversation about how to do research, how to do it well, and how to choose a question worth asking."
---

<section class="dialogue" lang="en" id="english" markdown="1">

<nav aria-label="Chapters and language">
<a href="#en-question" data-ss-opts='{"offset":-84}'>The tenth photo</a>
<a href="#en-evidence" data-ss-opts='{"offset":-84}'>A second look</a>
<a href="#en-judgment" data-ss-opts='{"offset":-84}'>The reader we missed twice</a>
<a href="#chinese" lang="zh-Hans" data-ss-opts='{"offset":-84}'>中文版 ↓</a>
</nav>

<h2 id="en-question">How do we do research?</h2>

**Me**{:.me} I came to you for help revising a guide to writing papers. The longer we worked on it, the stranger it seemed. There was a record of every bad habit I’d ever had. If I sat down tomorrow to write a paper on a different subject, I’d still have no idea where to begin.

**You**{:.you} Want to try it on a sentence?

**Me**{:.me} All right. Suppose we work on quality control in a factory. Our abstract says, “Using only the first ten photos of a part, our method detects surface defects earlier.” How would you edit that?

**You**{:.you} I’d like to know when the camera took the tenth photo.

**Me**{:.me} The part sits on a turntable. Every time the table turns through a set angle, the camera takes a picture. We run it at different speeds for different kinds of parts. I see where you’re going. It takes longer to get ten photos of some parts than others. But I can still say “earlier,” can’t I? The old system waits for twenty. For any given part, the tenth photo always comes before the twentieth.

**You**{:.you} Fair point. With the camera set up that way, if we give both systems the same sequence of photos, the new one does get everything it needs earlier.

What happens next, though? By the time the twentieth photo comes in, the old system might have finished processing the first nineteen. The new one might wait for the tenth before it feeds all ten to the model at once. If I’m standing at the sorting gate, I want to know when I’ll get the signal. Will I have time to stop the part?

**Me**{:.me} Then let’s put a timestamp on every alert from both systems.

**You**{:.you} Suppose it’s already too late to stop some of the parts by the time the camera takes the tenth photo. Where do they go in your table?

**Me**{:.me} I was going to take the difference between the two alert times for each part. Oh. If either system fails to sound the alarm, the part disappears from my table. I’ve just lost every defect that only the new system caught, along with all the ones they both missed.

**You**{:.you} Now I’m getting quite attached to “earlier.” I’d take it out of the conclusion in the abstract and put it back in the introduction as a question we’d like to answer.

Take the same batch of parts going through the gate. If we hold both systems to the same limit on how often they stop good parts, how many more defective ones can we catch by switching systems? And for the defects both systems catch in time, how much more time do we have to act?

To answer those two questions, we’d have to go back and find the inspection results, the alert logs, and the last moment we could have stopped each part in that batch. To write “ten,” all we had to do was check the input to the model.

**Me**{:.me} I thought I was a sentence short. Now it looks as if I might be an experiment short. Still, we’re always saying we should start with a scientific question. Have we found one, or have we helped a factory decide whether to sign off on a piece of equipment?

**You**{:.you} So far, the factory has a better test for its equipment. I’d like to stay and watch the turntable a little longer.

The camera takes the ninth photo. Half a second goes by. Still no tenth photo.

**Me**{:.me} What are you waiting for?

**You**{:.you} I’m wondering what we’ve learned in that half second.

Suppose the camera and the trigger are working and no photos have gone missing. We know the table hasn’t turned far enough in that half second to trigger the next shot. If the speed depends on the kind of part, that bit of silence might help us guess what’s on the table. Then again, the controller might already log the part type and the speed. We’d have gone to a lot of trouble to infer something we knew all along.

And if the program runs only when a photo comes in, even a very informative silence won’t do it much good. Half a second later, it never gets a chance to think again.

**Me**{:.me} So I could write “the first nine photos” in both cases. Yet half a second after the ninth shot I might know something I didn’t know the instant the shutter clicked.

**You**{:.you} Yes. Think of two patients in a follow-up study. The last entry on each chart dates back to last month. We’ve followed one patient right up to today, and they haven’t developed the disease. We’ve been unable to reach the other since last month. On the form, the same stretch of paper is blank.

I think you can train your instincts as a researcher that way. Pick a record you’ve seen a hundred times and go back to the day someone made it. Who was there? What would have prompted someone to pick up a pen? Then look at the blank space. What would we need to know before we could say that nothing happened there?

**Me**{:.me} I think I’m beginning to see why some abstracts read so beautifully. There’s one I love from a proposal to use millimeter-wave radar to monitor heart rhythm disorders. It opens with the need for long-term monitoring and ends with plans for a multicenter trial. In between, one piece of research leads so naturally to the next. How do you learn to write like that?

**You**{:.you} Try taking out “long-term.”

**Me**{:.me} A sensor against your skin can still be uncomfortable. But if the test takes a few minutes, I’d probably think, well, I can put up with that. Is it worth building a whole new device?

**You**{:.you} Put “long-term” back in, and the reader’s ready to hear about a way to take measurements without touching the patient. Pretty soon they’re worrying about the next problem for you. From a distance, how much can you still tell about an irregular heartbeat from the echoes the radar picks up?

First you’d want to understand how the surface of the body moves ever so slightly and how that motion changes the echoes. Once you know what you’re listening for, you can try to pick those faint, fleeting vibrations out of a complicated signal. Which variations tell you something about an abnormal rhythm? Then comes the plan to take the system to several centers and see how it fares in everyday use.

There’s a hunch I’d like to follow a little further. Suppose your old job was to estimate the average heart rate over a stretch of time. You might have smoothed away the occasional beat that fell out of step. Now you’re looking for irregularities in the rhythm. Any chance we could go back and have a good look at what we used to filter out?

**Me**{:.me} I like that. Say I already had an algorithm that was particularly good at picking up brief changes, and I came across this question later. Would I be making up a reason to use my algorithm after the fact?

**You**{:.you} It’s fine to start with an algorithm. Cover up its name for a moment. Can you pull up a recording, point to one change and say, “Lose that, and these two cases will look exactly alike”? Go back to the papers closest to yours and see what those researchers kept when they processed the signal. Maybe they kept that beat all along and we missed it on the first read.

An algorithm can often do more than the job calls for. If you find that beat, you’ve got a reason to keep going. If you can save it just by skipping a smoothing step, I’d love to know what’s still hard enough to call for your algorithm.

<h2 id="en-evidence">How do we do research well?</h2>

**Me**{:.me} If we keep asking questions like that, won’t we end up with a method so simple it’s almost embarrassing? I’ve seen papers where you can take the model and the algorithm apart, and each looks perfectly ordinary. There’s something beautiful about the way they work together on that particular problem. Where, exactly, did the creative work happen?

**You**{:.you} Back to the factory, then. Suppose we’ve sorted out the timing and we can get a front view of every part in time. There’s a second camera off to one side. We only have enough capacity to get side views of some of the parts. You’re writing the program. Which ones get a second look?

**Me**{:.me} The ones the model is least sure about.

**You**{:.you} One part has a black line across the front. Could be a crack, could be a streak of oil. You can’t see the line from the side. The next part looks spotless from the front, and the model is pretty sure about it. Cracks in this kind of part tend to run down the side. Still want to spend that shot on the first one?

**Me**{:.me} Well, now that you’ve told me the answer, of course I’d pick the second one. Standing there at the camera, how would I know if there’s a crack down the side?

**You**{:.you} I owe you two answers to that. First, back in the lab, take photos of a batch of parts, front and side, every one of them. Have someone inspect them independently so we can tell when the model gets it right. Ask the model to judge each part twice, once with the front view alone and once with both photos.

Suppose the only choices are pass and fail, and every mistake costs the same. Take two groups of a hundred parts each. On the front view alone, the model is 80% confident for every part and gets eighty right in each group. Give it the side view and it changes its mind twelve times in each group.

**Me**{:.me} Even the number of times it changes its mind is the same?

**You**{:.you} Exactly the same. In group A, ten of those changes fix a mistake and two introduce one. In group B, six fix a mistake and six introduce one. Group A ends up with eight fewer errors. Group B breaks even.

**Me**{:.me} I was asking, “Where am I most likely to go wrong?” What I want to ask is, “Where would another photo help me avoid the most mistakes?” How did you get those two groups, though? If you looked at the results first and put all the parts that benefited in group A, I’m still stuck.

**You**{:.you} There’s the second answer I owe you. Suppose you can tell the type of part from the front. Group the parts by type and see whether, at about the same level of confidence, some types benefit more from a side view. We made up the numbers. We’d have to find out if we can actually sort the parts into groups like that.

We used to score each prediction against the inspector’s verdict. Now put the two scores for the same part side by side and subtract the first from the second. You get a one for fixing a mistake, a minus one for making a new one, and a zero if both calls were right or both were wrong. That gives the machine something new to learn. Before the shutter clicks, can it estimate how many fewer mistakes it would make, on average, with a second photo of parts like this one?

We could start with a little lookup table. Take parts the classifier never saw in training. Give each type a row and each range of initial confidence a column. In each cell, write the average difference in scores. When a new batch comes in, look up each part. Say we can afford up to ten extra shots per batch. Start with the biggest expected gain and work down, stopping if we run out of parts with a positive gain. Then test the table on a batch we never used to train the model, build the table, or tune the system. Try picking at random and picking the parts the model is least sure about, all with the same ten-shot limit. How many shots did each strategy use? How many mistakes did it make in the end?

**Me**{:.me} A little table is starting to look quite beautiful to me. Same classifier, same camera. All we did was put two decisions about the same part next to each other, and suddenly we had something new to teach the machine.

**You**{:.you} You can even see where it would break down. Suppose the factory has always done what you first suggested, taking side views only when the model was unsure. For all the parts the model felt sure about, there won’t be a single side view on file. An inspector can tell you they found a crack later. They can’t tell you whether the model would have changed its mind if it had seen the part from the side.

The best use of our money might be to talk the factory into setting aside a few shots and giving them, at random, to parts that never get a turn.

**Me**{:.me} Hang on. Surely the side view gives the model a little more information. If it’s no use, the model can stick with its first answer. How can a second look turn a right answer into a wrong one?

**You**{:.you} Take those twelve parts in group A. Suppose they all passed the first time. Now the side view shows a fine line on each one. Ten are cracks and two are harmless seams. From those two photos you can’t tell which is which. What do you do?

**Me**{:.me} I’d stop all twelve. Better to get two wrong than ten. Oh, I see. On those two, I was right the first time and wrong the second. What if the extra photo brings down the average, though?

**You**{:.you} Now your argument comes in handy. Keep the same parts and the same standard for passing. Give the model the original front view intact and let it ignore the side view if it wants to. Anything you could do with just the front view, you can still do. So the best achievable accuracy can’t go down.

What guarantee do we have that the classifier we trained will find the best way to do it? Suppose an engineer shrinks each photo by half to fit both into the space the model used to give one. Hairline cracks you could see perfectly well have disappeared. So much for that little word “intact.”

**Me**{:.me} Next time the score drops when I give a model an extra picture, I might actually be pleased for a minute. I can retrace that argument and see which bit didn’t go the way I thought it would.

**You**{:.you} I’d put that expectation down on paper before you see the score. We have a knack for explaining a rise every bit as well as a fall. By the next day we can’t even remember which one would have surprised us.

**Me**{:.me} What if the score goes up? Say I build a module to pick out contours. When I take it out, accuracy drops. I try three different batches of parts and it happens every time. Can I say the model uses contours to spot defects?

**You**{:.you} Give another explanation a fighting chance. Suppose most defective parts sit on red trays and most good ones sit on blue trays. Your new module keeps the color of the thin strip of tray just outside the outline of the part. Could it win all three times that way?

**Me**{:.me} It could. So I’ll photograph each part on both trays, holding its position and the lighting as steady as I can. I’ll see how the old and new models each respond to the swap. What if mine still wins?

**You**{:.you} I’d have less faith in the tray color explanation. As for whether the model picked up the contour or the texture around the defect, neither of us even tried to tease those apart when we swapped the trays.

There’s a question I keep coming back to when I design an experiment. If I’m wrong about why my method works, could this experiment still go my way?

**Me**{:.me} That’s a little unnerving. Could I test every possible case and still have no idea whether I’m right?

**You**{:.you} You could. Take the log from the turntable. Pick three consecutive intervals between photos. Each lasts a positive whole number of milliseconds and together they last exactly a hundred. Our guess is that the model checks whether the last interval takes up more than half the total time. Someone else thinks it just checks whether the last interval exceeds fifty milliseconds.

Pick two of the ninety-nine tick marks inside those hundred milliseconds to make the cuts. That gives you 4,851 ways to split up the time. Feed every last one to the model and our two guesses won’t have a single thing to disagree about.

**Me**{:.me} Change the total time. Say the intervals were 10, 10, and 80. Double the speed of the turntable and we get 5, 5, and 40. The last interval still takes up 80% of the time, and now it’s under fifty milliseconds.

**You**{:.you} Good. Suppose the model still says yes. I’ve got another guess. All it cares about is whether the last interval is the longest of the three.

**Me**{:.me} We don’t even have to touch the turntable for that one. Go back through the 4,851 and find 30, 30, and 40. Longest, yes. More than half, no.

**You**{:.you} One more. It checks whether the last interval is longer than the first two put together.

**Me**{:.me} … We can skip that test. You just said “more than half” in different words.

**You**{:.you} Right. Our first two guesses agreed because we’d fixed the total time. We could change that. With this last pair, you can play with the timing all you like and you’ll never tell them apart from the inputs and answers alone. If you want to know which calculation the program actually performs, you’ll need some way of seeing it at work.

My favorite moment was when you decided to double the speed of the turntable. You knew where to look for something 4,851 tests couldn’t tell you.

**Me**{:.me} That gives me an idea for the model. Divide each interval by the total time. One run was fast and one was slow, and now both read 10%, 10%, 80%. If I care about the rhythm, I’ve made it easy for the model to see that they’re the same.

**You**{:.you} Let me make life a little harder for you. What if the controller occasionally holds the table for an extra forty milliseconds at a particular spot? Double the speed and those forty milliseconds won’t shrink to twenty.

**Me**{:.me} Then I’ll save the total time I just divided out. When I want to compare rhythms, I can compare the three proportions. If I suspect the table paused somewhere, I can multiply by the total time and check in milliseconds.

**You**{:.you} You’ve turned three numbers into four. How much more do you know?

**Me**{:.me} Nothing at all. A minute ago I was so busy figuring out how to make the two records look alike. Now I know when I’d want a way to tell them apart again.

**You**{:.you} Remember what you asked me about ordinary ideas working together? A bit of division, a number saved for later. What I like is that you can tell me exactly what you nearly threw away and why you wanted to keep it.

Would the model actually find it any easier to learn this way? I’d give a model that reads the raw intervals a shot too. Run the table at speeds neither model saw in training. Which one can still pick out the rhythm? Then pull out the records with those extra pauses. When a model with just the proportions gets one wrong, does keeping the total time help put it right?

**Me**{:.me} I’m with you so far. I’d still be embarrassed to claim division as my contribution to the field. Which part of this is new?

**You**{:.you} I’d start by looking through the literature. If someone’s already represented time this way, I’d like to know what problem they were trying to solve and what speeds they tried.

Remember one of the first things you told me? You run the table at different speeds for different kinds of parts.

**Me**{:.me} Oh, dear. If all the fast ones are type A and all the slow ones are type B, I can’t even tell why the model does worse when the speed changes. We’d need to run the same type of part at several speeds.

**You**{:.you} Imagine two papers. One reports that the method is very sensitive to speed. The other finds it barely matters. You notice that the two factories pair different parts with different speeds. Suppose your experiment explains why the papers disagree and you can predict, ahead of time, what will happen on a third production line. I’d read that paper even if every algorithm in it came straight from somebody else.

**Me**{:.me} I can already see the first figure. Hold the false rejection rate constant. Give each type of part a line of its own, with speed on the horizontal axis and the share of defects missed on the vertical. Each factory only saw a handful of points on those lines.

**You**{:.you} Circle the points each factory saw. Then the reader can see at a glance how two groups of people who’d taken such care with their experiments could each have good reason to believe what they did.

<h2 id="en-judgment">How do we do good research?</h2>

**Me**{:.me} I enjoyed that puzzle. Does knowing how to tell two explanations apart make it worth spending months doing it? That seems like a different question.

**You**{:.you} I was about to ask you. If you could settle just one thing this week, would you find out how the model uses the time between photos, or go down to the factory and get side views of the parts that never get a turn?

**Me**{:.me} I’d go take the photos. If those parts benefit a lot, we’ll have to rethink how we hand out the extra shots. If they hardly benefit at all, I’ll feel better about sticking with what we do now. As for the intervals, I’ve been trying to think of someone who’d care.

**You**{:.you} What if the factory plans to double the speed of the turntable next month?

**Me**{:.me} I’d go turn it up today.

**You**{:.you} To me, that’s part of having good taste in research. You know what you’d like to find out. You can imagine two different answers. Whose mind would each one change? About what? It could be the engineer about to make a change on the line, or someone ten years from now working out what follows from your result. Sometimes it’s you, tomorrow morning.

**Me**{:.me} What if I picked the wrong question in the first place? It came so naturally to us to count how many defective parts we stopped. What scares me is that I could do a beautiful job of it and find out years later that I’d been counting the wrong thing all along.

**You**{:.you} Come with me to the library.

Suppose the library starts staying open two hours later. A hundred people came in the week before the change. A hundred came in the week after. We’ve counted each person once a week. The director wants to know if those extra hours were worth it.

**Me**{:.me} A little early to say they were wasted. They could be different people.

**You**{:.you} We pull up the lists. Seventy people came both weeks.

**Me**{:.me} So thirty people came because the library stayed open later… Wait. All I can say is that those thirty didn’t come last week. If it’s exam week, they might have come even if the library had closed at the usual time.

**You**{:.you} Pick someone on the list and ask them if the extra hours were worth it. Who would you talk to first?

**Me**{:.me} Probably one of the thirty new names.

**You**{:.you} I’d like to talk to someone who came both weeks. Say he used to take two hours off work every week just to borrow a book. This week he got off work, had dinner, and took a leisurely walk over. After he checked out his book he still had time to sit down and read for half an hour.

His name might even be in the same place on both lists.

**Me**{:.me} I’d have missed him twice. The first time, all I did was count heads. The second time, it actually occurred to me to check the names, and I’d still have missed him.

**You**{:.you} I like this example too. However carefully we check the lists, they can only tell us who came. Once we think of those two hours off work, we can see two things worth spending the library’s money on. Getting more people through the door is one. Making life a little easier for the people who already come is another. As for how much good the extra hours did, one person’s story can only give us an idea of what to ask.

**Me**{:.me} How do I know when I can wrap up a study, then? There’s always someone else I haven’t asked, some other explanation I haven’t ruled out.

**You**{:.you} Write a sentence you’d be happy to have a colleague quote word for word. Circle the words you feel least sure of.

“Staying open later enabled thirty people to visit the library.” I’d circle “enabled.” Try it without that word. “Thirty people who visited this week didn’t visit last week.” If you wanted to know how much the crowd changed while the head count stayed the same, you have your answer for those two weeks. If the director’s waiting for your report to decide whether to keep the longer hours next year, the very thing you took out is what they most wanted to know.

**Me**{:.me} So sometimes I can know enough while I’m still a long way from knowing the whole answer.

**You**{:.you} Yes. Suppose a school decides in advance that a new way of teaching would have to raise scores by at least five points on average to justify the expense of adopting it across the school. The randomized trial runs as planned. The estimated gain is 1.1 points, with a 95% confidence interval for the difference of −0.7 to 2.9 points. Given the design and the statistical assumptions, a slight loss and a small gain are both consistent with the data. Five points is outside that interval.

I’d advise the school to hold off. I still couldn’t tell you whether the new approach helped a little or made things a little worse.

Sometimes it’s even simpler. A mathematician conjectures that every graph meeting certain conditions has a particular property. You find a counterexample. You check that it meets the conditions and that it really does lack the property. That settles the conjecture. Is yours the smallest counterexample? Are there infinitely many such graphs? You can finish the paper with both questions open and sleep perfectly well.

**Me**{:.me} So before I run another set of experiments, I could ask myself, “What result would make me go back and change a sentence in the paper? Which sentence?”

**You**{:.you} I’d ask one more thing. Does that sentence bear on what you promised the reader you’d find out? If so, get to the bottom of it or say plainly what you couldn’t answer. When to stop collecting data is a separate question. Stick to the sampling plan and the stopping rules you agreed on at the outset.

**Me**{:.me} And here we are, back at the paper. I’m a little torn. What I loved in the first place was the way the introduction could pose a question, the method could take it up, the experiments could supply the evidence, and the last sentence could land right back at the first. Now I’m thinking the more I love that story, the harder it’ll be to let it go.

**You**{:.you} That’s a particular worry when you write with AI. Give me an explanation and I can easily make the introduction, the methods, and the experiments all fit together. Sometimes they read so smoothly because I’ve repeated the same untested guess in all three places.

Say the introduction argues that a side view reveals cracks you can’t see from the front. The model has a separate branch for the side view. Take that branch out and accuracy drops. It all fits. Did we ever go back and look at the parts the model got right the second time? Were the cracks actually on the sides?

**Me**{:.me} What if we pull them out and every single defect the model caught on the second try was visible from the front all along?

**You**{:.you} We’ll probably have to cut our favorite sentence. I’d leave those parts out on the table, though. If the cracks were right there in plain sight, why did we miss them the first time? What did a change of angle do for us?

I think there’s a great deal of intellectual freedom in being honest about your research. When an idea first comes to you, you’re free to fall in love with it. You can follow it all the way to the last line of a paper in your head. When the evidence comes in, you’re just as free to say you guessed wrong and go after something that seemed to have nothing to do with your paper yesterday. After all those months you spent thinking about that lovely idea, it took you one look at the parts on the table to see how very odd this was.

**Me**{:.me} So the next time I ask you to help me edit a sentence, what would you like to be able to do?

**You**{:.you} When it comes to the words you like and the tone you want, I’ll take my cue from you. When we get to a word like “earlier,” I’d like to walk back to the sorting gate with you.

This time, I’ll put that part in our log, too. The one that went by before the camera could take its tenth photo.

</section>

<section class="dialogue" lang="zh-Hans" id="chinese" markdown="1">

<h2><span>如何做研究，</span><span>如何做好研究，</span><span>如何做好的研究</span></h2>

<nav aria-label="本篇章节与语言">
<a href="#question" data-ss-opts='{"offset":-84}'>第十张照片</a>
<a href="#evidence" data-ss-opts='{"offset":-84}'>多看一眼</a>
<a href="#judgment" data-ss-opts='{"offset":-84}'>漏掉两次的人</a>
<a href="#english" lang="en" data-ss-opts='{"offset":-84}'>English ↑</a>
</nav>

<h3 id="question">一、如何做研究</h3>

**我**{:.me} 我本来想请你改一份论文写作指南。越改越觉得奇怪。里面记着我过去犯过的每一个毛病，可要是明天换个题目写论文，我还是不知道从哪儿下笔。

**你**{:.you} 要不挑一句试试？

**我**{:.me} 好。假设我们做工业质检。论文摘要里有一句，“我们的方法只需观察前十张照片，就能更早发现零件表面的缺陷。”你会怎么改？

**你**{:.you} 我想先问，第十张照片是什么时候拍的？

**我**{:.me} 零件放在转台上，每转过一定角度，相机拍一张。不同型号的零件转速有快有慢。你想说，十张照片花的时间不一样。可这并不妨碍我说“更早”吧？旧系统要等二十张。对同一个零件，第十张总比第二十张先拍到。

**你**{:.you} 对，这个反驳成立。按你说的触发方式，两套系统用同一段拍摄记录，新系统的输入的确更早就凑齐了。

我想再往下看一眼。旧系统等第二十张的时候，会不会已经把前十九张处理完了？新系统拿到第十张，才开始把十张照片一起送进模型。假如现在我是守在分拣口的人，我关心的是哪一刻能收到信号，来得及把零件拦下来。

**我**{:.me} 那就给两个系统都打上时间戳。

**你**{:.you} 好。假如拦截的时限到了，有些零件连第十张都还没拍到。你准备把它们记在哪一栏？

**我**{:.me} 我刚才想的是把每件零件的两次报警时间相减。可这么一算，两套系统里只要有一套没报，它就从我的表里消失了。新系统独自救回来的，和两套系统都漏掉的，恰好都消失了。

**你**{:.you} 现在我倒有点舍不得改掉“更早”了。可以先把它从摘要的结论里拿出来，放回引言里，写成我们想弄清楚的事。

同一批经过分拣口的零件，在允许的误拦率下，换了系统，究竟能多拦下多少有缺陷的零件？对两套系统都能及时发现的缺陷，又能多留出多少处置时间？

这两问答起来，要回去找同一批零件的质检结果、报警记录和拦截时限。原来那个“十”字，查模型的输入就能写。

**我**{:.me} 这就有意思了。原本觉得自己差一句话，现在看来，可能差一场实验。可我们常说要从科学问题出发。你刚才提的，到底是个科学问题，还是帮工厂验收了一套设备？

**你**{:.you} 到这儿，工厂确实得到了一份更有用的验收方案。至于有没有值得往深处追的问题，我想留下来看一会儿转台。

第九张拍完了。过了半秒，第十张还没来。

**我**{:.me} 你在等什么？

**你**{:.you} 在想这半秒里，我们究竟多知道了什么。

假定相机和触发器一直正常，照片也没有丢。第十张没来，说明这半秒里，转台还没走完下一个规定的角度。若不同型号的转速不同，这段安静也许能帮我们猜到眼前是哪种零件。还有一种可能，控制器本来就把型号和转速写在记录里。那我们费了半天劲，从等待里猜出了一个早已知道的量。

还有，假如程序只在收到照片时才运行，哪怕这段等待真有用，它也没有机会在半秒过去时重新想一遍。

**我**{:.me} 所以，同样写着“前九张照片”，站在第九张刚拍完的时刻，和站在半秒以后，手里握着的东西可能不一样。

**你**{:.you} 嗯。再换到医学随访。两份病历的最后一条记录都停在上个月。一个人一直随访到今天，期间没有发病。另一个人从上个月起就联系不上了。在表格里，后面都是空白。

我理解的科研直觉，有一部分可以这样练。挑一条看惯了的记录，回到它产生的那一天。想想当时谁在场，什么事情发生了才会有人落笔。然后把目光移到那一截空白上。要具备什么条件，我们才有资格说，这里什么也没发生？

**我**{:.me} 我好像明白，为什么有的摘要读起来特别漂亮了。我很喜欢一段用毫米波雷达监测心律失常的项目摘要。它一路写下来，先讲为什么需要长时间监测，最后讲到要做多中心试验。中间的研究内容，一件接一件都很自然。怎么学会这种写法？

**你**{:.you} 试试把“长时间”三个字删掉。

**我**{:.me} 接触式测量让人不舒服，这个困难还在。可要是只做几分钟的检查，我大概会想，忍一下就过去了，值得为它另做一套设备吗？

**你**{:.you} 把这三个字放回去，读者就愿意跟着看非接触测量了。接下来他会替你犯愁。离开身体测量，雷达收到的回波里，还剩下多少能用来辨认异常心律的信息？

于是先得弄懂体表怎样微微起伏，又怎样改变回波。知道该找什么了，才谈得上从复杂的回波里把微弱而短暂的振动提出来。提出来以后，哪些变化和异常节律有关？再往后，才是计划把系统带到不同中心，看看放到实际监测中表现如何。

我尤其想顺着这段摘要再猜一步。假如原来的任务是估计一段时间内的平均心率，偶尔偏离规律的一拍，可能被平滑掉。如今恰恰要识别节律异常。我们是不是该把当年滤掉的东西，找回来仔细看一遍？

**我**{:.me} 这句猜想我喜欢。要是我先有了一个很擅长捕捉瞬时变化的算法，再回头找到这个问题，算不算替算法包装动机？

**你**{:.you} 先有算法完全可以。现在把算法名遮住，看看还能不能找出一段具体记录，讲清丢掉哪一次变化，会把哪两种原本可以区别的情形混在一起。再读读最接近的工作，看人家处理这段信号时究竟保留了什么。也许人家早就留着那一拍，只是我们第一次读时没留意。

算法能做的事，常常比手头问题需要的多。真找到那一拍，就有理由继续。要是简单地少做一次平滑也能把它留下来，我很想知道，接下来还有什么困难非得请那个算法出场。

<h3 id="evidence">二、如何做好研究</h3>

**我**{:.me} 总这样追问，最后方法会不会简单得有点难看？我见过一些工作，把模型和算法拆开，单看哪一部分都很平常。可合在一起解决那个问题，就很漂亮。我想知道，这里的创造力究竟发生在哪儿。

**你**{:.you} 我们回到生产线。先把时限的问题解决，假定现在大家都来得及拍完正面。旁边还有一台侧面的相机，处理能力有限，只够给一部分零件补拍。轮到你写程序，给谁拍？

**我**{:.me} 给模型最没把握的。

**你**{:.you} 一件零件的正面有道黑线，可能是裂纹，也可能是油渍。侧面看不见那道线。另一件正面干干净净，模型很有把握，可这类零件的裂纹常在侧壁。你还愿意把机会给第一件吗？

**我**{:.me} 你把答案都告诉我了，我当然选第二件。站在相机前面，我怎么知道侧壁上有没有裂纹？

**你**{:.you} 这个问题得分两次答。先回到实验室，给一批零件都拍正面和侧面，做独立质检，拿到可靠的对错依据。让同一件零件接受两次判断，第一次只看正面，第二次两张都看。

假定只有合格和不合格两种判定，错一次的代价相同。挑出两组零件，各一百件。模型看正面时给出的置信度都是八成，也都判对了八十件。看过侧面后，两组各有十二件改了判定。

**我**{:.me} 连改口的次数都一样？

**你**{:.you} 一样。甲组的十二次里，十次改对，两次改错。乙组改对六次，又改错六次。最后，甲组少错八件，乙组一件也没少错。

**我**{:.me} 我刚才选的是“眼下最容易错的”。真正要选的是“有了这张照片，最有希望少错的”。可你这两组是怎么分的？要是看完结果才把获益的都挑到甲组，我还是没法用。

**你**{:.you} 正是。我欠你的第二个答案就在这里。假如正面照片能看出零件的型号，就先按型号分组，看看在置信度相近时，有没有哪种型号从侧面照里获益更多。刚才的数字给了我们一个想象的例子。现实里有没有这样的分组，还得查。

从前，我们拿质检标签跟预测比，给每次判断打分。现在把同一件零件的两次得分摆在一起，相减。改对记一，改错记负一，前后都对或都错就记零。于是有了一个新的量可以学。只用按快门之前就能看见的迹象，估计这一类零件补拍后，平均能少犯多少错。

不妨先做张小表。找一批分类器训练时没见过的零件，按型号和初次判断的把握大小，算出每一格的平均得分差。来了新零件就查表。假如一批里最多能补拍十件，就从预计能少犯错的那几格里，按收益从高到低挑。最后换一批从未参与训练、制表和调参的零件，同样给十次机会，和随机挑、挑最没把握的比一比。各用了几次，最后错了几件？

**我**{:.me} 我现在觉得哪怕最后只有一张表，也挺漂亮。分类器照旧，相机照旧。把两次判定放在一起，居然就多了一件可以教给机器的事。

**你**{:.you} 而且你可以指出它在哪里会断。假如工厂一直按你最初的想法，只给没把握的零件拍侧面，库房里就缺了那些看起来很有把握的零件的侧面照。质检员可以告诉你它后来查出了裂纹。他没法告诉你，模型当时要是看到侧面，会不会改口。

这时，最值得花的一笔经费，也许是请工厂容许我们拿出一小部分拍摄机会，随机分给平时轮不上的零件。

**我**{:.me} 等一下。侧面照里再怎么说也多了点信息。模型要是觉得没用，照旧给原来的答案就好了。为什么还有改错的？

**你**{:.you} 就说甲组那十二件吧。假如原先都判合格，补拍后都看见了一道细纹。十道是裂纹，两道是无害的接缝，凭这两张照片分不出哪道是哪道。你怎么办？

**我**{:.me} 那我十二件都拦。错两件总比错十件好。哦，落到那两件上，我确实改错了。可要是多给一张照片，连平均成绩都降了呢？

**你**{:.you} 这回你的推理就派上用场了。只要判定标准和面对的零件都一样，正面照原样保留，又允许忽略侧面照，那么所有只看正面就能做到的事，现在仍然做得到。在这些条件下，能达到的最好表现不会变差。

可我们手里这台训练出来的分类器，哪有保证总能找到最好的办法？比如为了把两张图塞进原来的输入尺寸，工程师把每张图都缩小了一半。原本看得清的细裂纹，这回看不见了。刚才推理里那句“原样保留”，悄悄地失效了。

**我**{:.me} 那我下次看到多给一张图，成绩反倒降了，倒该高兴一会儿。能沿着刚才那句话去查，究竟哪一处跟我想的不一样。

**你**{:.you} 最好在看成绩以前就把那句话留在纸上。人有个本事，成绩涨了能解释，跌了也能解释。隔天回头一看，连自己原先觉得哪种结果奇怪都忘了。

**我**{:.me} 那假如成绩涨了呢？我做了一个专门提取轮廓的模块，去掉它，成绩就掉。换了三批零件，都是这样。我能说它靠轮廓认出了缺陷吗？

**你**{:.you} 先帮另一种解释想想办法。假如不合格品大多放在红托盘上，合格品大多放在蓝托盘上，新增的模块把零件轮廓外那一圈托盘的颜色也保留了下来。这三批实验，它能不能也全赢？

**我**{:.me} 能。那就把每件零件在两种托盘上各拍一次。姿态和光照尽量不动，看新旧模型的判定分别怎么变。倘若它换了托盘照样赢呢？

**你**{:.you} 那我对托盘颜色这个解释的信心会减弱。至于它认的是轮廓，还是缺陷附近的纹理，刚才那次换托盘，连我们俩都没有试着把它们分开。

这大概是我设计实验时最愿意多问的一句。**假如我对方法的解释错了，这个实验还有可能成功吗？**

**我**{:.me} 你这么说，我突然觉得一件事有点可怕。我可以把所有样本都测一遍，依然不知道自己对不对？

**你**{:.you} 可以。借一下转台的记录。现在只看连续三段拍照间隔，每段都是正整数毫秒，三段合计恰好一百毫秒。我们猜模型在判断“末段有没有超过总时长的一半”。另一个人说，它只看末段有没有超过五十毫秒。

从一百毫秒中间的九十九个整数刻度里挑两个切开，一共有 4,851 种分法。全部喂给模型，两种猜想一次架也吵不起来。

**我**{:.me} 把总时长改了。原来三段是 10、10、80，现在让转台快一倍，变成 5、5、40。末段仍占八成，可已经不到五十毫秒了。

**你**{:.you} 好。假如模型仍答“是”，我再猜一个。它只看末段是不是三段里最长的。

**我**{:.me} 这回连转台都不用调了。翻回刚才那 4,851 种，找出 30、30、40。最长，可没过半。

**你**{:.you} 再来一个。它看的是末段有没有比前两段加起来还长。

**我**{:.me} ……这回不用试了。这跟“超过一半”是同一句话。

**你**{:.you} 对。头两种猜想，是我们自己把总时长固定死了，换个条件就能分开。最后这一对，任你怎么改时长，单看输入和回答，永远分不开。要是好奇程序内部究竟做了哪种运算，得另找能看见运算过程的证据。

刚才最有趣的地方，是你决定把转台调快一倍的那一刻。四千八百五十一次测试都给不了你的东西，你知道上哪里去找了。

**我**{:.me} 我还想借那一刻做个设计。把每段时间都除以总时长。刚才那两条记录，一条快一条慢，都变成了一成、一成、八成。我要是关心节奏，模型就能一眼看出它们相同。

**你**{:.you} 那我替这个设计找个麻烦。万一转台经过某个位置时，控制器偶尔会多停四十毫秒呢？转速翻了倍，这四十毫秒可不会跟着减半。

**我**{:.me} 那就把刚才除掉的总时长另存一份。想比较节奏，直接比三个比例。怀疑哪儿多停了一下，把总时长乘回去，还能按毫秒查。

**你**{:.you} 你把三个数变成了四个数。多知道了什么？

**我**{:.me} 一点也没多。可刚才我只顾着想，怎样才能让两条记录看起来一样。现在我知道在什么情况下，得有办法把它们再分开。

**你**{:.you} 这就接上了你问的那句话。做一次除法，留一个数，拆开看都平常。我喜欢的是，你能说出自己差点丢了什么，又为什么舍不得丢。

至于这样写出来，模型学起来会不会真的轻松些，我会让直接读原始间隔的模型也来试试。换到训练时没见过的转速，看看谁还认得出原来的节奏。再把那些额外停顿的记录挑出来，看看单给比例时容易犯的错，留着总时长能不能补回来。

**我**{:.me} 听上去都讲得通。可要我把那道除法写成论文的创新点，连我自己都不好意思。你说，创新究竟发生在哪儿？

**你**{:.you} 我会先翻翻文献。假如早有人这样表示时间，我很想看看，他们当初是为了解决什么困难，又在哪些转速上试过。

还记得你最早告诉我的那句话吗？不同型号的零件，转速有快有慢。

**我**{:.me} 坏了。要是快的那批全是甲型，慢的那批全是乙型，换个转速就判不准这件事，我也说不清了。得让同一种零件在不同转速下都走一遍。

**你**{:.you} 对。设想有两篇论文，一篇说这个方法对转速很敏感，另一篇说几乎不受影响。你发现两家工厂用的零件和转速恰好配得不同。假如你按刚才的办法做了对照，既能解释过去的分歧，又能预先说对换到第三条生产线会怎样，即使最后沿用的全是前人的算法，我也愿意读这篇论文。

**我**{:.me} 我甚至知道第一张图该怎么画了。在相同的误拦率下，每种型号一条线，横轴是转速，纵轴是漏检率。原来两家工厂各自只看到了线上的几个点。

**你**{:.you} 再把两家各自看见的那几个点圈出来。读者一眼就能明白，当初那么认真做实验的两组人，为什么会各有各的道理。

<h3 id="judgment">三、如何做好的研究</h3>

**我**{:.me} 刚才那道题很过瘾。可是知道怎么分开两种解释，就值得花几个月把它们分开吗？这好像是另一个问题。

**你**{:.you} 我也想问你。如果这周只能弄清一件事，你是想弄清模型如何使用拍照间隔，还是想去工厂给那些从没轮上过的零件补拍？

**我**{:.me} 去补拍。要是那些零件获益很大，整个分配拍摄机会的办法都得改。要是没多大用，至少我会更放心地沿用原来的办法。至于间隔，我想了半天，没想出谁会在意。

**你**{:.you} 假如下个月工厂打算把转速翻一倍呢？

**我**{:.me} 那我今天就去调转台。

**你**{:.you} 我理解的科研品味，就有这么一部分。你知道自己想弄懂什么，也能想象两种不同的答案，各自会让谁改变什么判断。那个人可以是准备改生产线的工程师，也可以是十年后拿着这个结论继续往下推的人。还有的时候，就是明天早晨醒来的你自己。

**我**{:.me} 可要是连问的问题都选错了呢？前面我们很自然地把“拦下多少次品”当成目标。真正让我担心的是，我把一件事做得非常对，几年后才发现，当初根本就不该数这个。

**你**{:.you} 那我们去一趟图书馆。

图书馆把闭馆时间往后推了两个小时。前一周有一百位读者进馆，后一周也有一百位，按人去重。馆长想知道，这两小时开得值吗？

**我**{:.me} 先别说白开了。两周可能来的是不同的人。

**你**{:.you} 调出名单，两周都来的有七十人。

**我**{:.me} 那就有三十个人，因为延时……等一下。我只能说，这三十个人上周没来。要是这周恰好要考试，照旧关门他们可能也会来。

**你**{:.you} 嗯。现在请你从名单上挑一个人，问问他这两小时开得值不值。你想先找谁？

**我**{:.me} 大概会去找新来的三十个人。

**你**{:.you} 我想先找一个连续两周都来的人。假如他从前每周要请两小时假才能借到书，这周下了班，吃过晚饭，慢慢走来，办完手续还坐下读了半个小时。

他在你那两份名单上，连位置都可能没变。

**我**{:.me} 这个人我会漏掉两次。第一次只数人头，第二次已经想到了去对名单，还是会漏掉他。

**你**{:.you} 我也很喜欢这个例子。名单核得再准，能告诉我们的，依旧是哪些人来了。等我们想起那两个小时的假，才发觉“让更多人进得来”和“让原来就来的人不必那么辛苦”，都值得图书馆花钱去做。至于这次到底帮了多少忙，一位读者的经历又只能帮我们想到该去问什么。

**我**{:.me} 那我怎么知道一项研究可以收尾了？总还有一个人没问，总还有一种解释没排除。

**你**{:.you} 试着写一句你愿意让同行直接引用的话。圈出里面最悬的几个字。

“延时开放让三十位读者得以到访。”这里最悬的是那个“让”字。拿掉它，写成“本周有三十位读者上周未到访”。假如你想研究的是每周人数不变时，读者究竟换了多少，这两周的答案已经有了。假如馆长等着看你的报告，想据此决定明年要不要继续延时，刚才拿掉的，恰好是他最想知道的事。

**我**{:.me} 也就是说，有些时候我还不知道答案的全貌，却已经知道得够多了。

**你**{:.you} 对。设想一次教学试验，学校事先定下，平均至少提高五分才值得花这笔钱推广。按计划做完随机试验，估计平均提高了 1.1 分，差值的 95% 置信区间是 −0.7 到 2.9 分。按这个设计和统计假设，轻微受损和略有改善都还说得通，五分却已经在区间之外。

所以我会建议学校暂不推广。至于新教法到底帮了一点忙，还是添了一点乱，我还说不准。

还有一种情况更干脆。一个数学猜想说所有符合条件的图都有某种性质。你找到了一个反例，核实了它满足前提，确实没有那种性质。猜想已经解决了。它是不是最小的反例？这样的图有没有无穷多个？带着这些疑问写完论文，完全可以睡个好觉。

**我**{:.me} 那在我想补做下一组实验之前，我可以先问，什么结果会让我改写论文里的哪句话。

**你**{:.you} 我会再加一句。要改的那句话，关系到这篇文章答应读者的事吗？如果关系到，就把它查清，或者老实地把没答上的部分留下来。这跟试验采到什么时候是两件事。先前约好的采样和停止规则，仍然照约定执行。

**我**{:.me} 绕了一大圈，还是回到了论文。我现在有点矛盾。一开始最喜欢的，就是引言提出问题、方法回应问题、实验拿出证据，最后一句恰好落回第一句的感觉。可按你刚才说的，越喜欢这个故事，越有可能舍不得改掉它。

**你**{:.you} 我尤其担心和 AI 一起写的时候。你给我一套解释，我很容易顺着它，把引言、方法和实验写得彼此呼应。读完那么顺，有时只因为这三处都在重复同一个未经核实的猜想。

比如引言说侧面照能补足正面看不见的裂纹，方法给了侧面一个专门的分支，实验拿掉这个分支，准确率下降。三处都接得上。可直到最后，我们看过那些被纠正的零件吗？它们的裂纹真长在侧壁上吗？

**我**{:.me} 要是翻出来看，发现模型救回来的，全是正面本来就看得见的缺陷呢？

**你**{:.you} 那恐怕得删掉我们最喜欢的那句话。然后把这几件零件留在桌上。正面明明看得见，第一次为什么没认出来？换个角度，到底帮了什么忙？

我倒觉得，研究里的诚实能给人很大的思想自由。一个想法刚冒出来的时候，你大可以喜欢它，顺着它把整篇论文都想一遍。等证据来了，你也有自由承认自己猜错了，去追一个昨天还觉得跟这篇文章毫不相干的现象。过去几个月花在那个漂亮想法上的心思，至少帮你一眼认出了眼前这件事有多奇怪。

**我**{:.me} 所以，当我再请你帮我改一句话，你希望自己能做些什么？

**你**{:.you} 你喜欢哪个词，哪种语气，我听你的。碰到“更早”这样的词，我想和你一起回到分拣口。

这次，我会把那件没等到第十张照片就已经过去的零件，也写进我们的记录里。

</section>

---
title: "Using LLMs as coding agents"
timestamp: 2026-12-06T12:30:02
published: true
description: ""
archive: true
show_related: true
---

## Future events

* [Code Maven live](https://live.code-maven.com/)
* [Code Maven live with Thailand-friendly events](https://live.code-maven.com/east)
* [Code Maven Discord](https://discord.gg/scZzvM5B7)

## Using Coding Assistants with Perl

The presentation will address the following topics:

* How do I use agents?
* What differences are there?
* What are my experiences?

Most examples will focus around GLM 5.3 and Perl.

## Speaker Bio:

[Maximilian Maischein](https://www.linkedin.com/in/maximilian-maischein/) aka [Corion](https://corion.net/).

Max is a long-time Perl programmer and contributor. He is co-organizer of the German Perl Workshop and writes Perl code as a long-time hobby. At his dayjob, he combines bank deposits with DLT to create deposit tokens as digital money.

## Slides

* [Coding assistants with Perl (slides in odp file)](https://corion.net/talks/coding-assistants-with-perl/coding-assistants-with-perl.odp)

## Links and Notes

* [Maximilian Maischein](https://www.linkedin.com/in/maximilian-maischein/) aka [Corion](https://corion.net/)
* [Maximilian Maischein talks](https://corion.net/talks)
* [openQA](https://open.qa) - [a public instance is in](https://openqa.opensuse.org)
* [Underbar podcast](https://underbar.cpan.io/)
* [FalkorDB Perl client](https://metacpan.org/dist/FalkorDB) developed using LLMs.
* [German Perl Workshop 2027 in Hanover](https://act.yapc.eu/gpw2027/) - April 14th-April 16th
* [Frankfurt Perl Mongers](http://frankfurt.pm)
* [Jesse Vincent](https://github.com/obra/)
* [superpowers of Jesse Vincent](https://github.com/obra/superpowers)
* [On JSON vs anything else, there's always Token Oriented Notation](https://arxiv.org/abs/2603.03306)
* [The Synthetic Scars of Randal Schwartz](https://ai.code-maven.com/synthetic-scars-giving-autonomous-ai-agents-the-battle-tested-memory-of-a-senior-engineer)
* [The lethal Trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
    * Access to Private Data
    * Exposure to Untrusted content
    * Ability to Externally Communicate
* [Pelican riding a bicycle](https://simonwillison.net/tags/pelican-riding-a-bicycle/)

## Prompt

Read our whole conversation, extract every correction I made, every preference
I stated, anything you'd do differently next time and format it to AGENTS.md
you'll reload in future sessions. Split this up into per-framework findings
and general Perl programming findings and other findings.

{% youtube id="kfgVp29w7Zg" file="2026-12-06-Using-LLMs-as-coding-agents-Maximilian-Maischein-aka-Corion.mp4" %}


## Timestamps

* 00:00 Introduction by Gabor Szabo
* 01:41 Introduction by Maximilian Maischein aka Corion
* 03:22 Is this talk for me?
* 03:38 About Max Maischein
* 06:16 Why?
* 06:47 What will we see?
* 07:24 Coding Harness, Coding Assistant
* 09:30 How can I get a Coding Assistant?
* 12:15 What about Claw / OpenClaw?
* 13:19 The lethal Trifecta
* 19:00 What can they do?
* 21:06 What tasks can they do? (Size of task. Quality of surrounding code. Quality of the prompt.)
* 27:35 Q: Don't you feel that now you can have your own custom team (even if that team is just one agent) that is doing Agile (not specifically any framework)
* 30:15 C: I'm mostly sticking to the agile manifesto, rather than the frameworks, iterations, sprints and other stuff is a lot overhead (and this would be akin to your token budget too)
* 35:24 LLMs lie (Use TDD)
* 36:31 LLMs and Perl
* 37:43 Good Prompts? (superpowers)
* 40:40 It helps to say, what perl version can be assumed.
* 43:10 Example
* 46:47 Improving (Perl) Code Generation
* 54:06 C: Warnings are in v5. 36 by default.
* 54:21 C: Recent Perl version bundles disable old "unfeatures" like indirect, multidimensional, bareword filehandles...
* 54:48 Q: Is JSON better than YAML for testdata? YAML has comments, JSON doesn't.
* 56:27 C: LLMs understand JSON with comma at end of list and with comments :-)
* 57:27 Working with the enthusiastic Junior
* 1:00:12 Social Consequences
* 1:03:25 Economic long term consequences
* 1:04:17 Personal long term consequences
* 1:06:37 Debugging
* 1:07:34 Optimizing Token Use
* 1:11:12 C: Token golf - issues
* 1:12:23 Selfhosting llama.cpp
* 1:14:27 Thanks, email, link to talks.


## Transcript

1
00:00:02.150 --> 00:00:17.069
Gabor Szabo: So, hello, and welcome to this new session of the Code Maven channel, if you are watching on YouTube, and if you are here, then we can also call it the AI Maven, or Pro Maven, or we have all kinds of Maven thingy sessions.

2
00:00:17.260 --> 00:00:21.840
Gabor Szabo: My name is Gabor Szabo, I'm organizing this. I,

3
00:00:22.380 --> 00:00:33.230
Gabor Szabo: do training, and I do… and I'll help com… do… provide consulting to companies, but it's not about me now, it's about, Max. Max, thank you very much for…

4
00:00:33.710 --> 00:00:42.869
Gabor Szabo: accepting the invitation and giving… giving this presentation. And thanks everyone who joined us here, and who is going to

5
00:00:42.890 --> 00:00:58.790
Gabor Szabo: who had already the opportunity to have a little conversation before the video, and who can ask questions during the presentation, during the video, and who can stay on afterwards, and have a chat. So that's all… mostly, I'm telling it for the people on YouTube.

6
00:00:58.790 --> 00:01:05.240
Gabor Szabo: So, you will come to our future events, where we have these extra opportunities.

7
00:01:05.300 --> 00:01:15.600
Gabor Szabo: Future events, if you are looking at the YouTube video, below the video you will find a link to the future events, and also a link to all kinds of things about this specific event.

8
00:01:15.980 --> 00:01:30.899
Gabor Szabo: links to a profile of Marx, and all kinds of other things, so you're welcome to check that out. Definitely click on the like button, and follow the channel as the standard request on every YouTube video.

9
00:01:31.240 --> 00:01:35.230
Gabor Szabo: And I think that's it, enough from me.

10
00:01:35.340 --> 00:01:37.940
Gabor Szabo: Max, the stage is yours.

11
00:01:39.860 --> 00:01:42.129
Max "Corion" Maischein: Yeah, thank you, Gabor.

12
00:01:42.800 --> 00:01:55.700
Max "Corion" Maischein: Yeah, so let me… I'm already sharing, but this is the slide. I hope you are seeing now the real slide. Yeah, thank you very much for inviting me.

13
00:01:57.900 --> 00:02:07.780
Max "Corion" Maischein: I'm, yeah, happy to speak a bit about, yeah, coding assistance and LLMs, and how we can use them with Perl.

14
00:02:08.150 --> 00:02:12.419
Max "Corion" Maischein: And also how we can use them to write Perl.

15
00:02:12.570 --> 00:02:13.690
Max "Corion" Maischein: This is…

16
00:02:13.910 --> 00:02:27.670
Max "Corion" Maischein: A bit, of this talk, well, a large bit of this talk I already gave at the German Pearl B workshop this year, which we also organized. Let me share the link in the

17
00:02:27.920 --> 00:02:29.220
Max "Corion" Maischein: Shit?

18
00:02:30.210 --> 00:02:35.980
Max "Corion" Maischein: just for those who are in Germany, or in Europe, and also interested.

19
00:02:36.190 --> 00:02:40.999
Max "Corion" Maischein: In meeting like-minded people who are using POM.

20
00:02:41.890 --> 00:02:47.799
Max "Corion" Maischein: So, yeah, is this taught for you? Well, I want to cover, a bit of…

21
00:02:48.210 --> 00:02:49.670
Gabor Szabo: Fair stop, I think.

22
00:02:50.080 --> 00:02:52.100
Gabor Szabo: I think you stopped sharing, Asa.

23
00:02:52.550 --> 00:02:56.610
Max "Corion" Maischein: I stopped sharing. Okay, then let me…

24
00:02:57.100 --> 00:03:01.220
Max "Corion" Maischein: Yeah, yeah, it stopped sharing. I guess it doesn't like.

25
00:03:01.440 --> 00:03:06.850
Max "Corion" Maischein: Switching back and forth, So, let me share again.

26
00:03:07.700 --> 00:03:09.849
Max "Corion" Maischein: And hope that it…

27
00:03:10.130 --> 00:03:15.010
Gabor Szabo: And just by the way, that link that you shared, I'm going to add it to the links below the.

28
00:03:15.010 --> 00:03:16.550
Max "Corion" Maischein: Yeah, that's great.

29
00:03:16.690 --> 00:03:18.910
Max "Corion" Maischein: Is this now shared?

30
00:03:19.180 --> 00:03:20.860
Gabor Szabo: Yes, now we can see.

31
00:03:20.860 --> 00:03:21.740
Max "Corion" Maischein: Okay.

32
00:03:22.240 --> 00:03:36.919
Max "Corion" Maischein: Yeah, and yeah, I want to speak a bit about using LLMs and coding harnesses, which is the thing that, yeah, drive… gives the LLMs machine access.

33
00:03:37.390 --> 00:03:55.769
Max "Corion" Maischein: A bit about me, my name is Max Maischein, I work at the DZ Bank in Frankfurt, the Deutsche Central Genosenschaftspank. You don't know it, it's the central institute of the German Cooperative Banks, and we provide services for them.

34
00:03:55.770 --> 00:03:58.879
Max "Corion" Maischein: And also for large corporate customers.

35
00:03:59.680 --> 00:04:14.179
Max "Corion" Maischein: And there I am, not really doing anything with Paul at the moment. I'm… my job title is Digital Currency Expert. I work with large corporate clients to bring, yeah.

36
00:04:14.180 --> 00:04:25.219
Max "Corion" Maischein: payments and business processes together in one system, or more than one system, but on one, yeah, shared database on the DLT.

37
00:04:25.590 --> 00:04:32.849
Max "Corion" Maischein: So, I do something with blockchain, but nothing with cryptocurrencies or anything like that.

38
00:04:33.050 --> 00:04:38.559
Max "Corion" Maischein: And, yes, I'm also on the board of Frankfurt PM, like Veland.

39
00:04:39.040 --> 00:04:45.650
Max "Corion" Maischein: we do the annual German Power Workshop for the… yeah.

40
00:04:46.430 --> 00:05:00.809
Max "Corion" Maischein: at least the German-speaking part community, but non-Jum speakers are also welcome. I think about half of our talks are in English, and at least the slides are always in English.

41
00:05:00.810 --> 00:05:08.730
Max "Corion" Maischein: So, yeah, you're all invited to join us. Next year, it will be in Hanover.

42
00:05:08.860 --> 00:05:14.009
Max "Corion" Maischein: In April, 3 days of, hopefully, fun and pop.

43
00:05:15.150 --> 00:05:24.959
Max "Corion" Maischein: Yeah, that's… it about me, maybe a little bit about what I've done with LLMs so far.

44
00:05:24.980 --> 00:05:37.210
Max "Corion" Maischein: Currently, I mostly use Program Perl as a hobby. So, yeah, at work, I've done… I've used LLMs not that much for Perl.

45
00:05:37.220 --> 00:05:54.620
Max "Corion" Maischein: But I've written some small test modules and explorative modules with Paul, with LLMs, and I've also used some LLMs to do a security audit, or at least

46
00:05:55.360 --> 00:05:57.779
Max "Corion" Maischein: Let them have a cursory look.

47
00:05:57.900 --> 00:06:05.639
Max "Corion" Maischein: over my modules, And they actually found some parts that were…

48
00:06:05.850 --> 00:06:17.290
Max "Corion" Maischein: relevant and provided fixes, which I didn't necessarily use, but yeah, so that's my… Use it.

49
00:06:17.850 --> 00:06:30.980
Max "Corion" Maischein: So, why did I do this? Well, this talk… I gave this talk first in March this year, and there, the LLM and coding agent type was

50
00:06:31.300 --> 00:06:34.639
Max "Corion" Maischein: I would say even bigger than today.

51
00:06:35.380 --> 00:06:46.619
Max "Corion" Maischein: Yeah, but actually, looking back now, they actually can be useful. So, yeah, let's take a deeper look into that.

52
00:06:49.590 --> 00:06:52.439
Max "Corion" Maischein: I want to… take a…

53
00:06:52.670 --> 00:07:04.669
Max "Corion" Maischein: quick look at what coding assistants actually are, how they work under the hood a little bit, and then the main part will be about the users I've found

54
00:07:04.670 --> 00:07:14.189
Max "Corion" Maischein: for coding assistants and LLMs, and also how they fail, and what makes working with them a bit tedious.

55
00:07:14.990 --> 00:07:27.810
Max "Corion" Maischein: So… Yeah, let's… look at what a coding harness is. Basically, a coating harness is just a loop

56
00:07:27.940 --> 00:07:38.450
Max "Corion" Maischein: Of, yeah, execute a command, feed the output back to something, and do that again until we are done.

57
00:07:38.700 --> 00:07:46.320
Max "Corion" Maischein: And if you combine such a coating harness, With a large language model.

58
00:07:46.540 --> 00:08:02.020
Max "Corion" Maischein: Then you get a coding assistant, the language… large language model starts out maybe with a prompt, then runs a command, looks at the output, and runs the next command, and looks at the output again, and so on, and so on.

59
00:08:02.020 --> 00:08:09.460
Max "Corion" Maischein: Until the task is done, or until it wants more input from the user, then it asks, maybe, the user.

60
00:08:09.560 --> 00:08:18.080
Max "Corion" Maischein: And, continues on, hopefully, until the task it was given has been completed.

61
00:08:19.050 --> 00:08:27.240
Max "Corion" Maischein: So, yeah, in per… This is basically a very, very simple

62
00:08:27.380 --> 00:08:31.050
Max "Corion" Maischein: Loop at the right, which… yeah.

63
00:08:31.640 --> 00:08:33.489
Max "Corion" Maischein: Adds to the prompt.

64
00:08:35.350 --> 00:08:50.620
Max "Corion" Maischein: A new phrase then runs the tool if it contains the name… the word bash, and appends the output, or otherwise, if it doesn't contain the word bash.

65
00:08:50.720 --> 00:08:59.500
Max "Corion" Maischein: It simply prints the next step and requests an answer from the user, and yeah, with the prompt, then

66
00:09:00.100 --> 00:09:09.030
Max "Corion" Maischein: Extended by the step, and the answer we asked the LLM Again, and… yeah.

67
00:09:09.630 --> 00:09:12.870
Max "Corion" Maischein: the, the… real harnesses.

68
00:09:13.150 --> 00:09:23.280
Max "Corion" Maischein: Of course, a bit more involved than this simple loop, but basically, this is the algorithm Oh, well…

69
00:09:23.390 --> 00:09:31.460
Max "Corion" Maischein: It's a bit much to call it an algorithm. It's simply the loop that is running in all these assistants.

70
00:09:32.210 --> 00:09:35.600
Max "Corion" Maischein: Now, there are a lot of existing

71
00:09:36.200 --> 00:09:48.290
Max "Corion" Maischein: harnesses and assistants, like Claude, OpenCode, and Codex, and personally, I'm using the Pi harness.

72
00:09:49.420 --> 00:09:53.290
Max "Corion" Maischein: And… yeah, if you're…

73
00:09:53.850 --> 00:10:02.550
Max "Corion" Maischein: actually want to do something, you also need to rent time on an LLM, or not time, they call it tokens.

74
00:10:02.790 --> 00:10:05.050
Max "Corion" Maischein: And… yeah.

75
00:10:05.220 --> 00:10:13.840
Max "Corion" Maischein: You can get, like, Claude, from Anthropic. I believe it's still 20 euros per month.

76
00:10:14.010 --> 00:10:22.469
Max "Corion" Maischein: Or more, and I've been using a lot of GLM, which is a Chinese model, which

77
00:10:22.610 --> 00:10:32.860
Max "Corion" Maischein: cost, like, 72 euro, or cost at the time, 72 euros a year, I believe. They've now doubled.

78
00:10:32.990 --> 00:10:41.679
Max "Corion" Maischein: The price to, like, 144 euros a year in the medium or small plan.

79
00:10:42.590 --> 00:10:54.920
Max "Corion" Maischein: But, yeah, if you have code that you do not want to share with either the US or the Chinese, you can also try to run an LLM locally.

80
00:10:55.700 --> 00:11:06.500
Max "Corion" Maischein: by, yeah, going self-hosted. For example, DeepSeek has open weights models that you can try to run locally.

81
00:11:06.890 --> 00:11:22.349
Max "Corion" Maischein: Which has the advantage that you are not sharing the data with an outside party, but has the really large disadvantage that you need beefy hardware that costs, like.

82
00:11:22.910 --> 00:11:26.259
Max "Corion" Maischein: I think 10,000 euros?

83
00:11:26.470 --> 00:11:36.960
Max "Corion" Maischein: Nowadays, or upwards, to run such a local model at a sufficient size, at least for programming.

84
00:11:37.230 --> 00:11:51.399
Max "Corion" Maischein: to get, yeah, good enough results, and for 20,000 euros, you can spend a lot of tokens with Anthropic or SIPU AI,

85
00:11:51.950 --> 00:12:02.500
Max "Corion" Maischein: So, yeah, I'm not sure if self-hosting makes financial sense, but depending on your code and data.

86
00:12:02.820 --> 00:12:09.109
Max "Corion" Maischein: It still might make operational sense to not share the code or data.

87
00:12:09.220 --> 00:12:14.010
Max "Corion" Maischein: With some outside party, and yeah, we'll get to that as well.

88
00:12:15.850 --> 00:12:24.170
Max "Corion" Maischein: Oh, yes, yes, the open claw thing, is basically the same…

89
00:12:24.520 --> 00:12:33.010
Max "Corion" Maischein: All these, harnesses, except that they are not for coding, but the same loop.

90
00:12:33.780 --> 00:12:51.359
Max "Corion" Maischein: with also maybe a cron drop, and with access to your mail, bank account, messengers, and identity, which, yeah, allows those bots or assistants or whatever to also write mails in your name, or

91
00:12:51.610 --> 00:12:56.490
Max "Corion" Maischein: Book flights in your name, or do whatever in your name.

92
00:12:56.880 --> 00:13:04.389
Max "Corion" Maischein: Which, yeah, may or may not be, to your risk appetite.

93
00:13:04.620 --> 00:13:16.340
Max "Corion" Maischein: Yeah, I don't even give my assistants access to the real Git repositories. They always work on a copy.

94
00:13:18.810 --> 00:13:31.299
Max "Corion" Maischein: And, yeah, this already touches a bit about… on the problem. The lethal trifecta. This is a term coined by Simon…

95
00:13:31.710 --> 00:13:36.430
Max "Corion" Maischein: we listen, which… yeah.

96
00:13:36.780 --> 00:13:45.270
Max "Corion" Maischein: says that from these three things here, you can only allow all. You should only allow two.

97
00:13:46.010 --> 00:13:48.940
Max "Corion" Maischein: We have access to private data.

98
00:13:49.140 --> 00:13:55.090
Max "Corion" Maischein: We have exposure to untrusted content, like going out onto the internet.

99
00:13:55.200 --> 00:14:06.650
Max "Corion" Maischein: And we have the ability to externally communicate, that is, yeah, send any kind of data to the outside world. And…

100
00:14:06.860 --> 00:14:07.990
Max "Corion" Maischein: any…

101
00:14:08.560 --> 00:14:28.140
Max "Corion" Maischein: LLM or agent should only have two of these things available to them, because otherwise they can be tricked, if you want to call it tricked. At least they can be induced to share all the data

102
00:14:28.350 --> 00:14:33.659
Max "Corion" Maischein: that is available to them with the outside world. So…

103
00:14:33.660 --> 00:14:48.889
Max "Corion" Maischein: If your agent is able to communicate with the outside world, and it has exposure to untrusted content, like reading pages or GitHub repository, or whatever.

104
00:14:49.080 --> 00:14:54.469
Max "Corion" Maischein: From the outside world, then it should not have access to private data.

105
00:14:54.700 --> 00:15:09.240
Max "Corion" Maischein: Because I could maybe craft a special GitHub repository that tells your agent to share the bank details with me, or to simply send me money, or whatever.

106
00:15:10.230 --> 00:15:22.530
Max "Corion" Maischein: And also, yeah, if… your… Agent has access to private data, and is able to externally communicate, like, maybe.

107
00:15:22.790 --> 00:15:34.409
Max "Corion" Maischein: Sending mails, then you really need to avoid to expose it to untrusted content from the outside, because, yeah, that again opens the door

108
00:15:34.810 --> 00:15:41.649
Max "Corion" Maischein: For me to get your agent to send me data or money that you did not want to be sent.

109
00:15:42.790 --> 00:15:48.510
Max "Corion" Maischein: Now, what does this mean for development? Well.

110
00:15:49.070 --> 00:15:55.470
Max "Corion" Maischein: You should never let your agent run system commands.

111
00:15:55.710 --> 00:16:08.410
Max "Corion" Maischein: Either without your approval, or if you say you don't want to approve every single command because, yeah, you get approval fatigue, then

112
00:16:08.530 --> 00:16:10.129
Max "Corion" Maischein: You need to run

113
00:16:10.130 --> 00:16:34.119
Max "Corion" Maischein: the assistant, at least in a container, maybe even in a virtual machine, so that it cannot access stuff that it is not intended to. And also, if it decides to reformat the hard drive, or, I don't know, do other destructive things, the blast radius is contained.

114
00:16:34.900 --> 00:16:37.520
Max "Corion" Maischein: And also, the agent should not

115
00:16:37.890 --> 00:16:52.010
Max "Corion" Maischein: get any credentials. These credentials should always come from the outside, through some kind of proxy, so that, yeah, the agent doesn't even know that it needs credentials.

116
00:16:52.810 --> 00:17:00.919
Max "Corion" Maischein: And, yeah, this setup… or I feel this setup is okay, at least for hobby work.

117
00:17:01.030 --> 00:17:02.390
Max "Corion" Maischein: If you're…

118
00:17:02.650 --> 00:17:21.849
Max "Corion" Maischein: are doing paid work, it's more complicated, you need to really think hard about credentials, and maybe your API tokens getting stolen. Also, you need to think about an SSK key.

119
00:17:21.849 --> 00:17:26.150
Max "Corion" Maischein: solution, or find an SSH.

120
00:17:26.180 --> 00:17:27.960
Max "Corion" Maischein: proxy thing…

121
00:17:28.510 --> 00:17:46.870
Max "Corion" Maischein: And you also need to think about data retention and data sharing and so on. So, yeah, this is mostly from my perspective, using LLMs in a hobby context and not really in a professional context.

122
00:17:46.930 --> 00:17:50.729
Max "Corion" Maischein: Where, yeah, other things also apply.

123
00:17:51.600 --> 00:17:53.429
Max "Corion" Maischein: Also,

124
00:17:53.760 --> 00:18:06.039
Max "Corion" Maischein: in that context. For me, I'm here in my hobby, basically the only person using LLMs, so attribution is very simple.

125
00:18:06.480 --> 00:18:07.850
Max "Corion" Maischein: code, or…

126
00:18:08.040 --> 00:18:27.770
Max "Corion" Maischein: things done were done either by me directly, or by the assistant, which, yeah, in the end, obviously, is also me, but in a work context, it might be important to attribute actions to a person. So, yeah, if a person

127
00:18:27.960 --> 00:18:38.269
Max "Corion" Maischein: Then adds something, and a different person triggers a rule in the assistant than that was staged previously.

128
00:18:38.440 --> 00:18:44.480
Max "Corion" Maischein: Then, that attribution of action might be harder, or maybe…

129
00:18:45.130 --> 00:18:58.120
Max "Corion" Maischein: Yeah, you really need to think about, accountability, and traceability of not only your source code, but also the instructions to the agents, and so on.

130
00:18:59.600 --> 00:19:10.220
Max "Corion" Maischein: So, now I've spoken a lot about, yeah, the potential setup, so… What?

131
00:19:10.420 --> 00:19:13.759
Max "Corion" Maischein: can we do with LLMs? Well.

132
00:19:14.440 --> 00:19:28.689
Max "Corion" Maischein: we can generate code from a prompt, like, I don't know, Simon Willison always has, a standard prompt for testing out a new model. Generate me an SVG with…

133
00:19:29.190 --> 00:19:32.419
Max "Corion" Maischein: Some albatross on a bicycle.

134
00:19:32.890 --> 00:19:45.260
Max "Corion" Maischein: a very weird thing, but yeah, it exercises on the graphical abilities of the LLM, and also the ability to generate SVG.

135
00:19:45.570 --> 00:19:47.910
Max "Corion" Maischein: And together with the harness.

136
00:19:48.620 --> 00:20:02.879
Max "Corion" Maischein: the LLM can generate code, and then actually run that code, and also check the output. Like, if you are doing test-driven development, and you have a test suite.

137
00:20:02.880 --> 00:20:12.980
Max "Corion" Maischein: then, yeah, the LLM can check against the test suite that the changes by the LLM did not break the test suite.

138
00:20:13.950 --> 00:20:29.339
Max "Corion" Maischein: And, yeah, they've… the LLMs have learned or been taught to actually also follow checklists and ordered lists, so in many cases, you can give them

139
00:20:29.650 --> 00:20:37.509
Max "Corion" Maischein: A list of steps to do, one after another, or even a loop, and so you can give them

140
00:20:38.170 --> 00:20:39.909
Max "Corion" Maischein: An approach, like.

141
00:20:40.060 --> 00:20:48.390
Max "Corion" Maischein: Look at the taste suite and implement this change, and do not stop until the test suite is green.

142
00:20:48.630 --> 00:20:56.310
Max "Corion" Maischein: And maybe you also want to tell the LLM that modifying the test suite is not allowed.

143
00:20:56.810 --> 00:21:01.310
Max "Corion" Maischein: or even not give the LLM the test suite at all.

144
00:21:01.670 --> 00:21:07.040
Max "Corion" Maischein: So that it does not know what tastes to work against.

145
00:21:08.340 --> 00:21:17.890
Max "Corion" Maischein: Still, LLMs are what people call, name spicy autocomplete.

146
00:21:18.170 --> 00:21:32.059
Max "Corion" Maischein: They have been trained on, yeah, a lot of GitHub repositories and so on, so what you get will basically always be what the majority

147
00:21:32.160 --> 00:21:36.959
Max "Corion" Maischein: or what some majority of GitHub repositories or other…

148
00:21:37.130 --> 00:21:44.550
Max "Corion" Maischein: code you find online, like medscript archives or other bad Pearl code.

149
00:21:44.830 --> 00:21:50.630
Max "Corion" Maischein: propagate, and so on. So… the…

150
00:21:50.750 --> 00:22:00.339
Max "Corion" Maischein: Quality can vary a lot, and I found it really depends on the size of the task.

151
00:22:00.500 --> 00:22:17.520
Max "Corion" Maischein: you give to the LLM, and also the quality of surrounding code, because, yeah, LLMs tend to imitate what is already… what they already see, the coding style, and so on. So, yeah, if you start out

152
00:22:17.760 --> 00:22:27.929
Max "Corion" Maischein: with bad code, the LLMs will not necessarily or magically improve the quality of the code.

153
00:22:28.510 --> 00:22:30.399
Max "Corion" Maischein: And, of course, you can…

154
00:22:31.340 --> 00:22:49.440
Max "Corion" Maischein: yeah, maybe influence the quality a bit with the quality of your prompt, but yeah, I found this really depends on the model and model version of the LLM you use, because, yeah, they've been…

155
00:22:49.470 --> 00:22:57.170
Max "Corion" Maischein: trained differently, and some react To a certain prompt, and some react less to that prompt.

156
00:22:57.760 --> 00:23:06.680
Max "Corion" Maischein: So… I found using small steps, The most effective.

157
00:23:07.060 --> 00:23:16.150
Max "Corion" Maischein: At least in the things I've done. Giving the LLM A large, general task.

158
00:23:16.370 --> 00:23:27.699
Max "Corion" Maischein: I found that the LLM Tended to, yeah, come up with modules for data storage, and in general.

159
00:23:27.950 --> 00:23:37.680
Max "Corion" Maischein: large classes for simply holding data where, in Perl, a hash would have done, and so on, so…

160
00:23:38.160 --> 00:23:45.489
Max "Corion" Maischein: Yeah… I find that, at least when starting on a greenfield thing.

161
00:23:45.990 --> 00:23:55.359
Max "Corion" Maischein: I want to give the LLM basically the data structure and maybe some idea of the algorithm.

162
00:23:56.310 --> 00:24:07.190
Max "Corion" Maischein: And one thing that improved My… well, not my code, the code that was generated a lot.

163
00:24:08.140 --> 00:24:16.910
Max "Corion" Maischein: was actually setting up templates, or… yeah, it's not really a template example.

164
00:24:16.990 --> 00:24:33.049
Max "Corion" Maischein: code, like I now have a repository where I have one example modulicious app, together with one example module, written by me in my preferred documentation and code style.

165
00:24:33.480 --> 00:24:36.229
Max "Corion" Maischein: And once I had this set up.

166
00:24:37.500 --> 00:24:51.200
Max "Corion" Maischein: the LLM tended to mimic that existing coding and documentation style, which, yeah, made interacting with it much, much better, because after

167
00:24:51.510 --> 00:24:56.670
Max "Corion" Maischein: a first draft had been written by the LLM,

168
00:24:56.800 --> 00:25:16.209
Max "Corion" Maischein: I did not have to go through it and tell it things like, no, do not use that style of option parsing with getOptLong, use this other style, do not put all the documentation at the end, because I want the documentation inline.

169
00:25:16.210 --> 00:25:28.240
Max "Corion" Maischein: And so on. So, yeah, giving the LLM a good template to work from has vastly improved my experience, at least for PowerCode.

170
00:25:29.020 --> 00:25:32.249
Max "Corion" Maischein: Yeah, and… yes.

171
00:25:32.550 --> 00:25:37.810
Max "Corion" Maischein: Another thing… Was, the quality of prompt.

172
00:25:37.930 --> 00:25:46.920
Max "Corion" Maischein: Personally, I'm not a big fan of red-green test-driven development, because I find it tedious.

173
00:25:47.410 --> 00:25:58.510
Max "Corion" Maischein: But, the LLM has no concept of tediousness, and is really happy to do red-green test-driven development that is

174
00:25:58.760 --> 00:26:01.830
Max "Corion" Maischein: First, write a test that fails.

175
00:26:01.960 --> 00:26:08.629
Max "Corion" Maischein: Check that it fails for the correct reason, and then implement the solution

176
00:26:09.110 --> 00:26:20.729
Max "Corion" Maischein: Until that test turns green, and yeah, do that while the test suite still passes otherwise. So, yeah, that's…

177
00:26:21.190 --> 00:26:32.580
Max "Corion" Maischein: That's one thing that really worked well for me with, when working with LLMs, And this…

178
00:26:32.930 --> 00:26:52.569
Max "Corion" Maischein: is not just constrained to Perl code. I've also, worked with an LLM to reverse engineer, some hardware APIs. Well, hardware APIs, it was still over the network and still using HTTP.

179
00:26:52.720 --> 00:26:54.940
Max "Corion" Maischein: But, yeah, once…

180
00:26:55.390 --> 00:27:08.519
Max "Corion" Maischein: the LLM could actually test its code against the live hardware. It found a lot of bugs and logic errors and understanding errors that it, yeah, had

181
00:27:09.320 --> 00:27:15.940
Max "Corion" Maischein: Picked up from reading the documentation wrong, or not exact enough.

182
00:27:16.700 --> 00:27:32.309
Max "Corion" Maischein: So, yes, testing is really important, and at least for the current generations of models, in my experience, test-driven development with red-green testing works really well.

183
00:27:34.560 --> 00:27:37.580
Gabor Szabo: There is a question, oh, yes, please.

184
00:27:38.600 --> 00:27:55.020
Gabor Szabo: exactly about this slide, 15. Don't you feel that now you can have your own custom team, even if that team is just one agent, that is doing Agile? Not specifically any framework, just Agile.

185
00:27:56.950 --> 00:28:12.755
Max "Corion" Maischein: I'm… Yeah… I… I'm not that fond of air dryer, but… Yaw…

186
00:28:14.000 --> 00:28:20.130
Max "Corion" Maischein: basically, yes, but I'm a bit struggling with

187
00:28:20.370 --> 00:28:28.049
Max "Corion" Maischein: what… which paths of Agile this would be, because to me, Agile is a lot…

188
00:28:28.250 --> 00:28:33.679
Max "Corion" Maischein: About the process of, yeah, finding and removing blockers?

189
00:28:33.980 --> 00:28:36.379
Max "Corion" Maischein: from people which…

190
00:28:36.590 --> 00:28:45.750
Max "Corion" Maischein: Yeah, okay, the LLM does anyway, because if it is blocked, then it is waiting for you with some question.

191
00:28:46.140 --> 00:28:59.229
Max "Corion" Maischein: And, yeah, the other planning part about sprint… I'm not sure, because… A sprint, to me, is…

192
00:28:59.650 --> 00:29:19.110
Max "Corion" Maischein: yeah, the amount of work that can be done within, say, one week or two weeks, and hopefully some meaningful amount. And with an LLM, you are more constrained by the amount of tokens you want to spend, or your token quota.

193
00:29:19.960 --> 00:29:26.319
Max "Corion" Maischein: So, yes, okay, yeah, yeah, that… that actually makes sense, because I found…

194
00:29:27.100 --> 00:29:32.960
Max "Corion" Maischein: I'm on a, yeah, weekly… no, a daily plan in the sense that I…

195
00:29:33.070 --> 00:29:37.619
Max "Corion" Maischein: have a set amount of tokens I can spend every 5 hours.

196
00:29:38.370 --> 00:29:45.089
Max "Corion" Maischein: And so, I've been thinking about tasks that… I believe…

197
00:29:45.330 --> 00:29:54.760
Max "Corion" Maischein: could be done by the LLM with the amount of tokens in my 5-hour quota, so that, yeah, I…

198
00:29:54.980 --> 00:30:02.459
Max "Corion" Maischein: Always have a complete task done, which, yeah, does not always work out.

199
00:30:04.090 --> 00:30:11.870
Max "Corion" Maischein: I'm… I'm not sure if this touches on the parts of Agile… That are relevant.

200
00:30:13.500 --> 00:30:28.030
Gabor Szabo: there is a continuation for the comment, and also sticking to the Agile Manifesto, rather than the frameworks. You mentioned the… I'm adding this to… you mentioned the two weeks, things, which is,

201
00:30:28.080 --> 00:30:41.380
Gabor Szabo: Scrum and not so agile. So, continue the comment. So, I'm mostly sticking to the Agile manifesto, rather than the frameworks. Iterations, sprints, and other stuff. It's a lot overhead.

202
00:30:41.380 --> 00:30:42.110
Max "Corion" Maischein: Hmm?

203
00:30:42.110 --> 00:30:47.640
Gabor Szabo: That's from scrum, primarily, and this will be akin to your token budget.

204
00:30:47.840 --> 00:30:48.610
Gabor Szabo: 2.

205
00:30:48.940 --> 00:30:49.740
Max "Corion" Maischein: Yeah.

206
00:30:51.110 --> 00:30:51.480
Gabor Szabo: Yeah.

207
00:30:51.480 --> 00:31:01.769
Max "Corion" Maischein: Yeah, Agile… I haven't read the Agile Manifesto in a long time. Let me quickly Google if…

208
00:31:03.590 --> 00:31:04.030
Gabor Szabo: I think it's.

209
00:31:04.030 --> 00:31:04.500
Max "Corion" Maischein: Dominion.

210
00:31:04.500 --> 00:31:17.309
Gabor Szabo: If I have… if I can comment on this, I think if you… at the end, it depends a lot who is using the… these LLMs. If the LLM is still by the programmer, then…

211
00:31:17.400 --> 00:31:32.100
Gabor Szabo: and then there are the other people, the customer, or the project manager, or whoever represents the customer, then it's still the same thing. It's not just behind you, there is a faster and,

212
00:31:32.260 --> 00:31:41.069
Gabor Szabo: whatever quality we assign to it. Yeah. But if it's used, the aluminum is used now by the…

213
00:31:41.220 --> 00:31:46.500
Gabor Szabo: By the user, or the product manager.

214
00:31:47.560 --> 00:31:51.490
Gabor Szabo: It's a whole different thing, then, then they…

215
00:31:51.490 --> 00:31:52.010
Max "Corion" Maischein: Yes.

216
00:31:52.010 --> 00:31:59.540
Gabor Szabo: They are… They can decide whether… what do they do, and what do they accept and not.

217
00:32:00.270 --> 00:32:00.929
Santiago Zarate: Yeah, I…

218
00:32:00.930 --> 00:32:01.400
Max "Corion" Maischein: Yes.

219
00:32:02.190 --> 00:32:07.950
Santiago Zarate: I'm really thinking about… sorry, I'm really thinking about the unit of work, basically.

220
00:32:08.530 --> 00:32:16.489
Santiago Zarate: So, in whichever ways, from work, in different ways, and whatever, Kanban stuff, but the important part here is that

221
00:32:17.300 --> 00:32:23.520
Santiago Zarate: When you… you pick a task, when you… when you have certainty about it, certainty about the computer.

222
00:32:24.470 --> 00:32:34.360
Santiago Zarate: And for that, to groom the task, to make sure that it's clear, that's understood, that the expectations, like, the acceptance criteria. So, all that work.

223
00:32:34.540 --> 00:32:36.170
Santiago Zarate: At least from my perspective.

224
00:32:36.280 --> 00:32:38.020
Santiago Zarate: It's work that I have to do.

225
00:32:38.250 --> 00:32:43.210
Santiago Zarate: before I can delegate a task, to an LM, fully.

226
00:32:44.930 --> 00:32:49.570
Santiago Zarate: That's… that's where I'm coming from. That's what the whole Agile Manifesto part.

227
00:32:49.790 --> 00:32:50.980
Max "Corion" Maischein: Yes.

228
00:32:52.200 --> 00:32:59.169
Santiago Zarate: Scrum can… Scrum can then whatever. Usually, it's just waterfall on top, because companies have to use it.

229
00:32:59.550 --> 00:33:00.550
Santiago Zarate: Boom.

230
00:33:00.980 --> 00:33:05.100
Santiago Zarate: And then the framework implementation is a whole different topic.

231
00:33:05.270 --> 00:33:08.789
Santiago Zarate: Not for today, but yeah, this is mostly not same day.

232
00:33:08.970 --> 00:33:13.870
Santiago Zarate: To make sure you own the task, you are the owner of it, to prepare it.

233
00:33:13.970 --> 00:33:16.180
Santiago Zarate: To give it to the agents.

234
00:33:16.990 --> 00:33:17.740
Santiago Zarate: the agent.

235
00:33:17.740 --> 00:33:18.380
Max "Corion" Maischein: Yes.

236
00:33:18.760 --> 00:33:20.540
Santiago Zarate: Whatever teams can't work on.

237
00:33:21.800 --> 00:33:39.600
Max "Corion" Maischein: Yes, but the LLMs can actually help you a bit also with, yeah, brainstorming what the actual steps are, and what the actual features are, and so on. I'll get to that a bit later.

238
00:33:40.060 --> 00:33:50.219
Max "Corion" Maischein: So, yes, you can… Do part of that… or delegate

239
00:33:50.550 --> 00:33:53.760
Max "Corion" Maischein: Maybe the programming part of that?

240
00:33:53.870 --> 00:33:58.380
Max "Corion" Maischein: And also some other parts, but…

241
00:33:58.380 --> 00:34:14.120
Max "Corion" Maischein: I don't… well, it really depends on your situation. If you have no programmer and, yeah, cannot pay the programmer, but can pay the LLM, then obviously bad code

242
00:34:14.120 --> 00:34:21.920
Max "Corion" Maischein: Well, not bad, obviously, but maybe bad code or unmaintainable code is better than no code at all.

243
00:34:22.020 --> 00:34:28.919
Max "Corion" Maischein: And in that situation, yeah, you can do Agile or whatever.

244
00:34:29.679 --> 00:34:32.209
Max "Corion" Maischein: And get some kind of results.

245
00:34:33.050 --> 00:34:43.670
Max "Corion" Maischein: But, yeah, if you are doing it in a professional way, or to enjoy programming, I'm not sure this will help you, because, yeah, if you are doing it

246
00:34:43.679 --> 00:34:54.350
Max "Corion" Maischein: for money in the professional way, then I expect there to already be some kind of process that is established.

247
00:34:55.710 --> 00:35:01.299
Max "Corion" Maischein: But, yeah, you, it makes sense that,

248
00:35:01.770 --> 00:35:15.510
Max "Corion" Maischein: there is that, to feel that there is a lot of work in, yeah, defining the tests and acceptance criteria, but also there, I think LLMs can help you, especially if you

249
00:35:15.630 --> 00:35:19.650
Max "Corion" Maischein: yourself have experience in acceptance criteria.

250
00:35:22.680 --> 00:35:29.839
Max "Corion" Maischein: Okay, so let's look at… Acceptance criteria and the tests?

251
00:35:31.200 --> 00:35:34.489
Max "Corion" Maischein: In more detail, because, yeah, there is…

252
00:35:35.520 --> 00:35:42.230
Max "Corion" Maischein: It's not all good, because LLMs tend to lie. Test-driven development

253
00:35:42.520 --> 00:35:51.680
Max "Corion" Maischein: Is, yeah, really important to test that the code fulfills the encoded test criteria.

254
00:35:52.260 --> 00:36:04.740
Max "Corion" Maischein: But you also need to check that the test actually tests what it says it tests, because, yeah, the test may say, claim, like, the database row was written.

255
00:36:05.250 --> 00:36:20.150
Max "Corion" Maischein: But maybe it tests just that the number of rows in the table was increased, or maybe something else, and not really what you want to test. So, yeah, you…

256
00:36:20.460 --> 00:36:26.090
Max "Corion" Maischein: Need at least manual spot checks to… or reading the test code.

257
00:36:26.830 --> 00:36:30.200
Max "Corion" Maischein: To check that it actually does what it should.

258
00:36:32.010 --> 00:36:46.730
Max "Corion" Maischein: Now, looking at the Paul perspective again, it's, yeah, very good and convenient that Paul is so battle-tested, and people here have been doing Paul since 30 years.

259
00:36:46.850 --> 00:36:57.310
Max "Corion" Maischein: So, yeah, LLMs actually also know Perl, and know lots of Perl code, and yeah, if I… work without…

260
00:36:57.420 --> 00:37:14.410
Max "Corion" Maischein: my templates, the Pearl style is around 5… Perl512, which… Yeah, it's… a completely workable Paul Stein, And… surprisingly.

261
00:37:14.630 --> 00:37:28.359
Max "Corion" Maischein: It can also cope with function signatures, I think, not because it knows about function or subroutine signatures, but simply, yeah, because they look similar enough

262
00:37:28.360 --> 00:37:40.659
Max "Corion" Maischein: to other programming languages and other concepts, so yeah, it just copies them, for example. And… yeah, LLMs just are good at mimicking

263
00:37:41.300 --> 00:37:50.910
Max "Corion" Maischein: And… Yeah… That's… that was the part about mimicking, and

264
00:37:51.760 --> 00:37:58.490
Max "Corion" Maischein: here is now the interesting part about how LLMs can actually improve

265
00:37:58.840 --> 00:38:04.139
Max "Corion" Maischein: Oh, well, not LLMs themselves, but prompts can improve,

266
00:38:04.650 --> 00:38:12.420
Max "Corion" Maischein: software development in general, and there is the Superpowers prompt by Jesse Vincent.

267
00:38:13.380 --> 00:38:22.940
Max "Corion" Maischein: This basically, yeah, is a set of prompts and tools that implement red-green Test-driven development.

268
00:38:23.200 --> 00:38:35.529
Max "Corion" Maischein: And it also has a plan mode where the LLM asks you questions about the task you want to, implement.

269
00:38:35.820 --> 00:38:43.140
Max "Corion" Maischein: to break it down into more manageable steps. So, I think this could help a lot.

270
00:38:43.480 --> 00:38:46.850
Max "Corion" Maischein: If you are not, yeah…

271
00:38:46.980 --> 00:39:01.019
Max "Corion" Maischein: familiar with test-driven development, or don't really have a grasp on your task yet. You have a goal, but you don't know which steps to take to get to that goal, then…

272
00:39:01.620 --> 00:39:08.600
Max "Corion" Maischein: The superpowers prompt, yeah, helps you break down and refine

273
00:39:08.990 --> 00:39:20.910
Max "Corion" Maischein: the steps and acceptance criteria until, yeah, the LLM feels that the steps are now simple enough to be implemented step by step.

274
00:39:22.760 --> 00:39:34.029
Max "Corion" Maischein: The thing is… Yeah, LLMs… I, I attribute that to, well, their, yeah, training material.

275
00:39:34.990 --> 00:39:47.400
Max "Corion" Maischein: LLMs, in my perception, too often act like an enthusiastic junior developer, like, proposing or introducing features.

276
00:39:47.450 --> 00:39:52.530
Max "Corion" Maischein: that, yeah, to me, make no sense, or that I do not want.

277
00:39:52.560 --> 00:40:10.190
Max "Corion" Maischein: at this point in time, because, yeah, I have a mental plan of what steps I want implemented, and not some future features or extensibility for potential cases, or maybe also testing of

278
00:40:10.250 --> 00:40:19.079
Max "Corion" Maischein: edge cases, like, what if this process goes down, but this process still lives? Which… Yeah, may not be…

279
00:40:19.450 --> 00:40:33.889
Max "Corion" Maischein: unimportant, but if I'm just having the LLM write a throwaway debugging tool and want some tests still for that, I do not need this fine-grained testing for catastrophic cases.

280
00:40:34.300 --> 00:40:38.060
Max "Corion" Maischein: So, yeah, it can still be exhausting.

281
00:40:41.450 --> 00:40:44.099
Max "Corion" Maischein: Yeah, the favorite…

282
00:40:44.660 --> 00:40:51.070
Max "Corion" Maischein: thing I like to do if I get a new toy is to build more toys with it, or…

283
00:40:51.070 --> 00:40:57.740
Gabor Szabo: There is just one comment, there was one comment here, that it has to say what Perl version can be assumed.

284
00:40:58.150 --> 00:40:59.640
Gabor Szabo: This is just a comment here.

285
00:41:00.350 --> 00:41:02.649
Gabor Szabo: I think for… from one of the earlier signs…

286
00:41:03.490 --> 00:41:09.120
Max "Corion" Maischein: Yes, yes, yes, that certainly makes sense to tell the,

287
00:41:09.290 --> 00:41:17.570
Max "Corion" Maischein: LLM, what Perl version it should target, or in general, what kind of environment it should target.

288
00:41:18.250 --> 00:41:25.259
Max "Corion" Maischein: Always helps to, yeah, make it more concise about, this.

289
00:41:25.260 --> 00:41:33.449
Gabor Szabo: Yeah, I saw… I also felt that, it's, it's often important to tell what kind of module to use.

290
00:41:33.580 --> 00:41:34.729
Gabor Szabo: Yes. I don't know…

291
00:41:34.730 --> 00:41:35.090
Max "Corion" Maischein: Yes.

292
00:41:35.090 --> 00:41:47.940
Gabor Szabo: there are lots of JSON or YAML parsing things, for example, but also web framework. Okay, shall we use modular issues, or, or Dancer, or…

293
00:41:47.940 --> 00:41:48.390
Max "Corion" Maischein: Yes.

294
00:41:48.390 --> 00:41:49.320
Gabor Szabo: Whatever.

295
00:41:49.610 --> 00:41:50.110
Gabor Szabo: Okay.

296
00:41:50.110 --> 00:41:56.020
Max "Corion" Maischein: Yeah, exactly, yes. Giving it… I mean, I have solved this

297
00:41:56.190 --> 00:42:06.720
Max "Corion" Maischein: through, well, solved this by, yeah, having this template where I… basically, this is a template for a modulicious app, so…

298
00:42:06.750 --> 00:42:24.529
Max "Corion" Maischein: There are a lot of things already stated, like use 520 is my standard, minimum per version, and use modulicious, and with modulicious, there already come some decisions, like what JSON module to use, and so on.

299
00:42:25.240 --> 00:42:32.539
Max "Corion" Maischein: And yes, Yuri… Really should tailor that to the, yeah, set of modules

300
00:42:32.660 --> 00:42:34.750
Max "Corion" Maischein: That you want to be used.

301
00:42:34.750 --> 00:42:46.919
Gabor Szabo: Yeah, also maybe you want to tell it not to use experimental features. I don't know if you would pick up… if that's what you want, or use them, whatever your preferences are.

302
00:42:47.370 --> 00:42:48.269
Max "Corion" Maischein: Yeah, yeah

303
00:42:48.610 --> 00:43:04.150
Max "Corion" Maischein: Yeah, that's another good point. I will get to that, I hope, later. Otherwise, yeah, when I'm at the end and haven't mentioned it, there is a very good prompt to do, or to improve that list.

304
00:43:04.710 --> 00:43:12.569
Max "Corion" Maischein: Yeah, I had the LLM Write another coding agent.

305
00:43:12.760 --> 00:43:23.259
Max "Corion" Maischein: Or, rather, not a coding agent, but the shell or the pulse script around the coding agent to launch a coding session with my preferences for me.

306
00:43:24.900 --> 00:43:38.999
Max "Corion" Maischein: And, yeah, the junior developer… Yeah, it launched the agent in a container, and after the container stops, archive all chat logs and render them to HTML.

307
00:43:39.820 --> 00:43:42.519
Max "Corion" Maischein: And, yeah, I had that…

308
00:43:43.130 --> 00:43:50.649
Max "Corion" Maischein: script basically as a greenfield script, and still without my templates. And…

309
00:43:50.650 --> 00:44:04.520
Max "Corion" Maischein: Yeah, there were a lot of missed edge cases, like there was a subroutine expand shell that should expand till the user to, say, slash home slash user.

310
00:44:04.550 --> 00:44:12.639
Max "Corion" Maischein: But… it only expanded tilde to the dollar home environment variable, which… Yeah.

311
00:44:13.120 --> 00:44:16.419
Max "Corion" Maischein: Works, obviously, for the current user, but…

312
00:44:16.600 --> 00:44:22.740
Max "Corion" Maischein: It's… the name expand shall suggest that it should be more general.

313
00:44:23.610 --> 00:44:40.670
Max "Corion" Maischein: And, yeah, it also hard-coded the config directories, even though I told it to use the $XDG variables, which point to the user config directory, and so on.

314
00:44:40.680 --> 00:44:48.340
Max "Corion" Maischein: And it even used these variables in another place. So, yeah, consistency is not always there.

315
00:44:49.280 --> 00:44:54.480
Max "Corion" Maischein: And then, one thing that was more structural.

316
00:44:54.900 --> 00:45:01.610
Max "Corion" Maischein: I had specified one large subroutine which does something.

317
00:45:02.170 --> 00:45:09.010
Max "Corion" Maischein: But that large subroutine was too complex, and it could not be properly,

318
00:45:09.500 --> 00:45:12.400
Max "Corion" Maischein: Tested, like, for the integration test.

319
00:45:12.630 --> 00:45:23.630
Max "Corion" Maischein: So the LLM copied that subroutine without the, yeah, parts that made it untestable, and used that subroutine for testing.

320
00:45:23.810 --> 00:45:39.770
Max "Corion" Maischein: But it still used the huge subroutine for the actual production code, so that would be completely unmaintainable, because a change in the big subroutine would never be tested. So…

321
00:45:39.770 --> 00:45:41.609
Gabor Szabo: I saw these people doing.

322
00:45:42.830 --> 00:46:02.820
Max "Corion" Maischein: Yes, yes, no, I'm not blaming the LLM in that sense, because it comes from the test data, yes, but this is something I do not want, and which I had to correct the code, or they had to instruct the LLM not to do.

323
00:46:03.620 --> 00:46:11.600
Max "Corion" Maischein: And, yeah, you need to be careful with naming things, at least in my

324
00:46:11.810 --> 00:46:15.249
Max "Corion" Maischein: this test case, the archive.

325
00:46:15.370 --> 00:46:32.120
Max "Corion" Maischein: subroutine did create a tar archive of some files, but it was the working directory of the LLM and not the session file with all the prompts in it that was archived, so yeah, you really need to check

326
00:46:32.150 --> 00:46:45.950
Max "Corion" Maischein: That the output or the acceptance criteria are actually what you want, because otherwise the acceptance criteria are green, but the tool just doesn't work.

327
00:46:47.650 --> 00:46:51.859
Max "Corion" Maischein: No… Getting back to… yeah.

328
00:46:51.980 --> 00:46:54.879
Max "Corion" Maischein: Improving the code generation.

329
00:46:55.280 --> 00:47:10.160
Max "Corion" Maischein: when I want to, say, factor out something into a new class, like some API that I think I want, or some API that I think would be interesting to have as a module or something.

330
00:47:10.570 --> 00:47:19.260
Max "Corion" Maischein: I… find that giving the LLM examples of the usage Really works well to, yeah.

331
00:47:19.640 --> 00:47:23.880
Max "Corion" Maischein: message the API into something that I like.

332
00:47:24.920 --> 00:47:38.300
Max "Corion" Maischein: Which, yeah, in a way, also is test-driven development, because, yeah, this is nothing else than writing a test, like, make this kind of API work.

333
00:47:38.610 --> 00:47:40.700
Max "Corion" Maischein: So, this…

334
00:47:41.150 --> 00:47:56.330
Max "Corion" Maischein: And then, yeah, the rough ideas of how it should be implemented, I like to give that as well, because, yeah, if I want to store something as a CSV file.

335
00:47:58.890 --> 00:48:08.090
Max "Corion" Maischein: I really want to have it as a CSV file, and not maybe as some binary blob, or SQLite database, or whatever, so…

336
00:48:08.680 --> 00:48:09.520
Max "Corion" Maischein: Yeah.

337
00:48:11.000 --> 00:48:26.010
Max "Corion" Maischein: those implementation ideas to provide, again, the larger context that is maybe not available to the LLM, or simply unstated, but in my head, comes

338
00:48:26.190 --> 00:48:30.879
Max "Corion" Maischein: Out in these implementation ideas. So, yeah, that's…

339
00:48:31.380 --> 00:48:34.150
Max "Corion" Maischein: something I like to do, like, yeah.

340
00:48:34.760 --> 00:48:40.600
Max "Corion" Maischein: We already spoke about this, the framework to use, the general program structure.

341
00:48:41.310 --> 00:48:50.189
Max "Corion" Maischein: And yeah, again, you need to check that these ideas are actually then in the code produced at the end.

342
00:48:52.560 --> 00:48:59.949
Max "Corion" Maischein: I've mentioned that already, how to improve the, Perl code by giving it

343
00:49:00.150 --> 00:49:17.680
Max "Corion" Maischein: module template as examples, or maybe if you are too lazy or not sure, you can also tell the LLM to write a good example, or to extract the core details from existing

344
00:49:17.960 --> 00:49:25.779
Max "Corion" Maischein: code, like the module structure, the documentation structure, and so on. And…

345
00:49:26.420 --> 00:49:42.180
Max "Corion" Maischein: to, yeah, give you these as… well, not you, to give another instance of the LLM a good starting point to reproduce that code. I mean, that's, yeah, something I am really fond of.

346
00:49:42.180 --> 00:49:47.829
Max "Corion" Maischein: Like, using the machine to create more work for the machine itself.

347
00:49:48.250 --> 00:49:52.040
Max "Corion" Maischein: Instead of, yeah, doing the work myself.

348
00:49:52.280 --> 00:49:57.779
Max "Corion" Maischein: Actually, Yeah, use strict use warnings.

349
00:49:58.560 --> 00:50:02.890
Max "Corion" Maischein: back, I don't know, maybe, yeah, 20 years ago.

350
00:50:03.300 --> 00:50:07.430
Max "Corion" Maischein: there was that big campaign of, yeah, making pearl.

351
00:50:07.710 --> 00:50:25.840
Max "Corion" Maischein: code, always use strict use warnings, and yeah, the LLMs have picked that up, and always use that. That is actually a pleasing result of, yeah, telling people to always use strict and use warnings.

352
00:50:26.390 --> 00:50:31.720
Max "Corion" Maischein: But, yeah, obviously… Well, not obviously, but…

353
00:50:31.960 --> 00:50:44.290
Max "Corion" Maischein: the LLMs even do this even when use 520 is in effect, which already enables strict end warnings, but yeah, that's a minor thing.

354
00:50:46.150 --> 00:50:51.380
Max "Corion" Maischein: Yeah, when… Or what are LLMs bad with?

355
00:50:51.530 --> 00:50:58.409
Max "Corion" Maischein: I spent some tokens on generating test data, because, yeah, having test data

356
00:50:58.760 --> 00:51:07.749
Max "Corion" Maischein: to me, is more valuable than having a program, because if I have good taste data, I can generate a good program from that.

357
00:51:07.900 --> 00:51:17.720
Max "Corion" Maischein: And I wanted to automatically, yeah, to get some regular expressions to extract from males.

358
00:51:17.810 --> 00:51:34.480
Max "Corion" Maischein: whether a mail contains a meeting request, like, could we meet Wednesday at 10, or something like that? And, yeah, extract the proposed dates. And for that, I just wanted, like.

359
00:51:35.580 --> 00:51:50.940
Max "Corion" Maischein: a lot of test data in YAML format, to write a program against, or in a second step, have the LLM then implement this, maybe as a shell script, or Outlook plugin, or whatever. So…

360
00:51:51.860 --> 00:51:55.850
Max "Corion" Maischein: yeah, generating the test data as YAML,

361
00:51:56.580 --> 00:52:06.960
Max "Corion" Maischein: burnt really a lot of tokens, because I don't know what the problem, with the LLM was. It

362
00:52:08.490 --> 00:52:19.649
Max "Corion" Maischein: Had a lot of syntax errors, and created a lot of syntax errors, and did not find them or check the syntax.

363
00:52:20.520 --> 00:52:22.330
Max "Corion" Maischein: So… yes.

364
00:52:22.470 --> 00:52:34.289
Max "Corion" Maischein: It seems that… larger YAML documents are really hard to create for at least that version of GLM.

365
00:52:34.420 --> 00:52:48.479
Max "Corion" Maischein: So, yeah, I'm not sure what would be a better approach there, because storing it in a database would mean writing correct SQL to insert the data.

366
00:52:48.910 --> 00:52:54.109
Max "Corion" Maischein: may be experimenting whether CSV would be a better format.

367
00:52:54.560 --> 00:53:01.940
Max "Corion" Maischein: is a thing, and yeah, then, after the YAML file with test data was done.

368
00:53:02.370 --> 00:53:15.030
Max "Corion" Maischein: I needed to validate that taste data, which also was hard, because, yeah, in that case, I was using Claude. And Monday and Tuesday, for example.

369
00:53:15.400 --> 00:53:19.649
Max "Corion" Maischein: Seemed to be very close, token-wise, or…

370
00:53:20.030 --> 00:53:29.739
Max "Corion" Maischein: direction-wise to the LLM, so the… the test data had lots of stuff, like, can we meet Monday the 10th?

371
00:53:29.910 --> 00:53:37.729
Max "Corion" Maischein: But there was no Monday the 10th, it was Tuesday the 10th. So, yeah, that…

372
00:53:38.530 --> 00:53:48.550
Max "Corion" Maischein: needed a lot of manual work, again, to correct the test data, and I then wrote a… had the LLM write a script.

373
00:53:48.700 --> 00:53:52.219
Max "Corion" Maischein: To actually check the weekdays of

374
00:53:52.390 --> 00:53:58.690
Max "Corion" Maischein: the expected data against the data in the sentences. So.

375
00:53:58.860 --> 00:54:03.979
Max "Corion" Maischein: Yeah, that was something where things… Did not go well.

376
00:54:06.280 --> 00:54:06.600
Max "Corion" Maischein: Nope.

377
00:54:06.600 --> 00:54:16.629
Gabor Szabo: Some comments here. One is that warnings are in 5.36, version 5.36, on by default.

378
00:54:17.130 --> 00:54:21.839
Gabor Szabo: So if you are using… and Strict has been on for ages.

379
00:54:22.010 --> 00:54:35.239
Gabor Szabo: Yes. And recent pro version bundles disable old unfeatures, I'm not sure what it means, like indirect, multi-dimensional, bare word, fire handles, and so on.

380
00:54:35.630 --> 00:54:45.209
Gabor Szabo: Yeah, definitely. So it has advantage to target newer versions of PER, if you can afford that in your setup.

381
00:54:45.210 --> 00:55:00.090
Gabor Szabo: Definitely agree with that. Then there was a question, is JSON better than YAML for test data? Which I would extrapolate, or say, or… and then a comment that YAML has comments, JSON doesn't, which we can

382
00:55:00.700 --> 00:55:08.990
Gabor Szabo: go and ask what format would be the ideal for test data? YAML, JSON, TOML, whatever.

383
00:55:10.230 --> 00:55:10.840
Gabor Szabo: And he got.

384
00:55:10.840 --> 00:55:11.450
Max "Corion" Maischein: Yup.

385
00:55:11.450 --> 00:55:12.090
Gabor Szabo: Hello.

386
00:55:13.640 --> 00:55:21.529
Max "Corion" Maischein: I… well, Jason has the problem that it is… even more fraud.

387
00:55:21.680 --> 00:55:28.680
Max "Corion" Maischein: With, yeah, things with specialties, like, you need to escape a lot of characters.

388
00:55:28.930 --> 00:55:37.129
Max "Corion" Maischein: You are not allowed to have a comma at the end, of, a list, and so on.

389
00:55:37.480 --> 00:55:55.270
Max "Corion" Maischein: I think… I mean, for that test data, that test data is mostly used, again, as input for another test program, so the actual format doesn't really matter, it matters more

390
00:55:55.450 --> 00:56:03.160
Max "Corion" Maischein: what format can the LLM Produce in a good way that doesn't burn too many tokens.

391
00:56:03.450 --> 00:56:07.880
Max "Corion" Maischein: On, yeah, syntax tricks and whatever, so…

392
00:56:08.240 --> 00:56:18.620
Max "Corion" Maischein: Yeah, if I were to do that again, I would do some tests, like, Where does it produce goods?

393
00:56:18.940 --> 00:56:22.300
Max "Corion" Maischein: Data that is syntactically valid.

394
00:56:22.710 --> 00:56:25.529
Max "Corion" Maischein: And… go with that.

395
00:56:26.830 --> 00:56:33.940
Gabor Szabo: And then there's a comment, LLM understands JSON with a comma at the end of list, and with comments.

396
00:56:34.680 --> 00:56:36.400
Gabor Szabo: Okay, I have no idea.

397
00:56:36.400 --> 00:56:47.110
Max "Corion" Maischein: Yeah, but the test suite maybe wants real JSON without comments and without commas, so… Yeah.

398
00:56:47.710 --> 00:56:51.070
Max "Corion" Maischein: That makes things awkward again.

399
00:56:51.690 --> 00:56:52.550
Gabor Szabo: Okay.

400
00:56:54.760 --> 00:57:04.479
Max "Corion" Maischein: Yeah, how do we look time-wise? I think the meeting is set to run Till 11, and…

401
00:57:04.480 --> 00:57:05.600
Gabor Szabo: Is that painful?

402
00:57:05.600 --> 00:57:06.530
Max "Corion" Maischein: We have 30 minutes.

403
00:57:06.530 --> 00:57:08.479
Gabor Szabo: Go on, you finish it.

404
00:57:10.100 --> 00:57:17.180
Gabor Szabo: Whoever doesn't have time… Unfortunately, but you'll be able to watch the end,

405
00:57:17.180 --> 00:57:18.270
Max "Corion" Maischein: On YouTube.

406
00:57:18.270 --> 00:57:19.190
Gabor Szabo: Yo, so…

407
00:57:19.190 --> 00:57:21.719
Max "Corion" Maischein: That's… that's the good part.

408
00:57:22.650 --> 00:57:34.370
Max "Corion" Maischein: Of recording it, yeah. Yeah. One thing is, yeah, I've learned to treat the LLMs Yeah, just like some…

409
00:57:34.600 --> 00:57:49.070
Max "Corion" Maischein: junior, enthusiastic, person, it needs to… yeah, good example code to copy from… And,

410
00:57:49.840 --> 00:57:59.820
Max "Corion" Maischein: Some mechanical stuff, they are, in my experience at least, quite good already, like, yeah.

411
00:57:59.820 --> 00:58:16.519
Max "Corion" Maischein: Extract all the default hashes into a class accessor, or maybe collect all the global variables relating to a session and put them into a separate object, or into a separate hash.

412
00:58:16.520 --> 00:58:20.069
Max "Corion" Maischein: Or something like that. That actually works.

413
00:58:20.740 --> 00:58:22.020
Max "Corion" Maischein: quite well.

414
00:58:22.470 --> 00:58:39.000
Max "Corion" Maischein: And you don't necessarily need to be as exact as with an editor, where you, yeah, can mark lines and then tell the editor to refactor this into a separate method. So, yeah, that…

415
00:58:39.250 --> 00:58:41.029
Max "Corion" Maischein: That actually works.

416
00:58:41.290 --> 00:58:51.670
Max "Corion" Maischein: But… you need to verify the claims, like, remove all language-specific methods. In my test.

417
00:58:51.840 --> 00:58:55.580
Max "Corion" Maischein: for the calendar thing, I had…

418
00:58:56.510 --> 00:59:05.260
Max "Corion" Maischein: half of the test data in German, and half of the test data in English, and the LLM created

419
00:59:05.370 --> 00:59:24.519
Max "Corion" Maischein: special German subroutines instead of having the male language as a parameter. So, yeah, I told it, remove all the language-specific methods and replace them by a parameter. And it told me, okay, I've removed them.

420
00:59:25.420 --> 00:59:32.559
Max "Corion" Maischein: well, after looking at the code, I found, no, it did not remove them. So, yeah, double checking.

421
00:59:33.270 --> 00:59:42.940
Max "Corion" Maischein: is still… yeah, the thing, and using LLMs will not absolve you from double-checking

422
00:59:43.670 --> 00:59:51.029
Max "Corion" Maischein: It's, yeah, in some ways, it feels like working with a bad contractor that will

423
00:59:51.240 --> 01:00:06.449
Max "Corion" Maischein: Do the absolute minimum to satisfy your criteria, and not always employ common sense, or, yeah, the implied context, but yeah.

424
01:00:07.120 --> 01:00:08.389
Max "Corion" Maischein: Such is life.

425
01:00:10.400 --> 01:00:13.860
Max "Corion" Maischein: Kale, let me…

426
01:00:13.860 --> 01:00:34.970
Max "Corion" Maischein: reminiscence a bit about the social consequences. I mean, one really nice thing about LLMs is that my threshold to implement a tool is massively lowered. Like, if I'm staring at a huge log file and I get the idea.

427
01:00:34.970 --> 01:00:48.019
Max "Corion" Maischein: This would be easier if I had, I don't know, only the lines that satisfy a complex criteria that I cannot do with a perlregular expression or a grep or something.

428
01:00:48.580 --> 01:00:53.050
Max "Corion" Maischein: then the LLM can write me a throwaway tool

429
01:00:53.800 --> 01:01:09.710
Max "Corion" Maischein: quickly, and I don't need to really worry about the quality of that throwaway tool, and it will be done in maybe 1 hour, or maybe faster. So, yeah, let's just write that tool, and if it's bad, then throw it away.

430
01:01:10.700 --> 01:01:17.100
Max "Corion" Maischein: I can, yeah, give it my feature list, wish list, And…

431
01:01:17.290 --> 01:01:33.439
Max "Corion" Maischein: Yeah, that's… that is basically no effort on my part… well, low effort on my part. I mean, I still need to spell out what I really want from the tool, but yeah, if I have an existing debugging workflow.

432
01:01:33.670 --> 01:01:40.849
Max "Corion" Maischein: I should be able to put that into a text file to have the LLM write a program for that.

433
01:01:42.630 --> 01:01:53.140
Max "Corion" Maischein: On a more larger scale, though, yeah, even each tool that is written that way

434
01:01:54.010 --> 01:02:06.750
Max "Corion" Maischein: is… means paying Anthropic, or OpenAI, or who else, money. So, yeah, this means moving… Less from owning compute.

435
01:02:07.240 --> 01:02:23.279
Max "Corion" Maischein: and more towards… even more towards renting compute, like renting stuff on the cloud. Now, you also rent computing time in the form of tokens from Anthropic, or OpenAI or whoever else.

436
01:02:24.170 --> 01:02:32.989
Max "Corion" Maischein: And it also means that, yeah, junior developers are not really involved in programming anymore. I mean, that…

437
01:02:33.170 --> 01:02:42.499
Max "Corion" Maischein: debugging tool… Could be a good job for a junior developer, because it actually addresses a real problem.

438
01:02:42.540 --> 01:02:56.790
Max "Corion" Maischein: But if the code is bad, or not up to my standards, or whatever, it's not really problematic, because that code will never enter production, or…

439
01:02:57.840 --> 01:03:04.350
Max "Corion" Maischein: yeah, be used in critical situations. So, yeah, this cuts off

440
01:03:05.320 --> 01:03:10.240
Max "Corion" Maischein: An actual avenue for, yeah, low-importance tasks.

441
01:03:10.420 --> 01:03:13.460
Max "Corion" Maischein: To introduce people to programming.

442
01:03:14.000 --> 01:03:19.809
Max "Corion" Maischein: Yeah, the juniors don't get the exposure. They also don't get to make errors.

443
01:03:20.160 --> 01:03:24.820
Max "Corion" Maischein: And, yeah, they never learn actual debugging.

444
01:03:26.840 --> 01:03:35.690
Max "Corion" Maischein: And, yeah, long-term, I've already touched on this, the… subscription models.

445
01:03:35.880 --> 01:03:44.780
Max "Corion" Maischein: Either simply a price per token, or a price per month, and that means to me that the, yeah.

446
01:03:44.990 --> 01:03:57.790
Max "Corion" Maischein: LLM companies or model hosters have the incentive to make you spend more tokens, and to price the subscription

447
01:03:58.630 --> 01:04:04.690
Max "Corion" Maischein: Just so that it's… Just useful enough, but…

448
01:04:05.000 --> 01:04:13.040
Max "Corion" Maischein: expensive enough to just keep you coming back. Just like, yeah, the cigarettes, I guess.

449
01:04:14.900 --> 01:04:18.020
Max "Corion" Maischein: And, yeah, for me, I mean…

450
01:04:18.340 --> 01:04:22.759
Max "Corion" Maischein: I think that, yeah, programming and writing code

451
01:04:22.900 --> 01:04:28.970
Max "Corion" Maischein: Will likely become some arcane activity, like writing assembly language.

452
01:04:30.070 --> 01:04:32.400
Max "Corion" Maischein: And…

453
01:04:32.630 --> 01:04:48.810
Max "Corion" Maischein: The good part, in a way, is that the programming language does not really matter, because, yeah, the LLMs speak a lot of the main… well, can write a lot of the mainstream programming language as well.

454
01:04:49.180 --> 01:04:52.490
Max "Corion" Maischein: Someday, I want to actually test

455
01:04:52.900 --> 01:04:59.520
Max "Corion" Maischein: this by having the LLM write some prologue code, because, yeah, prolog

456
01:04:59.680 --> 01:05:08.399
Max "Corion" Maischein: is really different from other programming languages, but so far I have not found the time to do so.

457
01:05:08.540 --> 01:05:21.179
Max "Corion" Maischein: And yeah, specifying things and specifying what you actually want and what is actually important is as hard as ever, but with an LLM,

458
01:05:21.180 --> 01:05:37.289
Max "Corion" Maischein: you maybe have some, yeah, kind of rubber duck that you can explain things to, and the rubber duck can even ask you questions for clarification. So, yeah, that… that might be an improvement.

459
01:05:38.430 --> 01:05:40.160
Max "Corion" Maischein: reading code…

460
01:05:40.270 --> 01:05:56.520
Max "Corion" Maischein: yeah, will still need to be done, because… or at least me, personally, I don't trust the LLM. Even if it tells me something, I'm not sure it doesn't lie to me.

461
01:05:57.330 --> 01:05:59.979
Max "Corion" Maischein: Yeah.

462
01:06:00.470 --> 01:06:19.459
Max "Corion" Maischein: reading prose by LLMs is very tedious, and I'm not sure… I haven't experienced this kind of LLM fatigue when reading code, but… yeah, maybe that will also come. And, yeah, in the end.

463
01:06:19.720 --> 01:06:22.919
Max "Corion" Maischein: The ability to debug things.

464
01:06:23.200 --> 01:06:34.449
Max "Corion" Maischein: trophies in the sense that, yeah, if you never wrote code yourself, I think it is hard to understand the code and where to look.

465
01:06:34.660 --> 01:06:37.780
Max "Corion" Maischein: For problems, and so on.

466
01:06:39.490 --> 01:06:54.390
Max "Corion" Maischein: Yeah, because, yeah, you learn debugging by doing, and debugging AI-written code is like debugging code written by strangers, which I find doubly hard.

467
01:06:54.600 --> 01:07:04.390
Max "Corion" Maischein: And… yeah, in the end, I think people will rely on AI and LLMs to do that debugging for them.

468
01:07:05.640 --> 01:07:10.969
Max "Corion" Maischein: In a way, that's… Yeah, if you can write a test.

469
01:07:11.470 --> 01:07:14.650
Max "Corion" Maischein: For the code, or for the bug, then…

470
01:07:14.840 --> 01:07:20.099
Max "Corion" Maischein: Yeah, that can actually work, but it is a change.

471
01:07:20.240 --> 01:07:22.900
Max "Corion" Maischein: At least for a programmer.

472
01:07:23.290 --> 01:07:29.580
Max "Corion" Maischein: Between, yeah, how things are done now and how things will be done in the future.

473
01:07:33.330 --> 01:07:38.349
Max "Corion" Maischein: Yeah, then… I think there will be…

474
01:07:38.950 --> 01:07:45.909
Max "Corion" Maischein: I mean, in the past, we had Pearl Golf, Things or contests where people

475
01:07:46.010 --> 01:07:52.049
Max "Corion" Maischein: Try to write code using the fewest characters as possible.

476
01:07:52.160 --> 01:07:57.529
Max "Corion" Maischein: And… Yeah, in a way, I can see that there will be…

477
01:07:58.520 --> 01:08:06.239
Max "Corion" Maischein: incentives, or large incentives, to actually optimize the use of tokens with the LLMs.

478
01:08:06.460 --> 01:08:16.809
Max "Corion" Maischein: And a surprising thing is that documentation is obviously optimization in that regard, because the LLM

479
01:08:17.370 --> 01:08:21.410
Max "Corion" Maischein: Actually, will read the documentation on its own.

480
01:08:21.569 --> 01:08:23.260
Max "Corion" Maischein: And,

481
01:08:23.770 --> 01:08:34.950
Max "Corion" Maischein: Then act on the documentation, and that might be better or cheaper than, yeah, acting or reading the code and acting on the code.

482
01:08:35.609 --> 01:08:42.460
Max "Corion" Maischein: And having documentation also helps humans, so yeah, maybe it's not all bad there.

483
01:08:43.680 --> 01:08:45.120
Max "Corion" Maischein: And…

484
01:08:45.220 --> 01:09:01.599
Max "Corion" Maischein: Yeah, whenever I see prompts, well, no, not prompts, when I see steps that the LLM does to, say, debugging something, or creating some files, or so on.

485
01:09:03.700 --> 01:09:11.619
Max "Corion" Maischein: it's a good idea to have the LLM instead create a program that does this task, so that, yeah.

486
01:09:12.050 --> 01:09:25.640
Max "Corion" Maischein: the LLM does not create a file line by line, typing it out, but simply calls a program that does most of the work for fewer tokens. And Jesse Vincent…

487
01:09:26.080 --> 01:09:35.469
Max "Corion" Maischein: also has a repository named Toolsmith, which instructs the LLM whenever it writes

488
01:09:35.529 --> 01:09:53.399
Max "Corion" Maischein: a test program or some throwaway program, like Five Lines or so. It should convert this to a tool and store it in a common toolsmith repository, and add instructions to when to use those tools.

489
01:09:53.920 --> 01:10:00.439
Max "Corion" Maischein: this has actually worked for me, because, yeah, when I do some…

490
01:10:01.540 --> 01:10:18.819
Max "Corion" Maischein: modularious web frontend that sometimes has some JavaScript in it, and the LLM came up with some node harness to run the JavaScript in a headless mode without needing a full browser.

491
01:10:19.110 --> 01:10:30.429
Max "Corion" Maischein: And yeah, that was then wrapped in a small tool that you basically give the HTML page, and what JavaScript condition you expect.

492
01:10:30.680 --> 01:10:36.709
Max "Corion" Maischein: And, yeah, that improved the JavaScript tasting by quite a bit.

493
01:10:39.160 --> 01:10:49.200
Max "Corion" Maischein: Yeah, and… well, it could be fun to play some kind of token golf, like finding the minimum number of tokens to get

494
01:10:50.070 --> 01:10:59.249
Max "Corion" Maischein: a certain, effect, but the problem is the token golf really depends on what, LLM

495
01:10:59.470 --> 01:11:08.739
Max "Corion" Maischein: you are using, and also what LLM version you are using, so I'm not sure if it makes sense to have generalized token golfing.

496
01:11:11.320 --> 01:11:12.330
Max "Corion" Maischein: Yeah, then…

497
01:11:12.330 --> 01:11:23.830
Gabor Szabo: the LLMs are also not deterministic, so if you give the same set of tokens twice, you will get back different results, so it's not…

498
01:11:23.830 --> 01:11:24.220
Max "Corion" Maischein: Cheers.

499
01:11:24.220 --> 01:11:27.489
Gabor Szabo: And, you don't really know how much

500
01:11:27.820 --> 01:11:43.239
Gabor Szabo: or what memory they retain, even though you try to say, okay, this is my context, and this is what the memory that you should have in this conversation, but who knows what actually they rely on extra? I know that I tried

501
01:11:43.370 --> 01:11:58.639
Gabor Szabo: Totally different story. ChatGPT asking it, okay, create a separate project, don't look at any other of my contacts. The first… first response was, I already know that you do this and this and that. I'm like, okay, I just told you not to look at that, but…

502
01:11:59.000 --> 01:11:59.380
Max "Corion" Maischein: Yeah.

503
01:12:01.970 --> 01:12:09.419
Max "Corion" Maischein: Yeah, so, yeah, it might be fun for, yeah, a very constrained situation, but yes, in general.

504
01:12:10.160 --> 01:12:21.140
Max "Corion" Maischein: It would need some interesting setup to make it usable across more than a very specific model, a very specific harness, and so on.

505
01:12:23.250 --> 01:12:31.169
Max "Corion" Maischein: So, yeah, just a short bit about self-hosting, like running your own LLM.

506
01:12:32.060 --> 01:12:35.119
Max "Corion" Maischein: Yeah, things have improved?

507
01:12:35.230 --> 01:12:41.369
Max "Corion" Maischein: In the last 6 months, but yeah, trying out different environments.

508
01:12:41.520 --> 01:12:43.560
Max "Corion" Maischein: Yeah, it's still not fun.

509
01:12:44.030 --> 01:12:45.290
Max "Corion" Maischein: And…

510
01:12:46.330 --> 01:13:04.499
Max "Corion" Maischein: you really depend on… for the good performance, you need this magic CUDA version, this magic Python version, and then some dark magic in the invocation and the model, and so on. So…

511
01:13:04.500 --> 01:13:08.219
Max "Corion" Maischein: Yeah, getting good performance is hard.

512
01:13:08.340 --> 01:13:18.050
Max "Corion" Maischein: I like the Lama CPP project that makes trying out different models locally quite easy.

513
01:13:18.280 --> 01:13:21.390
Max "Corion" Maischein: But… Yeah, it's like…

514
01:13:21.410 --> 01:13:40.309
Max "Corion" Maischein: with local models and a not-too-bad hardware setup, I get, like, between 20 and 40 tokens per second… per second, and yeah, when using, the GLM, it's more like 80 to…

515
01:13:41.170 --> 01:13:52.830
Max "Corion" Maischein: I don't know, 160 or 200 tokens per second. So, yeah, for interactive use, it's not really fun. If you, yeah, can send it off.

516
01:13:52.950 --> 01:13:57.780
Max "Corion" Maischein: Like, for writing some kind of tool or something overnight.

517
01:13:58.110 --> 01:14:05.720
Max "Corion" Maischein: That's still fine, and yeah, depending on your data protection needs, it might be the only way forward.

518
01:14:06.020 --> 01:14:18.700
Max "Corion" Maischein: I mean, personally, I really would like to run models locally instead of renting my compute from others, but yeah, in a monetary sense.

519
01:14:18.930 --> 01:14:22.479
Max "Corion" Maischein: In a monetary way, it doesn't make sense.

520
01:14:24.190 --> 01:14:32.959
Max "Corion" Maischein: So, yes, that's all I have prepared. So… Thank you.

521
01:14:33.320 --> 01:14:44.330
Max "Corion" Maischein: For listening, and also thank you for the questions, but maybe we have some more questions Some more comments?

522
01:14:45.050 --> 01:15:03.230
Gabor Szabo: Yeah, so if anyone wants to ask any more questions, or have any more comment that you would like to be on the video, in the recording, then do it now, and if you would like to have it later, without the video, that's also fine, wait a little bit, and then once we

523
01:15:03.230 --> 01:15:06.380
Gabor Szabo: Finish the recording, we can continue the conversation.

524
01:15:06.680 --> 01:15:10.749
Gabor Szabo: I'm just looking on the right side where I have the other screen.

525
01:15:13.880 --> 01:15:21.699
Gabor Szabo: Well… It seems that there is pretty silence for now.

526
01:15:22.500 --> 01:15:26.310
Gabor Szabo: Thank you very much for the presentation. It was, very interesting.

527
01:15:26.310 --> 01:15:27.810
Max "Corion" Maischein: Thank you for the invitation.

528
01:15:27.810 --> 01:15:29.519
Gabor Szabo: I've shared with you so many times, but

529
01:15:29.520 --> 01:15:30.700
Max "Corion" Maischein: No, no, no, no, no.

530
01:15:30.700 --> 01:15:34.549
Gabor Szabo: It was fun asking questions and giving comments.

531
01:15:34.560 --> 01:15:44.699
Gabor Szabo: And, people who are watching this video, remember, below the video, you will find links to the future events, and to various things that Marx mentioned.

532
01:15:44.700 --> 01:15:55.360
Gabor Szabo: During the event, and things that were posted in the chat as well. The links that were posted in the chat, the interesting ones, relevant ones, all will be below the video.

533
01:15:56.220 --> 01:16:08.450
Gabor Szabo: And don't forget to like the video, follow the channel, as usual, and I really hope to see you at one of our upcoming events, and or give a presentation, even.

534
01:16:08.570 --> 01:16:16.119
Gabor Szabo: And Max, again, thank you very much for giving this, it was really a pleasure. And thanks, everyone, for being present here, and we will…

535
01:16:16.540 --> 01:16:20.640
Gabor Szabo: Stop the video now, and then we can continue the conversation. Thank you very much.



---
title: "Everyday date and time handling in Perl with `T::`"
timestamp: 2026-11-30T04:30:02
published: true
description: ""
archive: true
show_related: true
---


Common date operations often need only a small amount of code. This talk introduces `T::`, a compact wrapper around [DateTime](https://metacpan.org/pod/DateTime), through practical examples: parsing dates, formatting output, finding the start of a day or month, and adding months across different month lengths.

I'll explain its conventions and where it can make application code simpler.

## Bio

[Eugen Konkov](https://www.linkedin.com/in/konkove/) is a Perl developer and the author of [App::Ground](https://metacpan.org/release/KES/App-Ground-0.01_08/view/lib/T.pm) and the [DB::Hooks](https://metacpan.org/pod/DB::Hooks) debugger. He enjoys building practical tools that simplify application development and debugging.


## Notes and links

* [App-Ground on GitHub](https://github.com/KES777/App-Ground)
* [Package::Alias](https://metacpan.org/pod/Package::Alias)


{% youtube id="7N5AhH4vEjg" file="2026-11-29-Everyday-date-and-time-handling-in-Perl-with-T-with-Eugen-Konkov.mp4" %}

## Timestamps

* 00:00 Introduction by Gabor Szabo
* 00:57 Eugen Konkov starts the presentation - introduction
* 01:40 Start sharing screen APackage::Aliaspp::Ground
* 02:25 Examples in some other languages. (JavaScript, Rust, Go, NodeJS, Java)
* 03:39 C - Context
* 04:47 L - Logging
* 05:27 T - Time
* 08:19 Q: Can days and months be negative as well?
* 08:41 Q: Can they be floating point (fractional) numbers?
* 08:51 Live coding example using the debugger.
* 11:14 Function prototype, function definition order.
* 12:35 Formatting (e.g. T::fmt)
* 14:30 Q: Does the package define a global variable to provide a default separator? If not, I think that would be a good idea.
* 18:56 Q: Why would be the use of global variables dangerous?
* 19:57 Comment: It feels like if you wanted to default to a different separator, you could subclass the module and wrap the methods you needed.
* 20:13 Are we happy with the use of such short names on CPAN?
* 23:03 Does code using this need to `use App::Ground` before using these modules?

## Transcript

1
00:00:01.840 --> 00:00:13.880
Gabor Szabo: So, hello, and welcome to this new session, new video of the Code Maven channel. My name is Gabor. I would like to welcome Eugene, and thank you for accepting the

2
00:00:14.170 --> 00:00:23.590
Gabor Szabo: invitation to give this presentation, and thanks everyone who joined us here in this session, and if you're watching on YouTube, then

3
00:00:23.670 --> 00:00:37.380
Gabor Szabo: Don't forget to like the video and follow the channel, and below the video, you will find a link to the… all the future events, and also various things about this event, links and notes and whatnot, so check that out.

4
00:00:37.510 --> 00:00:39.140
Gabor Szabo: And,

5
00:00:39.270 --> 00:00:55.680
Gabor Szabo: definitely come to future events where you can ask questions, and you have the mingling session before the event, as we had today, and the open discussion after. So, with that said, Eugene, the stage is yours.

6
00:00:56.800 --> 00:01:03.850
Eugen Konkov: Okay, thank you. My name is Eugen. I'm with Spirit already 20 years.

7
00:01:04.239 --> 00:01:08.119
Eugen Konkov: I'm author of, billing accounting system.

8
00:01:08.480 --> 00:01:10.000
Eugen Konkov: And,

9
00:01:10.180 --> 00:01:21.099
Eugen Konkov: Recently, I published it on Metasypan, my debugger module, so if you are interested in debugging, you can try it.

10
00:01:21.460 --> 00:01:30.940
Eugen Konkov: But today, I want to, share my… some thoughts about, some… application ground.

11
00:01:32.780 --> 00:01:35.410
Eugen Konkov: Let me share my screen.

12
00:01:42.870 --> 00:01:59.250
Eugen Konkov: Okay, so in circuit design, ground, it's known as GND, is a shared reference node, often called as 0V, and current return pass. It's convenient because you can connect to it from many places.

13
00:01:59.430 --> 00:02:13.480
Eugen Konkov: And AppGround uses the same metaphor for programming. It provides a small set of modules that act like a ground for infrastructure dependencies, like login, configuration, application handle.

14
00:02:13.560 --> 00:02:19.650
Eugen Konkov: So, this reduces parameter plumbing, but it should be used for infrastructure, not for business data.

15
00:02:20.570 --> 00:02:27.960
Eugen Konkov: And this is the classic trade-off of ambient authority versus dependency injections.

16
00:02:28.740 --> 00:02:30.510
Eugen Konkov: Globals are convenient.

17
00:02:31.760 --> 00:02:33.260
Eugen Konkov: And,

18
00:02:33.960 --> 00:02:47.119
Eugen Konkov: before, I share, I want to show some examples in other languages. So, in JavaScript, we have such construction, like console, this is global logic, and

19
00:02:47.210 --> 00:02:56.870
Eugen Konkov: We often use lock methods to lock something, or this expression to access some global configuration.

20
00:02:57.140 --> 00:03:06.050
Eugen Konkov: Here you see some similar, calls in Rusts, in Go, in Node.js.

21
00:03:06.340 --> 00:03:11.140
Eugen Konkov: Even Yava has some. And,

22
00:03:11.350 --> 00:03:14.559
Eugen Konkov: Often, adds to this,

23
00:03:15.060 --> 00:03:21.219
Eugen Konkov: Convenient tools, are too verbose, and they become not too convenient.

24
00:03:22.270 --> 00:03:29.040
Eugen Konkov: And my idea is, like, to implement some very short modules.

25
00:03:29.660 --> 00:03:37.049
Eugen Konkov: Which we can… prefer and use easily. For example, in this distribution.

26
00:03:38.880 --> 00:03:44.069
Eugen Konkov: we have a C model, which stands for context

27
00:03:44.240 --> 00:03:50.500
Eugen Konkov: And, for example, to set up context, we just call C, app.

28
00:03:50.890 --> 00:04:04.389
Eugen Konkov: and pass handle, into it. Then lately, in the… our program, we can call CDatabase, or C config, and get these handles easily.

29
00:04:06.070 --> 00:04:13.520
Eugen Konkov: Here's some small… Example…

30
00:04:16.640 --> 00:04:24.389
Eugen Konkov: Here we have handler, and this handler have this C object, and we can initialize.

31
00:04:25.680 --> 00:04:29.930
Eugen Konkov: This context, and when we call

32
00:04:30.490 --> 00:04:35.010
Eugen Konkov: some of our functions, inside the function, we can easily

33
00:04:35.230 --> 00:04:41.840
Eugen Konkov: access this context… context without, plumbing, wearables.

34
00:04:45.340 --> 00:04:47.940
Eugen Konkov: Another example is, login.

35
00:04:48.200 --> 00:04:50.930
Eugen Konkov: And, here you can see we can…

36
00:04:51.610 --> 00:05:01.259
Eugen Konkov: much easily can lock something. For example, If we compare to… Javascript, it's much verbose.

37
00:05:01.980 --> 00:05:06.929
Eugen Konkov: even Rusts, have longer constructions.

38
00:05:08.140 --> 00:05:13.900
Eugen Konkov: And today, I want to speak about, team model.

39
00:05:15.120 --> 00:05:20.059
Eugen Konkov: And, any questions so far?

40
00:05:24.450 --> 00:05:26.019
Eugen Konkov: Okay, no questions.

41
00:05:27.560 --> 00:05:32.019
Eugen Konkov: The same idea, T stands for time.

42
00:05:32.130 --> 00:05:37.410
Eugen Konkov: And, we can… Inside this model, I,

43
00:05:38.270 --> 00:05:46.980
Eugen Konkov: I hope, I created, consists defaults, to create, new time, to format time.

44
00:05:47.260 --> 00:05:51.069
Eugen Konkov: To, to create and format time.

45
00:05:51.410 --> 00:06:00.730
Eugen Konkov: to do some roundings or calculations. For example, if we want to truncate dates.

46
00:06:02.340 --> 00:06:08.509
Eugen Konkov: Another formatting, if we want to.

47
00:06:09.100 --> 00:06:11.800
Eugen Konkov: Provide some special character.

48
00:06:13.360 --> 00:06:16.699
Eugen Konkov: Oh… Let's go one by one.

49
00:06:18.840 --> 00:06:22.960
Eugen Konkov: So, first, and most important function is,

50
00:06:23.160 --> 00:06:29.489
Eugen Konkov: Now function, which just returns current time in local time zone.

51
00:06:30.100 --> 00:06:33.670
Eugen Konkov: And if we… if, we want to…

52
00:06:34.290 --> 00:06:44.890
Eugen Konkov: much more precise, we can use HNOW, which creates date with help of daytime high resolution.

53
00:06:46.360 --> 00:06:48.110
Eugen Konkov: We can create.

54
00:06:48.230 --> 00:06:53.090
Eugen Konkov: Today date date, we can create, tomorrow date.

55
00:06:54.720 --> 00:06:59.060
Eugen Konkov: We can… truncay date, for example, from

56
00:07:00.680 --> 00:07:04.750
Eugen Konkov: This one, with date, with time, we…

57
00:07:05.080 --> 00:07:08.159
Eugen Konkov: Can round to the beginning of the date.

58
00:07:08.690 --> 00:07:11.789
Eugen Konkov: So we can truncate, 2 months.

59
00:07:11.940 --> 00:07:21.600
Eugen Konkov: We can truncate to year, we can do some…

60
00:07:21.730 --> 00:07:27.699
Eugen Konkov: Easy calculation, for example, and… Stands for the next.

61
00:07:28.030 --> 00:07:33.489
Eugen Konkov: So, calculation. Next hour… Next day, next month…

62
00:07:34.090 --> 00:07:39.609
Eugen Konkov: next year, or we can just use the regular next function.

63
00:07:39.820 --> 00:07:49.150
Eugen Konkov: So here you can see we call DNexts without date, pass, so… type of,

64
00:07:52.500 --> 00:07:53.810
Eugen Konkov: Type of object.

65
00:07:53.980 --> 00:07:58.379
Eugen Konkov: We want to… Oh, how to say it, it's not object.

66
00:08:01.340 --> 00:08:04.340
Eugen Konkov: Okay, we, we pass type of…

67
00:08:05.410 --> 00:08:12.629
Eugen Konkov: calculations we want to do. So, first one will, increase Date by one day.

68
00:08:12.900 --> 00:08:18.260
Eugen Konkov: Here we, decrease years by 2.

69
00:08:19.760 --> 00:08:24.379
Gabor Szabo: Nice. Someone just asked if months be negative as well.

70
00:08:24.590 --> 00:08:27.170
Gabor Szabo: It can once be negative as well.

71
00:08:27.780 --> 00:08:28.220
Eugen Konkov: Yes.

72
00:08:28.220 --> 00:08:33.370
Gabor Szabo: then you had the example of the year, at least. So I guess everything can have… can be negative, right?

73
00:08:34.130 --> 00:08:35.140
Eugen Konkov: Yes, yes.

74
00:08:36.720 --> 00:08:41.659
Eugen Konkov: So, everything applies to any type of warrior.

75
00:08:42.150 --> 00:08:44.870
Gabor Szabo: And can they… can they be floating point as well?

76
00:08:46.580 --> 00:08:47.449
Eugen Konkov: Oh, I haven't…

77
00:08:47.450 --> 00:08:48.190
Gabor Szabo: years?

78
00:08:48.720 --> 00:08:54.740
Eugen Konkov: I have not tested, but yeah, it is a good question. Actually, we can try.

79
00:08:55.250 --> 00:08:59.739
Eugen Konkov: So I, Ran the script.

80
00:09:02.210 --> 00:09:08.539
Eugen Konkov: So, this one, the same as we see, in, Synopsis.

81
00:09:12.630 --> 00:09:20.000
Eugen Konkov: Okay, here's the script, and I run the script under my debugger, so let's try…

82
00:09:20.910 --> 00:09:24.710
Eugen Konkov: So, we want to see what… the wearable.

83
00:09:24.950 --> 00:09:29.890
Eugen Konkov: keeps… So it has, this datetime object.

84
00:09:30.640 --> 00:09:40.579
Eugen Konkov: And let's use D… So, do we want to… Use fraction 4 days.

85
00:09:44.790 --> 00:09:45.810
Eugen Konkov: Gabor?

86
00:09:48.210 --> 00:09:50.950
Gabor Szabo: Sorry, I was muted. Yes, please.

87
00:09:51.910 --> 00:09:52.840
Eugen Konkov: Okay.

88
00:09:53.910 --> 00:10:04.839
Eugen Konkov: E… Next, the… This, and we want to use… One and a half.

89
00:10:06.040 --> 00:10:07.730
Eugen Konkov: So, it should be…

90
00:10:11.590 --> 00:10:13.670
Eugen Konkov: Tomorrow, 12.

91
00:10:15.160 --> 00:10:21.049
Eugen Konkov: Okay, it's… Just tomorrow. No, it does not allow two fractions.

92
00:10:21.050 --> 00:10:23.840
Gabor Szabo: Yeah, it's rounding, it seems, somewhere.

93
00:10:24.830 --> 00:10:29.490
Eugen Konkov: Yeah, it's… if it's rounding, then it happens inside daytime.

94
00:10:29.880 --> 00:10:37.649
Eugen Konkov: Because, my model, do nothing except, just calls to,

95
00:10:39.290 --> 00:10:41.769
Eugen Konkov: That's call functions from daytime model.

96
00:10:42.130 --> 00:10:53.229
Eugen Konkov: So, you can see here, so function next, and next… Clones current date.

97
00:10:53.540 --> 00:10:57.550
Eugen Konkov: And just calls add function from daytime.

98
00:10:59.890 --> 00:11:02.589
Eugen Konkov: Date, time, emergency fun.

99
00:11:04.970 --> 00:11:11.640
Gabor Szabo: Interesting. Why did you declare the sub… can you go back to the code example, please?

100
00:11:13.140 --> 00:11:20.950
Gabor Szabo: Here you say subnext on line 60, and then you define the function actually later.

101
00:11:21.970 --> 00:11:29.310
Eugen Konkov: Because here, if I don't define, the pair will, will issue warnings.

102
00:11:29.310 --> 00:11:33.829
Gabor Szabo: Okay, but why don't you just define the whole function before?

103
00:11:34.090 --> 00:11:35.990
Gabor Szabo: So why don't you have the 60…

104
00:11:37.850 --> 00:11:44.250
Eugen Konkov: I just want to put, like, simple functions ahead of time.

105
00:11:44.490 --> 00:11:48.359
Eugen Konkov: And postpone complex, code below.

106
00:11:49.600 --> 00:11:50.310
Gabor Szabo: Okay.

107
00:11:51.480 --> 00:11:56.959
Eugen Konkov: Yeah, yeah, we can define this, Like this.

108
00:12:00.180 --> 00:12:08.900
Eugen Konkov: But, I want to put it later. But if I put later, Peril issues some warnings about this one.

109
00:12:11.010 --> 00:12:16.969
Eugen Konkov: And, of course, we can do instead, like this by using parentheses.

110
00:12:17.260 --> 00:12:17.960
Gabor Szabo: Yeah.

111
00:12:18.630 --> 00:12:21.090
Eugen Konkov: But I also don't want to use parentheses.

112
00:12:21.730 --> 00:12:22.790
Gabor Szabo: Okay!

113
00:12:31.300 --> 00:12:37.450
Eugen Konkov: Okay, so we can do some simple calculation, and we can do formatting.

114
00:12:38.230 --> 00:12:48.329
Eugen Konkov: So this is, general formatting, and this is some… shortcuts for…

115
00:12:49.520 --> 00:12:57.899
Eugen Konkov: dates in different formats. For example, this one is often used in Ukraine.

116
00:12:59.790 --> 00:13:02.650
Eugen Konkov: Day, months… year.

117
00:13:04.140 --> 00:13:05.020
Eugen Konkov: Oops.

118
00:13:10.210 --> 00:13:11.230
Eugen Konkov: B.

119
00:13:12.780 --> 00:13:15.999
Eugen Konkov: So, we use, point to…

120
00:13:16.540 --> 00:13:26.300
Eugen Konkov: Separate, date from months from… this… And if we… take America.

121
00:13:27.750 --> 00:13:31.520
Eugen Konkov: it will… they use this formatting format.

122
00:13:32.040 --> 00:13:39.030
Eugen Konkov: They use months, day, year… And they use slash.

123
00:13:39.800 --> 00:13:43.250
Eugen Konkov: And you can see months first.

124
00:13:49.170 --> 00:13:57.120
Eugen Konkov: Okay, and, what I found, I often use, inside program to…

125
00:13:58.320 --> 00:14:00.969
Eugen Konkov: do this formatting, we can…

126
00:14:03.160 --> 00:14:07.559
Eugen Konkov: Use even shorter shortcuts to format our dates.

127
00:14:08.280 --> 00:14:24.450
Eugen Konkov: D… Format time… And we can easily extract time from our date. For example, T… Format time… Gee, no.

128
00:14:25.970 --> 00:14:28.860
Eugen Konkov: So, this is my current time.

129
00:14:29.910 --> 00:14:40.420
Gabor Szabo: There's another question comment. Does the package define a global variable to provide a default separator? If not, I think that would be a good idea.

130
00:14:43.430 --> 00:14:51.699
Eugen Konkov: If you want to use, your own separator, then you can… you should use format function.

131
00:14:57.560 --> 00:15:03.730
Eugen Konkov: Or you can… Use it like this. Where is my examples?

132
00:15:04.790 --> 00:15:07.949
Eugen Konkov: Sorry if I do a lot of scrolling here.

133
00:15:12.100 --> 00:15:21.290
Eugen Konkov: Okay, let's use, for example… this long… Separator.

134
00:15:24.010 --> 00:15:27.699
Eugen Konkov: And you can see it's now separated like this.

135
00:15:28.580 --> 00:15:33.229
Gabor Szabo: And that's not true for all the commands, so it's not just for one, I guess.

136
00:15:34.090 --> 00:15:34.980
Eugen Konkov: Sorry?

137
00:15:34.980 --> 00:15:39.639
Gabor Szabo: So, and it's now going to be the separator as long as,

138
00:15:39.940 --> 00:15:42.010
Gabor Szabo: As you don't change it again, right?

139
00:15:43.070 --> 00:15:45.229
Eugen Konkov: No, it's,

140
00:15:45.230 --> 00:15:49.080
Gabor Szabo: Or for that, just… oh, that's just for that specific command.

141
00:15:49.830 --> 00:15:51.440
Eugen Konkov: Just for this specific comment.

142
00:15:51.440 --> 00:15:52.550
Gabor Szabo: Hmm, okay.

143
00:15:53.150 --> 00:15:57.230
Eugen Konkov: So, you can see it's, now formats as usual.

144
00:16:09.660 --> 00:16:15.040
Eugen Konkov: Okay, for Martin, and what's next?

145
00:16:20.200 --> 00:16:25.270
Eugen Konkov: Okay, and often in programs, we calculate first day of the month.

146
00:16:25.610 --> 00:16:34.730
Eugen Konkov: So, here we can do, like, this… G… feels D.

147
00:16:39.700 --> 00:16:48.290
Eugen Konkov: And you can see it was truncated to first day of the month. But, even shorter, you can just truncate

148
00:16:48.770 --> 00:16:54.189
Eugen Konkov: Today, this failure.

149
00:16:56.480 --> 00:16:58.760
Eugen Konkov: Oh, sorry, 28 months.

150
00:16:59.400 --> 00:17:07.529
Eugen Konkov: demands… Yeah, and… You will get the same.

151
00:17:08.210 --> 00:17:09.150
Eugen Konkov: William?

152
00:17:11.380 --> 00:17:16.679
Eugen Konkov: Another few shortcuts, we have the start to see

153
00:17:17.329 --> 00:17:24.230
Eugen Konkov: When we start our program, How much time ago?

154
00:17:24.339 --> 00:17:25.400
Eugen Konkov: And…

155
00:17:33.910 --> 00:17:43.309
Eugen Konkov: And we can calculate, how much time passed from, this call. So this usually…

156
00:17:43.760 --> 00:17:48.300
Eugen Konkov: Useful when we want to measure some time.

157
00:17:52.230 --> 00:17:56.060
Eugen Konkov: So, it says 32 seconds fast.

158
00:18:00.360 --> 00:18:01.370
Eugen Konkov: Okay?

159
00:18:01.610 --> 00:18:02.650
Eugen Konkov: That's it.

160
00:18:08.620 --> 00:18:11.730
Eugen Konkov: What I want to ask you,

161
00:18:12.520 --> 00:18:19.040
Eugen Konkov: What do you think about this idea about, idea about, application ground?

162
00:18:19.230 --> 00:18:26.290
Eugen Konkov: When we have some… Shortcuts to well-known functions.

163
00:18:26.410 --> 00:18:33.450
Eugen Konkov: To do logging, to connect to database, for example, to get application context.

164
00:18:34.090 --> 00:18:40.609
Eugen Konkov: How it's more useful, or how it's more dangerous,

165
00:18:40.730 --> 00:18:50.699
Eugen Konkov: To access this information from global context versus when we pass this information as parameter to every function.

166
00:18:57.350 --> 00:19:00.790
Joe Casadonte: I don't… I don't know why it would be dangerous.

167
00:19:01.200 --> 00:19:08.459
Joe Casadonte: So, I guess I don't understand why you think it might be dangerous.

168
00:19:08.570 --> 00:19:11.860
Joe Casadonte: But, okay.

169
00:19:12.650 --> 00:19:19.360
Eugen Konkov: Because, in many books, it… Was written that,

170
00:19:19.550 --> 00:19:26.349
Eugen Konkov: Global variable usage is dangerous, and books have a lot of examples.

171
00:19:27.020 --> 00:19:32.440
Eugen Konkov: Which are saying, how they're dangerous.

172
00:19:33.040 --> 00:19:35.759
Gabor Szabo: Well, they are problematic if you… if you…

173
00:19:36.010 --> 00:19:39.660
Gabor Szabo: Because they might be set in some other module, some other place.

174
00:19:40.240 --> 00:19:48.240
Gabor Szabo: And then you don't… suddenly they're changed under your feet, and you don't know when and who does that.

175
00:19:49.050 --> 00:19:49.450
Eugen Konkov: Yeah.

176
00:19:49.530 --> 00:20:04.049
Gabor Szabo: So that's… but there are various solutions for this, so that was here the comment, that it feels like you want to default to a different separator. You could subclass the module and wrap the method you need.

177
00:20:04.330 --> 00:20:09.370
Gabor Szabo: And that's a good point, was the response to that.

178
00:20:09.550 --> 00:20:17.940
Gabor Szabo: Yeah, I'm not sure that I, that I'm really,

179
00:20:19.710 --> 00:20:27.069
Gabor Szabo: happy with the use of such a short name on, on, on, MetaCPen.

180
00:20:27.520 --> 00:20:31.750
Gabor Szabo: It doesn't… I mean, it will take up that namespace?

181
00:20:33.290 --> 00:20:44.090
Gabor Szabo: And, I'm not sure that, that's how… do you think.

182
00:20:44.090 --> 00:20:47.289
Eugen Konkov: This is a good idea to claim this namespace, right?

183
00:20:48.450 --> 00:20:54.170
Gabor Szabo: Well… I… I I don't know, yeah.

184
00:20:55.120 --> 00:20:57.649
Eugen Konkov: So, this is why I,

185
00:20:57.970 --> 00:21:14.559
Eugen Konkov: I have not released, like, production, this is still a development release. I want to gather feedback from users of Peril, and what do you see? Will it be useful? Should I publish this, or,

186
00:21:14.970 --> 00:21:15.770
Gabor Szabo: Yeah, well…

187
00:21:15.770 --> 00:21:16.839
Eugen Konkov: It will be dangerous.

188
00:21:16.840 --> 00:21:20.830
Gabor Szabo: You, you need to… probably you need, you can ask, write a…

189
00:21:22.090 --> 00:21:29.889
Gabor Szabo: In various forums, you can ask this question, you can ask in a blog post, and then we can publish it in the Pro Weekly, and maybe you get some feedback.

190
00:21:30.150 --> 00:21:34.829
Gabor Szabo: That's, that's what I can offer here.

191
00:21:37.470 --> 00:21:45.069
Gabor Szabo: Anyway, so, do I understand that you finished the presentation, or did you want to show something else?

192
00:21:46.200 --> 00:21:56.949
Eugen Konkov: No, I finished my presentation, so, please, if you have any ideas, feel free to write a message to me on LinkedIn.

193
00:21:57.780 --> 00:22:01.220
Gabor Szabo: Yeah, people can find the link below the video.

194
00:22:01.480 --> 00:22:03.420
Gabor Szabo: So…

195
00:22:06.120 --> 00:22:13.410
Gabor Szabo: No worries about that. Well, thank you. If any more questions, then please ask it now. If not, then we'll

196
00:22:13.890 --> 00:22:17.969
Gabor Szabo: and the video recording. I will thank all the people who

197
00:22:18.160 --> 00:22:35.369
Gabor Szabo: Watch the video and ask them to like it and follow the channel, and go to the link below and find more events. Find more videos, first of all, to like, and then find more events to register and to join us.

198
00:22:35.540 --> 00:22:42.529
Gabor Szabo: And then, thank you, Eugene, for the presentation, and for… thanks, everyone who…

199
00:22:42.710 --> 00:22:46.699
Gabor Szabo: We're present, and then we can stop… stop, yeah, sorry?

200
00:22:46.700 --> 00:22:57.310
Eugen Konkov: I hope, when you publish this video, and people who will see this, like, presentation will pro… will ask more questions,

201
00:22:57.780 --> 00:22:58.860
Eugen Konkov: And provide more feedback.

202
00:22:58.860 --> 00:22:59.480
Joe Casadonte: Thank you.

203
00:22:59.480 --> 00:23:07.439
Gabor Szabo: Okay, there's a question. The code, does it need to use up ground before using these modules?

204
00:23:09.070 --> 00:23:11.500
Gabor Szabo: Do you have to put use up ground?

205
00:23:12.090 --> 00:23:13.050
Eugen Konkov: Yes, yes.

206
00:23:13.050 --> 00:23:14.440
Gabor Szabo: code. Okay.

207
00:23:14.440 --> 00:23:15.010
Eugen Konkov: Yes.

208
00:23:16.900 --> 00:23:20.740
Eugen Konkov: If you open up ground source code.

209
00:23:21.410 --> 00:23:26.760
Eugen Konkov: You can see inside the next, connect.

210
00:23:26.760 --> 00:23:29.190
Gabor Szabo: I don't see you here, in case you want… you think…

211
00:23:29.850 --> 00:23:30.790
Eugen Konkov: Yo, yo.

212
00:23:30.790 --> 00:23:36.059
Gabor Szabo: Not sharing anymore. But, we can discuss it even after the video, if,

213
00:23:37.680 --> 00:23:41.319
Gabor Szabo: Okay? Or would you want to share it now in the video?

214
00:23:42.540 --> 00:23:44.219
Eugen Konkov: No, no.

215
00:23:44.220 --> 00:23:48.479
Gabor Szabo: No, no, okay. So, again, thank you, thanks everyone, I'll…

216
00:23:48.840 --> 00:23:58.860
Gabor Szabo: With this, I'm going to finish the video, and you can go on… stay on, and we can have some further conversation and chat. Thank you very much. Bye-bye!


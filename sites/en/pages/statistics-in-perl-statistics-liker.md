---
title: "Statistics in Perl-> Stats::LikeR"
timestamp: 2026-11-18T08:00:02
published: true
description: ""
archive: true
show_related: true
---


[Stats::LikeR](https://metacpan.org/pod/Stats::LikeR) provides fast, minimal dependency statistics in Perl.

There's no second language, and writing code in XS means that it's significantly easier on resources than other statistics packages. Results are checked using R and python's own tests to confirm correctness.

## Bio

[David Condon](https://www.linkedin.com/in/david-condon-743a8132/), PhD, chemistry, 11 years experience in bioinformatics, uses programming regularly but not an official programmer.


{% youtube id="b1XIuvveyNI" file="2026-12-16-Statistics-in-Perl-Stats-LikeR-David-Condon.mp4" %}

## Links


* [Future events](https://live.code-maven.com/)
* [Perl Maven on linkedIn](https://www.linkedin.com/showcase/perl-maven/posts/?viewAsMember=true)
* [Perl Maven on Telegram](https://t.me/PerlMaven)
---
* [Python using AI Course of Gabor](https://github.com/code-maven/wis-python-course-2026-10)
---
* [David Condon](https://www.linkedin.com/in/david-condon-743a8132/)
---
* [Stats::LikeR](https://metacpan.org/pod/Stats::LikeR)
* [Matplotlib::Simple](https://metacpan.org/pod/Matplotlib::Simple)
* [Devel::Mutator](https://metacpan.org/pod/Devel::Mutator)
* [ICPSR](https://www.icpsr.umich.edu/)
* [All of Us Research Program](https://www.nih.gov/allofus)
* [stats on GitHub](https://github.com/hhg7/stats/)

## Timestamps

* 00:00 Introduction by Gabor Szabo
* 01:20 Introduction by David E. Condon
* 01:56 The problem - dataframes
* 04:26 Getting Started
* 05:39 Three Languages, Three Files
* 09:40 Reading and Viewing (Titanic)
* 11:12 Dropping Columns While Reading
* 12:51 Filtering Rows While Reading
* 13:54 Streaming the data?
* 15:20 Speed of read_table and write_table
* 21:24 summary
* 22:13 filter with col()
* 23:27 agg and pivot_table
* 24:09 Speed of Data Frame Operations
* 26:33 Speed of Reductions
* 28:34 Speed of Set Operations
* 29:37 Speed of Transformations
* 30:46 table_one
* 33:09 Q: Do you have an option for dense rank and a bench with standard rank?
* 33:23 t_test
* 34:26 chisq_test and fisher_test
* 35:08 Linear Model (lm): the same digits as R
* 35:46 Generalized Linear Models (glm): logistic regression
* 36:22 Planning and Correcting
* 38:06 Over 120 Functions
* 38:39 Tested Against R, SciPy and pandas
* 39:19 Try it!
* 40:00 Q: Did you write this yourself or using AI? (AI generate tests. Test coverage?)
* 40:42 Q: Suugesting mutation testing using Devel::Mutator
* 42:51 Q: Curious if there's a complimentary library for pumping out the graphs? I tend to be glued to R in no small part due to GGPlot2.
* 44:50 Speaking of mission creep, I also had to wonder if a Raku port would benefit from some of the typing there?


## Notes

* Is there an equivalent of a column converted to a factor?
* you may have covered it and I just had attention deficit, but how's the merging/joining between data frame equivalents?
* well, if you had two separate import .csvs and they needed to be spliced together on various criteria
* If I have data in a SQL database can I link it directly to your module as :

```perl
my $dataFrame = $dbh->selectall_arrayref("SELECT grp, salaire, age FROM employes", { Slice => {} });
my $modele = lm($dataFrame, 'salaire ~ age');
my $stats  = agg(group_by($dataFrame, 'grp'), salaire => \&mean);
```

## Transcript

1
00:00:01.890 --> 00:00:16.719
Gabor Szabo: So, hello, everyone. My name is Gabor Szabo, and you are in the Code Maven channel, and you're watching this per-related event. David, thank you very much for accepting the invitation and volunteering to present this.

2
00:00:16.720 --> 00:00:22.790
Gabor Szabo: Topic. And thanks everyone who's joined us, and hopefully you're going to ask questions.

3
00:00:22.910 --> 00:00:32.029
Gabor Szabo: And if you're watching on YouTube, then, first of all, below the video, you will find a link to various information about this event.

4
00:00:32.780 --> 00:00:40.610
Gabor Szabo: and also a link to our future events, both SPRL and other stuff. So you're welcome to check that out, and

5
00:00:40.630 --> 00:00:42.530
Gabor Szabo: Register and join us.

6
00:00:42.530 --> 00:01:01.959
Gabor Szabo: at one of our future events, I think it has the nice advantage that you can participate in the mingling before that, and then you can ask questions during the event, and after the event, you can stay on and have this free and off-the-record conversation, which is usually very nice in these sessions.

7
00:01:02.500 --> 00:01:09.739
Gabor Szabo: I think that's it, basically, what I wanted to say. People know that they can ask questions.

8
00:01:10.090 --> 00:01:19.219
Gabor Szabo: Yeah, sure, if you're watching the video, please like it and follow the channel, as usual. So, thank you very much, and the stage is yours, David!

9
00:01:19.820 --> 00:01:29.420
David Condon: Great, thank you. So, hello everyone, this is a project, to do statistics in R. I… sorry, like R in Perl.

10
00:01:29.680 --> 00:01:40.729
David Condon: I've been working on this by myself pretty, entirely, so, I want criticism from the… constructive criticism from the community.

11
00:01:40.730 --> 00:01:54.809
David Condon: This is, I like working in Pearl, I think it's an underappreciated language in the world, but the statistics is somewhat weak, so I've attempted to expand that, and I think I've been…

12
00:01:54.850 --> 00:01:56.850
David Condon: fairly successful.

13
00:01:58.010 --> 00:02:02.679
David Condon: Oop. Okay, so I use statistics in DataFrame

14
00:02:02.870 --> 00:02:08.909
David Condon: for lots of different things, all throughout the day. I do computational chemistry and bioinformatics.

15
00:02:09.220 --> 00:02:29.120
David Condon: again, my goal is to stay in Perl. So, Python has a few large libraries for this. Perl has many small libraries, each of which has their own conventions, and there's just more mental load to use those, in my opinion.

16
00:02:29.480 --> 00:02:33.489
David Condon: So my goal is to harmonize and simplify.

17
00:02:33.670 --> 00:02:43.899
David Condon: So, instead of a Tower of Babel mix of languages and modules, I just want one pipeline.

18
00:02:43.910 --> 00:02:54.649
David Condon: And I can do that as simply as you can see here on the left. So, use stats like R, quote words, min, mean, SD, and it just…

19
00:02:54.730 --> 00:02:57.559
David Condon: Prints that. Here you have an array reference.

20
00:02:58.100 --> 00:02:59.369
David Condon: And there you go.

21
00:02:59.590 --> 00:03:14.110
David Condon: So, it has over 120 documented functions, so that's read tables to mixed models. I should mention that statistics is an enormous field. This is

22
00:03:14.110 --> 00:03:21.260
David Condon: cannot be a comprehensive module. I want this to be of…

23
00:03:22.810 --> 00:03:27.669
David Condon: Do the basics for you for 99% of the people.

24
00:03:27.780 --> 00:03:39.519
David Condon: For example, and one of the inspirations for this project is the shift in computing. So, I want to use something called the All of Us project.

25
00:03:40.550 --> 00:03:45.620
David Condon: You can only do that in Python and in R.

26
00:03:46.120 --> 00:03:53.969
David Condon: So… I want to be able to use Perl, so many of these data sources

27
00:03:54.080 --> 00:04:04.340
David Condon: won't let you keep the data on your own laptop. That's because of patient privacy, or HIPAA, as we call it here in the U.S.

28
00:04:04.870 --> 00:04:17.349
David Condon: So, they bill for every CPU cycle and every byte of RAM, so I want this to be as computationally efficient

29
00:04:17.630 --> 00:04:27.109
David Condon: as I possibly can get it, because they bill every little penny. I would greatly prefer to run this on my laptop, but I don't have that option.

30
00:04:28.900 --> 00:04:35.830
David Condon: So, getting started, it's really, really easy. Everything start… everyth… every…

31
00:04:36.040 --> 00:04:39.979
David Condon: every function is documented with H,

32
00:04:40.160 --> 00:04:45.600
David Condon: In Perl, you just do that H, and then… in quotes.

33
00:04:45.860 --> 00:04:50.689
David Condon: t-test, want to find out about t-test, how separate are two functions?

34
00:04:52.720 --> 00:04:57.779
David Condon: And, everything is written in C, or in,

35
00:04:58.120 --> 00:05:02.989
David Condon: Perl's extension of C, or Extensible subroutines XS.

36
00:05:03.270 --> 00:05:11.479
David Condon: I don't export anything by default, which is a standard Perl practice, and All the functions, it…

37
00:05:11.650 --> 00:05:26.779
David Condon: as far as I… as far… if I've done my work correctly, we'll accept four types of data frames, that's array of array, array of hash, hash of array, and hash of hash. So, each one has their own pluses and minuses.

38
00:05:27.370 --> 00:05:39.050
David Condon: And I try to match R as closely as I can with conventions and input and output arguments.

39
00:05:39.320 --> 00:05:41.750
David Condon: So…

40
00:05:41.780 --> 00:05:43.609
Gabor Szabo: Two questions, at least. If you could.

41
00:05:43.610 --> 00:05:44.300
David Condon: Sure.

42
00:05:44.300 --> 00:05:45.519
Gabor Szabo: Two, two slides?

43
00:05:47.320 --> 00:06:01.119
Gabor Szabo: Or maybe it's three, one more. So this project, if I understand correctly, all of us project is hosting, hosting, so it's executed on their servers, right? Not on your…

44
00:06:01.120 --> 00:06:03.679
David Condon: It's something called Verily.

45
00:06:04.390 --> 00:06:05.200
Gabor Szabo: Okay.

46
00:06:05.300 --> 00:06:16.539
Gabor Szabo: So, both you need to have the language to support the tools that are needed, and they have to agree and accept the language somehow.

47
00:06:16.840 --> 00:06:35.240
David Condon: Yeah, they actually said that they'd be interested in Perl for it, so… Oh, nice. I was very… I was very happy about that. My primary limitation is that I have to run it on their server, and the bill for that can very quickly eat up.

48
00:06:35.240 --> 00:06:38.450
David Condon: eat up your budgets. And, that's,

49
00:06:38.600 --> 00:06:52.919
David Condon: source of stress, I don't like it. So there… the All of Us program has hundreds of thousands of people in it. They give their genomes, they give their medical record data, some of them give their Fitbit exercise data, and you can…

50
00:06:53.450 --> 00:07:03.369
David Condon: do all sorts of research for that, and I like it in some ways, I don't like it in other ways. I, their data availability is…

51
00:07:04.180 --> 00:07:15.660
David Condon: Not so good. I tried to do a project about prostate cancer. They don't have enough patients for that. I should also say that stats like R has been…

52
00:07:16.110 --> 00:07:21.749
David Condon: Designed with the goal of basic statistics, but biostatistics is the…

53
00:07:21.940 --> 00:07:26.659
David Condon: Fundamental goal to be able to work on something like all of us.

54
00:07:27.260 --> 00:07:37.890
Gabor Szabo: I would definitely be happy to get the link to this later on, after the presentation is fine, and then I will include it in below the video, okay?

55
00:07:37.890 --> 00:07:38.630
David Condon: Erb.

56
00:07:38.630 --> 00:07:49.330
Gabor Szabo: And the next thing I wanted to ask… I'm actually not familiar with this syntax, the minus M module name, that's fine, but the equal H I don't understand.

57
00:07:49.330 --> 00:07:51.140
David Condon: That's, that's…

58
00:07:51.280 --> 00:08:02.040
David Condon: very complicated. I don't use that myself, I just include it for completeness. I prefer the H syntax, so in R, you just start it with a question mark.

59
00:08:02.300 --> 00:08:03.939
David Condon: And then the function name.

60
00:08:04.390 --> 00:08:15.350
David Condon: I like that, but I can't do something exactly like that in Perl, just the way the syntax works.

61
00:08:15.950 --> 00:08:18.350
David Condon: So I've tried to match pythons.

62
00:08:18.350 --> 00:08:18.789
Gabor Szabo: Break them up.

63
00:08:18.790 --> 00:08:19.630
David Condon: mostly here.

64
00:08:19.630 --> 00:08:21.860
Gabor Szabo: What does the equal age do there?

65
00:08:22.900 --> 00:08:23.720
Gabor Szabo: That's the problem.

66
00:08:23.720 --> 00:08:26.240
David Condon: I think help, yeah.

67
00:08:28.000 --> 00:08:28.730
Gabor Szabo: Okay.

68
00:08:29.520 --> 00:08:32.110
David Condon: So, Education to help menu.

69
00:08:33.610 --> 00:08:34.549
Gabor Szabo: Okay, okay, sorry.

70
00:08:34.559 --> 00:08:41.759
David Condon: So, I've also tried for simplicity. Simplicity really wins people over. You really…

71
00:08:42.069 --> 00:08:47.339
David Condon: you don't need AI to do this particular part of the…

72
00:08:47.459 --> 00:09:00.119
David Condon: Of programming the stats like R. Some things can be a little more complex, but if you want to read a CSV, you only use the function read table.

73
00:09:00.279 --> 00:09:09.539
David Condon: And it automatically determines what kind of data it is, whether it's a comma-separated variable, tab-separated variable, or Excel workbook.

74
00:09:09.639 --> 00:09:11.659
David Condon: It automatically… it reads everything.

75
00:09:12.269 --> 00:09:15.249
David Condon: And in, I've…

76
00:09:15.769 --> 00:09:24.149
David Condon: tried to match, Python Pandas and R, so R, you would have separate libraries for reading Excel.

77
00:09:24.319 --> 00:09:37.419
David Condon: But I… you don't have to worry about, oh, what's… what tab-separ… is this a tab-separated file, or is this a comma-separated file? It's just supposed to be simpler, easier on the end user, me.

78
00:09:37.559 --> 00:09:39.939
David Condon: Just one less thing that can go wrong.

79
00:09:40.669 --> 00:09:50.729
David Condon: So, I like, common data examples, things that most people have heard of. The Titanic dataset is very useful, I think, for explaining

80
00:09:50.729 --> 00:10:03.829
David Condon: what's going on, because… or how to interpret basic statistics, because basically everyone knows the Titanic story. The ship sunk at 2 in the morning, hit an iceberg, and so on. Most…

81
00:10:03.899 --> 00:10:08.939
David Condon: A male was more… much… much more likely to die than a female was.

82
00:10:09.409 --> 00:10:20.549
David Condon: younger people were less likely to die than older people, and so on. So, I have also made a view function, so this is the rough equivalent of

83
00:10:21.399 --> 00:10:26.039
David Condon: R's head to just view the top.

84
00:10:26.189 --> 00:10:28.749
David Condon: And it's… you can see a,

85
00:10:29.339 --> 00:10:45.659
David Condon: A banner here showing the data frame type, so it's array of hash, which is the default, and then 22,207 rows, so each row is a passenger, and it gives you the size and the memory.

86
00:10:46.269 --> 00:10:52.389
David Condon: So, and I really like the coloring that just appeals to me, it's so visually…

87
00:10:52.989 --> 00:11:05.799
David Condon: easier to interpret. I've borrowed this from one of the best Perl packages out there, which is a data printer, or DDP. I really like DDP, I use it on all my Perl scripts.

88
00:11:06.069 --> 00:11:11.219
David Condon: If… I would like it to be included in the Pearl Core, I think it's that good.

89
00:11:12.449 --> 00:11:19.489
David Condon: But, one issue with lots of bioinformatics data is that

90
00:11:20.369 --> 00:11:32.679
David Condon: these… the files are often enormous. It's not like the Titanic file, which is, I think, 45 kilobytes, which is easily manageable, even on a 6-year-old laptop like this one.

91
00:11:33.869 --> 00:11:52.289
David Condon: And there, I have… I can drop columns to save data, and then print it again. I drop from 1.9 megabytes to 1.7 megabytes. Again, for… this is a trivial example, but sometimes the files that I have are multiple gigabytes in size, and

92
00:11:52.289 --> 00:11:54.569
David Condon: The computer can't read at all.

93
00:11:54.689 --> 00:11:59.599
David Condon: So, I try to… Economize RAM.

94
00:11:59.600 --> 00:12:09.090
Gabor Szabo: So is this… is the memory usage there? Is the… is the memory… so that's the memory usage, not the data on disk, right? Because you said it's…

95
00:12:09.090 --> 00:12:10.180
David Condon: Memory, yeah.

96
00:12:10.590 --> 00:12:12.130
David Condon: Memory usage, yes.

97
00:12:12.130 --> 00:12:12.830
Gabor Szabo: Yeah.

98
00:12:13.420 --> 00:12:14.330
David Condon: Sorry, it's… it's…

99
00:12:14.330 --> 00:12:15.390
Gabor Szabo: folder, right?

100
00:12:15.770 --> 00:12:21.679
David Condon: It's about a 45 kilobyte file, and goes up to 1.7 megabytes of RAM.

101
00:12:22.750 --> 00:12:31.079
David Condon: I like the coloring, because it shows you what's a string, what's a… what's a numeric value, and so on.

102
00:12:32.390 --> 00:12:53.070
David Condon: And for example, I had some Medicaid data, which is a medical record data. I… there's no way I can read that. My computer would have to be… have to have 4 times as much RAM as it does, and very few computers have 100GB of RAM, so I have to economize what data I want and what data I don't want.

103
00:12:53.130 --> 00:12:56.310
David Condon: So, one thing I added, and I was expired…

104
00:12:56.950 --> 00:13:05.789
David Condon: from, I was inspired from a pro package to text, CSVXS, which is a really nice package.

105
00:13:06.120 --> 00:13:09.439
David Condon: To add a filter as it's reading.

106
00:13:09.800 --> 00:13:18.349
David Condon: neither Python nor R can do this. So, this prevents the memory from just growing enormously.

107
00:13:18.920 --> 00:13:29.430
David Condon: And I put, I don't know, filter, so I only want to consider women. Now, I tried to figure out simpler syntax than this. It's kind of a…

108
00:13:29.930 --> 00:13:33.550
David Condon: It's kind of gnarly there, but I'd like to…

109
00:13:34.280 --> 00:13:38.899
David Condon: In the future, I'd like to try to figure out a way to simplify those.

110
00:13:39.130 --> 00:13:41.509
David Condon: And then, I get only women.

111
00:13:42.360 --> 00:13:50.210
David Condon: And here I can say… I can see 2,200 rows have been reduced to 489 rows, and everyone is female.

112
00:13:53.300 --> 00:14:01.199
Michael McClennen: Have you considered, putting in a facility for streaming the data through as opposed to reading it all into memory at once?

113
00:14:01.650 --> 00:14:10.729
David Condon: I've thought about that. TextCSV Access has that similar one. I've thought about doing that.

114
00:14:10.730 --> 00:14:21.709
David Condon: There is advantage and disadvantage to this, because, with the streamer, you know, something I can put into a for each or a while would be,

115
00:14:22.190 --> 00:14:30.909
David Condon: I think that that's a good add-on. Right now, I'm… I kind of put this project on the back burner. I'm writing proposals, which are,

116
00:14:31.040 --> 00:14:35.600
David Condon: That's how I keep my salary. That's why I've prioritized.

117
00:14:35.810 --> 00:14:43.900
David Condon: But this project is, very, interesting to me, and I've also copied functions from…

118
00:14:43.900 --> 00:14:56.059
David Condon: I mean, I not really copied the function, I'm using functions with the same name from pandas, for example. If I see, for example, how many women survived from the previous table.

119
00:14:56.060 --> 00:15:01.759
David Condon: So I read in the table, the CSV, and I view the women, so…

120
00:15:01.760 --> 00:15:07.169
David Condon: 130 did not survive, 359 did survive.

121
00:15:07.260 --> 00:15:19.889
David Condon: I should say that women may not be a good title, because there are female children involved in there, too. But then I use value counts to automatically go through and calculate everything.

122
00:15:21.470 --> 00:15:35.430
David Condon: So, again, speed, as I mentioned, is important. Also, RAM use. I've gotten read and read table within roughly…

123
00:15:35.760 --> 00:15:41.449
David Condon: roughly the same area as Python and R, which have been heavily optimized.

124
00:15:41.580 --> 00:15:49.200
David Condon: I should say that, over the last 9 months or so that I've been working on this project.

125
00:15:49.560 --> 00:15:55.480
David Condon: I… I find bugs here and there, but one…

126
00:15:56.030 --> 00:16:00.179
David Condon: one particular technique I use to…

127
00:16:00.590 --> 00:16:04.300
David Condon: Keep the bugs down is to use tests.

128
00:16:04.300 --> 00:16:21.130
David Condon: So I use tests from Python, and I use tests from R, or any other source that I might find, and incorporate that into them. Now, the installation for stats like R, it's… there's, like, 70,000, I can't remember the exact number of tests, but there's a lot of tests in there.

129
00:16:21.170 --> 00:16:27.600
David Condon: And that is done explicitly to keep,

130
00:16:27.770 --> 00:16:31.290
David Condon: the reliability as high as I can. So…

131
00:16:31.680 --> 00:16:46.430
David Condon: Python, Pandas, and R have had hundreds, even thousands of people work on them, and I'm trying to use their tests in Perl to make this as reliable as I can.

132
00:16:47.420 --> 00:16:48.330
David Condon: So…

133
00:16:48.330 --> 00:16:54.739
Gabor Szabo: Is there an equivalent of column converted to factor?

134
00:16:55.160 --> 00:16:56.590
Gabor Szabo: I'm not sure I understand this.

135
00:16:57.310 --> 00:16:58.090
David Condon: Hold on.

136
00:16:59.940 --> 00:17:13.820
David Condon: Factor? No, I don't have every function. I remember using factor in R. I don't have the… I don't have an equivalent, exact equivalent of that. Also, Perl doesn't have

137
00:17:13.819 --> 00:17:29.930
David Condon: I mean, it kind of has types, but it doesn't really. I mean, underneath you have scalar values, SV, UV, IV, and so on, but the average user doesn't see that sort of thing. You only see that when you're working in XS.

138
00:17:30.010 --> 00:17:32.249
David Condon: So, a lot of the tests,

139
00:17:32.410 --> 00:17:36.060
David Condon: from Python and R wouldn't really apply to that.

140
00:17:37.060 --> 00:17:38.139
David Condon: But,

141
00:17:38.430 --> 00:17:53.979
David Condon: So, with read table and write table, which I think are… those… of all the functions I use when I use stats like R, these are the ones that I use the most common. So, I do 7 runs for each… for each of the 4 sizes here.

142
00:17:55.060 --> 00:18:05.230
David Condon: Reading in a… I'm using… I'm benchmarking against pandas on Python 3.11 and R4.61.

143
00:18:05.440 --> 00:18:14.889
David Condon: Reading a mixed CSV is a tie. I really don't see much of a difference here.

144
00:18:15.020 --> 00:18:19.850
David Condon: I can… I can read roughly…

145
00:18:20.030 --> 00:18:29.610
David Condon: I would say roughly the same. Now, reading a table on XLSX, I mean, 14 times faster than Python. That's really nice for… by my standards.

146
00:18:30.050 --> 00:18:47.079
David Condon: And even from going from, a thousand rows to… that's about 14 times faster than Python. Now, is the average user going to see that? I'm not sure. But, will it make a difference on the all of us, or…

147
00:18:47.260 --> 00:18:55.569
David Condon: any other, source. I should say that All of Us is not the only data source.

148
00:18:55.720 --> 00:19:12.340
David Condon: that can do this. There's also something called TSMIS. I might be messing up the letters, but that's another enormous data source. Medicaid, which charges you a lot of money to be able to access that data, and…

149
00:19:12.850 --> 00:19:29.850
David Condon: You can only use it on their servers. And again, they'll bill you every penny, for every CPU cycle. Now, I've been able to get write table a lot faster than read table. I'm not exactly sure why.

150
00:19:30.040 --> 00:19:34.690
David Condon: But why it works so much better than Python or R does.

151
00:19:35.040 --> 00:19:36.089
David Condon: Oh, can I…

152
00:19:36.090 --> 00:19:44.229
Michael McClennen: Now, there's a, for anybody who's interested, another big data store like that for social sciences, ICPSR.

153
00:19:45.060 --> 00:19:46.070
David Condon: Oh, okay.

154
00:19:46.450 --> 00:19:50.280
Michael McClennen: Inter University Consortium for Political and Social Research.

155
00:19:51.580 --> 00:19:52.260
David Condon: Are you telling me.

156
00:19:52.260 --> 00:19:59.529
Michael McClennen: a similar policy that you have to run your code on their servers for the same reason, because of,

157
00:19:59.800 --> 00:20:01.770
Michael McClennen: data confidentiality.

158
00:20:02.540 --> 00:20:08.140
David Condon: Oh, okay. Yeah, the, one of the odd things about American privacy

159
00:20:08.180 --> 00:20:25.509
David Condon: is, so there's identifying information, like name, address, and those… obviously identifying, but, there's some really gray areas in that. For example, if someone reaches the age of 90,

160
00:20:26.260 --> 00:20:40.680
David Condon: only about 5% of the population makes it to age 90. That's considered identifying. But if I tell you… if I tell you someone's age, sex, and race in the United States, that's less than 1% of that population, but that's not considered identifying.

161
00:20:41.350 --> 00:20:50.020
David Condon: Which doesn't make any sense to me. But, I don't control these things, so… I've also tried to,

162
00:20:50.380 --> 00:21:02.390
David Condon: Use benchmark memory. So, I've gotten everything in roughly the same

163
00:21:02.550 --> 00:21:06.640
David Condon: neighborhood as Python with R, with the exception of writing

164
00:21:07.020 --> 00:21:13.070
David Condon: XLSX. So this is an enormous improvement here.

165
00:21:13.790 --> 00:21:16.759
David Condon: Just the scaling is so much better.

166
00:21:20.360 --> 00:21:31.669
David Condon: So, and there's also a summary function, which is named, just like the R function, just reading through summary, and it reads through, so…

167
00:21:31.980 --> 00:21:42.820
David Condon: Age, so 2205 values, and then I see… so the average person on the ship was 30.44 years old.

168
00:21:43.110 --> 00:21:49.340
David Condon: Max is 74? I'm actually surprised, that's younger… that's younger than… I thought there would have been people older than that on there.

169
00:21:50.440 --> 00:21:54.150
David Condon: And then they show fare. I'm guessing those are British pounds.

170
00:21:54.450 --> 00:21:57.479
David Condon: From, from 1912.

171
00:21:57.800 --> 00:22:02.629
David Condon: And then it won't, do a,

172
00:22:03.390 --> 00:22:11.019
David Condon: It obviously can't do a minimum, medium, mean on a non-numeric value, like yes or no, for example.

173
00:22:13.900 --> 00:22:28.520
David Condon: I can also filter with the call function, so I've tried my best to mimic pandas here, so it builds the product at once, and filters tests in every row.

174
00:22:28.670 --> 00:22:30.390
David Condon: in excess.

175
00:22:30.930 --> 00:22:34.900
David Condon: One personal programming preference, this is…

176
00:22:35.210 --> 00:22:41.839
David Condon: This is me, this… other people feel differently, but one of the strengths of Pearl is there's more than one way to do it.

177
00:22:42.240 --> 00:22:47.490
David Condon: I… if something's… Wrong.

178
00:22:47.600 --> 00:22:49.010
David Condon: And a script.

179
00:22:49.180 --> 00:23:06.270
David Condon: I want it to die immediately. And that's one change that I made. I said, okay, if I give you, for example, if I misspell… if there's a typo in one of the column names, I want it to die immediately, so I don't waste time and I don't get false results.

180
00:23:07.650 --> 00:23:15.400
David Condon: So that… and here I say, I'm only interested in first-class women. How many of them survived?

181
00:23:15.930 --> 00:23:20.680
David Condon: So only 5 died, and 139 survived. That's…

182
00:23:20.830 --> 00:23:27.449
David Condon: That's pretty good. Being a woman in first class was a very high probability of survival.

183
00:23:28.950 --> 00:23:35.010
David Condon: There's also a pivot table and ag functions, which are very common.

184
00:23:35.660 --> 00:23:44.950
David Condon: And you can see, how many… so you can use an index function, columns, values. This is, the equivalent of,

185
00:23:45.110 --> 00:23:55.449
David Condon: These are both named after the pandas functions. The crew, for example, they were paid to be there, so they didn't pay anything to be there.

186
00:23:56.500 --> 00:23:58.869
David Condon: And you can see,

187
00:23:59.080 --> 00:24:08.450
David Condon: here, you aggregate the fares. So, first-class females paid this much. I'm curious why the females pay more than the males. I don't understand that.

188
00:24:10.410 --> 00:24:12.330
David Condon: You can also…

189
00:24:12.460 --> 00:24:23.580
David Condon: There are lots of other data frame operations, merge, value counts, filter, drop duplicates. Now, this speed here is…

190
00:24:24.120 --> 00:24:29.789
David Condon: I'm not as impressed with it as I was with the other functions that I've been able to do.

191
00:24:30.430 --> 00:24:32.140
David Condon: So…

192
00:24:32.140 --> 00:24:37.440
Gabor Szabo: The females paid more than the men. That's just average, no?

193
00:24:37.880 --> 00:24:44.600
David Condon: That's just average, yes. It may be that there were different gradations within the classes, I think.

194
00:24:44.600 --> 00:24:46.030
Gabor Szabo: Yeah, exactly, more women.

195
00:24:46.030 --> 00:24:46.730
David Condon: Man, of course.

196
00:24:46.730 --> 00:24:47.780
Gabor Szabo: Glasses, right?

197
00:24:48.250 --> 00:24:54.660
David Condon: There may have been not just first class, but first class, and then, oh, a slightly nicer room. You pay a little…

198
00:24:54.850 --> 00:24:56.460
David Condon: Pay a little more.

199
00:24:56.810 --> 00:24:58.620
David Condon: So,

200
00:24:58.770 --> 00:25:01.060
Gabor Szabo: And the crew, mostly mayor.

201
00:25:01.970 --> 00:25:07.289
David Condon: Crew, mostly male. The ship itself was 3 quarters male, 3 males for every female.

202
00:25:08.710 --> 00:25:09.880
David Condon: Which was a…

203
00:25:10.810 --> 00:25:14.910
David Condon: No, not a good place to look for a date, but that's not what they were doing.

204
00:25:15.220 --> 00:25:27.670
David Condon: So, when I look at the filter function, That's probably one of the… Performance-wise, less good functions.

205
00:25:27.920 --> 00:25:38.509
David Condon: It's normally slower than both Python and R, but select calls, I can get something like 50 times faster than Python.

206
00:25:38.830 --> 00:25:41.980
David Condon: a little faster than R, and…

207
00:25:42.090 --> 00:25:46.729
David Condon: good 01 scaling, which is ideal.

208
00:25:47.040 --> 00:25:52.650
David Condon: Transpose is, again, one of the harder functions that I've done.

209
00:25:52.950 --> 00:25:55.240
David Condon: But, I can,

210
00:25:57.120 --> 00:26:02.610
David Condon: I don't know how I can improve this any more than I already have, but my top priority is…

211
00:26:02.730 --> 00:26:10.029
David Condon: correctness. I want to get it correct first, then make it fast, but I've run out of ideas of how to make this any faster.

212
00:26:10.620 --> 00:26:15.519
David Condon: With memory, it's also… it's fair… it's fairly good. I can…

213
00:26:15.630 --> 00:26:22.920
David Condon: it actually… the select calls function is one of the best functions I have in terms of performance against the competing packages.

214
00:26:23.120 --> 00:26:25.950
David Condon: From R in Python.

215
00:26:26.990 --> 00:26:32.749
David Condon: But, again, RAM is precious, so you want to only use it when you have to.

216
00:26:33.560 --> 00:26:49.720
David Condon: There are also, basic numeric functions. I compared these against listUtil, and I've also incorporated list utils tests for, sum, min, and max, and tried to get them working more quickly.

217
00:26:50.010 --> 00:26:52.670
David Condon: And… That I've done.

218
00:26:53.560 --> 00:26:55.420
David Condon: These are,

219
00:26:55.810 --> 00:27:04.880
David Condon: when I run sum, I can get it 2 and a… almost 3 times faster than listUtil. I can get it almost 5 times faster than Python.

220
00:27:05.040 --> 00:27:10.199
David Condon: The listUutil needs the array flattened, which costs…

221
00:27:10.690 --> 00:27:20.690
David Condon: memory. Stats like R reads the array reference in place, so it can take either a reference, an array reference, or an array itself.

222
00:27:21.080 --> 00:27:30.200
David Condon: So, these are Perl, core functions, but I have been able to beat them significantly in terms of, and…

223
00:27:30.490 --> 00:27:33.600
David Condon: for both speed and RAM.

224
00:27:34.400 --> 00:27:41.239
David Condon: So, R is, still a little faster, because its vectors are typed C arrays.

225
00:27:42.470 --> 00:27:57.789
David Condon: SKU and kurtosis, which are just, skew is, like, if you visualize a distribution, it's just visually like this. But it has an arithmetic definition, but I'm very visual, that's the way I try and interpret it.

226
00:27:59.860 --> 00:28:04.539
David Condon: In terms of, RAM use, I can…

227
00:28:04.780 --> 00:28:14.709
David Condon: the scaling is excellent. I've also run this, through it, I mean, trying to improve it, trying to find bugs.

228
00:28:14.860 --> 00:28:34.789
David Condon: One function that's missing here is a mode, like mean, median, and mode, and I've gotten all of these working pretty well. I've tried to minimize cognitive effort in writing the… if… in writing the packet, so when I use it, it costs very little.

229
00:28:35.400 --> 00:28:52.950
David Condon: Another Pro package that I really like is ListCompare, so it's doing set operations, like intersection, left only, right only, getUnion, and getEquivalent, I think are the functions, and I've managed to really improve on those.

230
00:28:53.090 --> 00:28:54.970
David Condon: With speed.

231
00:28:55.680 --> 00:29:09.500
David Condon: those are significantly faster, anywhere from 6 to 12 times faster than List Compare. List… List Compare also uses the,

232
00:29:10.060 --> 00:29:19.260
David Condon: the object-oriented Pearl, so you have to declare the object first. It's more mental effort for me. I just want to do it once in one step.

233
00:29:21.000 --> 00:29:39.320
David Condon: And I can beat it significantly in both RAM and speed. And I've also incorporated all of Let's Compare's tests into stats like R in order to maximize the reliability.

234
00:29:40.590 --> 00:29:54.559
David Condon: There's also… there's also common functions, like rank, and it just reports a rank. For example, you have a list of values. Which one's the top value? Get zero. Which one's the maximum value? You just get the number of,

235
00:29:55.060 --> 00:30:00.160
David Condon: item elements, that's rank. Scaling, which you can do, just…

236
00:30:00.280 --> 00:30:04.180
David Condon: There's a way of visualizing. Also, area under the curve.

237
00:30:05.940 --> 00:30:08.579
David Condon: Seek is one of the…

238
00:30:09.040 --> 00:30:12.539
David Condon: which is the R function, which is essentially for each.

239
00:30:13.010 --> 00:30:15.579
David Condon: The dot dot in Perl.

240
00:30:16.520 --> 00:30:21.359
David Condon: Significantly slower than… Anything else that I've made.

241
00:30:21.470 --> 00:30:26.670
David Condon: It works, but I haven't gotten it to be fast.

242
00:30:27.060 --> 00:30:32.700
David Condon: So, as Larry Wall himself said, get it working correctly, then quickly.

243
00:30:34.660 --> 00:30:41.869
David Condon: I've also, in just visualizing the RAM, I've gotten it within the same neighborhood.

244
00:30:42.070 --> 00:30:47.450
David Condon: as, as the competing packages.

245
00:30:48.690 --> 00:30:58.439
David Condon: Able 1, most clinical tapers open with a table that shows you how all the variables describe a population.

246
00:30:58.600 --> 00:31:16.459
David Condon: And this is a really, really nice package. So, it just returns… it picks the summary and the test by type, so it gives a mean, standard, and a standard deviation in parentheses here, and a t-test for the numbers. So, t-test just says.

247
00:31:16.610 --> 00:31:21.259
David Condon: How separated, or how significant, is this particular variable?

248
00:31:21.710 --> 00:31:35.659
David Condon: So, if anyone hasn't heard of a p-value, that's defined as the probability of attaining test results at least as extreme as the result actually observed. Under the

249
00:31:35.750 --> 00:31:55.520
David Condon: assumption that the null hypothesis is correct. So, in other words, the lower the value, the more significant it is. So, going from gender into survived, so if I use by survived, how does each… how did each of these values influence

250
00:31:56.210 --> 00:32:02.890
David Condon: whether someone survives. So, is gender significant in determining survival?

251
00:32:03.250 --> 00:32:13.499
David Condon: p-value 10 to the negative 107th power. That's a really, really, really small p-value. That's really significant. And…

252
00:32:13.740 --> 00:32:22.150
David Condon: I would say… yes, I mean, we know that they would say, no men in lifeboats, women first. So, yes, you know that

253
00:32:22.830 --> 00:32:24.790
David Condon: The gender had an influence.

254
00:32:25.810 --> 00:32:31.670
David Condon: Age did have an influence as well. It was women and children first, into the lifeboats, so…

255
00:32:31.960 --> 00:32:39.249
David Condon: However, that particular p-value is not as strong as being male or female.

256
00:32:40.820 --> 00:32:48.130
David Condon: And and then you can also write class, class had an influence, and fair.

257
00:32:48.660 --> 00:32:52.139
David Condon: The… every variable here had,

258
00:32:52.760 --> 00:32:58.129
David Condon: Had an influence, but of all of them, the gender was by far the strongest.

259
00:32:59.240 --> 00:33:02.170
David Condon: And probably the…

260
00:33:02.170 --> 00:33:02.820
Gabor Szabo: On the question?

261
00:33:02.820 --> 00:33:03.220
David Condon: Yes.

262
00:33:03.270 --> 00:33:09.060
Gabor Szabo: For dance rank, and the bench with standard rank?

263
00:33:10.360 --> 00:33:16.219
David Condon: Oh, I haven't seen that, okay. I'm not sure about that, I'm not sure, no, I'm not sure about that, no.

264
00:33:18.510 --> 00:33:19.210
Gabor Szabo: Okay.

265
00:33:19.790 --> 00:33:22.639
David Condon: I should look up… look up into that,

266
00:33:24.680 --> 00:33:31.060
David Condon: So, with the t-test, that's just measuring, is this… are these two variables significantly different?

267
00:33:32.750 --> 00:33:52.589
David Condon: And that gives you the same… and I use the same terms that R would have used, the t-test statistic, the degrees of freedom, the p-value, and the confidence interval. Here, the p-value does not cross zero, or the… sorry, the confidence interval does not cross zero. That's another way of saying that this is significant.

268
00:33:54.650 --> 00:33:57.760
David Condon: And whenever you want to…

269
00:33:57.870 --> 00:34:02.340
David Condon: get the help menu for anything in there, you just choose Help, T-Test.

270
00:34:03.040 --> 00:34:09.010
David Condon: And then, it shows you… this is… this is in the documentation.

271
00:34:09.719 --> 00:34:19.810
David Condon: to, visualize what it's like. The small… the p-value is essentially the integral here in this distribution.

272
00:34:20.389 --> 00:34:25.499
David Condon: And the smaller this integral is, the more significant the…

273
00:34:25.730 --> 00:34:27.639
David Condon: Variable that you're looking at is.

274
00:34:28.670 --> 00:34:37.119
David Condon: There's lots of basic statistical tests in here, chi-squared test, and Fisher test, and I've incorporated.

275
00:34:37.250 --> 00:34:46.620
David Condon: Pythons and R's tests in here. So, female survived, male survived, So…

276
00:34:46.900 --> 00:34:55.890
David Condon: doing the chi-squared test, p-value with its correction, p-value, 1.1 times 10 to the negative 7th, Fisher test.

277
00:34:56.080 --> 00:35:01.460
David Condon: Gives you odds ratio, wow, 10 times more likely to survive if you're female.

278
00:35:01.830 --> 00:35:03.080
David Condon: That's impressive.

279
00:35:05.600 --> 00:35:10.739
David Condon: I also use linear models, and I can show the,

280
00:35:10.930 --> 00:35:20.419
David Condon: the Motor Trend Cars dataset, which is what R uses for this. So, I just want to see if I put in the formula here, and we're each…

281
00:35:20.550 --> 00:35:33.960
David Condon: term is a column here. Can I predict the miles per gallon as a function of the weight and of the horsepower? So, are each of these terms, significant?

282
00:35:34.540 --> 00:35:42.009
David Condon: So the weight here is more significant in determining the miles per gallon than the horsepower.

283
00:35:45.590 --> 00:35:50.590
David Condon: You can also use, generalized linear models, so,

284
00:35:51.350 --> 00:35:56.590
David Condon: The… here, the filter rewrites survive to zero.

285
00:35:57.010 --> 00:36:04.870
David Condon: Here, in this line, when the file is read, the GLM returns odd ratios with walled intervals.

286
00:36:05.070 --> 00:36:09.349
David Condon: For every non-Gaussian family, so…

287
00:36:09.660 --> 00:36:16.899
David Condon: Here you can see man's odds of surviving were 7% of women's of the same age and same class.

288
00:36:18.220 --> 00:36:19.030
David Condon: Aww.

289
00:36:19.220 --> 00:36:25.470
David Condon: Pretty impressive, actually. But, so, there's also,

290
00:36:25.880 --> 00:36:32.140
David Condon: Power, statistical power, which has to be done In planning studies?

291
00:36:33.100 --> 00:36:45.710
David Condon: For example, when I, whenever, when I was… if you're doing a proposal, like I'm doing right now, and you have to say, if I'm looking for a statistical difference, if I put in

292
00:36:46.370 --> 00:36:57.439
David Condon: how many… what's the standard deviation that I'm looking for? What's the power that I'm looking for? And will I be able to tell these two separation… these two populations apart?

293
00:36:58.240 --> 00:37:10.709
David Condon: And this, it reports to this. There's also p-value, or sorry, p-value's P-adjust, which is, I've named it after the R, which is just… in R, it's P dot adjust.

294
00:37:11.240 --> 00:37:17.140
David Condon: But, if they… This is dealing with the problem of multiple correction.

295
00:37:17.690 --> 00:37:35.839
David Condon: So, if you… a p-value is essentially random chance, and it's uniformly distributed, or at least it should be uniformly distributed if the null hypothesis is true. But if you take a p-value test a whole bunch of times, you should get something significant

296
00:37:36.010 --> 00:37:41.739
David Condon: Sometimes, but how can you tell that that's actually significant, or if it's just random chance? If I…

297
00:37:41.740 --> 00:37:57.679
David Condon: I do that in genome-wide association studies, so you have to… if you run a p-value test a thousand times, you have to do some sort of correction, and one of those corrections is Benjamin E Hochberg. There's,

298
00:37:57.710 --> 00:38:00.099
David Condon: There's also Bonferroni correction.

299
00:38:00.640 --> 00:38:06.510
David Condon: Each one of them, is stronger or weaker, there's different preferences.

300
00:38:07.460 --> 00:38:11.379
David Condon: Again, for each function, there's, help.

301
00:38:12.360 --> 00:38:19.420
David Condon: every documented function, and I've tried to match Python style, just because it's… it's easily… it's easily read.

302
00:38:20.140 --> 00:38:39.219
David Condon: I'm not gonna go over every single function here, but it's got the basic stuff, like analysis of variables, ANOVA one-way test, a Wilcox test, Shapiro test, it's got all the basic stuff that you would find in R.

303
00:38:40.170 --> 00:38:50.639
David Condon: So, I've got about… 70,000 tests and 344 files. I use the reference language's own test cases.

304
00:38:50.890 --> 00:39:01.940
David Condon: I do use my own tests in there as well, but every time I find a bug, I make a test out of it so I know I don't encounter that bug in the future.

305
00:39:02.560 --> 00:39:08.989
David Condon: And… So far, it's doing all… all… the latest version is

306
00:39:09.250 --> 00:39:16.410
David Condon: 0.3507, and so far it's passed all the tests. This is the last time that I checked.

307
00:39:19.630 --> 00:39:22.129
David Condon: And I'm happy to take,

308
00:39:22.940 --> 00:39:26.440
David Condon: Any additional questions that may have arisen.

309
00:39:26.630 --> 00:39:32.340
David Condon: I'm very hope… I'm very hopeful to get bug reports.

310
00:39:33.390 --> 00:39:38.389
David Condon: So, trying to make this better, both for myself and for the community.

311
00:39:40.090 --> 00:39:44.079
David Condon: Oh, that's all, that's all. I'm happy to take your questions.

312
00:39:44.500 --> 00:40:00.609
Gabor Szabo: Yeah, so first of all, thank you for the presentation, and I also would like to reiterate that if anyone has questions, then please go ahead and ask, or in the chat, or just speak up if you would like. I…

313
00:40:01.000 --> 00:40:07.499
Gabor Szabo: wanted to ask you, did you write it your own, everything yourself? Did you use AI to write this?

314
00:40:07.910 --> 00:40:08.560
David Condon: Both.

315
00:40:08.960 --> 00:40:10.409
Gabor Szabo: Booth. Have you.

316
00:40:10.410 --> 00:40:10.900
David Condon: Right.

317
00:40:10.900 --> 00:40:15.830
Gabor Szabo: run… ask the AI to generate more tests, or…

318
00:40:15.830 --> 00:40:17.620
David Condon: Oh, yeah. Oh, yeah.

319
00:40:17.620 --> 00:40:20.599
Gabor Szabo: Find, find bugs, or whatever, like, like…

320
00:40:20.600 --> 00:40:21.130
David Condon: different.

321
00:40:21.450 --> 00:40:22.590
David Condon: Oh, yes.

322
00:40:22.590 --> 00:40:24.150
Gabor Szabo: Do you know what is the te-?

323
00:40:24.260 --> 00:40:26.750
Gabor Szabo: test coverage of this, so…

324
00:40:26.750 --> 00:40:33.330
David Condon: more than 90%. I was going to do that, I probably should do that and make it an additional figure.

325
00:40:34.100 --> 00:40:42.140
David Condon: But the test coverage is pretty thorough. I can't recall the exact numbers, but they're over 90%.

326
00:40:42.140 --> 00:40:46.469
Gabor Szabo: Yeah. You could also try to run mutation testing on it.

327
00:40:46.700 --> 00:40:48.190
David Condon: What's that called?

328
00:40:48.190 --> 00:40:49.880
Gabor Szabo: Mutation testing.

329
00:40:49.880 --> 00:40:51.320
David Condon: Mutation testing.

330
00:40:51.320 --> 00:41:00.909
Gabor Szabo: What it does, it takes your code, changes one operation from a plus to a minus, or something like this.

331
00:41:01.030 --> 00:41:01.580
Gabor Szabo: And Ron…

332
00:41:02.590 --> 00:41:09.470
Gabor Szabo: And if the tests pass, Then it means that this case is… this part is not well tested.

333
00:41:11.100 --> 00:41:12.009
Gabor Szabo: So it might be…

334
00:41:12.010 --> 00:41:12.640
David Condon: I'm trying to…

335
00:41:12.640 --> 00:41:27.049
Gabor Szabo: My tests, but it's not… so there's… there was a case in one of the provinces where we worked on this, that the test was calling the function, but then wasn't actually checking the return value.

336
00:41:27.510 --> 00:41:33.079
Gabor Szabo: So, coverage, the function was covered, but it was never verified.

337
00:41:33.700 --> 00:41:42.660
David Condon: Wow. Yeah, I'm… I'm… I'm scared that bugs like that exist. I've done everything I can to make sure that they don't exist.

338
00:41:42.770 --> 00:41:44.250
David Condon: But,

339
00:41:44.250 --> 00:41:55.699
Gabor Szabo: Yeah, mutation test would probably show it to you, because then it will change an operator, and the test will still pass, because it's not actually checking something.

340
00:41:57.180 --> 00:42:03.610
Gabor Szabo: And, and then that way you will find various things, so that could be an interesting way…

341
00:42:03.610 --> 00:42:04.630
David Condon: testing.

342
00:42:05.490 --> 00:42:07.000
David Condon: Cut up. Thank you, Gabor.

343
00:42:07.000 --> 00:42:12.920
Gabor Szabo: I'll, I'll… find a link for it, I don't remember now what did you use in Pure for that?

344
00:42:13.410 --> 00:42:18.150
Gabor Szabo: Any questions?

345
00:42:18.440 --> 00:42:19.789
Gabor Szabo: from the audience.

346
00:42:22.880 --> 00:42:29.869
Gabor Szabo: It seems that they have asked all of their questions, or they are waiting for asking questions when we are not recording. I don't know.

347
00:42:29.870 --> 00:42:30.550
David Condon: Knocker.

348
00:42:30.550 --> 00:42:38.710
Gabor Szabo: In either case, well, thank me, let me thank again. It was a very clear… clear…

349
00:42:38.830 --> 00:42:44.760
Gabor Szabo: And well, well… I don't know, organized presentation.

350
00:42:45.120 --> 00:42:47.700
Gabor Szabo: So thank you very much. I'll…

351
00:42:48.020 --> 00:42:54.910
Gabor Szabo: link this one as well, and there is a question, now that I'm rumbling.

352
00:42:54.910 --> 00:43:00.529
David Condon: I do… so, I have my own plotting library called MatplotlibSimple.

353
00:43:00.530 --> 00:43:02.180
Gabor Szabo: Could you read the…

354
00:43:03.080 --> 00:43:20.080
David Condon: Oh, oh, sorry. So, Joshua asks, curious if there's a complementary library for pumping out the graphs? I tend to be glued to R in no small part due to GGplot2. So, I have my own plotting library in…

355
00:43:21.340 --> 00:43:40.000
David Condon: in Perl, called MatplotlibSimple, which uses… now, it's called Matplotlib because it's what it originally uses, but it… you can determine which engine you use, whether GGplot2, or Matplotlib, or GNUplot, so those are the three engines that it uses.

356
00:43:40.640 --> 00:43:47.120
David Condon: And you can plot out any graph that you want. I thought of that originally, because

357
00:43:47.410 --> 00:43:50.929
David Condon: R has base plotting packages, in…

358
00:43:51.160 --> 00:44:00.990
David Condon: which always load up when you boot up R. Ggplot2 is not necessarily installed. So…

359
00:44:01.510 --> 00:44:11.340
David Condon: I thought that would be, like, a mission creep or something like that, so I decided to keep that in a separate library.

360
00:44:11.740 --> 00:44:19.200
David Condon: I use something that's… That's what I use for… potting.

361
00:44:25.520 --> 00:44:33.099
David Condon: So it is a complementary library. It's not like R, where it's done within the base language and with other add-ons.

362
00:44:33.260 --> 00:44:41.329
Gabor Szabo: Yeah, so I'm going to put the… you just pasted it in the chat, I'm going to put it in the show notes, in the links below, so…

363
00:44:42.210 --> 00:44:43.080
Gabor Szabo: Yeah.

364
00:44:43.300 --> 00:44:43.990
Gabor Szabo: I also…

365
00:44:43.990 --> 00:44:45.040
David Condon: So, alright?

366
00:44:45.350 --> 00:44:47.379
Gabor Szabo: Go ahead, read the one, I think.

367
00:44:47.380 --> 00:44:56.459
David Condon: Oh, so… so Joshua wrote, speaking of mission creep, I had to wonder if a Rakut port would benefit from some of the typing there.

368
00:44:57.160 --> 00:45:00.749
David Condon: Rakut should be able to import Perl5 code, I think.

369
00:45:02.470 --> 00:45:09.949
David Condon: It doesn't always work. I tried to get Data Printer working in Rakut, and it didn't work, unfortunately.

370
00:45:11.880 --> 00:45:19.840
Gabor Szabo: I don't know if I missed it or what, can… is there a function to read MATLAB files? Read and write MATLAB files.

371
00:45:19.840 --> 00:45:23.180
David Condon: I don't have nothing specific from MATLAB, no.

372
00:45:23.180 --> 00:45:23.890
Gabor Szabo: Okay.

373
00:45:28.080 --> 00:45:38.660
David Condon: So it can read a TSV, CSV, or any text file with an arbitrary separator, or XLSX, or…

374
00:45:38.880 --> 00:45:40.560
David Condon: Ods.

375
00:45:41.530 --> 00:45:46.500
David Condon: I'm… Following along with pandas in that regard.

376
00:45:46.880 --> 00:45:48.170
Gabor Szabo: Yeah. Good.

377
00:45:49.630 --> 00:46:05.100
Gabor Szabo: Okay, I think we can finish now the recording, and then, as usual, as in these sessions, people can stay on and ask even more questions and have an open discussion, and people who are watching the video will visit, sorry for that.

378
00:46:05.330 --> 00:46:22.729
Gabor Szabo: But next time, you might want to join us when we have a session, so it's a good idea to join our sessions. So again, please like the video and follow the channel if you are on the YouTube, and below the video, you will find the links and what were mentioned here.

379
00:46:23.680 --> 00:46:40.690
Gabor Szabo: And link to future events. And, David, thanks again for the presentation, and, thanks every… thanks to everyone who joined us and asked questions, or didn't ask questions here. And, see you at our next event.

380
00:46:41.470 --> 00:46:42.480
Gabor Szabo: Goodbye!




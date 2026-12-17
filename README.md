![学迹 · Xueji study planner](xueji-cover.png)

# 学迹 · Xueji

**把复习计划、课件和专注记录放在一起。** 从课程导图选出今天的任务，在日历里安排时间，学完后回看自己的进度。打开浏览器即可体验，无需注册。

Xueji is a study planner for students. Break a course into tasks, attach your notes, import an ICS timetable and track focus sessions. Try the sample workspace without signing up. Your records stay in this browser and do not sync across devices.

![React](https://img.shields.io/badge/React-19-086C86?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-764ABC?logo=vite&logoColor=white)
![Dexie](https://img.shields.io/badge/Dexie-IndexedDB-00796B)
[![GitHub Stars](https://img.shields.io/github/stars/siempreverdesia/xueji?style=social)](https://github.com/siempreverdesia/xueji/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/siempreverdesia/xueji?style=social)](https://github.com/siempreverdesia/xueji/forks)

**[在线体验 · Try Xueji](https://siempreverdesia.github.io/xueji/)** · [查看图文指南](#guide)

## 15 秒看学迹 · Quick tour

![从课程导图到学习时间线的六屏循环演示](xueji-tour.gif)

如果学迹帮你安排好了下一次复习，欢迎点击仓库右上角的 **☆ Star** 收藏项目，方便下次找到它。

If Xueji helps you study, give it a **Star** on GitHub to find it again.

<a id="guide"></a>

## 使用指南 · Study with Xueji

[打开学迹网页版](https://siempreverdesia.github.io/xueji/) · [我的课程](https://siempreverdesia.github.io/xueji/#courses) · [日程日历](https://siempreverdesia.github.io/xueji/#calendar) · [成长记录](https://siempreverdesia.github.io/xueji/#growth)

离考试还有一周，今晚先复习哪一章？上次没做完的习题和老师发的讲义放在哪儿？

学迹把课程、资料和复习计划放在一起。打开首页，拖动书架浏览书籍，往下看课程进度和近期任务，选出今天要完成的一件事。

![学迹首页，书架上的书籍与“每一步，都算数。”标语](xueji-home.png)

> 首次打开会进入「示例体验空间」。以下截图均来自学迹省赛版的实际运行界面，展示的是示例数据。

## 把一章书拆成今晚能做完的任务

在「我的课程」里打开一门课，沿着导图从章节找到具体任务。比如复习高数时，可以把“复习导数”拆成“读一遍讲义”和“重做三道错题”。把讲义挂到对应任务上，下次就能从这里接着学。

![课程导图从课程名称展开到章节和具体任务](xueji-map.png)

导图支持拖动和缩放。每个任务都可以设置计划日期、填写备注，或添加 PDF、PPT、PPTX 和 DOCX 资料。

## 在课表的空档里安排复习

导入 ICS 课表后，先看看哪天有空。选中日期，右侧就能看到当天安排。老师临时补充了作业要求，也可以直接记在那节课的备忘录里。

![日程日历按日期排列课程，右侧展示选中日期的安排](xueji-calendar.png)

**想先试一下？** 在新手导览中下载示例 ICS 文件，就可以练习导入课表。

## 记下一次专注，回看一段时间

开始复习前，在「成长记录」里写下这次要做的事，启动计时。中途切换页面或刷新，计时仍会继续。结束时记得点击「暂停并保存」。

![成长记录中的专注计时器、时长统计与学习时间占比环形图](xueji-focus.png)

复习几天后，可以从两个角度回看自己的安排。环形图告诉你时间花在了哪里，按小时和日期展示的图表则帮你找出最常学习的时段。

![按小时统计的专注分布与每日专注时长趋势](xueji-trend.png)

## 把阶段目标挂上时间线

[打开时间线](https://siempreverdesia.github.io/xueji/#timelines)，把期末复习分成“梳理章节、完成练习、回看错题”三个节点。每完成一步就勾选一次。整段计划完成后，节点会以悬挂卡片的形式保留下来，方便回顾。

![完成后的多条学习时间线以悬挂卡片展示各阶段节点](xueji-timeline.png)

## 开始自己的学习

点击顶部的 **「开始自己的学习」**，进入独立的空白空间。想再看看示例时，点击 **「查看功能示例」** 即可。两个空间的课程、日程和统计互不影响。

**数据保存在当前浏览器中。** 学迹使用 IndexedDB 在本地保存记录和附件，换设备或浏览器不会自动同步。清除站点数据会删除记录。使用机房电脑演示时，建议留在示例空间，重要资料请另存副本。

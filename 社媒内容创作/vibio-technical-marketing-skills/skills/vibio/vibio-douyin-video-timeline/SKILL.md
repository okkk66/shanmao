---
name: vibio-douyin-video-timeline
description: "Use when converting Vibio technical marketing material into a Douyin short-video script or content plan using a timeline: first 3 seconds hook, 5-15 seconds retention, 15-60 seconds value progression, closing judgment, publishing strategy, and concrete conversion instructions for Vibio website/SEO technical marketing. Built from the user's extracted executable Douyin rules, not generic Douyin theory."
version: 1.0.0
author: Vibio + Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [vibio, douyin, short-video, technical-marketing, script]
    related_skills: [material-driven-content-agent]
---

# Vibio Douyin Video Timeline

## Overview

Use this skill to adapt Vibio 技术性营销内容 into a Douyin video script or video-content plan.

This is not a generic Douyin theory skill. It answers one question:

> 根据可执行抖音规则，一条 Vibio 建站/SEO 技术性营销视频应该怎么写、怎么改、怎么安排时间线？

Use it together with `material-driven-content-agent` when generating actual scripts. The final script must still sound like a person who just finished real external-trade website work and came back to explain what they saw.

## When to Use

Use when the user asks for:

- 抖音时间线;
- 抖音脚本规则;
- 一条抖音视频怎么写;
- technical marketing video adaptation;
- turning a Vibio technical judgment into a short-video script.

Do not use for:

- generic Douyin algorithm education;
- platform-history explanation;
- broad account strategy unrelated to a specific video;
- content that is not grounded in Vibio technical materials.

## Timeline Overview

```text
前3秒：钩子设计 — 筛目标人群，提出具体场景/冲突
前5-15秒：留存设计 — 兑现钩子，抛出真实技术变量
15-60秒：价值递进 — 解释变量为什么影响结果
收尾：动作引导 — 不硬喊行动，用判断引发收藏/评论/复访
发布策略：连续输出同一类技术判断，形成账号表征
```

## 一、前3秒：钩子设计

Goal: decide whether the target viewer should stay, and whether non-target viewers should leave.

Use these rules:

- **先筛人，不讨好所有人.** 前3秒要让目标客户知道“这条是不是给我看的”。宁可让非目标人群划走，也不要为了泛流量把口子开宽。
- **钩子可以有冲突，但必须马上兑现.** 不用标题党骗停留。前3秒提出的冲突，5-15秒必须进入真实技术判断。
- **做认知泛化，不做人群泛化.** 专业内核不变，把入口换成客户更容易听懂的业务场景。不蹭无关热点，不娱乐化稀释人群。

### Vibio Conversion

Do not open with generic topics:

```text
外贸网站怎么做？
建站公司怎么选？
SEO怎么优化？
```

Open with a concrete first-person scene:

```text
我看过一个外贸站，页面挺完整，但询盘表单根本没人填。
我给一个外贸站测速度，老板以为要换服务器，我让他先别花钱。
我遇到过一种交付，看起来源码给了，结果下一个技术人员根本跑不起来。
```

Reject if the opening is a broad viewpoint, generic customer label, title bait, or ungrounded conflict.

## 二、前5-15秒：留存设计

Goal: prevent early drop-off by delivering the first real technical variable.

Use these rules:

- **兑现前3秒，不让用户感觉被骗.** If the hook says “不是服务器问题,” this section must reveal the real variable, such as JS, LCP, image loading, schema, or deployment docs.
- **短内容只讲一个小变量.** Do not squeeze a whole delivery system into one short video.
- **经得住懂行裁判看.** The judgment must have real technical basis.

### Vibio Conversion

Change surface problem into technical variable:

```text
网站慢 → 首屏加载了不必要的 JS 动画库，拖慢 LCP。
源码已经交付 → 没有 README、没有环境变量示例、没有部署说明，别人接不住。
多语言已经上线 → hreflang 关系不完整，Google 不知道这些页面互相对应。
```

Reject if the first 15 seconds are still setup, repeat the hook, become tutorial steps, or throw out multiple variables.

## 三、15-60秒：价值递进

Goal: create a reason for save, revisit, replay, or profile exploration by deepening one technical judgment.

Use these rules:

- **把获得感放进单条内容.** A viewer should leave with one concrete judgment.
- **长一点不是注水，是增加价值密度.** Add scene, technical variable, and causal explanation; do not add filler.
- **优先设计收藏和复访理由.** Include a judgment, standard, or detail worth revisiting. Do not merely aim for likes.
- **少做模仿爆款，多做真实技术判断.** Extract from real projects, acceptance standards, and implementation tradeoffs.

### Vibio Conversion

Use this internal progression:

```text
specific scene
→ surface misdiagnosis
→ technical variable
→ why the variable affects result
→ portable judgment
```

Example:

```text
我给一个站看速度，老板以为要换服务器。
PageSpeed 移动端 23 分，LCP 4.1 秒。
我打开代码，真正拖慢首屏的是一个滚动渐显动画库。
这种动画客户没感觉，但 Google 会把 LCP 算进去。
所以我现在看外贸站速度，第一眼不是看服务器，是看首屏 JS。
```

Reject if length increases without judgment, the script becomes a tutorial/checklist, or the technical point is not grounded in source material.

## 四、收尾：动作引导

Goal: create comments, saves, revisits, or profile exploration without cheap CTA.

Use these rules:

- **结尾落在判断，不落在推销.**
- **评论区要引出真实问题，不要浅互动.** Use a natural technical judgment to invite real feedback; do not use “扣1”, intentional mistakes, or cheap interaction bait.
- **收藏理由藏在判断里，不要硬喊收藏.**

Good closing judgments:

```text
所以我现在看外贸站速度，第一步不是升服务器，是查首屏 JS。
所以源码交付的关键，不是有没有发一份代码，而是别人能不能继续接手。
所以 SEO 不是上线后补作业，而是建站时就要写进页面结构里的交付标准。
```

Avoid:

```text
欢迎咨询。
有需要可以联系我。
建议你收藏。
你的网站也有这个问题吗？
以上就是三个方法。
```

Reject if the ending is a CTA, summary, advice, explicit save/comment request, or not a judgment.

## 五、发布策略

Goal: keep account representation stable and let one video connect to the next.

Use these rules:

- **早期稳定输出同一类技术判断.** Continuous technical-judgment content helps the system and users understand what the account solves.
- **主页和内容矩阵要承接单条爆款.** One video opens the door; other videos must build a coherent technical trust matrix.
- **复盘看停留点，不只看播放量.** Review which second or sentence caused stay, swipe, replay, comment, or save.
- **保留真人感，不要做公司宣传片.** Avoid over-polished, memorized, promotional video style.

Early content clusters should stay around:

```text
外贸站交付标准
源码与可维护性
SEO写进代码
性能 / LCP / Core Web Vitals
三端真机测试
结构化数据优先级
多语言 / hreflang
```

Do not mix early account content with:

```text
泛AI客服
公司介绍
抖音算法教学
无关热点
泛外贸鸡汤
```

Only use these publishing rules from source materials:

- keep content theme stable;
- reply to real comments to extend discussion;
- use precise topic labels when relevant;
- avoid forcing hot topics or mismatched labels.

Do not turn unverified exact timing or frequency claims into rules.

## 六、对接技术性营销

Goal: convert Vibio technical materials into Douyin scripts while preserving technical-marketing style.

### Convert Technical Judgment to Video Topic

Take one narrow technical judgment from source material:

```text
源码给了，但没有 README，等于没交付。
SEO 不是上线后补的，是从代码结构里写进去的。
网站慢不一定是服务器问题，可能是首屏 JS 在拖 LCP。
响应式不是一句承诺，是三端真机逐页测试。
多语言不是翻译完上线，是 hreflang 关系完整。
```

### Convert Technical Material to First 3 Seconds

Turn standards/checklists into a first-person scene.

Bad:

```text
源码交付有三个要点。
```

Good:

```text
我遇到过一种交付，看起来源码给了，结果下一个技术人员根本跑不起来。
```

### Convert Checklist to Technical Variable

Do not reproduce the checklist. Extract the one variable that caused the problem:

```text
README缺失
.env.example缺失
LCP超2.5秒
WebSite + Organization缺失
hreflang不互惠
移动端真机没测
```

### Convert Variable to Value Progression

Explain why that variable matters:

```text
缺 README → 别人接不住 → 客户仍被原服务商绑定。
首屏 JS 拖 LCP → 页面看着没问题 → Google 和移动端用户先受影响。
hreflang 不完整 → 多语言页上线了 → Google 不知道它们互相对应。
```

### Convert Ending to Technical Judgment

Always end with one judgment:

```text
所以源码交付的关键，不是有没有发代码，而是别人能不能继续接手。
```

## Mandatory Style From Technical Marketing Skill

When generating actual scripts, apply `material-driven-content-agent` rules:

- sounds like a person who just finished work;
- use “我”;
- avoid “你/您/大家”;
- no tutorial tone;
- no checklist tone;
- no sales CTA;
- data embedded in story;
- ending is a judgment.

Before outputting a Douyin script, run this internally:

- no numbered-list or dense bullet-list body;
- no headings named “步骤/方法/技巧/要点/建议”;
- “我” appears at least 3 times in the main script;
- final sentence lands as a judgment;
- first paragraph sounds like a story/article opening, not a tutorial opening.

## Output Format

When asked for a plan, use:

```markdown
# 标题

## 视频脚本

[口播正文]

## 使用到的时间线规则
- 前3秒：
- 前5-15秒：
- 15-60秒：
- 收尾：
- 发布策略：
```

If the user asks only for the script, output only the script.

## Common Pitfalls

1. **Algorithm lecture.** The model explains Douyin theory instead of writing a script. Fix by returning to the timeline.
2. **Generic hook.** The first 3 seconds label the audience but do not show a scene. Fix with first-person work scene.
3. **Too many variables.** The script tries to explain all delivery standards. Fix by choosing one variable.
4. **CTA ending.** The script asks for consultation, comments, or saves. Fix with a technical judgment.
5. **Lost technical-marketing voice.** The script becomes teaching or consulting. Fix by applying `material-driven-content-agent`.

## Verification Checklist

- [ ] Hook screens target viewer through a concrete scene.
- [ ] 5-15s reveals one technical variable.
- [ ] 15-60s deepens one judgment, not a checklist.
- [ ] Closing is a judgment, not CTA/advice/summary.
- [ ] Script uses first-person “我”.
- [ ] No “你/您/大家” in main script.
- [ ] No numbered-list body.
- [ ] No tutorial headings.
- [ ] Publishing advice avoids unverified timing/frequency claims.

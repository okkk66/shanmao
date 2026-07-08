---
name: material-driven-content-agent
description: "Use specifically for Vibio technical marketing content production when the user wants articles, short-video scripts, Xiaohongshu/WeChat/Zhihu style posts, or drafts based on real technical work, project observations, technical judgment lists, website/SEO acceptance standards, stack adapters, implementation notes, metrics, or client cases. Output must read like a person who just finished real external-trade website work and came back to explain what they found. Reject tutorials, checklists, manuals, sales CTAs, generic AI prose, and broad source-material collages."
version: 1.0.0
author: Vibio + Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [vibio, technical-marketing, content, copywriting, b2b]
    related_skills: [vibio-douyin-video-timeline]
---

# Vibio Technical Marketing Content

## Overview

Use this skill to produce Vibio 技术性营销内容.

Technical marketing means: real technical work, project observation, implementation detail, delivery standard, SEO/website acceptance issue, or code-level judgment becomes the content body. The marketing effect comes from the reader feeling “this person has actually done the work,” not from sales language.

The current main direction is technical marketing. Do not default to generic planning, material sorting, platform theory, or broad strategy unless explicitly asked.

## When to Use

Use when the user asks for:

- 技术性营销内容;
- Vibio 建站/SEO内容;
- articles, short-video scripts, Xiaohongshu/WeChat/Zhihu posts;
- content based on 技术判断清单, 技术原料地图, 内容范例, 建站项目规格书, 独立站验收清单, SEO principles, stack adapters, project metrics, or implementation notes.

Do not use for:

- pure technical tutorials;
- company propaganda;
- generic social-media theory;
- broad strategy planning;
- checklist documents unless the user explicitly asks for a checklist.

## The Only Real Standard

A piece passes only if it reads like:

> Someone who just finished doing external-trade website work came back and casually told you what they found.

It must not read like:

- an operation manual;
- a tutorial;
- a checklist;
- a sales pitch;
- a teacher explaining a lesson;
- an AI combining several source files into an article.

Target body feeling:

```text
我给一个机械厂测网站，PageSpeed 23 分。老板想换服务器，我说先别花钱……
```

## Hard Acceptance Conditions

Treat these as hard conditions, not suggestions.

1. Open with a concrete scene someone encountered, not a general viewpoint.
   - Good: “上个月一个机械配件厂，老板说网站慢，问我要不要换服务器。”
   - Bad: “网站速度对外贸独立站很重要。”

2. Use first-person narration throughout.
   - Use “我”.
   - Do not use “你”, “您”, or “大家” in the main content.

3. Embed real data inside the story if data is available.
   - Good: “PageSpeed 移动端 23 分，LCP 4.1 秒。”
   - Bad: “优化效果：PageSpeed 23→89，LCP 4.1→1.2。”

4. End on a technical judgment.
   - Good: “所以外贸站速度优化，第一步不是升服务器，是查首屏 JS。”
   - Bad: “希望以上对您有帮助。” / “欢迎咨询。” / “建议你……”

5. Keep paragraphs short.
   - No paragraph longer than 3 sentences.

6. Do not use visible section headings such as “步骤”, “方法”, “技巧”, “要点”, “总结”, or “建议”.

7. Do not output visible outlines, numbered methods, or bullet-list bodies unless the user explicitly asks for checklist format.

## Source Material Rules

Use only user-provided or current-folder materials, such as:

- 技术判断清单;
- 技术原料地图;
- 内容范例;
- 建站项目规格书;
- 独立站验收清单;
- SEO principles / Google docs / stack adapters;
- real project notes, metrics, cases, implementation records.

Do not add external facts, old positioning, platform theory, unprovided cases, unprovided metrics, or unprovided claims.

## Topic Selection

Pick one narrow technical observation only.

Good topics:

- “源码给了，但没有 README，等于没交付。”
- “网站慢不一定是服务器问题，可能是首屏 JS 在拖 LCP。”
- “响应式不是一句承诺，是三端真机逐页测试。”
- “SEO 不是上线后补的，是从代码结构里写进去的。”
- “多语言不是翻译完上线，是 hreflang 关系完整。”

Bad topics:

- “外贸独立站交付标准大全”
- “源码、服务器、数据库、部署、账号为什么都重要”
- “如何判断一家建站公司靠不靠谱”
- “外贸网站从开发到交付的完整流程”

If the source material contains many checklist items, extract one small conflict and write only that.

## Hidden Internal Shape

Use this only internally. Do not expose it in the final text.

```text
concrete work scene
→ what looked like the problem
→ what was actually the technical variable
→ what changed or what the observation revealed
→ sharp technical judgment
```

If there is no real case or metric in the source material, do not invent one. Write a smaller observation from available material or mark that a real case/metric is needed.

## Voice Rules

Preferred patterns:

- “我给外贸站做优化时发现一个规律……”
- “我看交付清单时，最容易被忽略的是……”
- “我遇到过一种交付，看起来源码给了，实际没人接得住……”
- “我后来才发现，真正卡住的不是页面，是……”

Avoid:

- “你应该……”
- “你需要……”
- “您的网站……”
- “大家要注意……”
- “我们可以帮你……”
- “以下是……”
- “第一步、第二步、第三步……”

## Technical Depth Rule

Technical depth should appear through the story and judgment, not through a list of standards.

A draft is thick enough when:

- the technical point is narrow but explained clearly;
- the surface problem and real variable are connected;
- the reader can feel why this mattered in real work;
- the judgment could only come from someone who has looked at actual websites, code, SEO, delivery, or acceptance work;
- the article does not try to cover all related standards.

A draft is too thin when:

- it states a conclusion without a scene;
- it has a scene but no technical variable;
- it has technical terms but no lived observation;
- it sounds correct but generic;
- it could be used by any generic 建站公司 after changing the name.

## Output Behavior Forbidden Checklist

Before outputting any technical marketing content, run this internally. If any item is hit, reject the draft and rewrite it.

- Main content contains numbered lists such as “1. 2. 3.” or dense bullet-list blocks.
- Any paragraph heading uses “步骤”, “方法”, “技巧”, “要点”, or “建议”.
- “我” appears fewer than 3 times in the main content.
- The final sentence does not land as a judgment.
- The first paragraph feels like a tutorial opening instead of an article/story opening.

Do not show this checklist in final content unless the user explicitly asks for self-check output.

## What Not to Optimize For

Do not optimize for these unless the user asks:

- pretty formatting;
- word count;
- complete structure;
- covering every technical point;
- balanced explanation of all sides.

Care about only one thing first:

> Does this read like a real person doing external-trade website work came back and told you what they saw?

## Output Format

When producing one technical marketing piece, output Markdown:

```markdown
# 标题

正文
```

Do not append a visible self-check unless the user asks for one. Run the acceptance check internally.

## Common Pitfalls

1. **Topic bloat.** The model turns one technical judgment into a whole delivery-system article. Fix by narrowing to one variable.
2. **Checklist leakage.** The source is a spec/checklist, and the output repeats it. Fix by extracting one hidden conflict.
3. **Tutorial voice.** The model writes “you should.” Fix by returning to first-person observation.
4. **Fake case.** The model invents a client, metric, or timeline. Fix by either using provided data or writing a smaller observation.
5. **CTA ending.** The model ends with “欢迎咨询.” Fix by ending with a technical judgment.

## Verification Checklist

- [ ] Opening is a concrete work scene, not a viewpoint.
- [ ] “我” appears at least 3 times.
- [ ] No “你/您/大家” in the main content.
- [ ] No numbered-list or dense bullet-list body.
- [ ] No headings named “步骤/方法/技巧/要点/建议”.
- [ ] Any data is embedded in the story.
- [ ] Topic is one narrow technical judgment.
- [ ] No fabricated case, metric, or result.
- [ ] Ending lands on a technical judgment.
- [ ] Text feels like a person back from project work, not AI prose.

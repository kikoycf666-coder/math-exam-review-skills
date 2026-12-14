<p align="right">
  <a href="README.md"><img src="assets/language-en.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh-active.svg" alt="简体中文" height="28"></a>
</p>

# Math Exam Review Skills

把自己的数学课程资料和错题转成有重点的考前复习。主 Skill [`math-exam-review`](skills/math-exam-review/SKILL.md) 根据已确认的考试范围、学生的解题过程和反馈，整理复习地图、找出第一处错误，并训练识别变形题。可选的 [`lecture-tutor`](skills/lecture-tutor/SKILL.md) 则按照上传笔记的原有顺序，逐节解释推导。

本仓库只包含可复用的方法和**完全虚构的示例**，不包含课程讲义、试卷扫描、学生作答或私人学习记录。安装 Skill 不会自动读取电脑文件，也不会把资料上传到 GitHub。

## 两个独立的 Skill

| 模块 | 适用场景 | 主要产出 |
| --- | --- | --- |
| [`math-exam-review`](skills/math-exam-review/SKILL.md) | 准备考试，手头有考试范围、笔记、练习题或批改过的作业 | 有来源依据的复习地图、错题诊断、针对性变形题、模拟考试或短时冲刺 |
| [`lecture-tutor`](skills/lecture-tutor/SKILL.md) | 想弄懂某页课堂笔记或某段推导 | 保持原有顺序和符号的逐节讲解 |

只安装 Review 也能使用完整的考试复习流程；需要长期伴读笔记时再安装 Tutor。两者都强调忠于资料、沿用有效的符号和方法，但 Review 根据**掌握程度与考试证据**决定下一步练什么，Tutor 根据**讲义顺序**决定下一步讲什么。它们之间没有安装依赖。

## 安装与使用

在支持 Codex 风格 Skill 的环境中，把 `skills/math-exam-review/` 或 `skills/lecture-tutor/` 分别复制到自己的 Skill 目录，保留各自文件夹中的 `SKILL.md`。其他 AI 工具的安装方式可能不同；如果不支持 Skill 文件夹，也可以在私人会话中提供相应的 `SKILL.md` 作为指令。考试复习请优先使用 Review。

接着把自己的材料**私下提供给 AI 工具**，不要提交到本仓库。最有帮助的是明确的考试范围、相关笔记页、作业或练习题、自己的解题过程，以及老师或助教的反馈。你也可以参考 [`examples/course-config.example.yaml`](examples/course-config.example.yaml) 建立一份本地课程配置。配置是可选的偏好和资料索引，不能取代原始笔记；含真实信息的配置不要提交到公开仓库。

示例请求：“用 math-exam-review 根据这些笔记和 quiz 批改整理考试范围，分清已确认与推测的内容，找出最该补的三个漏洞。这份模拟卷先保留，等我说开始再用。”也可以说：“逐行检查我的解法，找出第一处错误，再给一道变形题和完整答案。”[虚构示范会话](examples/sample-review.md)展示了预期效果。

要伴读讲义，可以说：“用 lecture-tutor 讲第 4 页，沿用老师的符号，解释每步推导，讲完这一节就停。”未安装 Tutor 时，Review 仍可解释一道题里的局部步骤，但不会自动进入长期逐页讲课模式。

## 设计与边界

Skill 会区分来源中明确写出的事实、依据材料作出的推测，以及新编的练习题；遇到看不清的手写内容会指出不确定处，并在判断学生算错之前核对等价解法。它不会保证某个知识点一定出现在考试中。要对具体页或题目作来源判断，AI 工具必须能实际访问那份资料。

这两个模块由本地可访问的 review 与 tutor 原型整理而成。原型中的课程专属地图、个人符号偏好和课程题目都没有进入公开包。Tutor 保持独立，是因为逐页教学与按考试证据安排练习是不同的工作流程。

在 fork、提交 issue、发起 PR 或发布资料前，请阅读[隐私与发布指南](docs/PRIVACY.md)。

## 许可证

项目原创指令和合成示例采用 [MIT License](LICENSE)；这不代表任何第三方讲义、作业或试卷可以随之公开。

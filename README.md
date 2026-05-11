# Job Hunter — AI-Powered Career Assistant

[English](#english) | [中文](#中文)

---

## English

A Claude Code skill that helps you land jobs. Give it a job description, and it analyzes the role, matches your experience, and generates tailored application materials — self-introductions, cover letters, interview prep, and more.

**Built by an actual job seeker, for job seekers.**

### What It Does

| Feature | Description |
|---------|-------------|
| JD Analysis | Parses any job description (text, screenshot, or URL) and extracts what the role REALLY needs |
| Experience Matching | Maps your profile against every JD requirement with match strength ratings |
| Self-Introduction | Generates a spoken-ready intro tailored to the role (Chinese + English) |
| Cover Letter | Writes a tailored cover letter that complements your resume |
| Resume Tuning | Suggests which experiences to highlight and which keywords to add |
| Interview Prep | Predicts tough questions and prepares response strategies |
| Job Tracker | Logs every application — company, role, date, status |

### Quick Start

```bash
# 1. Clone
git clone https://github.com/aojiarui0714-code/job-hunter.git ~/.claude/skills/job-hunter

# 2. Set up your profile
cp ~/.claude/skills/job-hunter/templates/profile-template.md ~/.claude/skills/job-hunter/data/profile.md
cp ~/.claude/skills/job-hunter/templates/preferences-template.json ~/.claude/skills/job-hunter/config/preferences.json
```

Then edit `data/profile.md` and `config/preferences.json` with your own information.

### How To Use

In Claude Code, just share a job description any way you like:

- Paste the JD text directly
- Share a screenshot
- Send a link to the job posting

The skill triggers automatically. You'll get a full analysis, experience match matrix, and ready-to-use materials.

### File Structure

```
job-hunter/
├── SKILL.md                    # Skill definition (AI reads this)
├── README.md                   # You are here
├── .gitignore                  # Keeps your personal data local
├── data/
│   └── profile.md              # YOUR PROFILE (you fill this in)
├── config/
│   └── preferences.json        # YOUR PREFERENCES (you fill this in)
├── prompts/                    # AI instruction templates
│   ├── analyze-jd.md
│   ├── match-experience.md
│   ├── generate-intro.md
│   ├── generate-cover-letter.md
│   └── predict-questions.md
├── jobs/
│   └── _tracker.md             # Application tracker
├── output/                     # Generated materials
└── templates/                   # Blank templates for new users
    ├── profile-template.md
    └── preferences-template.json
```

### No API Keys. No Dependencies. No Code.

Just fill in your profile, share a JD, and Claude does the rest.

### License

MIT

---

## 中文

一个 Claude Code Skill，帮你找工作。给它一份 JD，它会分析岗位要求、匹配你的经历、生成量身定制的求职材料——自我介绍、求职信、面试准备，一步到位。

**由真正的求职者打造，为求职者服务。**

### 功能

| 功能 | 说明 |
|------|------|
| JD 分析 | 解析任何形式的 JD（文本/截图/链接），提炼岗位真正需要的能力 |
| 经历匹配 | 将你的档案与 JD 每条要求逐一匹配，标注匹配强度 |
| 自我介绍 | 针对岗位生成中英文口语自我介绍，拿来就能说 |
| 求职信 | 生成量身定制的 Cover Letter，补充而非重复简历 |
| 简历优化 | 建议优先展示哪些经历、添加哪些关键词 |
| 面试准备 | 预测可能被问到的刁钻问题，并提供回答策略 |
| 岗位追踪 | 记录每次投递：公司、岗位、日期、进度 |

### 快速开始

```bash
# 1. 克隆
git clone https://github.com/aojiarui0714-code/job-hunter.git ~/.claude/skills/job-hunter

# 2. 设置你的档案
cp ~/.claude/skills/job-hunter/templates/profile-template.md ~/.claude/skills/job-hunter/data/profile.md
cp ~/.claude/skills/job-hunter/templates/preferences-template.json ~/.claude/skills/job-hunter/config/preferences.json
```

然后编辑 `data/profile.md` 和 `config/preferences.json`，替换成你自己的信息。

### 怎么用

在 Claude Code 中，用任意方式分享 JD 即可：

- 直接粘贴 JD 文本
- 分享截图
- 发送岗位链接

Skill 会自动触发，一次性输出岗位分析、经历匹配表和即用材料。

### 文件结构

```
job-hunter/
├── SKILL.md                    # Skill 定义（AI 读这个）
├── data/profile.md             # 你的个人档案（你需要填写）
├── config/preferences.json     # 你的偏好设置（你需要填写）
├── prompts/                    # AI 提示词模板
├── jobs/_tracker.md            # 投递记录
├── output/                     # 生成的文件
└── templates/                  # 给新用户的空白模板
```

### 没有 API Key。没有依赖。不需要写代码。

填好档案，发一份 JD，剩下的交给 Claude。

### 许可

MIT

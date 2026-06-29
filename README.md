# 小红书收藏整理 Codex Skill

`xhs-favorites-organizer` 是一个 Codex skill，用来通过 Playwright 浏览器自动化整理小红书收藏，把收藏笔记分类并归入不同专辑。

## 功能

- 读取小红书网页端可访问的收藏列表
- 生成或执行分类方案
- 创建缺失专辑
- 批量移动收藏笔记到目标专辑
- 处理旧专辑中的笔记迁移
- 保存进度，支持中断后续跑
- 生成最终核对报告

## 安装

把仓库中的 `xhs-favorites-organizer` 文件夹复制到 Codex 的 skills 目录。

Windows:

```powershell
%USERPROFILE%\.codex\skills\xhs-favorites-organizer
```

macOS / Linux:

```bash
~/.codex/skills/xhs-favorites-organizer
```

然后重新打开 Codex 或开启一个新对话。

## 使用

在 Codex 中输入：

```text
用 $xhs-favorites-organizer 整理我的小红书收藏
```

也可以指定专辑：

```text
用 $xhs-favorites-organizer 把我的小红书收藏按这些专辑整理：旅行、AI效率、职场、装修、美食、购物、学习、健康、生活杂项。先生成分类方案给我确认，再移动。
```

## 前置条件

- 使用者需要能正常登录小红书网页版。
- Codex 需要能使用 Playwright。
- 第一次使用时，如果 Playwright 没装，让 Codex 帮你安装。

## 安全说明

- 本仓库不包含任何账号、cookie、收藏数据或浏览器登录资料。
- skill 默认不会删除专辑、不会取消收藏、不会修改已有专辑隐私。
- 新建专辑默认私密。
- 使用者应自行遵守小红书平台规则。

## 文件结构

```text
xhs-favorites-organizer/
  SKILL.md
  agents/openai.yaml
  scripts/xhs_favorites_tool.mjs
  references/data-format.md
  references/xhs-flow-notes.md
```

## 高级用法

读取收藏：

```bash
node <skill-dir>/scripts/xhs_favorites_tool.mjs collect \
  --profile-dir=work/xhs-edge-profile \
  --profile-url=https://www.xiaohongshu.com/user/profile/<userId>?tab=fav&subTab=note \
  --expected-count=<小红书显示收藏数> \
  --output=work/xhs_all_favorites_list.json
```

执行整理：

```bash
node <skill-dir>/scripts/xhs_favorites_tool.mjs organize \
  --profile-dir=work/xhs-edge-profile \
  --user-id=<userId> \
  --classification=work/xhs_album_classification.json \
  --progress=work/xhs_organize_progress.json \
  --report=outputs/xhs_favorites_organization_report.md \
  --privacy=1 \
  --delay=350
```

如果需要把旧专辑里的笔记迁移到新专辑：

```bash
--fix-from-existing=MBA,工作技巧
```

## License

建议发布者根据自己的意愿选择 License。若希望他人自由使用和修改，可以添加 MIT License。

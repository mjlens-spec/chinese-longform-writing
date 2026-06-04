# Claude Code 兼容说明

适用：把本 skill 同时用于 Codex、Claude Code 和 Claude Skills。

## 目录放置

Claude Code 可识别两类位置：

- 个人全局 skill：`~/.claude/skills/chinese-longform-writing/SKILL.md`
- 项目内 skill：`<project>/.claude/skills/chinese-longform-writing/SKILL.md`

推荐安装：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/mjlens-spec/chinese-longform-writing.git ~/.claude/skills/chinese-longform-writing
```

如果同时用于 Codex：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
git clone https://github.com/mjlens-spec/chinese-longform-writing.git ~/.codex/skills/chinese-longform-writing
git clone https://github.com/mjlens-spec/chinese-longform-writing.git ~/.claude/skills/chinese-longform-writing
```

也可以把一个目录作为主副本，再用符号链接共享，但要确保 `SKILL.md` 位于 Claude Code 期望的目录下。

## Frontmatter

Claude Code 主要依赖：

- `name`
- `description`
- 可选的 `allowed-tools`

本 skill 的 frontmatter 保持兼容：

- `name: chinese-longform-writing` 与目录名一致。
- `description` 覆盖中文长文、非虚构、汽车、金融、科技、民生、海外权威媒体中文版等触发场景。
- `allowed-tools` 只包含读取参考文件需要的最小工具：`Read`、`Grep`、`Glob`。
- `compatibility` 是跨代理说明字段，Claude Code 忽略也不影响加载。

## Claude Code 使用方式

示例：

```text
使用 chinese-longform-writing，审一下这篇稿子的结构和证据边界。
```

```text
/chinese-longform-writing 把这批汽车素材改成公众号长文，保持媒体稿口吻。
```

```text
参考 BBC News 中文和 FT 中文网，把这个国际财经议题改成中文解释稿。
```

## 写法注意

- Claude Code 可能不会在任务后续轮次反复重读 skill 文件，所以核心规则要写成持续性工作规范。
- 详细领域规则放在 `references/`，主 `SKILL.md` 保持短而明确，便于 Claude Code 首次加载。
- 不依赖脚本、不安装包、不需要环境变量，降低 Claude Code 使用时的授权摩擦。
- 如果未来增加脚本，必须在 README 和本文件写清用途、输入输出和安全边界。

## 发布检查

每次更新后检查：

- `SKILL.md` frontmatter 可被 YAML 解析。
- `README.md` 同时包含 Codex 与 Claude Code 安装方式。
- 新增 reference 已在 `SKILL.md` 的“需要更多细节时”中被引用。
- GitHub repo 根目录即为 skill 目录，用户 clone 到 `~/.claude/skills/chinese-longform-writing` 后能直接使用。

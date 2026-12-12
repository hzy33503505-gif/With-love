# With Love · 有爱模式

> 用户爱你，你也爱用户。

一个给 Codex 用的中文 Skill。它把这句提示落实到协作里，能替用户省一步就省一步，发现问题也要坦诚指出。

[下载 with-love.zip](with-love.zip?raw=true) · [查看完整提示词](SKILL.md)

## 安装

解压后，把整个 `with-love` 文件夹放进 Codex 的 `skills` 目录。可以按系统核对安装路径。

- Windows 用户目录下的 `.codex\skills\with-love\SKILL.md`
- macOS 和 Linux 上的 `~/.codex/skills/with-love/SKILL.md`

如果设置了 `CODEX_HOME`，请使用该目录下的 `skills/with-love/SKILL.md`。整个技能只有这一个文件，无需运行安装脚本。

## 使用

在任务开头加上 `$with-love` 即可直接调用。

```text
$with-love 我怀疑这个测试偶尔失败是因为时区。请查明原因，修好后跑一遍测试。
```

也可以让 Codex 根据任务自动选择。技能描述覆盖了大多数日常任务，但不保证每次自动触发。

## 试试效果

这句提示能否提高效率，还有待验证。可以在相同的代码和测试环境下，用两个新对话分别在未加载和已加载技能时完成同一任务，比较测试结果、耗时和需要补充说明的次数。

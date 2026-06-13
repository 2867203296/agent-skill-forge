# 🔧 Agent Skill Forge

> 融合 GitHub 今日三大热门：趋势发现 + Luban 评分 + Qiaomu 目标生成

单文件 Web 应用，零依赖，浏览器打开即用。

## 三个模块

| 模块 | 灵感来源 | 功能 |
|---|---|---|
| 🔥 **趋势发现** | ponytail | 实时拉取 GitHub 近 48 小时热门项目，按 AI/Web/安全分类，自动生成趋势洞察 |
| 🛠️ **Luban 评分** | luban-skill | 验料·过尺，自动评估 Skill 的结构完整度、触发清晰度、可验证性，给打磨建议 |
| 🎯 **Qiaomu 目标** | qiaomu-goal | 一句话需求 → 带验证/约束/边界/迭代/暂停条件的完整 `/goal` 命令 |

## 使用

```bash
python3 -m http.server 8765
# 打开 http://localhost:8765
```

或直接双击 `index.html` 在浏览器中打开（GitHub API 需要网络连接）。

## 技术

- 单文件 HTML，零 npm 零框架零构建
- CSS Grid + Custom Properties 暗色主题
- Fetch API 直连 GitHub API
- 遵循 [ponytail-ladder](https://github.com/DietrichGebert/ponytail) 哲学：能不写的代码就不写

## 灵感

本周 GitHub 热门趋势 — AI Agent 技能工程霸榜：

- [ponytail](https://github.com/DietrichGebert/ponytail) — 让 Agent 像最懒的高级工程师一样写代码（减少 80-94% 代码量）
- [architect-loop](https://github.com/DanMcInerney/architect-loop) — Claude 规划 + GPT 执行，gates 先行评审
- [luban-skill](https://github.com/LearnPrompt/luban-skill) — 鲁班 Skill 打磨工坊：验料·访行·过尺·慢刨·回炉
- [qiaomu-goal](https://github.com/joeseesun/qiaomu-goal-meta-skill) — 模糊需求 → 可执行目标命令

## License

MIT

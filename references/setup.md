# Serenity Scanner 环境配置

> 确保 web_search 功能可用，否则评分依赖模型训练知识（不包含最新估值数据）

## 必要前提

### Firecrawl（Web 搜索）

该 Skill 的 Serenity 评分需要搜索实时数据（市场份额、估值分位、历史涨幅等）。
搜索不可用时，评分中的"低位冷门"判断无法实时验证。

**安装**：
```bash
npx -y firecrawl-cli@latest init --all -k fc-xxx
npx -y firecrawl-cli@latest make default
```

**配置到 Hermes**：
在 `~/.hermes/.env` 中添加：
```bash
FIRECRAWL_API_KEY=fc-xxx
```

⚠️ 修改 `.env` 后需要**重启 Hermes 会话**才能生效。当前会话中搜索不可用时，可改用终端：
```bash
npx -y firecrawl-cli@latest search "关键词" --limit 5
```

### 依赖的 wiki 页面

- `~/wiki/strategies/产业链瓶颈选股理论.md` — Serenity 四标准完整定义
- `~/wiki/entities/quant-prompts.md` — CO-STAR 模板

## 回退方案

当 Firecrawl 搜索不可用时：

1. Serenity 评分仍可使用，但"低位冷门"的判断依赖模型训练知识
2. 所有 [数据不足] 的标记是诚实的——不要编造数据代替搜索
3. 建议用户在搜索恢复后重新分析以获取更准确的评分

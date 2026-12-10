# 购物省钱宝 · PriceCompare

京东 / 淘宝 / 拼多多三平台商品比价、优惠券查询、分享口令解析与优惠链接转换的 AI Agent Skill。

一句话：帮用户找到同一件商品在三个平台里最便宜的买法。

## 功能

- **多平台比价**：一个关键词，同时查京东 / 淘宝 / 拼多多
- **优惠券查询**：搜索结果附带可用的优惠信息
- **口令解析**：粘贴电商分享口令或短链，自动解析出商品
- **链接转换**：把商品链接转成省钱购买链接
- **平台名智能识别**：支持中文名（京东/淘宝/拼多多）、别名（JD/TB/pdd/tmall）、自动识别链接域名

## 安装

```bash
# Claude Code / Cursor / Copilot / Codex 等（自动检测本地 Agent）
npx skills add zhangjiun1/pricecompare-skill

# 只安装这一个 skill
npx skills add zhangjiun1/pricecompare-skill --skill pricecompare

# OpenClaw / ClawHub 生态
clawhub install pricecompare
```

也可用 SkillsMP 安装：

```bash
npx skillsmp install pricecompare
```

## 使用示例

触发词（对 Agent 说）：

- 「帮我查 XX 的价格」
- 「XX 在哪买最便宜」
- 「这个口令帮我看看」
- 「这个链接有优惠吗」
- 「哪个平台买 XX 最省钱」

## 支持的 Agent

Claude Code、Cursor、GitHub Copilot、Codex、Cline、Windsurf、Gemini CLI、Zed、VS Code、OpenClaw、WorkBuddy 等所有兼容 Agent Skills 标准的工具。

## 隐私与依赖

- 本 Skill 通过 HTTPS 将查询关键词 / 链接发送至其自有服务端 `op.squirrel2.cn` 处理，数据仅用于本次查询。
- 不含任何本地敏感信息读取、文件写入或破坏性操作。
- 无需 API Key，开箱即用。

## 版本

遵循语义化版本。当前版本见 [`skills/pricecompare/SKILL.md`](skills/pricecompare/SKILL.md) 的 `version` 字段。

## License

MIT

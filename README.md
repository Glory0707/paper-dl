# paper-dl

一个给 AI agent 用的**批量下载文献 PDF** 技能（Skill）：只负责下载，不做检索。

当检索和筛选已经完成、手里有确定的待下载清单（DOI 或链接，一行一篇）时，让 agent 用 Playwright MCP 逐篇打开出版社页面，找到正文 PDF 入口并把文件取回本地；能直接下的才下，遇到人机验证、打不开、很慢、没有入口或跨域取不到的，直接放弃，最后把放弃的链接一次性批量打开交给你手动下载。

## 它解决什么问题

- 逐篇处理 ACS / RSC / Elsevier / Wiley / Nature / Springer / T&F / SAGE / IOP / PMC / arXiv 等不同出版社的 PDF 入口差异。
- 用浏览器上下文 `fetch` 取 PDF，绕过一部分直接下载的跨域/鉴权问题。
- 明确划定"放弃线"：验证码、登录墙、超时、CORS，不硬绕、不反复刷新。
- 出口 IP 不对（连续多篇不同出版社都只给购买入口、PDF 一律 403）时立即停下，提示检查 Clash / 校园网，而不是自己改代理。

## 依赖

- 支持 Skills 的 agent 环境（Claude Code、ZCode 等）。
- **Playwright MCP**：提供 `browser_navigate`、`browser_find`、`browser_evaluate`、`browser_tabs` 等工具。技能启动时会先探测一次；如果没装，agent 会自己安装（`claude mcp add playwright -- npx @playwright/mcp@latest`）后继续。
- 本地 Python + PyMuPDF（可选，用于读 PDF 文字核对 DOI）。

## 安装

把 `SKILL.md` 放进 agent 的 skills 目录，例如：

```bash
# 用户级（所有项目可用）
mkdir -p ~/.agents/skills/paper-dl
cp SKILL.md ~/.agents/skills/paper-dl/
```

Windows 下对应 `C:\Users\<你>\.agents\skills\paper-dl\SKILL.md`。

## 使用

在对话里给出确定的清单即可触发，例如：

```
把这些论文的 PDF 下下来：
10.1021/acs.analchem.4c00180
10.1038/s41586-022-04615-2
...
```

触发词：下载文献、批量下载 PDF、把这些论文下下来、download these papers / PDFs。

## 设计原则

- **只下载**：不检索、不补找、不判断相关性，清单之外的不加。
- **不碰网络设置**：不检测、不改系统代理或 hosts，网络由用户自己准备。
- **快速放弃**：单篇 30–60 秒没到正文就放弃，不跟验证码和登录墙纠缠。
- **有据可查**：放弃的每条都记录链接和一句话原因，最后汇总。

## License

未指定。如需开源授权，请自行添加 LICENSE 文件。

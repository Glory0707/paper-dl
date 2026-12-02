---
name: paper-dl
description: >-
  批量下载文献 PDF（只负责下载，不做检索）。当检索/筛选已经完成、待下载清单（DOI 或链接）已经确定时使用：
  用浏览器 MCP（Playwright MCP）逐篇打开页面，找到正文 PDF 入口并把文件取回本地；能直接快速下载的才下，
  遇到人机验证、打不开、很慢、没有入口或跨域取不到的直接放弃，最后把放弃的链接一次性批量打开交给用户手动下载。
  下载过程中如果发现出口 IP 不对（多篇不同出版社都只给购买/登录入口、PDF 一律 403），立即停止并告知用户。
  触发词：下载文献、批量下载 PDF、把这些论文下下来、download these papers / PDFs。
---

# paper-dl：用浏览器 MCP 批量下载文献

## 什么时候用

- 检索、筛选、去重都做完了，手里有确定的待下载清单（DOI 列表或链接列表，一行一篇）。
- 只做下载：不检索、不补找、不判断相关性，清单之外的不要自己加。
- 网络环境（Clash、校园网）用户自己会准备好：**不要检测、不要碰 Clash、不要改系统代理或 hosts**。

## 开始前：确认 Playwright MCP 可用

动手前先探一下工具：调一次 `browser_tabs`（`action: "list"`），或 `browser_navigate` 打开 `about:blank`。

- 能正常返回 → 继续。
- 工具不存在、报 not found / 未连接 → **先自己把它装上，不要问用户、也不要改用别的浏览器工具硬下**：
  - Claude Code：运行 `claude mcp add playwright -- npx @playwright/mcp@latest`
  - 其他客户端：在 MCP 配置文件/设置里加一个 server，command 填 `npx`，args 填 `["@playwright/mcp@latest"]`
  - 装好后重连 MCP，再探一次；仍然不可用才停下来说明卡在哪。

## 单篇怎么下（Playwright MCP）

1. `browser_navigate` 打开。DOI 用 `https://doi.org/<doi>`，arXiv 用 `https://arxiv.org/abs/<id>`，PMC 用 `https://pmc.ncbi.nlm.nih.gov/articles/<PMCID>/`。
   出版社的“请稍候 / Checking your browser”页会自己过，等 5–10 秒再看，不要刷新硬刷。
2. `browser_find` 搜 `PDF`（或看 `browser_snapshot`），找正文入口：`Download PDF` / `PDF` / `View PDF`。
3. 拿 PDF 的真实地址：
   - 是链接或页面有 `meta[name=citation_pdf_url]`：直接用它的 URL；
   - 是 JS 按钮（ACS 就是 `PDF Link / Open PDF` 这种）：`browser_click` 点它，新标签会打开 PDF 地址，用 `browser_tabs` 看这个标签的 URL。
4. 回到**同域名的普通页面**（文章页即可），用 `browser_evaluate` 把 PDF 取成文件：

```js
async () => {
  const url = '把上一步的 PDF 地址填这里';
  const r = await fetch(url, { credentials: 'include' });
  const buf = await r.arrayBuffer();
  const head = new TextDecoder().decode(new Uint8Array(buf.slice(0, 8)));
  if (!head.startsWith('%PDF')) return { ok: false, status: r.status, ct: r.headers.get('content-type'), bytes: buf.byteLength };
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([buf], { type: 'application/pdf' }));
  a.download = '临时文件名.pdf';
  document.body.appendChild(a); a.click(); a.remove();
  return { ok: true, status: r.status, bytes: buf.byteLength };
}
```

   MCP 会接住这次下载，把文件存到工作区的 `.playwright-mcp\` 并回报 `Downloaded file ... to ...`。
   **只有看到这条回报才算拿到了文件**——点完 PDF 在浏览器里能看到 PDF，并不等于文件已下载。

5. 用 Bash 把文件移到目标目录并改名（按用户图书馆习惯，例如 `作者_年份_类型_简述.pdf`），核对一下：是 PDF、页数正常、正文第一页能找到目标 DOI（或标题）。不是这篇就换下一个入口重来。
6. 关掉这次多开的 PDF 标签（`browser_tabs` close），继续下一篇。同一出版社的连着做，别一次并发开一堆标签。

## 直接放弃（不要纠缠）

- 人机验证 / 验证码（`Verify you are human`、`Just a moment`、press-and-hold、reCAPTCHA/hCaptcha）：等 5–10 秒看它能不能自己过；过不去就放弃。不绕验证、不反复刷新。
- 页面打不开、一直转圈、重定向循环：单篇 30–60 秒还没到正文就放弃。
- 只有 `Get Access` / `Purchase` / `Sign in to access`，没有 PDF 入口：放弃。
- PDF 在跨域 CDN 上、`fetch` 被 CORS 挡住（RSC 常见）：放弃，不要换各种办法硬绕。
- `browser_evaluate` 超时（MCP 单次调用约 60 秒），或返回 ok 但一直没等到下载回报：放弃。

放弃的每条都记下：链接 + 一句话原因。

## 出口 IP 看起来不对：停下来告诉用户

不主动检测网络；但如果下载中出现下面这些迹象，基本就是出口 IP 不对（而不是学校没订）：

- 连着几篇、不同出版社都只显示购买/登录入口；
- 出版社页面直接提示访问受限/需要机构订阅，而之前同一出版社能下；
- 所有 PDF 一律 403，或所有页面都打不开（`ERR_PROXY_CONNECTION_FAILED` 之类，可能是系统代理还指着已经关掉的 Clash）。

→ **立即停止下载**，告诉用户：卡在第几篇、哪个出版社、页面显示什么，让用户确认 Clash/校园网；等用户说继续再接着下。不要自己去改网络设置。

## 结束

- 把放弃的链接**一次性批量打开**给用户手动下：在 MCP 浏览器里逐个 `browser_tabs` 新建，或用系统默认浏览器打开（Bash：`cmd /c start "" <url>`，每 1–2 秒一个，别一次开几十个）。打开后不要再替用户点。
- 给用户一段汇总：成功几篇（文件在哪）、放弃几篇（原因）、哪些链接已经打开等他手动下。

## 注意事项（都是踩过的坑）

- MCP 的下载落在**当前工作区的 `.playwright-mcp\`**，文件名里的点会变成 `-`；那是副本，移走后记得清理，别留几百 MB 垃圾。
- MCP 会自己开一个有头 Chrome 窗口（配置在 `%LOCALAPPDATA%\ms-playwright-mcp\mcp-chrome-*`，是它自己的持久配置，不是用户日常浏览器），别去关它。状态诡异（一直验证、页面错乱）时 `browser_close` 重开一次再试。
- 单次 MCP 工具调用约 60 秒超时：把“打开 / 找入口 / 取文件”拆成几次调用，别在一个调用里死等一篇。
- 一页里可能有好几个 PDF：正文、Supporting Information、Appendix、Graphical abstract、引用导出。优先正文的 `Download PDF` / `View PDF`，补充材料不要当正文存。
- 常见入口：ACS 是 JS 按钮；RSC 是 `Download PDF`（PDF 在跨域 CDN 上）；Elsevier 的 `View PDF` 会开阅读器页且常带验证；Wiley / Nature / Springer / Annual Reviews / T&F / SAGE / IOP 一般是 `/doi/pdf/...` 或页面上的 `Download PDF`；PMC 的 PDF 会先过一个小页面；arXiv 直接 `/pdf/<id>`。
- 别用 `mcp__node_repl__js` 或别的浏览器技能来替代 Playwright MCP，除非用户明确要求。
- 需要读 PDF 文字核对 DOI 时用 `D:\tools\envs\main\Scripts\python.exe -I` + `import pymupdf`（`fitz` 已弃用）。

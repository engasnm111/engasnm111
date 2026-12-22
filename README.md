<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 560px)" srcset="./assets/orbit-mobile-still.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/orbit-still.webp">
  <source media="(max-width: 560px)" srcset="./assets/orbit-mobile.webp">
  <img src="./assets/orbit.webp" width="100%" alt="Adisorn Nimprasert, Senior Full-Stack Engineer. A moon orbits a blue ringed planet.">
</picture>

I write [Windows software for factory floors](https://adisorn.vercel.app/#work). When a connection drops, operators need to know which steps finished and what's safe to retry. I want the same answers when an AI agent works on my code.

<img src="./assets/signal.svg" width="100%" alt="">

## Open source

**[lnwjud](https://github.com/engasnm111/lnwjud)** &nbsp; `Rust` `Tauri` `MCP`<br>
A local runtime and MCP gateway for AI agents. I store [task checkpoints](https://github.com/engasnm111/lnwjud/blob/main/docs/codebase/ARCHITECTURE.md#durable-goals) in SQLite so work can resume after a restart. Revision checks keep stale clients from overwriting newer progress.

**[lnwjud Watcher](https://github.com/engasnm111/lnwjud-watcher)** &nbsp; `React` `PWA`<br>
Watcher lets me check on agents from my phone. Its [read-only API](https://github.com/engasnm111/lnwjud-watcher/blob/main/docs/ARCHITECTURE.md#trust-boundary) shows blocked tasks and Git status without giving the phone shell access.

**[lnwdeck](https://github.com/engasnm111/lnwdeck)** &nbsp; `Rust` `TypeScript` `SQLite`<br>
This Windows app tracks token usage and costs from [local logs](https://github.com/engasnm111/lnwdeck/blob/main/docs/02_SYSTEM_ARCHITECTURE.md#local-incremental-collection). The dashboard shows remaining quota only when the provider reports it.

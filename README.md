# hey, i'm rishii

**B.Tech CSE · Rust & AI agents · Servo + kornia-rs contributor**

bouncing between browser internals in rust, verifiable ai agents, and duct-taping 3d web stuff together when deep learning math turns my brain into soup.

[portfolio](https://rishiicreates.vercel.app) &nbsp;·&nbsp; [x / twitter](https://x.com/rishiicreates) &nbsp;·&nbsp; [linkedin](https://www.linkedin.com/in/rishiicreates) &nbsp;·&nbsp; [discord](https://discord.gg/qcQqjVNty) &nbsp;·&nbsp; [email](mailto:rishiicreates@gmail.com)

---

### upstream open source

#### [servo](https://github.com/servo/servo) (12 merged PRs)
- **script & dom bindings** ([#50142](https://github.com/servo/servo/pull/50142), [#50115](https://github.com/servo/servo/pull/50115), [#49774](https://github.com/servo/servo/pull/49774), [#49637](https://github.com/servo/servo/pull/49637), [#49636](https://github.com/servo/servo/pull/49636), [#49635](https://github.com/servo/servo/pull/49635), [#49490](https://github.com/servo/servo/pull/49490), [#49409](https://github.com/servo/servo/pull/49409), [#49328](https://github.com/servo/servo/pull/49328)): migrated `HTMLIFrameElement` and `GamepadHapticActuator` to `safe_borrow_mut`, wired `UrlWithBlobClaim` tracking across `favicon.rs`, `navigator.rs`, `layout_image.rs`, and `ServiceWorkerGlobalScope`, and threaded `JSContext` through DOM layout queries.
- **layout & webgl** ([#50290](https://github.com/servo/servo/pull/50290), [#49632](https://github.com/servo/servo/pull/49632), [#49415](https://github.com/servo/servo/pull/49415)): clamped flex gap to zero on empty flex containers and lines, handled invalid enum queries in WebGL `getParameter` texture bindings, and cleaned up deprecated numeric primitives in layout tests.

#### other merged work
- **[kornia-rs](https://github.com/kornia/kornia-rs)** ([#1774](https://github.com/kornia/kornia-rs/pull/1774), [#1857](https://github.com/kornia/kornia-rs/pull/1857), [#1858](https://github.com/kornia/kornia-rs/pull/1858)): fixed SmolVlm/SmolVlm2 image preprocessing crashing on extreme aspect-ratio images — clamped resized dimensions to a 1px minimum and rejected empty images with a proper error instead of a tensor shape mismatch; made unsafe operations explicit with `SAFETY` comments in `kornia-3d`; added a SigLIP2 ONNX inference example, verified on a real model.
- **[mesa](https://github.com/mesa/mesa)** ([#3892](https://github.com/mesa/mesa/pull/3892), [#3889](https://github.com/mesa/mesa/pull/3889)): preserved integer `dtype` for `agent_id` in NumPy datasets and stopped `discrete_space` from flipping empty flags on rejected agent additions.
- **[pr-agent](https://github.com/The-PR-Agent/pr-agent)** ([#3860](https://github.com/The-PR-Agent/pr-agent/pull/3860), [#3807](https://github.com/The-PR-Agent/pr-agent/pull/3807)): sanitized echoed `/ask` answers against quick actions and capped and ordered sub-issue fetches per ticket.
- **[aossie](https://github.com/AOSSIE-Org)** ([OpenVerifiableLLM #197](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/197), [#195](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/195), [OrgExplorer #341](https://github.com/AOSSIE-Org/OrgExplorer/pull/341), [Gitcord #158](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/158)): non-Linux GPU closure test guards, safer Discord inactivity permission checks, and template fixes.
- **[sympy](https://github.com/sympy/sympy)** ([#30768](https://github.com/sympy/sympy/pull/30768)): ensured core `__floor__`, `__ceil__`, and `__trunc__` return `int`.

---

### things i'm building

#### [rawfy](https://github.com/rishiiicreates/rawfy)
universal web perception engine in rust for ai agents. converts any url or dom into structured web semantic markdown, json, and interactive element maps. indexed on the [xerj corpus hub](https://hub.xerj.org/contributors/rishiiicreates).

```bash
uvx --from git+https://github.com/rishiiicreates/rawfy.git#subdirectory=python rawfy https://example.com
```

#### [email-triage-env](https://github.com/rishiiicreates/email-triage-env)
openenv-compliant python benchmark environment for evaluating ai agents on multi-step inbox triage, spam/phishing classification, department routing, reply composition, and pii detection.

#### [context-grill (`cgrill`)](https://github.com/rishiiicreates/context-grill)
sub-5ms rust socratic ambiguity scanner, runtime state inspector, and line-drift patch guard cli and mcp tool for coding agents.

#### [shiro academic ai](https://github.com/rishiiicreates/shiro-academic-ai)
citation-backed rag and syllabus retrieval engine for coursework, lecture notes, and study workflows. live at [chiroshiro.vercel.app](https://chiroshiro.vercel.app).

#### notes & brain dumps
[book on llms](https://github.com/rishiiicreates/Rishii-s-Book-on-LLM) (systems engineering, math, information theory, tensor parallelism) &nbsp;·&nbsp; [book of dsa](https://github.com/rishiiicreates/Rishii-s-Book-of-DSA) (algorithms and data structures notes)

---

### stack

- **systems & browsers**: rust, c++, linux, browser internals, webassembly
- **ai & agents**: verifiable llm systems, mcp tooling, openenv evals, rag, pytorch
- **web & 3d**: typescript, react, next.js, three.js (webgpu / tsl), rapier3d, tailwind css

if you dig into the older repos, please close your eyes and pretend nothing happened. i was just aggressively mashing buttons (._.)

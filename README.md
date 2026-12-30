<div align="center">

<img src="docs/assets/rea-logo.png" alt="REA: Reverse Engineer Anything logo" width="200">

# REA: Reverse Engineer Anything

**See a feature you like. Understand how it works, down to the binary level.**

Ask your coding agent about an app, a game or a website. REA lets it look inside,<br />
explain how a feature works, show the evidence, and build a version for your project.

[![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=flat-square&logo=github)](https://github.com/morluto/rea/stargazers)
[![Monthly npm downloads](https://img.shields.io/npm/dm/rea-agents?style=flat-square&label=npm%20downloads)](https://www.npmjs.com/package/rea-agents)
[![MIT license](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](LICENSE)
[![skills.sh](https://skills.sh/b/morluto/rea?style=flat-square)](https://skills.sh/morluto/rea/reverse-engineer-anything)

<sub>**English** · [简体中文](docs/readme/README_zh.md) · [繁體中文](docs/readme/README_zh-TW.md) · [日本語](docs/readme/README_ja.md) · [한국어](docs/readme/README_ko.md) · [Türkçe](docs/readme/README_tr.md) · [Русский](docs/readme/README_ru.md) · [Tiếng Việt](docs/readme/README_vi.md) · [ไทย](docs/readme/README_th.md) · [Deutsch](docs/readme/README_de.md) · [Español](docs/readme/README_es.md) · [Français](docs/readme/README_fr.md) · [Українська](docs/readme/README_uk.md) · [Polski](docs/readme/README_pl.md) · [Português (Brasil)](docs/readme/README_pt-BR.md) · [العربية](docs/readme/README_ar.md) · [فارسی](docs/readme/README_fa.md) · [Bahasa Indonesia](docs/readme/README_id.md) · [Italiano](docs/readme/README_it.md) · [Ελληνικά](docs/readme/README_el.md) · [മലയാളം](docs/readme/README_ml.md) · [Roman Urdu](docs/readme/README_ur-Latn.md) · [Română](docs/readme/README_ro.md) · [Български](docs/readme/README_bg.md) · [हिन्दी](docs/readme/README_hi.md) · [Nederlands](docs/readme/README_nl.md) · [বাংলা](docs/readme/README_bn.md)</sub>

<a href="https://rea.tools/get-started/"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="https://discord.gg/GkcryMnJDM"><img alt="Join us on Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a> <a href="https://x.com/intent/follow?screen_name=reatools"><img alt="Follow REA on X" src="https://img.shields.io/badge/Follow%20us%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white" height="40"></a>

<br />

<img src="docs/assets/readme/hero.jpg" alt="Your coding agent asks REA what /usr/bin/true does. REA opens it in Hopper, finds the entry point at 0x100000368, and shows the two instructions: mov w0, #0x0 and ret. The program reports success and exits." width="1000" />

<sub>REA opening a real program in Hopper for an agent. The answer comes with the instructions behind it.</sub>

</div>

## What REA does

REA lets your coding agent inspect software locally when you have the built
artifact or a recording. It returns evidence such as functions, module
relationships, or network requests, along with the limits of what it examined.
Use it through MCP or run an individual analysis from your terminal.

## Get started

**[Follow the setup guide at rea.tools](https://rea.tools/get-started/)**. It
walks through each step for your computer and agent, and gives you a prompt
you can paste so your agent sets REA up for you.

Never used an AI agent? Start with the
[beginner's guide](https://rea.tools/guides/new-to-ai-agents/). New to the
term? Read [what reverse engineering is](https://rea.tools/guides/what-is-reverse-engineering/).

With [Node.js](https://rea.tools/get-started/#install-node) installed, run this
from a trusted folder outside the project you plan to analyze:

```bash
npx rea-agents setup
```

Choose your agent, approve the setup plan, then restart your agent. Setup
backs up your existing configuration first. Native analysis can use Hopper,
Ghidra, IDA or Kuna if you have one; setup can install Hopper for you after
asking. Then try [your first investigation](https://rea.tools/first-investigation/).

To update later, run `npx rea-agents@latest setup` again, or ask your agent to
update REA. Get REA only from this repository, [rea.tools](https://rea.tools/)
or the [rea-agents npm package](https://www.npmjs.com/package/rea-agents).

Setup works with the [supported agents](docs/getting-started/installation.md#supported-agents);
other agents that support local MCP servers can use
[manual registration](docs/getting-started/installation.md#mcp-registry). The
[installation guide](docs/getting-started/installation.md) also covers NixOS,
updates and troubleshooting. The Nix package includes Node.js.

## Showcases

Each example starts with one question to an agent. Read the case study to see
the evidence REA returned and how the result was checked.

### Dinosaur game: change how fast it runs

<a href="https://rea.tools/examples/dino-lab/"><img src="docs/assets/readme/dino.jpg" alt="The rebuilt dinosaur game mid-jump with a speed slider, next to the agent's answer: the speed starts at 6 and grows by 0.001 each update while it is below 13." width="800" /></a>

Find the rule that makes the game speed up, then rebuild it with a speed slider.
[Play the rebuilt game](https://rea.tools/examples/dino-lab/)

### Notion: follow a copy from the page to the clipboard

<a href="https://rea.tools/showcase/notion/"><img src="docs/assets/readme/notion.jpg" alt="The path of Notion's copy action, from the page through the preload and main process to Electron's clipboard, joined by the notion:clipboard:write channel." width="800" /></a>

Trace how Notion's desktop app copies text and HTML, step by step, with the
code at each step. [Read the case study](https://rea.tools/showcase/notion/)

### Aegis: rebuild an Android app's login codes

<a href="https://rea.tools/showcase/aegis/"><img src="docs/assets/readme/aegis.jpg" alt="A demo that turns a clock time into a 30-second block and a six-digit code, next to the agent's answer: the app mixes the block number with the account key." width="800" /></a>

Find how the Aegis authenticator makes its six-digit login codes, then rebuild
the calculation with a clock you can move. [Read the case study](https://rea.tools/showcase/aegis/)

### DX-Ball: recover a game's sound panning

<a href="https://rea.tools/showcase/dx-ball/"><img src="docs/assets/readme/dx-ball.jpg" alt="The DX-Ball sound-pan calculation, from the function at 0x00406400 to maintained C code checked against 3,205 original cases." width="800" /></a>

Recover how a brick's position sets where you hear the hit, and check the
rebuilt C against the original in 3,205 cases.
[Read the case study](https://rea.tools/showcase/dx-ball/) ·
[Reconstruction repository](https://github.com/N0zoM1z0/dx-ball)

### CTF: solve a flag checker

<a href="https://rea.tools/showcase/ctf/"><img src="docs/assets/readme/ctf.jpg" alt="One of the flag checker's masks selecting a single position, next to the agent's answer: 26 masks give 26 equations, and solving them gives the flag." width="800" /></a>

Find the checks in DownUnderCTF's masked squares challenge, turn them into
equations, and confirm the flag with the original program.
[Read the case study](https://rea.tools/showcase/ctf/)

### TH04: recover a DOS game's bullet rings

<a href="https://rea.tools/showcase/th04/"><img src="docs/assets/readme/th04.jpg" alt="Two 16-bullet rings, one fixed and one aimed at the player, spaced 16 angle units apart." width="800" /></a>

Find how the PC-98 game spaces a ring of bullets and aims it at the player.
[Read the case study](https://rea.tools/showcase/th04/) ·
[Reconstruction repository](https://github.com/N0zoM1z0/th04)

[See all case studies](https://rea.tools/showcase/)

Used REA on something interesting? Share it in an
[issue](https://github.com/morluto/rea/issues) or a
[pull request](https://github.com/morluto/rea/pulls) with the target, your
question, and what you found.

### Local tool environment (this workspace)

A set of reverse-engineering and runtime tools is pre-installed under
`.tools/` at the workspace root. The table below lists what is present and
its readiness for REA workflows. Items marked "not installed" may be needed
for specific targets but are not required for the native PE / Ghidra workflow
described in this document.

| Path                                                       | Tool                | Version           | REA role                                    | Status                                                  |
| ---------------------------------------------------------- | ------------------- | ----------------- | ------------------------------------------- | ------------------------------------------------------- |
| `.tools/node-v24.22.1-win-x64/`                            | Node.js + npm       | 24.22.1 / 11.19.1 | REA runtime and CLI                         | Installed                                               |
| `.tools/node-v24.22.1-win-x64/node_modules/rea-agents/`    | rea-agents          | 6.9.0             | REA CLI and MCP server                      | Installed (global)                                      |
| `.tools/engines/ghidra/ghidra_12.1.4_PUBLIC/`              | Ghidra              | 12.1.4            | Native binary analysis provider (PE x86-64) | Installed, `rea doctor` verified                        |
| `.tools/engines/jdk21/jdk-21.0.13+9/`                      | Eclipse Temurin JDK | 21.0.13 LTS       | JVM for Ghidra headless                     | Installed                                               |
| `.tools/engines/py314/`                                    | Python (embeddable) | 3.14.9            | Auxiliary scripts (pwntools, Frida, etc.)   | Installed (minimal embeddable)                          |
| `.tools/pycdc-rapid/`                                      | pycdc / pycdas      | —                 | Python `.pyc` decompiler / disassembler     | Installed (standalone)                                  |
| `.tools/prebuilds/frida-v17.23.2-napi-v8-win32-x64.tar.gz` | Frida prebuilt      | 17.23.2           | Native add-on prebuild for Frida bridge     | Prebuilt archive present                                |
| `.tools/rea-tarball/rea-agents-6.8.0.tgz`                  | rea-agents tarball  | 6.8.0             | Offline install archive                     | Archived (newer 6.9.0 installed)                        |
| —                                                          | Hopper              | —                 | Native binary analysis provider             | **Not installed** (optional; Ghidra used instead)       |
| —                                                          | IDA Pro             | —                 | Native binary analysis provider             | **Not installed** (optional; Ghidra used instead)       |
| —                                                          | JADX                | —                 | Android APK decompiler                      | **Not installed** (optional; not needed for PE targets) |
| —                                                          | Kuna                | —                 | Native decompiler                           | **Not installed** (optional)                            |

User-level environment variables configured for REA:

```powershell
$env:GHIDRA_INSTALL_DIR = "D:\Documents\My_Project_Test\.tools\engines\ghidra\ghidra_12.1.4_PUBLIC"
$env:JAVA_HOME          = "D:\Documents\My_Project_Test\.tools\engines\jdk21\jdk-21.0.13+9"
$env:REA_ANALYSIS_PROVIDER = "ghidra"
```

These are set permanently via `[Environment]::SetEnvironmentVariable(..., 'User')`
and are available in new terminal sessions. For large PE binaries (≥ 5 MB),
also set `REA_GHIDRA_STARTUP_TIMEOUT_MS` above the 600 000 ms default and
consider `REA_GHIDRA_DISABLED_ANALYZERS=WindowsResourceReference` to reduce
analysis time.

### 反编译临时目录约定（本工作区，强制）

所有 Ghidra 项目、反编译输出（`.c`/`.txt`/日志）、探针输出等临时产物，统一放在：

```text
D:\Documents\My_Project_Test\_reverse_tmp\<项目或目标名>\
├── ghidra_proj\        # Ghidra 分析工程
├── ghidra_out\         # DecompSpecific/DecompContaining 等脚本输出
└── logs\               # analyzeHeadless/导入日志
```

规则：

- **禁止**在 `D:\Documents\My_Project_Test` 根目录新建 `ghidra_out_*`、`ghidra_projects_*` 等反编译临时目录。
- **禁止**把 Ghidra 工程、反编译 `.c` 导出或临时日志放进 `rea` 仓库、项目仓库或工作区根的未跟踪目录。
- 调用 `analyzeHeadless` 时必须显式指定工程目录和输出目录，例如：
  `analyzeHeadless "D:\Documents\My_Project_Test\_reverse_tmp\<task>\ghidra_proj" <ProjName> ...`
  反编译脚本的输出参数必须显式指向 `...\_reverse_tmp\<task>\ghidra_out`。
- 任务完成或结论归档到项目 `docs/reverse/` 后，删除 `_reverse_tmp\<task>\` 下的临时产物；不要长期保留整个 Ghidra project。
- 如需复用脚本，统一放在 `D:\Documents\My_Project_Test\ghidra_scripts\`（不要散落到各任务目录）；脚本参数中的输出目录默认走上述 `ghidra_out`。

## How REA works

Give your agent a specific target and question, such as which module sends a
request. The agent selects the tools, reads their results, and decides what to
examine next. Ask it to cite the observations it used and call out what remains
unknown. Each CLI invocation runs one command. Save its Evidence to use it in a
later command.

<a id="current-status"></a>

## What you can analyze

REA covers native binaries, JavaScript and Electron apps, websites, .NET
assemblies, Android apps, firmware, and recorded runtime and network activity.
See [supported targets and requirements](docs/reference/supported-targets.md)
and the [guides](https://rea.tools/guides/).

Your agent can also look inside a program while it runs, for example to read its
memory, with Frida, or with GDB or Rizin on Linux.

<a id="choosing-a-deep-analysis-provider"></a>

For native decompilation, choose a provider that supports your target format
and host OS. See [choosing a deep analysis provider](docs/reference/supported-targets.md#choosing-a-deep-analysis-provider).
Already use Ghidra or IDA? See [use Ghidra or IDA with an AI agent](https://rea.tools/guides/ghidra-ida-ai-agent/).

## Also in the box

- **A command-line tool.** Run the same analysis from your terminal, for
  example `npx -y rea-agents@latest analyze-javascript-application /path/to/app --json`.
  See the [CLI and Evidence guide](docs/getting-started/cli.md).
- **Practice environments for agents.** Build a local copy of a recorded web
  session or a Linux desktop app so an agent can practice a task and check its
  result. See [Build an RL environment](https://rea.tools/guides/rl-environments/).

## Questions

Wondering whether you need Hopper, whether your app gets uploaded, or what to
do when something breaks? The [FAQ](https://rea.tools/faq/) has answers, and
you're always welcome to ask on [Discord](https://discord.gg/GkcryMnJDM).

## Documentation

Start with the website's [worked guides](https://rea.tools/guides/).
For exact options, prerequisites and result contracts:

- [Installation and setup](docs/getting-started/installation.md): agent registration, provider configuration, updates and uninstall.
- [Readiness and troubleshooting](docs/getting-started/installation.md#check-readiness-for-your-task): diagnose one agent or analysis engine.
- [CLI and Evidence](docs/getting-started/cli.md): commands, provider selection, snapshots, import/export and exit statuses.
- [MCP contracts](docs/reference/mcp-contracts.md) and [agent prompts](docs/getting-started/mcp-prompts.md): tool results, sessions and guided investigations.
- [Tool catalog](docs/reference/mcp-contracts.md#generated-catalog): generated inventory of tools, providers and CLI commands.

Report vulnerabilities through [SECURITY.md](SECURITY.md).

## Community

- **[Discord](https://discord.gg/GkcryMnJDM)**: ask questions and share what you're investigating.
- **[X (@reatools)](https://x.com/reatools)**: releases and new showcases.
- **[GitHub issues](https://github.com/morluto/rea/issues)**: report a bug or ask for a feature or file format.

## Contributing

We'd love your help with REA! [Open an issue](https://github.com/morluto/rea/issues) to
report a bug or suggest a feature, or [send a pull request](https://github.com/morluto/rea/pulls)
to improve the code or docs. See [CONTRIBUTING.md](CONTRIBUTING.md) for
development setup and checks, and the [testing guide](docs/development/testing.md)
for verification lanes.

Thanks to everyone using REA, reporting bugs, testing builds, and contributing fixes.

<a href="https://rea.tools/contributors/">
  <img src="website/public/contributors/avatars.png" alt="REA contributors" />
</a>

<a href="https://www.star-history.com/?repos=morluto%2Frea&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
    <img alt="REA GitHub star history" src="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
  </picture>
</a>

## Disclaimer

See [DISCLAIMER.md](DISCLAIMER.md) for responsible-use guidance.

The project's position on illegal or unauthorized use covers all REA versions,
distribution channels, and platforms; each copy retains its applicable licenses.

REA is for lawful research, education, interoperability, software preservation,
and analysis of software you own or are authorized to examine.

## License

[MIT](LICENSE)

REA-authored code is licensed under MIT. Third-party material retains its own
licenses and copyright notices; see
[Third-party notices](THIRD_PARTY_NOTICES.md) for the dependency inventory,
preserved license texts, and external-tool terms.

**You must legally obtain and be authorized to use commercial tools**, including
IDA Pro / Hex-Rays decompilers, Hopper, and JEB, under their applicable
licenses. REA grants no tool license, key, or activation entitlement. Trials and
demos remain subject to vendor terms, including user, feature, automation, and
output sharing restrictions. Cracked copies, stolen keys, unauthorized key
sharing, and bypassing license restrictions are not authorized. This guidance
does not amend MIT or third-party licenses.

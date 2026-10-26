> 文章定位：是 setup 不是 awesome

配置内容分类

- 维度1——是否开源：开源 or 公司私有，这里只讨论开源的
- 维度2——是否智能体通用：智能体通用 or 某智能体独享，一般来说都是通用的，对于不通用的会单独说明；`npx skill add`命令默认针对 Claude Code 、 CodeX 和 OpenCode 均安装。
- 维度3——种类：独立软件、skill、mcp、plugin，这里都会涉及
- 维度4——能力：通用能力（办公通用能力、编程通用能力）、垂类领域能力

- 必要工具：
    - Model Provider 管理：[farion1231/cc-switch](https://github.com/farion1231/cc-switch) 50k+star，事实标准，支持常用Agent；现在有 magpie 似乎是友商，但是还未试用。
    - Skills 管理：[vercel-labs/skills](https://github.com/vercel-labs/skills) 16k+star，事实标准，支持常用Agent。
    - 语音输入：目前 CodeX 本身支持，所以我没有做详细调研，有看到收费的 typeless 和开源的 input0（也许现在更百花齐放了）
    - Token 节省： [rtk-ai/rtk](https://github.com/rtk-ai/rtk) && [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)，我目前只使用了`rtk`。
    - 记忆：目前各大 Agent 基本都内置记忆了，领域信息基本通过知识库提供而非记忆，这里不涉及。
    - CLI：
        - MCP CLI：[openclaw/mcporter](https://github.com/openclaw/mcporter) 5k+star，龙虾项目空间下的，即开即用。
        - App to cli：HKUDS/CLI-Anything
        - Web to cli：`jackwener/opencli` && `microsoft/playwright-cli`

            ```bash
            npx --yes skills@latest add jackwener/opencli --skill "opencli-adapter-author" --skill "opencli-autofix" --skill "opencli-browser" --skill "opencli-usage" --agent "claude-code" --agent "codex" --agent "opencode" -y
            ```

        - Github to cli：TODO
    - `franzenzenhofer/big-arrow-on-the-screen`：让AI直接在屏幕中画图告诉你如何操作

# 通用

## 网络配置

```bash
# codex 默认使用 websocket, 在使用VPN情况下会 Reconnecting 直到5次然后降级为 HTTP 方式
# mac: ~/.codex/.env
http_proxy=http://127.0.0.1:7897   # 使用自己VPN软件的端口
https_proxy=http://127.0.0.1:7897  # 使用自己VPN软件的端口
all_proxy=socks5://127.0.0.1:7897  # 使用自己VPN软件的端口
no_proxy=localhost,127.0.0.1,::1
```
## 元能力

```bash
## skill creator, mcp-builder
npx --yes skills@latest add https://github.com/anthropics/skills --skill "skill-creator" --skill "mcp-builder" --agent "claude-code" --agent "codex" --agent "opencode" -g -y
```

## AI说人话

- `andrej-karpathy-skills`
- `ayghri/i-have-adhd`

## 图表生成

- draw.io：依赖 `drawio` 和 `graphviz`，告诉 Agent 如何使用 draw.io
```bash
npx --yes skills@latest add https://github.com/Agents365-ai/drawio-skill --agent "claude-code" --agent "codex" --agent "opencode" -g -y
```
- Excalidraw：TODO
```

```

- 技术相关（架构图、调用图、时序图）：
```bash
npx --yes skills@latest add https://github.com/yizhiyanhua-ai/fireworks-tech-graph --agent "claude-code" --agent "codex" --agent "opencode" -g -y  # 直接产出技术图
npx --yes skills@latest add https://github.com/tt-a1i/archify --agent "claude-code" --agent "codex" --agent "opencode" -y  # Github Trending tt-a1i/archify -> 可交互图表
npx --yes skills@latest add cathrynlavery/diagram-design --agent "claude-code" --agent "codex" --agent "opencode" -y  # 更丰富类型图表
# https://github.com/yuxinliang0301/yuxin-business-charts 商分同事的, 商业图表
npx --yes skills@latest add nutlope/hallmark --agent "claude-code" --agent "codex" --agent "opencode" -y # Github Trending 上榜的丰富图表
```

## 画面设计

- https://john.hartnup.uk/poster-prompts/

# 编程

## 元能力

```bash
## Git 相关
npx --yes skills@latest add https://github.com/github/awesome-copilot --skill "git-commit" --agent "claude-code" --agent "codex" --agent "opencode" -g -y
```

## workflow

```bash
## -[ ] obra/superpowers
## -[x] mattpocock/skills
## -[ ] github/spec-kit
## -[ ] Fission-AI/OpenSpec
## -[ ] mindfold-ai/trellis
## -[ ] 公司自定义

npx --yes skills@latest add https://github.com/mattpocock/skills \
    $(: 被依赖的 Skill) \
    --skill "grilling" $(: 研讨原语) \
    --skill "domain-modeling" $(: 领域建模原语, 关联 CONTEXT.md 和 ADR 目录) \
    --skill "codebase-design" $(: 接口设计) \
    $(: grill) \
    --skill "grill-me" \
    --skill "handoff" \
    --skill "to-questionnaire" $(: 用户调用) \
    --skill "prototype" $(: UI原型原语) \
    $(: workflow) \
    --skill "grill-with-docs" $(: specify and clarify) \
    --skill "to-spec" $(: like plan and task) \
    --skill "tdd" $(: implement) \
    --skill "code-review" $(: implement) \
    --skill "improve-codebase-architecture" $(: implement) \
    --skill "implement" $(: implement) \
    $(: misc) \
    --skill "resolving-merge-conflicts" \
    $(: 激进试用) \
    --skill "teach" \
    --skill "wayfinder" \
    $(: 指定智能体) \
    --agent "claude-code" --agent "codex" --agent "opencode" -y
```

## 前端

- 设计：
```bash
npx --yes skills@latest add https://github.com/anthropics/skills --skill "frontend-design" --agent "claude-code" --agent "codex" --agent "opencode" -y  # A➗skill
npx --yes skills@latest add https://github.com/leonxlnx/taste-skill --skill "design-taste-frontend" --agent "claude-code" --agent "codex" --agent "opencode" -y  # 品味
npx --yes skills@latest add nutlope/hallmark --agent "claude-code" --agent "codex" --agent "opencode" -y  # Github Trending上榜项目
npx --yes skills@latest add https://github.com/vercel-labs/agent-skills --skill "web-design-guidelines" --agent "claude-code" --agent "codex" --agent "opencode" -y # 是 Vercel 沉淀的前端 skill
```

- 实现：
```bash
# vue
npx --yes skills@latest add https://github.com/vuejs-ai/skills --agent "claude-code" --agent "codex" --agent "opencode" -y
# react
npx --yes skills@latest add https://github.com/vercel-labs/agent-skills --skill "vercel-react-best-practices" --skill "vercel-react-native-skills" --skill "vercel-react-view-transitions" --skill "vercel-composition-patterns" --agent "claude-code" --agent "codex" --agent "opencode" -y # 是 Vercel 沉淀的 React skill
```


## AI写好代码

```bash
# 马尾辫代码简化
# https://github.com/DietrichGebert/ponytail/

# 坏味道梳理
npx --yes skills@latest add https://github.com/github/awesome-copilot --skill refactor --agent "claude-code" --agent "codex" --agent "opencode" -y

# 高质量代码CR
npx --yes skills@latest add https://github.com/addyosmani/agent-skills --skill code-review-and-quality --agent "claude-code" --agent "codex" --agent "opencode" -y

# 新增 diff 简化
npx --yes skills@latest add https://github.com/EveryInc/compound-engineering-plugin --skill ce-simplify-code --agent "claude-code" --agent "codex" --agent "opencode" -y
```

# 教育

```bash
npx --yes skills@latest add https://github.com/dreambigou/eli5 --skill "eli5" --agent "claude-code" --agent "codex" --agent "opencode" -y # 通俗解释
npx --yes skills@latest add https://github.com/mattpocock/skills --skill "teach" --agent "claude-code" --agent "codex" --agent "opencode" -y # 系统教学
```

# Remotion

```bash
npx --yes skills@latest add https://github.com/remotion-dev/skills --skill "remotion-best-practices" --agent "claude-code" --agent "codex" --agent "opencode" -y
npx --yes skills@latest add Vincentwei1021/video-shotcraft --agent "claude-code" --agent "codex" --agent "opencode" -y
```

# DSH

```bash
# 第零步: 就 dsh 需要
dsh plugin --profile web add dshmarket  # 插件市场 (事实标准)
dsh plugin --profile web add dsh-setting-restart  # 在 Web 页面上重启

# 第一步: 追平 Codex
# dsh plugin --profile web add github:zhu1090093659/dsh-web  # UI 整合包
dsh plugin --profile web add dsh-better-sidebar@latest && cd ~/.dsh/profiles/web && pnpm approve-builds --all && dsh plugin --profile web add dsh-better-sidebar@latest  # 侧边栏
dsh plugin --profile web add "@ychris12138/dsh-usage-stats" # token 余额
dsh plugin --profile web add @michengai/dsh-archive-manager@latest --registry=https://registry.npmjs.org/ # 归档管理
dsh plugin --profile web add dsh-approval-gate # 自动审批
dsh plugin --profile web add @liustack/modsearch@5.10.1  # 联网搜索增强
# https://github.com/Fisfzy/dsh-ego-browser  # 浏览器操作能力
# 图片理解
dsh plugin --profile web add @linxin666/dsh-tool-describe-image@latest  # 方案一：接入 ChatGPT
dsh plugin --profile web add @liustack/modlens@3.25.4  # 方案二：使用本地其他Agent的视觉能力
dsh plugin --profile web add @michengai/dsh-skills-manager@latest --registry=https://registry.npmjs.org/ # 技能管理

# 第二步: 敌无我有的花活
dsh plugin --profile web add @linxin666/dsh-liangshen@latest # 梁神模式, ds的模型对于"极简模式"(只有两个工具)有后训练, 会变聪明, 该模式就是在开始使用极简模式让模型变聪明, 然后到后面自动回到标准模式
dsh plugin --profile web add @linxin666/dsh-client-ui-task-board@latest  # 任务看板, 类似 multica 的 issue 管理
dsh plugin --profile web add "github:PerryLink/dsh-memento#main"  # 记忆
dsh plugin --profile web add 'github:kingOfSoySauce/dsh-liang-skin'  # 滑动变祖器
# sub agent
dsh plugin --profile web add @deepseek-ai/dsh-subagent-codex  # codex
```

# 存档

### Github Client

用于一个比较常见的场景，针对一个Github开源项目分析。

对于一个 Github 探索, 目前有若干方案, 直接使用 Github MCP Server, 据说是需要消耗较多的 Token, 或者直接使用 Github CLI -- `gh`, 但是因为 gh 原本是给人类可读的, 开源社区有对其的 AI 友好封装 -- `gh-axi`。

```bash
npx --yes skills@latest add https://github.com/kunchenguid/gh-axi --agent "claude-code" --agent "codex" --agent "opencode" -g -y
```

也许现在已经不如直接让AI来更好了。

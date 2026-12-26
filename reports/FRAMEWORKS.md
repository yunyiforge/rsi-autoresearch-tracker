# RSI & AutoResearch 技术框架清单

> 自动生成于 2026-12-26T07:17:09Z（UTC）。精选 32 个（`config/frameworks.yaml`）+ 自动发现候选 80 个。Star 数据每日刷新。

## agent-infra

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) |  | 96,394 | 2026-12-26 |  | 开源软件工程 agent 平台，常作为自我改进编码循环的执行器 |
| [MetaGPT](https://github.com/geekan/MetaGPT) |  | 71,869 | 2026-01-21 |  | 多 agent 协作框架，含 Data Interpreter 等数据科学 agent |
| [AutoGen](https://github.com/microsoft/autogen) ⚠️ | Microsoft | 62,036 | 2026-11-12 |  | 多 agent 对话与编排框架 |
| [smolagents](https://github.com/huggingface/smolagents) | Hugging Face | 30,988 | 2026-12-24 |  | 轻量级 code-agent 框架，官方含 open deep research 示例 |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Princeton / Stanford | 21,038 | 2026-12-21 |  | 面向真实仓库修复的编码 agent 与 agent-computer interface |

## autoresearch-system

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [autoresearch](https://github.com/karpathy/autoresearch) | Andrej Karpathy | 102,954 | 2026-03-26 |  | 让 AI agent 在单 GPU 上自主修改训练代码、跑实验、保留改进的极简自动科研循环 |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Microsoft | 15,931 | 2026-12-10 |  | 面向数据驱动研发（量化、Kaggle、模型研发）的自动 R&D agent 框架 |
| [The AI Scientist](https://github.com/SakanaAI/AI-Scientist) | Sakana AI | 15,182 | 2026-12-09 | [arXiv](https://arxiv.org/abs/2408.06292) | 从想法生成、写代码做实验到撰写论文与自动评审的全自动科研流水线 |
| [PaperQA2](https://github.com/Future-House/paper-qa) | FutureHouse | 9,827 | 2026-12-14 | [arXiv](https://arxiv.org/abs/2409.13740) | 面向科学文献的高精度 RAG / 文献综述 agent |
| [The AI Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | Sakana AI | 7,661 | 2026-12-09 | [arXiv](https://arxiv.org/abs/2504.08066) | 基于 agentic tree search 的第二代 AI Scientist，产出过通过 workshop 评审的论文 |
| [Agent Laboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | AMD / JHU | 5,979 | 2025-08-20 | [arXiv](https://arxiv.org/abs/2501.04227) | 文献综述→实验→报告撰写的多 agent 科研助手，支持人类在环 |
| [AI-Researcher](https://github.com/HKUDS/AI-Researcher) | HKU Data Intelligence Lab | 5,975 | 2026-12-26 |  | 端到端自动化科研框架，覆盖文献、想法、实现、实验与论文写作 |
| [data-to-paper](https://github.com/Technion-Kishony-lab/data-to-paper) | Technion | 837 | 2025-07-19 |  | 从数据出发、可追溯地自动完成假设→分析→论文写作的科研流程 |

## deep-research

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [STORM](https://github.com/stanford-oval/storm) | Stanford OVAL | 32,098 | 2025-09-30 | [arXiv](https://arxiv.org/abs/2402.14207) | 多视角提问 + 检索，自动生成维基百科式长篇研究报告 |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) |  | 31,343 | 2026-12-19 |  | 开源自主研究 agent，自动检索并生成带引用的研究报告 |
| [deep-research](https://github.com/dzhng/deep-research) |  | 20,013 | 2026-12-24 |  | 极简的迭代式深度研究 agent 实现 |
| [Open Deep Research](https://github.com/langchain-ai/open_deep_research) ⚠️ | LangChain | 12,670 | 2026-08-10 |  | 可配置的开源 deep research agent 参考实现 |

## evolutionary-search

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [OpenEvolve](https://github.com/codelion/openevolve) |  | 8,130 | 2026-12-26 |  | AlphaEvolve 的开源实现，LLM 驱动的程序进化框架 |
| [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) | Sakana AI | 1,633 | 2026-12-24 |  | 样本高效的 LLM 程序进化框架，面向开放式科学发现 |
| [FunSearch](https://github.com/google-deepmind/funsearch) | Google DeepMind | 1,167 | 2024-02-05 |  | LLM + 进化搜索在数学问题上发现新构造的方法 |
| [AlphaEvolve](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | Google DeepMind |  |  | [arXiv](https://arxiv.org/abs/2506.13131) | Gemini 驱动的进化式编码 agent，用于算法与数学发现（未开源） |

## ml-engineering-agent

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [AIDE](https://github.com/WecoAI/aideml) | Weco AI | 1,670 | 2026-11-21 | [arXiv](https://arxiv.org/abs/2502.13138) | 在代码空间做树搜索的 ML 工程 agent，MLE-bench 上的主力基线 |

## prompt-program-optimization

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [DSPy](https://github.com/stanfordnlp/dspy) | Stanford NLP | 39,666 | 2026-12-25 | [arXiv](https://arxiv.org/abs/2310.03714) | 声明式 LM 程序与自动 prompt/权重优化框架 |
| [GEPA](https://github.com/gepa-ai/gepa) |  | 8,002 | 2026-12-14 | [arXiv](https://arxiv.org/abs/2507.19457) | 基于反思与 Pareto 进化的 prompt 优化器 |
| [TextGrad](https://github.com/zou-group/textgrad) | Stanford | 3,821 | 2025-07-25 | [arXiv](https://arxiv.org/abs/2406.07496) | 用文本“梯度”反向传播优化复合 AI 系统 |
| [GPTSwarm](https://github.com/metauto-ai/GPTSwarm) |  | 1,085 | 2026-02-05 | [arXiv](https://arxiv.org/abs/2402.16823) | 把 agent 建模为可优化计算图，自动优化节点 prompt 与连接 |

## self-improvement

| 框架 | 机构 | ⭐ | 最近提交 | 论文 | 说明 |
|---|---|---:|---|---|---|
| [Voyager](https://github.com/MineDojo/Voyager) | NVIDIA / Caltech | 7,397 | 2024-04-03 | [arXiv](https://arxiv.org/abs/2305.16291) | 通过自动课程与技能库持续自我扩展能力的终身学习 agent |
| [Darwin Gödel Machine](https://github.com/jennyzzt/dgm) | Sakana AI / UBC | 2,643 | 2025-08-13 | [arXiv](https://arxiv.org/abs/2505.22954) | 通过开放式进化不断改写自身代码的自我改进编码 agent |
| [ADAS (Meta Agent Search)](https://github.com/ShengranHu/ADAS) | UBC / Vector Institute | 1,677 | 2025-01-28 | [arXiv](https://arxiv.org/abs/2408.08435) | 用 meta agent 自动设计、迭代新的 agent 系统（Automated Design of Agentic Systems） |
| [Self-Improving Coding Agent (SICA)](https://github.com/MaximeRobeyns/self_improving_coding_agent) | University of Bristol | 437 | 2025-04-23 | [arXiv](https://arxiv.org/abs/2504.15228) | 能编辑自身代码库以提升基准成绩的编码 agent |
| [Gödel Agent](https://github.com/Arvid-pku/Godel_Agent) |  | 250 | 2025-09-17 | [arXiv](https://arxiv.org/abs/2410.04444) | 受 Gödel machine 启发、可递归修改自身逻辑的自指 agent 框架 |
| [STOP (Self-Taught Optimizer)](https://github.com/microsoft/stop) | Microsoft Research | 59 | 2024-01-01 | [arXiv](https://arxiv.org/abs/2310.02304) | 递归改进“改进器”代码本身的自我优化脚手架 |

## 自动发现的候选（待人工审核）

按 star 排序；审核通过后可移入 `config/frameworks.yaml`。

| 仓库 | 类别 | ⭐ | 主题 | 描述 |
|---|---|---:|---|---|
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | autoresearch-system | 61,758 | `AutoResearch` | Turn any AI agent into an AI Scientist. The #1 Agent Skills library for science, used by 250,000+ scientists worldwide. 177 ready-to-use val |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | self-improvement | 44,108 | `RSI` | Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills. |
| [letta-ai/letta](https://github.com/letta-ai/letta) | self-improvement | 25,833 | `RSI` | Platform for stateful agents: AI with advanced memory that can learn and self-improve over time. |
| [PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) | self-improvement | 23,319 | `RSI` | A self-improving RLM agent for coding workflows and long-running autonomous tasks. |
| [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | autoresearch-system | 20,240 | `AutoResearch` | Tongyi Deep Research, the Leading Open-source Deep Research Agent |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | autoresearch-system | 15,459 | `AutoResearch` | Comprehensive open-source library of AI research and engineering skills for any AI model. Package the skills and your claude code/codex/gemi |
| [aiming-lab/AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw) | self-improvement | 15,123 | `AutoResearch` `RSI` | Fully autonomous & self-evolving research from idea to paper. Chat an Idea. Get a Paper. 🦞 |
| [lsdefine/GenericAgent](https://github.com/lsdefine/GenericAgent) | self-improvement | 14,609 | `RSI` | Self-evolving agent: grows skill tree from 3.3K-line seed, achieving full system control with 6x less token consumption |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | self-improvement | 14,116 | `RSI` | One portable memory layer for every AI agent: local-first, Markdown-native, user-owned, and self-evolving across apps, tools, and workflows. |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | self-improvement | 12,706 | `RSI` | Self-evolving memory OS for LLM & AI Agents: ultra-persistent memory, hybrid-retrieval, and cross-task skill reuse, with 35.24% token saving |
| [aden-hive/hive](https://github.com/aden-hive/hive) | agent-infra | 11,248 | `RSI` | Multi-Agent Harness for Production AI |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | autoresearch-system | 10,312 | `AutoResearch` | The open source AI research agent. |
| [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | self-improvement | 9,322 | `RSI` | PraisonAI 🦞 — Hire a 24/7 AI Workforce. Stop writing boilerplate and start shipping autonomous self-improving agents that research, plan, co |
| [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch) | autoresearch-system | 9,238 | `AutoResearch` | Turn your coding agents into research agents |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) | self-improvement | 8,727 | `RSI` | The GEP-powered self-evolving engine for AI agents. Auditable evolution with Genes, Capsules, and Events. \| evomap.ai |
| [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) | autoresearch-system | 8,588 | `AutoResearch` | Autonomous experiment loop extension for pi |
| [dwzhu-pku/PaperBanana](https://github.com/dwzhu-pku/PaperBanana) | autoresearch-system | 8,150 | `AutoResearch` | PaperBanana: Automating Academic Illustration For AI Scientists |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | self-improvement | 7,620 | `RSI` | Infrastructure for continually self‑improving agents |
| [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | autoresearch-system | 7,451 | `AutoResearch` `RSI` | 达尔文.skill —— 一个让你的Skill无限进化的系统：评估→改进→测试→保留或回滚 \| Autoresearch-inspired autonomous skill optimization for Claude Code. Evaluate, improve, tes |
| [uditgoenka/autoresearch](https://github.com/uditgoenka/autoresearch) | autoresearch-system | 6,999 | `AutoResearch` | Claude Autoresearch Skill — Autonomous goal-directed iteration for Claude Code. Inspired by Karpathy's autoresearch. Modify → Verify → Keep/ |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | agent-infra | 6,900 | `AutoResearch` | The control plane for 24/7 always-on agents. Turn long-horizon goals into verifiable results across Codex, Claude Code, and custom runtimes— |
| [WUBING2023/PaperSpine](https://github.com/WUBING2023/PaperSpine) | autoresearch-system | 6,687 | `AutoResearch` | Open-source AI for Science Skill for research agents. Review literature, run analyses, make scientific figures, and deliver editable papers  |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | self-improvement | 6,489 | `RSI` | The Harness of Harnesses • Super Agent: a trusted, persistent, self-evolving multi-agent ecosystem for all-domain collaboration. |
| [Galaxy-Dawn/claude-scholar](https://github.com/Galaxy-Dawn/claude-scholar) | autoresearch-system | 6,251 | `AutoResearch` | Semi-automated research assistant for academic research and software development. Supports Claude Code, Codex CLI, Kimi Code CLI, and OpenCo |
| [future-agi/omega](https://github.com/future-agi/omega) | self-improvement | 5,973 | `RSI` | Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0) |
| [aiwaves-cn/agents](https://github.com/aiwaves-cn/agents) | self-improvement | 5,963 | `RSI` | An Open-source Framework for Data-centric, Self-evolving Autonomous Language Agents |
| [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) | autoresearch-system | 5,501 | `AutoResearch` | Convert Claude Code or Codex into the most intelligent Deep Research Agent. Collect, search, and synthesize web research into a persistent,  |
| [EvoScientist/EvoScientist](https://github.com/EvoScientist/EvoScientist) | autoresearch-system | 5,077 | `AutoResearch` `RSI` | 🔬 Harness Vibe Research with Self-evolving AI Scientists |
| [ruc-datalab/DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) | agent-infra | 4,896 | `AutoResearch` | DeepAnalyze is the first agentic LLM for autonomous data science. 🎈你的AI数据分析师，自动分析大量数据，一键生成专业分析报告！ |
| [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon) | self-improvement | 4,575 | `RSI` | The cross-harness, self-improving memory layer for AI agents. Join our community: https://discord.com/invite/zdNChS2fBu |
| [Prism-Shadow/penguin-harness](https://github.com/Prism-Shadow/penguin-harness) | self-improvement | 4,193 | `RSI` | 🐧 RSI Your Agents! A multi-model, self-evolving agent harness for everyone, at 1/10 the cost. |
| [letta-ai/letta-code](https://github.com/letta-ai/letta-code) | self-improvement | 4,077 | `RSI` | Agents that self-improve with experience |
| [yilewang/llm-for-zotero](https://github.com/yilewang/llm-for-zotero) | autoresearch-system | 3,819 | `AutoResearch` | An open-source research agent system for your Zotero library. |
| [ANative-Lab/EvoAgentX](https://github.com/ANative-Lab/EvoAgentX) | self-improvement | 3,474 | `RSI` | 🚀 EvoAgentX: Building a Self-Evolving Ecosystem of AI Agents |
| [PhyAgentOS/PhyAgentOS-core](https://github.com/PhyAgentOS/PhyAgentOS-core) | self-improvement | 3,472 | `RSI` | PhyAgentOS is a Recursive Self-Improving (RSI) physical agent operating system that enables agents to recursively self-improve through agent |
| [leo-lilinxiao/codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch) | autoresearch-system | 3,423 | `AutoResearch` | Codex Autoresearch Skill — A self-directed iterative system for Codex that continuously cycles through: modify, verify, retain or discard, a |
| [openags/paper-search-mcp](https://github.com/openags/paper-search-mcp) | other | 3,369 | `AutoResearch` | MCP, CLI, Skills for searching and downloading academic papers from multiple sources like arXiv, PubMed, bioRxiv, etc. |
| [neomjs/neo](https://github.com/neomjs/neo) | self-improvement | 3,362 | `RSI` | Neo.mjs is a self-evolving software organism: a professional end-to-end AI engineering team whose cross-model swarm inhabits live apps via N |
| [sentrux/sentrux](https://github.com/sentrux/sentrux) | self-improvement | 3,357 | `RSI` | Real-time architectural sensor that helps AI agents close the feedback loop, enabling recursive self-improvement of code quality. Pure Rust. |
| [facebookresearch/HyperAgents](https://github.com/facebookresearch/HyperAgents) | self-improvement | 3,008 | `RSI` | Self-referential self-improving agents that can optimize for any computable task |
| [OpenNSWM-Lab/FAROS](https://github.com/OpenNSWM-Lab/FAROS) | autoresearch-system | 3,000 | `AutoResearch` | A blueprint-driven AutoResearch runtime for orchestrating AI research workflows from idea generation and experiments to paper writing and pe |
| [sahibzada-allahyar/Formal-Verification-RSI](https://github.com/sahibzada-allahyar/Formal-Verification-RSI) | self-improvement | 2,979 | `RSI` | Millennium Harness: a recursively self-improving harness for formal verification of mathematical proofs, software, business decisions, laws  |
| [papersgpt/papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero) | autoresearch-system | 2,738 | `AutoResearch` | AI research agent for Zotero — Deep Research, chat with PDFs, whole-library search, literature review, AutoPilot. GPT-6.3, Claude Opus/Sonne |
| [YeQing17-2026/OmniAgent](https://github.com/YeQing17-2026/OmniAgent) | self-improvement | 2,599 | `RSI` | An agent capable of self-evolving and dynamically hardening security |
| [chrisworsey55/atlas-gic](https://github.com/chrisworsey55/atlas-gic) | autoresearch-system | 2,475 | `AutoResearch` `RSI` | ATLAS by General Intelligence Capital — Self-improving AI trading agents using Karpathy-style autoresearch |
| [guy-hartstein/company-research-agent](https://github.com/guy-hartstein/company-research-agent) | autoresearch-system | 2,333 | `AutoResearch` | An agentic company research tool powered by LangGraph and Tavily that conducts deep diligence on companies using a multi-agent framework. It |
| [AnotiaWang/deepfolio](https://github.com/AnotiaWang/deepfolio) | autoresearch-system | 2,239 | `AutoResearch` | AI deep-research agent that turns any question into a cited report: plans searches, reads real sources, verifies evidence. Self-hosted, mult |
| [AnotiaWang/deep-research-web-ui](https://github.com/AnotiaWang/deep-research-web-ui) | autoresearch-system | 2,232 | `AutoResearch` | AI deep-research agent that turns any question into a cited report: plans searches, reads real sources, verifies evidence. Self-hosted, mult |
| [EvoMap/AutoResearch](https://github.com/EvoMap/AutoResearch) | autoresearch-system | 2,172 | `AutoResearch` | AI/ML research agents from idea to paper-ready evidence. An EvoMap open-source project. |
| [hyperspaceai/agi](https://github.com/hyperspaceai/agi) | agent-infra | 2,105 | `AutoResearch` | The first distributed AGI system. Thousands of autonomous AI agents collaboratively train models, share experiments via P2P gossip, and push |
| [mims-harvard/ToolUniverse](https://github.com/mims-harvard/ToolUniverse) | autoresearch-system | 1,963 | `AutoResearch` | Democratizing AI scientists with ToolUniverse |
| [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx) | autoresearch-system | 1,923 | `AutoResearch` | Apple Silicon (MLX) port of Karpathy's autoresearch — autonomous AI research loops on Mac, no PyTorch required. |
| [OS-Copilot/OS-Copilot](https://github.com/OS-Copilot/OS-Copilot) | self-improvement | 1,801 | `RSI` | An self-improving embodied conversational agent seamlessly integrated into the operating system to automate our daily tasks. |
| [PKU-DAIR/AutoSci](https://github.com/PKU-DAIR/AutoSci) | autoresearch-system | 1,758 | `AutoResearch` | AutoSci: Your Personal Research Agent — an AI partner that remembers all of your research. (https://autosci.pkudair.site \| arXiv:2605.31468 |
| [zhengkid/Dream-RSI](https://github.com/zhengkid/Dream-RSI) | self-improvement | 1,702 | `RSI` | The offical repo for "Dream-RSI: Recursive Self-Improvement through Evolving Worlds (ICLR2027)" |
| [TokenRhythm/NeoHorse](https://github.com/TokenRhythm/NeoHorse) | self-improvement | 1,665 | `RSI` | NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness. |
| [mattprusak/autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) | autoresearch-system | 1,662 | `AutoResearch` | Structured prompts, vault templates, and archive guides for AI-assisted genealogy research. Built for Claude Code. |
| [miuuyy/Octopus-SI-OS](https://github.com/miuuyy/Octopus-SI-OS) | self-improvement | 1,660 | `RSI` | A self-evolving agentic OS. A new architecture for agent execution, built on operating-system principles, with the harness as a path toward  |
| [RightNow-AI/autokernel](https://github.com/RightNow-AI/autokernel) | autoresearch-system | 1,652 | `AutoResearch` | Autoresearch for GPU kernels. Give it any PyTorch model, go to sleep, wake up to optimized Triton kernels. |
| [huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain) | self-improvement | 1,620 | `RSI` | Self-evolving second brain with 49 AI skills, 10 agents, and people CRM. Closed-loop harness: a V-model verification lifecycle where the wor |
| [modelscope/AgentEvolver](https://github.com/modelscope/AgentEvolver) | self-improvement | 1,603 | `RSI` | AgentEvolver: Towards Efficient Self-Evolving Agent System |
| [hexdocom/lemonai](https://github.com/hexdocom/lemonai) | self-improvement | 1,577 | `RSI` | Lemon AI is the first Full-stack Open-source Self-Evolving General AI Agent, offering a fully local alternative to Agentic platforms like Ma |
| [dzhng/skills](https://github.com/dzhng/skills) | agent-infra | 1,555 | `AutoResearch` | Reusable AI agent skills for growing software farms: explore ideas, write specs, let agents build unattended, then curate what grew — weed,  |
| [LilMGenius/paperthin](https://github.com/LilMGenius/paperthin) | self-improvement | 1,513 | `RSI` | The skillbook for recursive self-improvement (RSI). NVIDIA's latest proof, unpacked with timeless engineering. Distilled from the OpenAI har |
| [ghostwright/phantom](https://github.com/ghostwright/phantom) | self-improvement | 1,503 | `RSI` | An AI co-worker with its own computer. Self-evolving, persistent memory, MCP server, secure credential collection, email identity. Built on  |
| [InternScience/SageAgent](https://github.com/InternScience/SageAgent) | autoresearch-system | 1,484 | `AutoResearch` | InternAgent-1.5: A Unified Agentic Framework for Long-Horizon Autonomous Scientific Discovery |
| [InternScience/InternAgent](https://github.com/InternScience/InternAgent) | autoresearch-system | 1,474 | `AutoResearch` | InternAgent-1.5: A Unified Agentic Framework for Long-Horizon Autonomous Scientific Discovery |
| [ruc-datalab/EvoOntology](https://github.com/ruc-datalab/EvoOntology) | self-improvement | 1,468 | `RSI` | EvoOntology: A Self-Evolving Ontology Layer for Data Agents ⚙️ EvoOntology插件为Claude Code/Codex 建立&进化本体层 |
| [CharlesQ9/Self-Evolving-Agents](https://github.com/CharlesQ9/Self-Evolving-Agents) | self-improvement | 1,362 | `RSI` |  |
| [greyhaven-ai/autocontext](https://github.com/greyhaven-ai/autocontext) | self-improvement | 1,359 | `AutoResearch` `RSI` | a recursive self-improving harness designed to help your agents (and future iterations of those agents) succeed on any task |
| [aiming-lab/Agent0](https://github.com/aiming-lab/Agent0) | self-improvement | 1,299 | `RSI` | [ICML'26 & COLM'26] Agent0 Series: Self-Evolving Agents from Zero Data |
| [OpenRaiser/NanoResearch](https://github.com/OpenRaiser/NanoResearch) | other | 1,285 | `AutoResearch` | 🦞+🔬 NanoResearch: The Autonomous AI Research Assistant |
| [Gen-Verse/RSI-Anything](https://github.com/Gen-Verse/RSI-Anything) | self-improvement | 1,277 | `RSI` | RSI-Anything: Unlocking Recursive Self-Improvement with World Models |
| [Human-Agent-Society/CORAL](https://github.com/Human-Agent-Society/CORAL) | autoresearch-system | 1,224 | `AutoResearch` `RSI` | Open-source autoresearch powered by autonomous coding agents. Run Claude Code, OpenCode, and Codex with grading, shared knowledge, and multi |
| [ZHangZHengEric/Sage](https://github.com/ZHangZHengEric/Sage) | agent-infra | 1,219 | `RSI` | An RSI Agent Harness for running, evaluating, and evolving agents—with tools, skills, MCP, stateful execution, and multi-agent workflows. |
| [OpenLAIR/dr-claw](https://github.com/OpenLAIR/dr-claw) | other | 1,217 | `AutoResearch` | A Super AI Lab with massive AI Doctors as Assistants. Best IDE for Research via AI Power. |
| [withkynam/vibecode-pro-max-kit](https://github.com/withkynam/vibecode-pro-max-kit) | self-improvement | 1,204 | `RSI` | Your AI forgets. This remembers. Spec-driven coding harness for vibecoders, product owners, CEOs and real builders — self-improving context  |
| [polyuiislab-admin/infiAgent](https://github.com/polyuiislab-admin/infiAgent) | autoresearch-system | 1,191 | `AutoResearch` | Build your own Cowork, AI Scientist and other SoTA Agents just by editing config files. Support anthropic skills. An infinite-horizon agent  |
| [polyuiislab/infiAgent](https://github.com/polyuiislab/infiAgent) | autoresearch-system | 1,190 | `AutoResearch` | Build your own Cowork, AI Scientist and other SoTA Agents just by editing config files. Support anthropic skills. An infinite-horizon agent  |
| [polyuiislab-org/infiAgent](https://github.com/polyuiislab-org/infiAgent) | autoresearch-system | 1,189 | `AutoResearch` | Build your own Cowork, AI Scientist and other SoTA Agents just by editing config files. Support anthropic skills. An infinite-horizon agent  |

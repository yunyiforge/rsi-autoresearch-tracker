# RSI & AutoResearch Benchmark 数据集

> 自动生成于 2027-01-02T07:45:30Z（UTC）。精选 16 个 + 自动发现候选 102 个；论文复现任务候选 184 个。构建方法见 [docs/BENCHMARK_PIPELINE.md](../docs/BENCHMARK_PIPELINE.md)。

## 精选 Benchmark

| Benchmark | 方向 | 机构 | 年份 | 规模 | 指标 | 论文 | ⭐ |
|---|---|---|---|---|---|---|---:|
| [METR Time Horizon](https://arxiv.org/abs/2503.14499) | ai-rnd | METR | 2025 |  | 50% 成功率对应的人类任务时长（time horizon） | [arXiv](https://arxiv.org/abs/2503.14499) |  |
| [MLRC-Bench](https://arxiv.org/abs/2504.09702) | ai-rnd |  | 2025 |  | 相对基线与人类最佳方案的提升 | [arXiv](https://arxiv.org/abs/2504.09702) |  |
| [RE-Bench](https://arxiv.org/abs/2411.15114) | ai-rnd | METR | 2024 | 7 个开放式 ML 研究工程环境 | 相对参考解的归一化得分，并与人类专家 8 小时成绩对比 | [arXiv](https://arxiv.org/abs/2411.15114) |  |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | coding | Princeton | 2023 | 2,294 个 GitHub issue（Verified 子集 500） | 解决率 (% Resolved) | [arXiv](https://arxiv.org/abs/2310.06770) | 6,396 |
| [HCAST](https://arxiv.org/abs/2503.17354) | general-agent | METR | 2025 | 189 个软件/ML/网络安全任务 | 按人类完成时长校准的成功率 | [arXiv](https://arxiv.org/abs/2503.17354) |  |
| [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) | ml-engineering | Stanford | 2023 | 13 个 ML 实验任务 | 相对基线提升 ≥10% 的成功率 | [arXiv](https://arxiv.org/abs/2310.03302) | 362 |
| [MLE-bench](https://github.com/openai/mle-bench) | ml-engineering | OpenAI | 2024 | 75 个 Kaggle 竞赛 | 获得 Kaggle 奖牌的比例 | [arXiv](https://arxiv.org/abs/2410.07095) | 1,833 |
| [MLGym](https://github.com/facebookresearch/MLGym) | ml-engineering | Meta | 2025 | 13 个跨领域 AI 研究任务 | performance profile / AUP | [arXiv](https://arxiv.org/abs/2502.14499) | 625 |
| [CORE-Bench](https://github.com/siegelz/core-bench) | paper-replication | Princeton | 2024 | 来自 90 篇论文的 270 个任务 | 准确率 | [arXiv](https://arxiv.org/abs/2409.11363) | 81 |
| [PaperBench](https://github.com/openai/preparedness) | paper-replication | OpenAI | 2025 | 20 篇 ICML 2024 论文，约 8,316 个可打分子任务 | 基于层级 rubric 的复现得分（LLM judge 评分） | [arXiv](https://arxiv.org/abs/2504.01848) | 1,360 |
| [SUPER](https://github.com/allenai/super-benchmark) | paper-replication | AI2 | 2024 | 45 个专家问题 + 152 个子问题 + 604 个自动生成问题 | 任务成功率 | [arXiv](https://arxiv.org/abs/2409.07440) | 58 |
| [BixBench](https://github.com/Future-House/BixBench) | scientific-discovery | FutureHouse | 2025 |  | 开放式答案准确率 | [arXiv](https://arxiv.org/abs/2503.00096) | 161 |
| [DiscoveryWorld](https://github.com/allenai/discoveryworld) | scientific-discovery | AI2 | 2024 | 120 个虚拟科学发现任务 | 任务完成度 / 解释性知识得分 | [arXiv](https://arxiv.org/abs/2406.06769) | 234 |
| [LAB-Bench](https://github.com/Future-House/LAB-Bench) | scientific-discovery | FutureHouse | 2024 | 2,400+ 道生物学研究实务题 | 准确率 / 精确率 | [arXiv](https://arxiv.org/abs/2407.10362) | 138 |
| [SciCode](https://github.com/scicode-bench/SciCode) | scientific-discovery |  | 2024 | 80 个主问题 / 338 个子问题 | 通过率 | [arXiv](https://arxiv.org/abs/2407.13168) | 252 |
| [ScienceAgentBench](https://github.com/OSU-NLP-Group/ScienceAgentBench) | scientific-discovery | OSU NLP | 2024 | 来自 44 篇论文的 102 个任务 | 成功率 / CodeBERTScore | [arXiv](https://arxiv.org/abs/2410.05080) | 197 |

## 自动发现的 Benchmark 候选

按方向统计：general-agent 27，coding 24，research-ideation 17，self-improvement 14，scientific-discovery 11，ai-rnd 5，ml-engineering 2，paper-replication 2

| 名称 | 方向 | 年份 | 论文 | 仓库 | 首次发现 |
|---|---|---|---|---|---|
| Physical RSI Gym | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2612.50975) |  | 2027-01-01 |
| ChemScientistBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2612.48285) | [lfy-123/ChemScientistBench](https://github.com/lfy-123/ChemScientistBench) | 2026-12-31 |
| RSIBench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2612.41450) |  | 2026-12-25 |
| EvolvingResearch Benchmark | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.41016) | [zjukg/EvolvingResearch](https://github.com/zjukg/EvolvingResearch) | 2026-12-25 |
| Speak, Plan, Switch | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2612.37610) |  | 2026-12-24 |
| BoLeBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2612.35887) |  | 2026-12-24 |
| Benchmarking Frontier Models as Post-Training Researchers | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2612.32598) |  | 2026-12-24 |
| Codar-Bio-Bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2612.25928) |  | 2026-12-18 |
| SkillSkepticBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2612.23635) |  | 2026-12-16 |
| RoboRSIBench | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.25122) |  | 2026-12-16 |
| KernelRank | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2612.24105) |  | 2026-12-16 |
| OpenPhysics-Bench | ai-rnd | 2026 | [arXiv](https://arxiv.org/abs/2612.18501) |  | 2026-12-14 |
| MI-MMSearch | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2612.17347) |  | 2026-12-11 |
| RSI-Exam 1.0 | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.12838) |  | 2026-12-09 |
| MLP-Bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2612.11740) |  | 2026-12-09 |
| RSI4S-Bench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2612.10785) | [PKU-YuanGroup/RSI4S](https://github.com/PKU-YuanGroup/RSI4S) | 2026-12-08 |
| HER-Bench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2612.09903) | [kekekawaii2839/her-bench](https://github.com/kekekawaii2839/her-bench) | 2026-12-08 |
| GameRecon | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.08539) | [learnmorezhan/GameRecon](https://github.com/learnmorezhan/GameRecon) | 2026-12-08 |
| Evaluating language agents on exact restatements of structural optimization ben… | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2612.08264) |  | 2026-12-08 |
| AutoResearch Arena | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.10395) | [agentos-openlab/autoresearch-arena](https://github.com/agentos-openlab/autoresearch-arena) | 2026-12-08 |
| DexUnison | coding | 2026 | [arXiv](https://arxiv.org/abs/2612.03165) |  | 2026-12-04 |
| LaunderBench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.38579) | [Jiajun-Jiao/launderbench](https://github.com/Jiajun-Jiao/launderbench) | 2026-12-01 |
| AutoAlphaBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2611.37610) |  | 2026-11-30 |
| EvoLink-Bench | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2611.34400) |  | 2026-11-26 |
| DRBench Pro | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.34852) | [ZJU-REAL/DRBenchPro](https://github.com/ZJU-REAL/DRBenchPro) | 2026-11-26 |
| RecurSciBench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2611.32508) |  | 2026-11-25 |
| WingBench | coding | 2026 | [arXiv](https://arxiv.org/abs/2611.28418) |  | 2026-11-24 |
| TwinLab-Bench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2611.26248) |  | 2026-11-20 |
| LINEAGE | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2611.25845) |  | 2026-11-20 |
| ClosureBench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.26335) |  | 2026-11-20 |
| RSIBench-Infra | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2611.24395) |  | 2026-11-19 |
| Where Does Hindsight Enter Clinical Agent Benchmarks? An Audit of Simulators an… | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.22241) |  | 2026-11-18 |
| Security of Deep Research Agents | coding | 2026 | [arXiv](https://arxiv.org/abs/2611.20045) |  | 2026-11-17 |
| tau2-bench | coding | 2026 | [arXiv](https://arxiv.org/abs/2611.14581) |  | 2026-11-14 |
| RSI-PDEbench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2611.14949) |  | 2026-11-13 |
| Toward Autonomous RTL and Synthesis Optimization: Benchmarking and Self-Improvi… | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2611.13713) |  | 2026-11-11 |
| ARE-bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.14364) |  | 2026-11-11 |
| DeepResearch RewardBench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.10156) |  | 2026-11-10 |
| Causal Discovery Bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.09934) | [mshen1019/causal-discovery-bench](https://github.com/mshen1019/causal-discovery-bench) | 2026-11-10 |
| What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benc… | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2611.08522) |  | 2026-11-09 |
| Flex-RSI | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2611.08946) |  | 2026-11-09 |
| CompressionBench | coding | 2026 | [arXiv](https://arxiv.org/abs/2611.06858) |  | 2026-11-05 |
| When Agent Evaluation Becomes Unreliable | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2610.16067) |  | 2026-11-03 |
| VibeTraining-Bench | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.26342) | [D2I-ai/VibeTraining-Bench](https://github.com/D2I-ai/VibeTraining-Bench) | 2026-11-03 |
| TSFLab | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.40901) | [D2I-Group/TSFLab](https://github.com/D2I-Group/TSFLab) | 2026-11-03 |
| TruthInsightBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2609.05079) | [TruthInsight-stack/TruthInsightBench](https://github.com/TruthInsight-stack/TruthInsightBench) | 2026-11-03 |
| Trace Evolution Bench | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.15055) |  | 2026-11-03 |
| Testing-Driven Reliability Audit of Trajectory-Based Early Outcome Prediction f… | coding | 2026 | [arXiv](https://arxiv.org/abs/2609.25647) |  | 2026-11-03 |
| SWE-bench-Style | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.39417) |  | 2026-11-03 |
| StableEval Arena | coding | 2026 | [arXiv](https://arxiv.org/abs/2609.18949) |  | 2026-11-03 |
| SoundnessBench | ai-rnd | 2026 | [arXiv](https://arxiv.org/abs/2605.30329) |  | 2026-11-03 |
| SelfImprove-Bench | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2611.02797) |  | 2026-11-03 |
| SEABench | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2609.35596) |  | 2026-11-03 |
| Sci$Π$vot | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2610.21082) |  | 2026-11-03 |
| Sci-MMR | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2609.11243) |  | 2026-11-03 |
| RSI Arena | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2610.33624) |  | 2026-11-03 |
| RobotAgentBench | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2610.34649) |  | 2026-11-03 |
| ResearchClawBench | general-agent | 2026 |  | [InternScience/ResearchClawBench](https://github.com/InternScience/ResearchClawBench) | 2026-11-03 |
| RATIO | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2608.27394) |  | 2026-11-03 |
| ProteinGeoBench | scientific-discovery | 2026 | [arXiv](https://arxiv.org/abs/2610.26829) | [Protege-AI/ProteinGeoBench](https://github.com/Protege-AI/ProteinGeoBench) | 2026-11-03 |
| ProjectionBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2605.30284) |  | 2026-11-03 |
| PostTrainBench | ai-rnd | 2026 | [arXiv](https://arxiv.org/abs/2603.08640) |  | 2026-11-03 |
| ParetoRSI-Gym | ml-engineering | 2026 | [arXiv](https://arxiv.org/abs/2610.34386) |  | 2026-11-03 |
| PAPERBENCHX | paper-replication | 2026 | [arXiv](https://arxiv.org/abs/2610.39744) |  | 2026-11-03 |
| Novel or Not? PatEx-Gym | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2610.33503) |  | 2026-11-03 |
| More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Cu… | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2610.40758) |  | 2026-11-03 |
| MMPostTrainBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2610.05398) | [sod1010/MMPostTrainBench](https://github.com/sod1010/MMPostTrainBench) | 2026-11-03 |
| MedHopQA | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2605.12361) |  | 2026-11-03 |
| M4Bench | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.37459) | [hannesill/m4](https://github.com/hannesill/m4) | 2026-11-03 |
| LifeSearch | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2610.18092) |  | 2026-11-03 |
| Identical Runs, Different Results | coding | 2026 | [arXiv](https://arxiv.org/abs/2609.33812) | [earino/identical-runs-different-results](https://github.com/earino/identical-runs-different-results) | 2026-11-03 |
| GameReplica | coding | 2026 | [arXiv](https://arxiv.org/abs/2609.22308) |  | 2026-11-03 |
| From Scientific Observations to Mechanisms: Benchmarking Hypothesis Generation… | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2610.05197) |  | 2026-11-03 |
| From Evaluation to Evolution | self-improvement | 2026 | [arXiv](https://arxiv.org/abs/2610.41210) |  | 2026-11-03 |
| FALSIFYBENCH | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2606.04751) |  | 2026-11-03 |
| EvoCowork | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.14828) | [DeepThinkingZhouLiu/cowork-evolution-benchmark](https://github.com/DeepThinkingZhouLiu/cowork-evolution-benchmark) | 2026-11-03 |
| EmbodiedCLBench | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.13021) |  | 2026-11-03 |
| DrugTargetWorld | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2610.09558) | [sammargolis/DrugTargetWorld](https://github.com/sammargolis/DrugTargetWorld) | 2026-11-03 |
| DataSense-Bench | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.12190) | [DataSense-Bench/DataSense-Bench](https://github.com/DataSense-Bench/DataSense-Bench) | 2026-11-03 |
| CentaurBench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2608.18554) |  | 2026-11-03 |
| Can Coding Agents Reproduce Official Statistics? Metadata, Retry Budget and the… | coding | 2026 | [arXiv](https://arxiv.org/abs/2609.22222) |  | 2026-11-03 |
| Beyond Watching and Searching | coding | 2026 | [arXiv](https://arxiv.org/abs/2610.31158) | [marinero4972/OmniDR-Bench](https://github.com/marinero4972/OmniDR-Bench) | 2026-11-03 |
| Benchmarking Automated Security Patch Backporting: How Far Are We? | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2608.17671) |  | 2026-11-03 |
| Benchmarking Argumentative Behaviour of LLMs: A Study of Defences Against Chara… | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2609.28673) |  | 2026-11-03 |
| Benchmarking and Error Analysis of Deep Search and Deep Research LLM Agents | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2610.29346) |  | 2026-11-03 |
| awesome-ai-auto-research | general-agent | 2026 |  | [worldbench/awesome-ai-auto-research](https://github.com/worldbench/awesome-ai-auto-research) | 2026-11-03 |
| Auto-Research Arena | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2610.35866) | [Auto-Research-Arena/auto-research-arena](https://github.com/Auto-Research-Arena/auto-research-arena) | 2026-11-03 |
| Auto-MD-bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2610.25069) | [Edwin0080/Auto-MD-bench](https://github.com/Edwin0080/Auto-MD-bench) | 2026-11-03 |
| ARAC | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2608.12788) |  | 2026-11-03 |
| AgentIdeaBench | research-ideation | 2026 | [arXiv](https://arxiv.org/abs/2609.07611) | [HKUST-KnowComp/AgentIdeaBench](https://github.com/HKUST-KnowComp/AgentIdeaBench) | 2026-11-03 |
| Agentic Commerce Bench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2609.35886) | [BuildWithGordonAI/agentcommercebench](https://github.com/BuildWithGordonAI/agentcommercebench) | 2026-11-03 |
| AFDBench | general-agent | 2026 | [arXiv](https://arxiv.org/abs/2608.24954) |  | 2026-11-03 |
| Adversarial Fast-Moving Real-World Domains as Test Beds for Benchmarking AI Sci… | paper-replication | 2026 | [arXiv](https://arxiv.org/abs/2608.03569) |  | 2026-11-03 |
| When AI Co-Scientists Fail | research-ideation | 2025 | [arXiv](https://arxiv.org/abs/2505.11855) |  | 2026-11-03 |
| TimeSeriesGym | ml-engineering | 2025 | [arXiv](https://arxiv.org/abs/2505.13291) | [moment-timeseries-foundation-model/TimeSeriesGym](https://github.com/moment-timeseries-foundation-model/TimeSeriesGym) | 2026-11-03 |
| SGI-Bench | scientific-discovery | 2025 |  | [InternScience/SGI-Bench](https://github.com/InternScience/SGI-Bench) | 2026-11-03 |
| PhysGym | scientific-discovery | 2025 |  | [principia-ai/PhysGym](https://github.com/principia-ai/PhysGym) | 2026-11-03 |
| HeurekaBench | scientific-discovery | 2025 |  | [mlbio-epfl/HeurekaBench](https://github.com/mlbio-epfl/HeurekaBench) | 2026-11-03 |
| EXP-Bench | ai-rnd | 2025 | [arXiv](https://arxiv.org/abs/2505.24785) | [Just-Curieous/Curie](https://github.com/Just-Curieous/Curie) | 2026-11-03 |
| deep_research_bench | general-agent | 2025 |  | [Ayanami0730/deep_research_bench](https://github.com/Ayanami0730/deep_research_bench) | 2026-11-03 |
| BaisBench | general-agent | 2025 |  | [EperLuo/BaisBench](https://github.com/EperLuo/BaisBench) | 2026-11-03 |
| ablation-bench | ai-rnd | 2025 |  | [ai-scientist-bench/ablation-bench](https://github.com/ai-scientist-bench/ablation-bench) | 2026-11-03 |

## 论文复现任务候选（自动构建）

共 184 个（难度提示：easy 9，hard 27，medium 148）。完整数据见 [`data/benchmark_tasks.jsonl`](../data/benchmark_tasks.jsonl)。

| 任务 | 论文 | 官方代码 | 难度 |
|---|---|---|---|
| `replicate:2612.50156` | [GROVE: Guiding Diverse Exploration for Autonomous Scientific Problem Solving](https://arxiv.org/abs/2612.50156) | [Misaka-N/GROVE](https://github.com/Misaka-N/GROVE) | medium |
| `replicate:2612.48285` | [ChemScientistBench: can AI agents work as computational chemists?](https://arxiv.org/abs/2612.48285) | [lfy-123/ChemScientistBench](https://github.com/lfy-123/ChemScientistBench) | medium |
| `replicate:2612.46397` | [Continual Self-Improvement for Personal Agents](https://arxiv.org/abs/2612.46397) | [modelscope/twinkle](https://github.com/modelscope/twinkle) | hard |
| `replicate:2612.46053` | [Cadence: bounded two-tempo recursive self-improvement in language-model agents](https://arxiv.org/abs/2612.46053) | [woodywff/cadence](https://github.com/woodywff/cadence) | medium |
| `replicate:2612.42961` | [CORVA: Contract-Orchestrated Visual Agents for Machine Learning Engineering](https://arxiv.org/abs/2612.42961) | [CORVA-GPR/CORVA](https://github.com/CORVA-GPR/CORVA) | medium |
| `replicate:2612.41016` | [EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](https://arxiv.org/abs/2612.41016) | [zjukg/EvolvingResearch](https://github.com/zjukg/EvolvingResearch) | medium |
| `replicate:2612.39806` | [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](https://arxiv.org/abs/2612.39806) | [CellScientist/CellScientist](https://github.com/CellScientist/CellScientist) | medium |
| `replicate:2612.37570` | [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) | [microsoft/FocalRL](https://github.com/microsoft/FocalRL) | hard |
| `replicate:2612.34105` | [From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging](https://arxiv.org/abs/2612.34105) | [Day333/ThermArena](https://github.com/Day333/ThermArena) | easy |
| `replicate:2612.32888` | [Code2Anything: Agent Harness and World Model Co-Evolution](https://arxiv.org/abs/2612.32888) | [AIGeeksGroup/Code2Anything](https://github.com/AIGeeksGroup/Code2Anything) | medium |
| `replicate:2612.32428` | [Measuring Trust in Persistent AI Memory: Access, Currency, Recall, and Private Memory for Teams of People and Agents](https://arxiv.org/abs/2612.32428) | [Achiral-AI/cognoscenti](https://github.com/Achiral-AI/cognoscenti) | medium |
| `replicate:2612.32030` | [Causality-Guided Proactive Research Agents for Personalized Medication Recommendation](https://arxiv.org/abs/2612.32030) | [lixiang-222/MedDR](https://github.com/lixiang-222/MedDR) | medium |
| `replicate:2612.29781` | [Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets](https://arxiv.org/abs/2612.29781) | [ProjectDXAI/math](https://github.com/ProjectDXAI/math), [ProjectDXAI/labrat](https://github.com/ProjectDXAI/labrat) | medium |
| `replicate:2612.28881` | [AdMuse Video: A Video Agent for End-to-End Advertising Video Production](https://arxiv.org/abs/2612.28881) | [Tencent/AdMuse](https://github.com/Tencent/AdMuse) | medium |
| `replicate:2612.29735` | [Virtual life from first principles and recursive self-improvement: eight virtual organs as case studies](https://arxiv.org/abs/2612.29735) | [ww20hust/virtual-organ-atlas](https://github.com/ww20hust/virtual-organ-atlas) | medium |
| `replicate:2612.25716` | [PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis](https://arxiv.org/abs/2612.25716) | [BaiCubed/PinPatch](https://github.com/BaiCubed/PinPatch) | easy |
| `replicate:2612.23623` | [RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623) | [Novix-Lab/RSI-Index](https://github.com/Novix-Lab/RSI-Index) | hard |
| `replicate:2612.22689` | [Evaluating Recursive Self-Improvement for Agent Token Efficiency](https://arxiv.org/abs/2612.22689) | [junle-li/RSI-Efficiency](https://github.com/junle-li/RSI-Efficiency) | medium |
| `replicate:2612.22657` | [Multi-Agent Differentiable Simulators](https://arxiv.org/abs/2612.22657) | [murzua7/mads-jax](https://github.com/murzua7/mads-jax), [murzua7/MADS-Replication](https://github.com/murzua7/MADS-Replication) | medium |
| `replicate:2612.21970` | [ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970) | [facebookresearch/ArtRL](https://github.com/facebookresearch/ArtRL) | hard |
| `replicate:2612.21771` | [RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?](https://arxiv.org/abs/2612.21771) | [SAIL-Research-Lab/RSI-Drift](https://github.com/SAIL-Research-Lab/RSI-Drift) | medium |
| `replicate:2612.21492` | [Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492) | [SalmanAlfarisi5/uproot-aaai27](https://github.com/SalmanAlfarisi5/uproot-aaai27) | medium |
| `replicate:2612.21080` | [Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers](https://arxiv.org/abs/2612.21080) | [AIDAChip-Inc/Onus](https://github.com/AIDAChip-Inc/Onus) | medium |
| `replicate:2612.20375` | [QwenPaw-Data 2.0: An Agentic Data System for Reliable and Adaptive Enterprise Analytics](https://arxiv.org/abs/2612.20375) | [agentscope-ai/QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data) | medium |
| `replicate:2612.18769` | [RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement](https://arxiv.org/abs/2612.18769) | [hypervolve-ai/rsi-compass](https://github.com/hypervolve-ai/rsi-compass) | medium |
| `replicate:2612.18215` | [RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design](https://arxiv.org/abs/2612.18215) | [redai-studio/RedRSI-RL](https://github.com/redai-studio/RedRSI-RL) | hard |
| `replicate:2612.17996` | [Policy Placement and Evidence Access in Multi-Agent EHR Workflows](https://arxiv.org/abs/2612.17996) | [xinkaichen97/ehr-agents-handoff](https://github.com/xinkaichen97/ehr-agents-handoff) | medium |
| `replicate:2612.17801` | [How Humans Search the Scientific Landscape: Exploration, Impact, and Lessons for Autonomous AI Scientists](https://arxiv.org/abs/2612.17801) | [GeQinwen/Scientific-Landscape](https://github.com/GeQinwen/Scientific-Landscape) | medium |
| `replicate:2612.17067` | [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067) | [mfischetti-arch/cg-lateral](https://github.com/mfischetti-arch/cg-lateral) | easy |
| `replicate:2612.16674` | [Better at Tasks, Better at Self-Improvement? Controlling Collateral Regressions in Recursive Self-Improvement via Error Books](https://arxiv.org/abs/2612.16674) | [zampttt/rsi-recursion-audit](https://github.com/zampttt/rsi-recursion-audit) | easy |

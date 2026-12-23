# paper-taste digest — 2026-12-23

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 3078 kept in the last 14)

1. **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744)** — quality 61  
   Chongjun Tu, Wei Cheng, Peng Ye et al. · 2026-12-22  
   _why:_ strong baselines; code released; weights/data released; 45 pages; HF daily papers: 29 upvotes  
   > Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained…

2. **[BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://arxiv.org/abs/2612.35410)** — quality 64  
   Xintian Li, Zhishuai Zhang, Lu Jie · 2026-12-21  
   _why:_ mechanistic / causal analysis; negative results / limitations; contamination check; code released; HF daily papers: 25 upvotes  
   > Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability…

3. **[WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899)** — quality 60  
   DreamX Team, Yong Wang, Xiangxiang Chu et al. · 2026-12-22  
   _why:_ strong baselines; code released; HF daily papers: 86 upvotes  
   > As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex,…

4. **[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998)** — quality 62  
   Runyang Xia, Ziyi Zhang, Zihan Zhang et al. · 2026-12-21  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; 71 pages; HF daily papers: 25 upvotes; 32-author team  
   > Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime…

5. **[Exploiting Complementary Item Information for Generative Recommendation](https://arxiv.org/abs/2612.35385)** — quality 59  
   Zhongjin Zhang, Cong Fu, Jiazhi Xia · 2026-12-21  
   _why:_ strong baselines; controlled experiments; negative results / limitations; code released; HF daily papers: 15 upvotes  
   > Semantic IDs (SIDs) compress continuous item representations into discrete codes for generative recommendation. However, relying solely on a single SID limits the information available for prediction in two respects: a single SID space struggles to capture diverse item…

6. **[CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071)** — quality 60  
   Yongwei Chen, Zexin He, Zhi Hou et al. · 2026-12-21  
   _why:_ ablations; strong baselines; code released; HF daily papers: 39 upvotes  
   > Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the…

7. **[Scalable Supervised Optimal Transport of Gaussian Mixture Models](https://arxiv.org/abs/2612.37146)** — quality 53  
   Damin Kühn, Michael T. Schaub · 2026-12-22  
   _why:_ strong baselines; mechanistic / causal analysis; reproduction / replication; code released; accepted: NeurIPS  
   > Optimal Transport (OT) distances between probability distributions depend critically on the ground metric, which defines the cost of moving mass between observations. In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect…

8. **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)** — quality 56  
   Chang Nie, Xiaoyu Liu, Yuhao Ji et al. · 2026-12-21  
   _why:_ strong baselines; code released; HF daily papers: 66 upvotes  
   > Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o…

9. **[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947)** — quality 58  
   Deyao Hong, Yixuan Shi, Yuchun Chen et al. · 2026-12-21  
   _why:_ ablations; code released; HF daily papers: 17 upvotes; 33-author team; shared on X by 1 account  
   > Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict…

10. **[LITHE: Lattice-Indexed Twin Hadamard Encoding for Diffusion Personalization](https://arxiv.org/abs/2612.36193)** — quality 52  
   Jian Jiang, Oya Celiktutan, Yaohui Wang et al. · 2026-12-22  
   _why:_ strong baselines; code released; weights/data released; accepted: NeurIPS; 54 pages  
   > Diffusion personalization services maintain growing catalogues of LoRA adapters, but GPU memory limits how many can stay resident (about 150 rank-16 adapters on an A100 80 GB GPU running FLUX.1-dev). We introduce LITHE, a LoRA-compatible deployment representation that stores…

11. **[Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](https://arxiv.org/abs/2612.33656)** — quality 57  
   Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev · 2026-12-20  
   _why:_ strong baselines; code released; HF daily papers: 91 upvotes  
   > Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured…

12. **[LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans](https://arxiv.org/abs/2612.34577)** — quality 54  
   Yuheng Liu, Yuelin Xin, Baihan Yang et al. · 2026-12-21  
   _why:_ reproduction / replication; code released; HF daily papers: 44 upvotes  
   > We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor…

13. **[Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](https://arxiv.org/abs/2612.36222)** — quality 52  
   Xia Wang, Ziyan An, Meiyi Ma et al. · 2026-12-22  
   _why:_ strong baselines; variance / significance; code released; accepted: ICLR; 30 pages  
   > Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack…

14. **[AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://arxiv.org/abs/2612.37602)** — quality 49  
   Wangyu Feng, Ziyu Chen, Zheyuan Yang et al. · 2026-12-22  
   _why:_ contamination check; code released; HF daily papers: 19 upvotes  
   > We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with…

15. **[CMM-Adapter: Cross-Modal Mixture of Adapters for RGB-X Semantic Segmentation](https://arxiv.org/abs/2612.36613)** — quality 50  
   Jinpeng Chen, Lingfeng Wang, Weiqing Min et al. · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; accepted: AAAI  
   > RGB-X semantic segmentation addresses the limitation of RGB-only methods under adverse conditions by incorporating complementary modalities. Adapter-based methods emerge as a compelling solution to RGB-X semantic segmentation. However, existing cross-modal interactive adapters,…

16. **[KV Thickets: Task Experts from Random Prefix-Cache Perturbations](https://arxiv.org/abs/2612.37173)** — quality 50  
   Liyao Wu, Gutao Tao, Ruixuan Zhang et al. · 2026-12-22  
   _why:_ strong baselines; model-scale sweep; code released; accepted: ICLR  
   > Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown. We therefore introduce KV Thickets, which searches the neighborhood…

17. **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)** — quality 52  
   Baiyang Dai, Yuanda Xu · 2026-12-21  
   _why:_ strong baselines; mechanistic / causal analysis; contamination check; code released; HF daily papers: 5 upvotes  
   > Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside…

18. **[Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents](https://arxiv.org/abs/2612.35146)** — quality 53  
   Chubin Zhang, Zhibin Wang, He Zhu et al. · 2026-12-21  
   _why:_ strong baselines; code released; HF daily papers: 15 upvotes  
   > We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and…

19. **[PriorAdapt: A Design Space for Reliability-Aware Prior Conditioning in Medical Image Segmentation](https://arxiv.org/abs/2612.35931)** — quality 52  
   Chengyin Li, Qisheng He, Doris N. Rusu et al. · 2026-12-21  
   _why:_ strong baselines; variance / significance; code released; accepted: AAAI  
   > Patient-specific mask priors are increasingly available in adaptive medical segmentation, but their deployment-time reliability is non-stationary: a prior may be accurate for one case and stale, misregistered, or absent for the next. This exposes a safety-floor problem (prior…

20. **[Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](https://arxiv.org/abs/2612.35267)** — quality 52  
   Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen et al. · 2026-12-21  
   _why:_ strong baselines; contamination check; code released; 56 pages; HF daily papers: 3 upvotes  
   > One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary…

21. **[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811)** — quality 52  
   Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al. · 2026-12-21  
   _why:_ model-scale sweep; variance / significance; code released; weights/data released  
   > Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops…

22. **[Homogeneous Autoencoders: Magnitude-Preserving Representation Learning](https://arxiv.org/abs/2612.34479)** — quality 53  
   Ashley Turner · 2026-12-21  
   _why:_ strong baselines; theory; contamination check; code released; accepted: ICLR  
   > Standard nonlinear dimension-reduction methods do not in general guarantee preservation of observation magnitude, limiting their use in magnitude-sensitive tasks such as extreme-value analysis. We introduce the Homogeneous Autoencoder (HAE), whose encoder preserves a prescribed…

23. **[PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?](https://arxiv.org/abs/2612.33171)** — quality 56  
   Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng et al. · 2026-12-20  
   _why:_ strong baselines; contamination check; code released; accepted: ICLR; HF daily papers: 4 upvotes  
   > AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's…

24. **[Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings](https://arxiv.org/abs/2612.34766)** — quality 52  
   Dejan Dodić, Srđan Jovković, Dejan Blagojević · 2026-12-21  
   _why:_ ablations; model-scale sweep; reproduction / replication; code released; 31 pages  
   > Positional encodings of Transformers either fail beyond the training length or impose one fixed distance penalty on every input. We introduce Temporal Wave Intelligence (TWI), a decoder without positional embeddings. Each block feeds the sequence through damped complex…

25. **[lit-acquisition: An Open Multi-source Multilingual Biomedical Literature Acquisition System and Multi-Truth Coverage Study](https://arxiv.org/abs/2612.36477)** — quality 49  
   Zhengshuai Yang, Changyun Li, Guihu Zhao · 2026-12-22  
   _why:_ ablations; strong baselines; code released; weights/data released  
   > Variant classification in clinical genetics (e.g., ACMG/AMP) requires assembling evidence scattered across publisher databases, preprint servers, regional archives, and non-English journals. We present lit-acquisition, an open-source pipeline unifying 18+ providers behind one…


## Blog posts & lab write-ups (last 14 days)

1. **[Will Claude discover dark matter? No, but it can help (a lot)](https://www.anthropic.com/research/will-claude-discover-dark-matter)** — quality 61  
   Anthropic Research · 2026-12-22  
   _why:_ mechanistic / causal analysis; reproduction / replication; long-form (33k chars); source tier 1  
   > In this guest post, Ben Safdi, a theoretical particle physics professor at UC Berkeley who focuses on understanding the microscopic nature of dark matter, shares how he and his collaborators are using Claude to accelerate the process of discovering dark matter by developing the…

2. **[How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research)** — quality 65  
   Anthropic Research · 2026-12-21  
   _why:_ strong baselines; variance / significance; negative results / limitations; long-form (50k chars); source tier 1  
   > We share new data on how research work is changing at Anthropic. Humans increasingly act as managers of AI agents, and no area of our research is fully automated.

3. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 55  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 145 points ⚠ near-duplicate of a recent item (sim 0.65)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

4. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

5. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.

6. **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)** — quality 52  
   Google DeepMind · 2026-12-22  
   _why:_ source tier 2; shared on X by 2 accounts  
   > An early assessment of Google DeepMind’s built-in security oversight agent.

7. **[Progress on FlashProve: New features and improved efficiency](https://www.anthropic.com/research/progress-on-flashprove)** — quality 76  
   Anthropic Research · 2026-12-17  
   _why:_ theory; reproduction / replication; negative results / limitations; weights/data released; long-form (53k chars); source tier 1  
   > FlashProve is our open-source research prototype for proving that an AI provider's replies are consistent with the model it committed to. This release adds a faster prover, longer contexts, architecture hiding, and steps toward floating-point proofs.

8. **[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)** — quality 52  
   Mistral AI · 2026-12-22  
   _why:_ reproduction / replication; contamination check; weights/data released; source tier 3; Hacker News: 1 submission, 1509 points  
   > Mistral Discovery is our new research team for science. Open models, datasets and tools built with scientists in physics, chemistry and mathematics.

9. **[How many neurons does a model use to store someone’s birthday?](https://transformer-circuits.pub/2026/birthyears/index.html)** — quality 63  
   Transformer Circuits · 2026-12-19  
   _why:_ ablations; mechanistic / causal analysis; reproduction / replication; contamination check; source tier 1  
   > Some facts have an interpretable neuron, but many can't be understood by looking at one neuron at a time.

10. **[Embedding-free topic discovery in Google Shopping](https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/)** — quality 50  
   Google Research · 2026-12-22  
   _why:_ theory; mechanistic / causal analysis; negative results / limitations; contamination check; source tier 2 ⚠ hype: paradigm shift  
   > Machine Intelligence

11. **[Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)** — quality 55  
   anthropic.com · 2026-12-21  
   _why:_ mechanistic / causal analysis; long-form (43k chars); source tier 3; shared on X by 2 accounts; Hacker News: 1 submission, 1288 points; in newsletters: AINews, Don't Worry About the Vase (Zvi)  
   > More thorough, more perceptive models for the work teams do most. Claude Opus 5.6 brings new depth to complex coding and 3D design, and Claude Sonnet 5.6 can bring higher quality to everyday reports, reviews, and bug fixes.

12. **[A Code-Agnostic Streaming AI Decoder for Real-Time Quantum Error Correction](https://research.nvidia.com/publication/2026-12_code-agnostic-streaming-ai-decoder-real-time-quantum-error-correction)** — quality 47  
   NVIDIA Research · 2026-12-22  
   _why:_ strong baselines; mechanistic / causal analysis; negative results / limitations; source tier 2  
   > A Code-Agnostic Streaming AI Decoder for Real-Time Quantum Error Correction Realizing fault-tolerant quantum computation will require accurate real-time decoders and ongoing code innovation. However, many decoders target just one code family, operate offline, or process every…


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 55  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 145 points ⚠ near-duplicate of a recent item (sim 0.65)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

2. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

3. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.

4. **[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947)** — quality 58  
   Deyao Hong, Yixuan Shi, Yuchun Chen et al. · 2026-12-21  
   _why:_ ablations; code released; HF daily papers: 17 upvotes; 33-author team; shared on X by 1 account  
   > Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict…

5. **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)** — quality 52  
   Google DeepMind · 2026-12-22  
   _why:_ source tier 2; shared on X by 2 accounts  
   > An early assessment of Google DeepMind’s built-in security oversight agent.

6. **[Progress on FlashProve: New features and improved efficiency](https://www.anthropic.com/research/progress-on-flashprove)** — quality 76  
   Anthropic Research · 2026-12-17  
   _why:_ theory; reproduction / replication; negative results / limitations; weights/data released; long-form (53k chars); source tier 1  
   > FlashProve is our open-source research prototype for proving that an AI provider's replies are consistent with the model it committed to. This release adds a faster prover, longer contexts, architecture hiding, and steps toward floating-point proofs.

7. **[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)** — quality 52  
   Mistral AI · 2026-12-22  
   _why:_ reproduction / replication; contamination check; weights/data released; source tier 3; Hacker News: 1 submission, 1509 points  
   > Mistral Discovery is our new research team for science. Open models, datasets and tools built with scientists in physics, chemistry and mathematics.

8. **[Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)** — quality 55  
   anthropic.com · 2026-12-21  
   _why:_ mechanistic / causal analysis; long-form (43k chars); source tier 3; shared on X by 2 accounts; Hacker News: 1 submission, 1288 points; in newsletters: AINews, Don't Worry About the Vase (Zvi)  
   > More thorough, more perceptive models for the work teams do most. Claude Opus 5.6 brings new depth to complex coding and 3D design, and Claude Sonnet 5.6 can bring higher quality to everyday reports, reviews, and bug fixes.

9. **[An update on OpenAI’s approach to safety cases](https://openai.com/index/openai-safety-cases-update)** — quality 46  
   OpenAI · 2026-12-22  
   _why:_ mechanistic / causal analysis; source tier 3; shared on X by 3 accounts; Hacker News: 1 submission, 72 points ⚠ hype: unprecedented  
   > OpenAI uses safety cases to decide when to start or pause a training run. We explain how teams assess alignment, containment, and monitoring.

10. **[Open-Source Agent Evaluation Platform](https://metr.org/blog/2026-12-17-hawk/)** — quality 65  
   METR · 2026-12-17  
   _why:_ strong baselines; mechanistic / causal analysis; contamination check; source tier 1; shared on X by 1 account  
   > METR maintains Hawk , an open-source AI evaluation platform: infrastructure for running large-scale and long-duration agentic evaluations, in which an AI model uses tools over many steps to complete a task. Hawk is already used by multiple organizations, including the EU AI…

11. **[Introducing OpenAI Voyager](https://openai.com/index/voyager)** — quality 45  
   OpenAI · 2026-12-21  
   _why:_ strong baselines; mechanistic / causal analysis; contamination check; source tier 3; shared on X by 4 accounts; Hacker News: 1 submission, 644 points ⚠ hype: groundbreaking, remarkably, unprecedented  
   > OpenAI Voyager is a new program giving companies and researchers access to the next major leaps in AI capabilities to solve longstanding problems and achieve previously impossible results.

12. **[Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)** — quality 56  
   OpenAI · 2026-12-18  
   _why:_ ablations; strong baselines; variance / significance; negative results / limitations; source tier 3; shared on X by 2 accounts  
   > OpenAI measures human oversight in AI research, tracking the decisions Codex makes when designing experiments and how often researchers can identify them.

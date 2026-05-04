# Artificial Intelligence Fields

This guide organizes artificial intelligence into major fields and subfields. At the lowest level, each area includes a short note on newer or currently trending concepts and research directions, based on public sources current as of **May 4, 2026**.

For topic-by-topic paper lists, see [reading_lists/README.md](/Users/yinuozhao/Desktop/General/ai_beginner_guide/reading_lists/README.md).

## 1. Artificial Intelligence

### 1.1 Core Learning Paradigms

#### 1.1.1 Machine Learning

##### 1.1.1.1 Supervised Learning
Supervised learning is still the standard approach for prediction and classification tasks such as fraud detection, medical diagnosis support, and recommendation systems. Recent work is less about inventing the basic paradigm and more about making models smaller, more efficient, more robust, and easier to adapt with limited labeled data. A major trend is combining supervised fine-tuning with synthetic data and automated evaluation pipelines.

##### 1.1.1.2 Unsupervised and Self-Supervised Learning
Self-supervised learning remains one of the most important foundations of modern AI because it lets models learn from huge amounts of unlabeled text, images, audio, and video. Current research is pushing toward richer pretraining across multiple modalities, longer context windows, and better latent representations that can transfer into reasoning, planning, and perception tasks. In practice, this area powers most frontier foundation models.

##### 1.1.1.3 Reinforcement Learning
Reinforcement learning has become especially prominent again through post-training of reasoning models and agents. A trending direction is using reinforcement learning not just for game-playing or robotics, but for improving multi-step problem solving, tool use, instruction following, and autonomous behavior in digital environments. Researchers are also focusing on verifiable rewards, rubric-based rewards, and safer exploration.

#### 1.1.2 Generative Modeling

##### 1.1.2.1 Large Language Models
Large language models are currently the most visible branch of generative AI. The newest trend is the shift from simple chatbots toward reasoning-focused models, longer-horizon task completion, and models that can actively use tools, code, search, and external memory. Research is also moving toward stronger instruction following, lower hallucination rates, and domain-specific adaptation for science, law, medicine, and software.

##### 1.1.2.2 Multimodal Models
Multimodal AI works across text, images, audio, video, and sometimes actions. One of the biggest current shifts is from models that merely "see" images to models that reason with them, ground answers in visual evidence, and connect perception to action. This area is central to assistants that can understand screenshots, documents, diagrams, voice, and live environments together.

##### 1.1.2.3 Image, Video, and Audio Generation
Image generation is now a mature public-facing technology, but the cutting edge has moved toward higher controllability, video generation, editing, consistency across scenes, and integration with 3D or simulation workflows. Diffusion-based systems remain influential, while newer work increasingly blends diffusion, transformers, and multimodal control methods. In audio, expressive speech generation and voice interaction remain especially active.

### 1.2 Perception and Understanding

#### 1.2.1 Computer Vision

##### 1.2.1.1 Image Understanding
Computer vision is increasingly merging with large multimodal models instead of remaining a fully separate stack. Trending topics include better grounding, counting, diagram understanding, OCR-heavy reasoning, and reducing visual hallucinations. Researchers are also pushing models to move beyond object recognition toward causal and physical understanding of scenes.

##### 1.2.1.2 Video Understanding
Video understanding is becoming more important because many real-world tasks depend on time, motion, and causality rather than single images. A major research trend is temporal reasoning: predicting what happens next, understanding intent, and answering counterfactual or planning questions from video. This is especially relevant for robotics, surveillance, sports analytics, and embodied agents.

#### 1.2.2 Speech and Audio AI

##### 1.2.2.1 Speech Recognition and Spoken Dialogue
Speech AI is moving from simple transcription toward full spoken assistants that can listen, reason, interrupt naturally, and respond with low latency. Current trends include end-to-end voice agents, multilingual speech interaction, emotional or conversational prosody, and more natural turn-taking. This area is becoming tightly integrated with multimodal assistants rather than staying as a standalone speech pipeline.

### 1.3 Decision-Making and Action

#### 1.3.1 AI Agents

##### 1.3.1.1 Tool-Using Agents
Agents are one of the clearest current trends in AI. Instead of only generating text, these systems break goals into steps, call tools, browse software, write code, retrieve data, and monitor their own progress. Current research is focused on planning, memory, self-correction, multi-agent coordination, and how to evaluate success on realistic computer tasks.

##### 1.3.1.2 Retrieval-Augmented and Enterprise Agents
In business settings, a major trend is connecting language models to private documents, databases, APIs, and workflows. The research challenge is no longer just retrieval, but reliable grounded reasoning over enterprise knowledge, permission-aware access, and action-taking under human oversight. Many real deployments now combine retrieval, tool use, and workflow automation into a single agentic system.

#### 1.3.2 Robotics and Physical AI

##### 1.3.2.1 Vision-Language-Action Models
Robotics is increasingly being shaped by vision-language-action models that connect perception, language instructions, and motor behavior. The trending idea is to build more general-purpose robots that can adapt to new tasks from natural-language prompts instead of relying on narrow task-specific programming. Safety, dexterity, and transfer from simulation to the real world remain core open problems.

##### 1.3.2.2 Embodied Reasoning
Embodied AI studies systems that learn by acting in physical or simulated environments. Current research is emphasizing common-sense interaction with the world, long-horizon task execution, and grounding abstract language in physical consequences. This area sits at the intersection of robotics, reinforcement learning, computer vision, and world modeling.

#### 1.3.3 World Models and Simulation

##### 1.3.3.1 Predictive World Models
World models try to simulate how environments change over time and how actions affect future states. This has become a hot topic because it offers a path toward better planning, robotics, game generation, and training agents in synthetic environments. A strong trend is toward interactive generated worlds rather than static outputs, which makes this area increasingly relevant to both physical AI and AI for games.

### 1.4 Trustworthy and Responsible AI

#### 1.4.1 Alignment and Safety

##### 1.4.1.1 Behavioral Safety and Alignment
As models become more agentic, alignment research is shifting from single answers to long-running behavior. Trending topics include hidden objectives, specification gaming, misuse resistance, model autonomy, and safer refusal behavior in high-risk domains. Another major direction is building better safeguards for systems that can use tools, browse the web, or operate software on a user's behalf.

##### 1.4.1.2 AI Evaluation and Red Teaming
Evaluation is now a major research field of its own. Researchers are building broader benchmarks, automated auditing tools, and adversarial testing systems that probe models for dangerous capabilities, deception, brittleness, or reliability failures. The trend is toward continuous evaluation in realistic environments rather than one-time benchmark scores.

#### 1.4.2 Interpretability and Explainability

##### 1.4.2.1 Mechanistic Interpretability
Mechanistic interpretability tries to understand how models actually compute internally, rather than only measuring outputs. This area is trending because advanced AI systems are still largely black boxes, and researchers want to identify internal concepts, circuits, and failure patterns before models become even more capable. It is increasingly connected to auditing, alignment, and model debugging.

##### 1.4.2.2 Explainable AI in High-Stakes Domains
Explainable AI remains important in medicine, finance, government, and law, where people need reasons they can inspect and challenge. The newer direction is combining strong predictive models with explanations that are actually useful for human decision-making, instead of relying on shallow importance scores alone. Reliability, calibration, and human trust are central concerns here.

### 1.5 AI for Science and Specialized Domains

#### 1.5.1 Scientific Discovery

##### 1.5.1.1 AI for Biology, Chemistry, and Physics
AI for science is moving from literature assistance toward hypothesis generation, experiment planning, and domain-specific reasoning. A major trend is using frontier models as research copilots for biology, chemistry, mathematics, and physics, with growing interest in whether they can accelerate real scientific discovery rather than just summarize papers. Benchmarks for expert-level scientific reasoning have become much more important recently.

##### 1.5.1.2 Drug Discovery and Materials Science
Drug discovery and materials research are strong application areas because they benefit from prediction, simulation, search, and large-scale pattern recognition. Current trends include multimodal lab data integration, molecular design, and coupling AI models with simulation pipelines and automated experiments. The big question is how to turn promising model outputs into experimentally validated breakthroughs.

#### 1.5.2 Software and Code Intelligence

##### 1.5.2.1 Code Generation and Agentic Coding
Code models are shifting from autocomplete toward full software agents that can inspect repositories, edit files, run tests, and reason across long engineering tasks. A newer research direction is giving models richer "world knowledge" of execution environments, such as interpreters, containers, tools, and feedback loops. This makes coding a major testbed for planning, reasoning, and agent design.

## 2. Big-Picture Trends Across AI

- **From single-turn answers to agents:** AI is moving from question answering toward systems that plan, act, use tools, and complete workflows.
- **From text-only to multimodal:** Modern systems increasingly combine language with images, audio, video, and actions.
- **From perception to reasoning:** Benchmarks and products now emphasize multi-step reasoning, grounded decisions, and long-horizon task completion.
- **From digital AI to physical AI:** Robotics, embodied agents, and world models are becoming much more central.
- **From model quality to system reliability:** Evaluation, alignment, auditing, and interpretability are now first-class research areas, not side concerns.
- **From general demos to domain impact:** Science, healthcare, enterprise automation, and coding are becoming some of the most important real-world proving grounds.

## 3. Sources for the "Trending Topics" Notes

- Stanford HAI, **2025 AI Index Report**: <https://hai.stanford.edu/ai-index/2025-ai-index-report>
- OpenAI, **Computer-Using Agent** (January 23, 2025): <https://openai.com/index/computer-using-agent/>
- OpenAI, **Thinking with images** (April 16, 2025): <https://openai.com/index/thinking-with-images/>
- Google DeepMind, **Gemini Robotics** (March 12, 2025): <https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/>
- Google DeepMind, **Genie 3: A new frontier for world models** (August 5, 2025): <https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/>
- Anthropic, **Auditing language models for hidden objectives** (March 13, 2025): <https://www.anthropic.com/research/auditing-hidden-objectives/>
- Anthropic, **Petri: An open-source auditing tool to accelerate AI safety research** (October 6, 2025): <https://www.anthropic.com/research/petri-open-source-auditing>
- Anthropic Alignment Science, **Stress-testing model specs reveals character differences among language models** (October 24, 2025): <https://alignment.anthropic.com/2025/stress-testing-model-specs/>
- OpenAI, **Evaluating AI's ability to perform scientific research tasks** (December 16, 2025): <https://openai.com/index/frontierscience//>
- OpenAI, **OpenAI for Science**: <https://openai.com/science/>
- Meta AI, **ASTRO: Teaching Language Models to Reason by Reflecting and Backtracking In-Context** (July 2, 2025): <https://ai.meta.com/research/publications/astro-teaching-language-models-to-reason-by-reflecting-and-backtracking-in-context/>
- Meta AI, **CausalVQA** (June 11, 2025): <https://ai.meta.com/research/publications/causalvqa-a-physically-grounded-causal-reasoning-benchmark-for-video-models/>
- Meta AI, **CWM: An Open-Weights LLM for Research on Code Generation with World Models** (September 24, 2025): <https://ai.meta.com/research/publications/cwm-an-open-weights-llm-for-research-on-code-generation-with-world-models/>

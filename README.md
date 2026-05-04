# AI Beginner Guide

An `.md`-first beginner guide to artificial intelligence, organized by field and supported by topic-based paper reading lists.

This repository is designed for readers who want:

- a high-level map of the AI landscape,
- a clean starting point for self-study,
- and curated paper lists for major subfields.

## What Is In This Repo

- [artificial_intelligence_fields.md](./artificial_intelligence_fields.md)
  A structured overview of artificial intelligence, divided into major fields and subfields. At the lowest level, each topic includes short notes on newer or trending concepts.

- [reading_lists/README.md](./reading_lists/README.md)
  An index of topic-specific reading lists.

- `reading_lists/*.md`
  Separate reading guides for major AI topics, each with around 10 recommended papers and short notes on why they matter.

## Suggested Path

If you are new to AI, a good reading order is:

1. [Artificial Intelligence Fields](./artificial_intelligence_fields.md)
2. [Foundation Models and Self-Supervised Learning](./reading_lists/foundation_models_and_self_supervised_learning.md)
3. [Large Language Models and Reasoning](./reading_lists/large_language_models_and_reasoning.md)
4. [Multimodal AI](./reading_lists/multimodal_ai.md)
5. [Agents, Tool Use, and RAG](./reading_lists/agents_tool_use_and_rag.md)
6. Then branch into robotics, safety, interpretability, science, or code intelligence based on your interests.

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── artificial_intelligence_fields.md
└── reading_lists/
    ├── README.md
    ├── foundation_models_and_self_supervised_learning.md
    ├── large_language_models_and_reasoning.md
    ├── multimodal_ai.md
    ├── generative_media.md
    ├── agents_tool_use_and_rag.md
    ├── robotics_and_embodied_ai.md
    ├── world_models_and_model_based_ai.md
    ├── alignment_safety_and_evaluation.md
    ├── mechanistic_interpretability.md
    ├── ai_for_science_and_molecular_discovery.md
    └── code_intelligence_and_software_agents.md
```

## Scope

This repo is intentionally lightweight:

- no build step,
- no docs framework,
- no notebook dependency,
- just readable Markdown files.

The goal is clarity and portability. Everything should display cleanly on GitHub.

## Who This Is For

- beginners building their first mental model of AI,
- students planning a self-study sequence,
- engineers who want a compact map of modern AI areas,
- and curious readers looking for paper recommendations without a lot of setup.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

This repository is available under the [MIT License](./LICENSE).

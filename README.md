# Language Models and Agents Survey

### Retrieval, memory and tool-using agents

**Explore retrieval-augmented generation, agent memory, tool use and efficient inference through method explanations, worked equations and thematic paper notes linked to original sources.**

English | [中文](<README_ZH.md>)

[Review](<%E7%BB%BC%E8%BF%B0.md>) · [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) · [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) · [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>)

![Literature learning map](<assets/cover.svg>)

*Concept diagram of the review workflow.*

## Start reading

The study documents and thematic paper discussions are written in **Chinese**. This English entry point describes their scope and navigation.

1. Follow the [reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) for prerequisites and small worked examples.
2. Read the [field review](<%E7%BB%BC%E8%BF%B0.md>) for the research map, methods, equations and limitations.
3. Compare [representative and recent research](<%E7%BB%BC%E8%BF%B0.md#representative-research>), then consult the [catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) and individual thematic paper discussions.

No software installation is required. Markdown equations are intended for a math-capable renderer such as GitHub.

## Contents and evidence

| Material | Purpose |
| --- | --- |
| [Field review](<%E7%BB%BC%E8%BF%B0.md>) | Research questions, methods, formulas and evidence boundaries |
| [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) | Foundational and recent directions, with source links |
| [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) | General learning stages and verification exercises |
| [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) | 43 primary-domain papers, 92 cross-domain papers, 0 additional reading references |
| [Bibliography](<bibliography.json>) | Public titles, index years, classifications, evidence levels and source links |

The cards cover 15 full-text-section checks, 84 abstract-level checks, and 36 title-only entries. Full-text entries specify the sections checked; abstract entries summarize reported scope, and title-only entries identify reading leads. Detailed method and result claims require the cited sections and versions.

The verification cutoff is **2026-10-02**. This curated reading review selects papers for research-method learning and continues to evolve. Index years, preprint versions and formal publication dates may differ; paper-level notes state these distinctions. Coverage overlaps with related field repositories, so counts across repositories cannot be added as unique papers.

## Sources and corrections

The reviews are educational summaries with links to original papers and official publication pages. Paper titles and research credit remain with their authors. Original papers can be consulted through the source links. Numerical or theoretical claims should be checked against the cited version and its assumptions. Corrections should identify the paper, version and supporting source.


## Read by research theme

Papers are grouped into chapters; each entry uses its full original title. The discussions are written in Chinese.

- [检索增强生成与知识组织](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/01-%E6%A3%80%E7%B4%A2%E5%A2%9E%E5%BC%BA%E7%94%9F%E6%88%90%E4%B8%8E%E7%9F%A5%E8%AF%86%E7%BB%84%E7%BB%87.md>)（11）
- [工具使用与智能体协作](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/02-%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E4%B8%8E%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C.md>)（23）
- [多模态理解与感知](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/03-%E5%A4%9A%E6%A8%A1%E6%80%81%E7%90%86%E8%A7%A3%E4%B8%8E%E6%84%9F%E7%9F%A5.md>)（18）
- [模型训练与高效推理](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/04-%E6%A8%A1%E5%9E%8B%E8%AE%AD%E7%BB%83%E4%B8%8E%E9%AB%98%E6%95%88%E6%8E%A8%E7%90%86.md>)（27）
- [模型安全与可靠评估](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/05-%E6%A8%A1%E5%9E%8B%E5%AE%89%E5%85%A8%E4%B8%8E%E5%8F%AF%E9%9D%A0%E8%AF%84%E4%BC%B0.md>)（31）
- [语言模型的领域应用](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/06-%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E7%9A%84%E9%A2%86%E5%9F%9F%E5%BA%94%E7%94%A8.md>)（25）

## Export references

Create a UTF-8 RIS file from selected paper IDs in reading order. Omit the IDs to export the entire catalog. Each record includes its title, source link and research domains. The catalog year and evidence level are saved as a note.

```sh
python export_ris.py P001 P003 --output reading.ris
```

To narrow a reading list, repeat `--index-year` for any of several catalog years. `--domain` matches an exact primary or related label in `bibliography.json`. Evidence increases from `title` through `abstract` to `fulltext`. The filters apply together after ID selection and preserve its order. An empty result leaves the destination untouched.

```sh
python export_ris.py --index-year 2026 --min-evidence abstract --domain "可信机器学习" --output filtered.ris
```

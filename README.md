<h1>
  <picture>
    <source media="(max-width: 543px) and (prefers-color-scheme: dark)" srcset="assets/profile-mobile-dark.png">
    <source media="(max-width: 543px)" srcset="assets/profile-mobile-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.png">
    <img src="assets/profile-light.png" alt="Daniel Glynn-Roe" width="1320">
  </picture>
</h1>

**Dual-qualified lawyer and data scientist** · **AI Technical Engineer** · Melbourne, Australia

I work as an AI Technical Engineer, delivering a tailored AI systems rollout across a national company.  I build and evaluate tools for legal work, with a focus on the source behind an answer, the cases it gets wrong, and where the data goes.

[**Explore the portfolio ↗**](https://danielkgr.github.io/)

## Selected work

<p>
  <a href="https://github.com/Danielkgr/legislation-monitor#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-legislation-dark.png"><img src="assets/work-legislation-light.png"
    alt="Legislation Monitor. Run the fictional demo for comparing Australian Act compilations." width="412"></picture></a>
  <a href="https://danielkgr.github.io/auslawexam-bench/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-auslawexam-dark.png"><img src="assets/work-auslawexam-light.png"
    alt="AusLawExam-Bench. View published runs and audit answers and citation matches." width="412"></picture></a>
</p>

<p>
  <a href="https://github.com/Danielkgr/contract-clause-classifier/blob/HEAD/outputs/comparison_report.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-contracts-dark.png"><img src="assets/work-contracts-light.png"
    alt="Contract Clause Classifier. Read the comparison. Macro F1 on 56 CUAD test contracts was 0.818 hosted and 0.736 local." width="412"></picture></a>
  <a href="https://github.com/Danielkgr/intake-agent#results"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-intake-dark.png"><img src="assets/work-intake-light.png"
    alt="Intake Agent. Compare the two arms. Both arms matched all four scored fields on 30 of 30 synthetic cases." width="412"></picture></a>
</p>

<p>
  <a href="https://github.com/Danielkgr/legal-rag-evaluation#results"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-legal-rag-dark.png"><img src="assets/work-legal-rag-light.png"
    alt="Legal RAG Evaluation. See recorded examples. An earlier two-Act probe ranked the correct Act first for 7 of 8 queries." width="412"></picture></a>
  <a href="https://github.com/Danielkgr/local-llm-inference-notes#investigations"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/work-inference-dark.png"><img src="assets/work-inference-light.png"
    alt="Local LLM Inference Notes. Explore 20 investigations across two AMD workstations." width="412"></picture></a>
</p>

<details>
<summary><strong>Project write-ups and evidence</strong></summary>

### [Legislation Monitor](https://github.com/Danielkgr/legislation-monitor)

Compare two compilations of a fictional Act in the [offline demo](https://github.com/Danielkgr/legislation-monitor#quick-start).  The app watches Commonwealth and Victorian Acts.

### [Contract Clause Classifier](https://github.com/Danielkgr/contract-clause-classifier)

[Compare 12 clause types](https://github.com/Danielkgr/contract-clause-classifier/blob/HEAD/outputs/comparison_metrics.csv) across a hosted zero-shot model and locally fine-tuned RoBERTa.  Macro F1 was 0.818 and 0.736 respectively on 56 CUAD test contracts.

### [AusLawExam-Bench](https://github.com/Danielkgr/auslawexam-bench)

Inspect the [published runs](https://danielkgr.github.io/auslawexam-bench/) and follow each score back to the raw answer.  Citations the small authority corpus leaves unmatched need manual review.

### [Intake Agent](https://github.com/Danielkgr/intake-agent)

Read the [agent trace](https://github.com/Danielkgr/intake-agent/blob/HEAD/results/claude/records.jsonl) from a synthetic intake evaluation.  The agent and rules baseline tied at 30 of 30 on the four scored fields.

### [Legal RAG Evaluation](https://github.com/Danielkgr/legal-rag-evaluation)

See a [cited answer and an abstention](https://github.com/Danielkgr/legal-rag-evaluation/blob/HEAD/results/chat_demo.json) from the local pipeline.  The 36-question Fair Work Act set is provisional and awaits a run.

### [Local LLM Inference Notes](https://github.com/Danielkgr/local-llm-inference-notes)

Read how a [matched reference changed a performance finding](https://github.com/Danielkgr/local-llm-inference-notes/blob/HEAD/notes/05-the-control-that-killed-a-false-claim.md), alongside 19 other investigations and the tools used to run checks.

</details>

## Upstream contribution

> **[ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF/pull/12)** merged my fix for a crash when reading the dtype of an inference-mode GGUF tensor.

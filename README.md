<h1>
  <picture>
    <source media="(max-width: 543px) and (prefers-color-scheme: dark)" srcset="assets/profile-mobile-dark.png">
    <source media="(max-width: 543px)" srcset="assets/profile-mobile-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.png">
    <img src="assets/profile-light.png" alt="Daniel Glynn-Roe" width="1320">
  </picture>
</h1>

**Dual-qualified lawyer and data scientist · AI Technical Engineer · Melbourne, Australia**

I work as an AI Technical Engineer, delivering a tailored AI systems rollout across a national company.  I build and evaluate tools for legal work, with a focus on the source behind an answer, the cases it gets wrong, and where the data goes.

[Portfolio site](https://danielkgr.github.io/)

## Selected work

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

## Upstream contribution

[ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF/pull/12) merged my fix for a crash when reading the dtype of an inference-mode GGUF tensor.

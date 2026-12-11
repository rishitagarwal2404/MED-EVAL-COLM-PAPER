# MED-EVAL-COLM-PAPER
This repo consists of the official paper and the web for the paper titled "MED -EVAL: Clinical Fact Alignment for Efficient Medical Reasoning"


Abstract: Similar aggregate evaluation scores can mask clinical failure modes in
long-form medical answers. One response may omit an important finding,
another may reverse a negation, and a third may introduce an unsupported
treatment relation. We introduce M ED -E VAL, a fact-centric evaluation
framework with a typed representation, linked evidence, provenance-aware
one-to-one alignment, and optional fact-feedback post-training. It iden-
tifies supported, contradicted, unsupported, missing, audit-needed, and
duplicate assertions while retaining material qualifiers and source spans.
The framework is deliberately light on expert labeling: two medical experts
independently annotated every sample in a 35-sample expert set, and the
resulting consensus annotations provide few-shot supervision that boot-
straps an automatic, gate-checked feedback signal. This keeps expert effort
a fixed, one-time cost, not a per-example burden. In a paired study of
two compact-model families on four medical-QA datasets, fact-feedback
supervised fine-tuning (SFT) raises pooled supported-fact rate by 6.6 points
for Llama and 5.9 points for Qwen2.5 while reducing severe-error rate
by 3.3 and 3.0 points, respectively. On the 35-sample expert seed, the
learned extractor reaches κ = .84 against expert consensus, versus .43 for
the strongest answer-level baseline, and it cuts expert review time by 1.7-1.8
minutes per answer. We treat this as preliminary expert validation rather
than independent clinical validation.

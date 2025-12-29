Your logic is fundamentally sound, but it needs tightening for clarity, correctness, and credibility—especially to avoid sounding like you are “training on trust labels,” which you are not.

Below I first explain what needs correction, then give you a clean, improved version you can use verbatim on a slide or as spoken explanation.

Key points that needed correction / clarification

“Data about algorithm performance”
You must be careful here:

You are not learning whether crowdsourced data is trustworthy (no ground truth).

You are learning how humans interact with the framework (weights, disagreement, dominance effects, uncertainty outcomes).

Set Transformer training signal
The Set Transformer is not trained on trust labels.
It is calibrated using:

consistency across users,

stability of outputs,

dominance/interaction patterns,

reduction of spurious uncertainty or overconfidence.

Softmax is not a “free parameter” in the same sense
Softmax is a design choice; what’s being learned is how inputs map to unnormalised scores, not softmax itself.

k estimation via MCMC
Correct, but it should be clearly stated that:

MCMC estimates confidence, not trust labels.

It uses inter-user disagreement, not correctness.

Revised and improved version (clear, correct, interview-ready)

You can use this almost verbatim:

Proposed extension and next phase of development

A limitation of the current due diligence framework is the presence of several free parameters that users must specify (e.g., weight scaling, confidence level, uncertainty zone), even though our initial evaluations show that the default values perform well in the majority of cases.

In the next phase of development, we propose to reduce manual parameter tuning by introducing a human–AI learning layer, while still avoiding any reliance on labelled training data.

Specifically:

We propose to use a Set Transformer to learn unnormalised relative importance scores for checklist questions directly from user inputs.
This allows the system to capture interactions, redundancy, and contradictions between questions, which the current algorithm cannot model explicitly.

Although no ground-truth trust labels exist for specific crowdsourced data items, we can collect data on how users interact with the framework across many assessments, including:

ordinal responses (0–5),

user-assigned importance weights (0–100),

resulting uncertainty outcomes and stability of decisions.

This meta-level interaction data can be used to calibrate the Set Transformer parameters, improving how it maps:

ordinal responses,

human-assigned weights, and

their interactions
into robust relative importance scores.

Instead of relying on a single user, we recommend that multiple users (e.g., 30) independently apply the due diligence checklist to the same data item.
This enables the system to model consensus and disagreement explicitly.

We then apply Hamiltonian MCMC to the aggregated multi-user inputs to estimate a posterior distribution of the global confidence parameter 
𝑘
k, which reflects how much trust should be placed in the collective human judgement, rather than assuming a fixed confidence level.

Overall, this extension transforms the framework from a static, rule-based system into an evolving human–AI collaboration, where:

humans provide structured judgement,

AI learns how judgements interact,

and uncertainty is quantified and propagated transparently.

One-sentence version (if you need it on a slide)

The next phase replaces manual parameter tuning with a Set Transformer to learn context-aware relative importance and Bayesian MCMC to infer confidence from multi-user disagreement—without requiring any trust labels.

Final assessment

✅ Your core idea is correct

✅ The method remains label-free

✅ The extension is methodologically defensible

✅ This framing will be well received by an interview panel

If you want, next we can:

turn this into a single “Limitations & Future Work” slide, or

map this extension directly onto the slides you’re planning for the second half of the talk.


[Back](https://github.com/igheyas/5InterviewPreparation/wiki/My-Algo1)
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

<img width="1968" height="594" alt="image" src="https://github.com/user-attachments/assets/0b6f4fb8-e029-40e7-9415-7ce6fb116d8c" />
<img width="1692" height="558" alt="image" src="https://github.com/user-attachments/assets/3935918b-8d25-4a00-ad74-5cc6d1d64d8e" />
<img width="1754" height="1072" alt="image" src="https://github.com/user-attachments/assets/356f52b4-9db7-41b0-8845-6318383aab24" />
<img width="1764" height="784" alt="image" src="https://github.com/user-attachments/assets/5cd3cfa7-993e-40a5-baed-6460b2478f23" />
<img width="1446" height="734" alt="image" src="https://github.com/user-attachments/assets/981ba819-0634-4833-9600-5b97d6798da8" />
<img width="1824" height="1014" alt="image" src="https://github.com/user-attachments/assets/cbd7663a-7640-4f45-adaa-095b71be20d6" />
<img width="1730" height="1086" alt="image" src="https://github.com/user-attachments/assets/e0ab21db-4fb6-46f8-ad04-bd0501bef592" />
<img width="1802" height="948" alt="image" src="https://github.com/user-attachments/assets/3240cb2f-979c-46d4-9797-83323fa061da" />
<img width="1526" height="998" alt="image" src="https://github.com/user-attachments/assets/c13bb3ae-d46a-471d-8df3-c590415b04e2" />
<img width="1720" height="606" alt="image" src="https://github.com/user-attachments/assets/06d10d8a-8948-4d59-9aa0-5c5563e3bfa1" />
<img width="1528" height="678" alt="image" src="https://github.com/user-attachments/assets/2a3e0390-fb90-4296-a7f7-3c7fa48b497e" />
<img width="1368" height="664" alt="image" src="https://github.com/user-attachments/assets/ee9c6b54-6946-4185-97da-fca69080f279" />
<img width="1702" height="770" alt="image" src="https://github.com/user-attachments/assets/35774a2b-28cc-40e1-88d0-14104360f7d1" />
<img width="1730" height="706" alt="image" src="https://github.com/user-attachments/assets/285e251c-e0af-45c7-83d7-00f9988f9a04" />

<img width="1746" height="912" alt="image" src="https://github.com/user-attachments/assets/079765a9-e89f-4077-abda-fd9f2f32da2c" />


<img width="1102" height="206" alt="image" src="https://github.com/user-attachments/assets/7312a9f4-f3d6-4779-8a81-de6d26e580ed" />

<img width="1684" height="698" alt="image" src="https://github.com/user-attachments/assets/ba0f71e2-fd94-4539-89e2-277ea6002071" />

# [Back](https://github.com/igheyas/5InterviewPreparation/wiki/My-Algo1)
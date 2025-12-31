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
<img width="1192" height="354" alt="image" src="https://github.com/user-attachments/assets/3cf2b266-55ef-43b2-9bb9-68497c391cd4" />
<img width="1696" height="1024" alt="image" src="https://github.com/user-attachments/assets/fbf02841-b661-4276-9b92-75a01ca6df95" />
<img width="1502" height="868
# aaaaaaaaaaaaaa
<img width="1680" height="648" alt="image" src="https://github.com/user-attachments/assets/9724f71d-5a86-49f0-bc4f-f7112ec43022" />
" alt="image" src="https://github.com/user-attachments/assets/d81b97bc-562b-4da7-a93c-17446dae6e10" />
<img width="1898" height="896" alt="image" src="https://github.com/user-attachments/assets/8376760b-3810-48f5-83be-1bbcbedd7401" />

<img width="1184" height="432" alt="image" src="https://github.com/user-attachments/assets/ebaafdee-9378-4a51-8fae-fb794e20f9fa" />
<img width="1748" height="632" alt="image" src="https://github.com/user-attachments/assets/5dd0159c-d17c-4ee7-b353-590b7de8f802" />
<img width="1752" height="598" alt="image" src="https://github.com/user-attachments/assets/f3002b0f-948c-4a34-9243-2a1ad2830399" />
<img width="1534" height="722" alt="image" src="https://github.com/user-attachments/assets/4d9d483f-deb6-483e-9182-860cbc54eead" />
<img width="1304" height="708" alt="image" src="https://github.com/user-attachments/assets/8d525c46-9770-45be-be97-9cf7995fa1e5" />
<img width="1388" height="772" alt="image" src="https://github.com/user-attachments/assets/b6dea076-2d3b-49bb-af9e-8d46a218ce9f" />
<img width="1694" height="566" alt="image" src="https://github.com/user-attachments/assets/47f0f88e-cf9c-4215-8617-07036bfcf991" />
<img width="1776" height="914" alt="image" src="https://github.com/user-attachments/assets/75137ab6-28a8-494b-8984-24843a8dc6df" />
<img width="1604" height="734" alt="image" src="https://github.com/user-attachments/assets/32ff2763-98c9-47e1-bf57-8da41221520c" />
<img width="1670" height="904" alt="image" src="https://github.com/user-attachments/assets/55d6abdb-855a-4e2b-8572-2a9e048126c0" />
<img width="1602" height="894" alt="image" src="https://github.com/user-attachments/assets/5d6e5ac6-451c-4d3b-8d06-f34376046652" />
<img width="1792" height="642" alt="image" src="https://github.com/user-attachments/assets/31492abe-3ff3-47fc-9a09-d0e3d1e303b5" />

<img width="1680" height="648" alt="image" src="https://github.com/user-attachments/assets/10d98462-7db4-42d5-8e2d-34e075bb5aac" />
<img width="1890" height="878" alt="image" src="https://github.com/user-attachments/assets/352acd55-fc9c-4f37-b90a-183ae8dff892" />
<img width="1598" height="608" alt="image" src="https://github.com/user-attachments/assets/b5879fb8-6a5c-4c4f-af83-1f7591d07353" />
<img width="1434" height="736" alt="image" src="https://github.com/user-attachments/assets/0cc37ed6-f547-4c91-8123-0a6510f1a564" />
<img width="1332" height="994" alt="image" src="https://github.com/user-attachments/assets/6c9774e3-20a0-46e5-9188-7cc36385411a" />
<img width="1634" height="992" alt="image" src="https://github.com/user-attachments/assets/a5272c86-ebc3-466a-baed-5432b5d4e239" />
<img width="1418" height="854" alt="image" src="https://github.com/user-attachments/assets/216a3074-8c6d-4af8-96bb-109fb1ec5c84" />

<img width="1766" height="1020" alt="image" src="https://github.com/user-attachments/assets/0d49cd61-eba8-4469-a912-05002afb4808" />
<img width="1544" height="508" alt="image" src="https://github.com/user-attachments/assets/5b4ef877-5277-4937-bc46-df51ca50fc16" />
<img width="1928" height="986" alt="image" src="https://github.com/user-attachments/assets/3edf628e-9c07-4896-916d-cbdda39ae77a" />

<img width="1210" height="682" alt="image" src="https://github.com/user-attachments/assets/d09313ea-11a1-41b2-b273-778c56e3d85b" />
<img width="1812" height="880" alt="image" src="https://github.com/user-attachments/assets/3e196806-d7d2-4401-b4c9-c96827f5e1fc" />
<img width="1570" height="762" alt="image" src="https://github.com/user-attachments/assets/300a9ccd-08c5-428d-825d-9527fd84bc24" />
<img width="1180" height="610" alt="image" src="https://github.com/user-attachments/assets/212da0d7-4890-4633-8b18-1f935136bdf7" />
<img width="1346" height="586" alt="image" src="https://github.com/user-attachments/assets/f4b53d61-249a-4eac-8bbd-6ee6c7fb17cf" />
<img width="1618" height="676" alt="image" src="https://github.com/user-attachments/assets/4dc51a9c-5e18-4aef-b8d9-f26e75b5a33c" />
<img width="1758" height="532" alt="image" src="https://github.com/user-attachments/assets/09af0066-37e6-454e-8e2e-d9808dfbf578" />
<img width="1552" height="932" alt="image" src="https://github.com/user-attachments/assets/03411ff9-daa0-4296-a5df-e4b361dbf3df" />

<img width="1556" height="436" alt="image" src="https://github.com/user-attachments/assets/27dba17f-0c29-49ec-8262-751da29899d5" />
<img width="1226" height="890" alt="image" src="https://github.com/user-attachments/assets/644ca50d-1039-4b3b-8bda-ec614cf3ccda" />
<img width="1840" height="792" alt="image" src="https://github.com/user-attachments/assets/a7784cce-15da-4a4f-8b8a-ddc69f2d3c81" />
<img width="1674" height="762" alt="image" src="https://github.com/user-attachments/assets/06eac576-2ba3-4fa2-a0b6-df9f9ec26034" />
<img width="1706" height="924" alt="image" src="https://github.com/user-attachments/assets/0e6cfe86-6653-4009-a5c9-8eb1b3fa14b3" />
<img width="1770" height="650" alt="image" src="https://github.com/user-attachments/assets/2b4f0539-8026-4e50-a7af-c870156df6c0" />
<img width="1742" height="870" alt="image" src="https://github.com/user-attachments/assets/ba96ee6e-426a-416d-8e61-d9b5fe9f5bb2" />
<img width="1638" height="722" alt="image" src="https://github.com/user-attachments/assets/3e4978f5-0442-4c69-99f6-48fe08fd959e" />

## SoftMax Optimisation Problem

<img width="1740" height="596" alt="image" src="https://github.com/user-attachments/assets/31d7d346-7182-49c3-9e8d-9f5c985bf012" />
<img width="1842" height="928" alt="image" src="https://github.com/user-attachments/assets/9b5cd784-afdf-495a-baad-594d52ac3181" />
<img width="1750" height="658" alt="image" src="https://github.com/user-attachments/assets/15065019-b59f-4209-9f5f-20b401fee6b2" />
<img width="1296" height="888" alt="image" src="https://github.com/user-attachments/assets/98ad65d7-95be-4573-8fab-e161f59fd2b4" />
<img width="1390" height="858" alt="image" src="https://github.com/user-attachments/assets/9fb30d9a-fb33-469c-8168-e06326d3c4bc" />
<img width="1364" height="848" alt="image" src="https://github.com/user-attachments/assets/1848113c-4fd5-4ce7-91e4-86dead8f0637" />
<img width="1140" height="900" alt="image" src="https://github.com/user-attachments/assets/87822a2d-0c70-4057-8562-904bfc46e5a6" />
<img width="1234" height="914" alt="image" src="https://github.com/user-attachments/assets/94f0a6bd-8c45-4d3a-9efd-4a5d363939db" />
<img width="1688" height="606" alt="image" src="https://github.com/user-attachments/assets/5ab58d3f-4b3b-48ba-85a0-2ad9bab00dd5" />
<img width="1662" height="900" alt="image" src="https://github.com/user-attachments/assets/af53664b-963e-412f-a6b6-bf60ab29159c" />

<img width="1686" height="1066" alt="image" src="https://github.com/user-attachments/assets/208f0760-cf26-4b9a-b8f5-3f67815e2842" />

<img width="1612" height="770" alt="image" src="https://github.com/user-attachments/assets/301150e0-27ea-4ff0-8aec-f82f8e2406ee" />
<img width="1750" height="1042" alt="image" src="https://github.com/user-attachments/assets/d324ca72-6c73-4866-ab64-a913257f1e37" />
<img width="1578" height="1080" alt="image" src="https://github.com/user-attachments/assets/ffe2b280-4a72-4975-b1ab-a0aceb6e4af4" />

<img width="1424" height="756" alt="image" src="https://github.com/user-attachments/assets/d275c464-739d-4b2a-8879-2cf7e900899d" />
<img width="1440" height="964" alt="image" src="https://github.com/user-attachments/assets/36767ff7-7e42-4eb7-86d0-a1766a0c87fe" />
<img width="1738" height="918" alt="image" src="https://github.com/user-attachments/assets/410c8440-5ccd-4895-996f-f822a9cf8887" />
<img width="1670" height="1086" alt="image" src="https://github.com/user-attachments/assets/55f0a239-8c30-4243-97af-de961ad77d96" />
<img width="1118" height="364" alt="image" src="https://github.com/user-attachments/assets/778348c6-71dd-4632-9fb4-04121dc9b093" />

<img width="1534" height="778" alt="image" src="https://github.com/user-attachments/assets/f187ac76-6d9d-42f4-bd64-a97caf5d7cb1" />
<img width="1380" height="894" alt="image" src="https://github.com/user-attachments/assets/45fbc23d-33a4-4a53-801b-a2cda37246c1" />
<img width="1190" height="1164" alt="image" src="https://github.com/user-attachments/assets/d7728bdf-7366-4aa1-9894-59d0be4bfa6d" />

<img width="1296" height="1068" alt="image" src="https://github.com/user-attachments/assets/192c36f0-6219-4586-b38d-f6ed75eba9b0" />
<img width="1318" height="654" alt="image" src="https://github.com/user-attachments/assets/bee0620a-3289-462f-a07a-691cd54f0039" />
<img width="1406" height="1052" alt="image" src="https://github.com/user-attachments/assets/121fb1ec-77ec-43be-b52b-895504aa30f9" />
<img width="1490" height="1214" alt="image" src="https://github.com/user-attachments/assets/013c0bd1-b13b-40d8-a037-346b287d453a" />
<img width="1690" height="638" alt="image" src="https://github.com/user-attachments/assets/5d03f332-c845-4613-bbce-955839872244" />
<img width="1538" height="644" alt="image" src="https://github.com/user-attachments/assets/250c7aec-ce77-4a6d-9d8f-aa4b44210f14" />

<img width="1584" height="840" alt="image" src="https://github.com/user-attachments/assets/70f9c8f9-a543-4d1d-8220-8af1f3676f01" />

<img width="1374" height="1140" alt="image" src="https://github.com/user-attachments/assets/56226bf7-117b-49f2-989a-5c67633d6f15" />

<img width="1552" height="794" alt="image" src="https://github.com/user-attachments/assets/22c106c6-2dec-485b-ba9d-2e01d8fbbdaf" />
<img width="1424" height="980" alt="image" src="https://github.com/user-attachments/assets/48dcdaa8-6b62-4448-b5c8-b81927d521b7" />
<img width="1498" height="988" alt="image" src="https://github.com/user-attachments/assets/7a08b12a-1fec-41b1-8770-5b6409cb408a" />
<img width="1358" height="708" alt="image" src="https://github.com/user-attachments/assets/f27932dd-0f3d-4b48-a8bc-de34612857d8" />

<img width="1326" height="292" alt="image" src="https://github.com/user-attachments/assets/e5abcfe1-eb6c-4e83-a06b-d1d3a9ad6578" />
<img width="1700" height="842" alt="image" src="https://github.com/user-attachments/assets/f79040be-e1e7-47f0-aece-f3f148f39061" />
<img width="1484" height="564" alt="image" src="https://github.com/user-attachments/assets/2d56f6b4-9d56-4c36-850e-ff8e544520f0" />
<img width="1792" height="926" alt="image" src="https://github.com/user-attachments/assets/05b2189f-148e-44a6-b611-efef02961d46" />
<img width="1414" height="688" alt="image" src="https://github.com/user-attachments/assets/b6223ed9-71f8-4b97-b7b3-7e0527c09933" />
<img width="1786" height="786" alt="image" src="https://github.com/user-attachments/assets/ca23afa3-c8a7-420c-84f9-f223664ac965" />
<img width="1892" height="718" alt="image" src="https://github.com/user-attachments/assets/413134eb-8204-47fe-926f-b62ff09bbed1" />

<img width="1244" height="602" alt="image" src="https://github.com/user-attachments/assets/9ce053a1-1ae7-48cd-8b79-a3e3bdac3ab1" />
<img width="2044" height="866" alt="image" src="https://github.com/user-attachments/assets/19acd9ee-80a7-4d87-b1ec-5c1d62107eda" />
<img width="1462" height="570" alt="image" src="https://github.com/user-attachments/assets/061c1c02-5473-40f9-b81c-11e988413f95" />
<img width="1622" height="994" alt="image" src="https://github.com/user-attachments/assets/b6d5f645-7a93-4a5e-8c2e-a1358665ee7c" />
<img width="1784" height="944" alt="image" src="https://github.com/user-attachments/assets/4fd7d410-d228-49ac-bfba-d56b539304de" />
<img width="1584" height="640" alt="image" src="https://github.com/user-attachments/assets/2a03ac67-1bc2-467d-8095-026f0c2e0a70" />

<img width="1726" height="1114" alt="image" src="https://github.com/user-attachments/assets/3324b92f-da0d-459c-ad50-fb498dd01e0f" />
<img width="1738" height="566" alt="image" src="https://github.com/user-attachments/assets/74b05978-bc1d-434a-b54a-ae8408a42d2b" />
<img width="1600" height="1174" alt="image" src="https://github.com/user-attachments/assets/f4ac808f-c681-4d98-a6ae-4369206c8f7f" />
<img width="1946" height="748" alt="image" src="https://github.com/user-attachments/assets/878b2daf-a736-4b35-bd40-9b74d200a612" />
<img width="1730" height="842" alt="image" src="https://github.com/user-attachments/assets/83b528ff-8642-4e26-aeef-e325dbb0021c" />
<img width="1890" height="1204" alt="image" src="https://github.com/user-attachments/assets/ef6b50f8-2e01-4068-bccd-65764ba94dbd" />
<img width="1576" height="780" alt="image" src="https://github.com/user-attachments/assets/d02f5ac2-81b5-4157-a36a-bc9c87f0dfd4" />
<img width="1454" height="1024" alt="image" src="https://github.com/user-attachments/assets/eb7984c0-2009-4f94-8225-4f7aa82ceced" />
<img width="2004" height="810" alt="image" src="https://github.com/user-attachments/assets/9662af95-4f61-42a9-86b4-a27d3fd71d63" />
<img width="1968" height="836" alt="image" src="https://github.com/user-attachments/assets/d51fb263-57c2-455a-b67a-42b4aef1d4f3" />
<img width="2084" height="826" alt="image" src="https://github.com/user-attachments/assets/5c2f2ff7-9e81-4162-b8b8-a1b6198f22b2" />
<img width="1514" height="934" alt="image" src="https://github.com/user-attachments/assets/bc87995b-f73f-4a22-9c75-0c08c747abb3" />
<img width="1670" height="864" alt="image" src="https://github.com/user-attachments/assets/9a2c39d1-c9b8-4a9b-8d5e-0ba80c6a4f8a" />
<img width="1410" height="1104" alt="image" src="https://github.com/user-attachments/assets/13ad29b6-d746-4c3e-87c1-31fb6991347a" />
<img width="1710" height="1044" alt="image" src="https://github.com/user-attachments/assets/6ec5bedb-a47d-476f-943a-b8f10da53e2d" />
<img width="1572" height="364" alt="image" src="https://github.com/user-attachments/assets/8010d190-9982-41ca-bc0a-c84aebf81e1c" />
<img width="1644" height="994" alt="image" src="https://github.com/user-attachments/assets/1e8d3f7e-b324-4bde-90fb-1c56a2e120f6" />
<img width="1504" height="740" alt="image" src="https://github.com/user-attachments/assets/909e419a-72e2-4670-8127-291f9120c1cc" />
<img width="1390" height="646" alt="image" src="https://github.com/user-attachments/assets/49b851cb-03a1-48af-9433-10515b539473" />
<img width="1752" height="814" alt="image" src="https://github.com/user-attachments/assets/94e60875-4fdd-459e-bb58-e40aa1c58885" />
<img width="1818" height="606" alt="image" src="https://github.com/user-attachments/assets/e3338e40-1eac-42d9-9302-23506b4ddb13" />
<img width="1618" height="970" alt="image" src="https://github.com/user-attachments/assets/8524634a-9135-453e-80cc-c7aaab90ca01" />
<img width="1698" height="978" alt="image" src="https://github.com/user-attachments/assets/8b784b88-0e6b-4d9e-89a2-51a42f28dcf4" />
<img width="1288" height="870" alt="image" src="https://github.com/user-attachments/assets/3556860a-fd6a-419e-86da-db6c03185b72" />
<img width="1812" height="926" alt="image" src="https://github.com/user-attachments/assets/faa6efc5-1771-4b52-9571-99471dd59e97" />
<img width="1470" height="922" alt="image" src="https://github.com/user-attachments/assets/29bb3387-fbfc-4303-a866-e10cd590eb49" />
<img width="1316" height="370" alt="image" src="https://github.com/user-attachments/assets/eff0fae8-048d-4475-9085-be128a8cb9a1" />

# [Back](https://github.com/igheyas/5InterviewPreparation/wiki/My-Algo1)
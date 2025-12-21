# Student1: Can you teach me Hamiltonian MCMC?

### Teacher G:
<img width="1714" height="988" alt="image" src="https://github.com/user-attachments/assets/acdab9e2-fa5a-4a9d-a9c5-e202752e3793" />
<img width="1132" height="590" alt="image" src="https://github.com/user-attachments/assets/cd2fb45c-1b78-4cea-b855-aded72abde45" />
<img width="1238" height="794" alt="image" src="https://github.com/user-attachments/assets/a5142cfc-d925-49bb-ace6-456a2c8283f0" />
<img width="1320" height="748" alt="image" src="https://github.com/user-attachments/assets/aadae7e9-05b0-4ed5-9caf-9df779669af7" />
<img width="1252" height="1070" alt="image" src="https://github.com/user-attachments/assets/69c94fc9-fb9e-4af6-96c4-d912ab511048" />
<img width="1572" height="514" alt="image" src="https://github.com/user-attachments/assets/e81a6c18-f976-45dd-829f-0efaffa66cdd" />
<img width="1034" height="506" alt="image" src="https://github.com/user-attachments/assets/f25b651b-af5d-43b0-9a8c-13fe243a0433" />
<img width="1556" height="946" alt="image" src="https://github.com/user-attachments/assets/8c2216bf-014a-473e-824b-30ecf0bbb745" />
<img width="1700" height="938" alt="image" src="https://github.com/user-attachments/assets/bc9b6ae1-ee70-4016-bc43-515b75c6053d" />
<img width="1548" height="608" alt="image" src="https://github.com/user-attachments/assets/117868f6-e787-455d-addc-a92d979b0fd5" />
<img width="1598" height="838" alt="image" src="https://github.com/user-attachments/assets/e081b50c-5f34-4cfc-86c6-c04846faa695" />
### Teacher C:
<img width="1632" height="660" alt="image" src="https://github.com/user-attachments/assets/e750eb31-8289-4a46-bf45-f65e90dc9eef" />
<img width="1428" height="570" alt="image" src="https://github.com/user-attachments/assets/577ad0bb-4844-487e-bc59-72ae4328b015" />
<img width="1296" height="740" alt="image" src="https://github.com/user-attachments/assets/df62f02e-5def-4208-8027-f4e358dc2ffc" />
<img width="1408" height="856" alt="image" src="https://github.com/user-attachments/assets/6be0e8a4-107d-4a1d-b612-06e7140223fc" />
<img width="1416" height="512" alt="image" src="https://github.com/user-attachments/assets/7f63dd68-61c2-4e31-b259-cc79fde01ef8" />
<img width="1606" height="888" alt="image" src="https://github.com/user-attachments/assets/2e53a8a2-40ec-4fa7-a0a0-f52f6e83eb85" />
<img width="1542" height="764" alt="image" src="https://github.com/user-attachments/assets/3dc3182a-4df7-40b5-be3e-99135338d9f1" />

```python
import numpy as np

def leapfrog(theta, p, grad_log_p, epsilon, L):
    theta, p = theta.copy(), p.copy()
    p = p + 0.5 * epsilon * grad_log_p(theta)
    
    for _ in range(L):
        theta = theta + epsilon * p
        p = p + epsilon * grad_log_p(theta)
    
    p = p - 0.5 * epsilon * grad_log_p(theta)
    return theta, p

def hmc_sample(theta_init, log_p, grad_log_p, epsilon, L, n_samples):
    theta = theta_init
    samples = []
    
    for _ in range(n_samples):
        p = np.random.randn(len(theta))  # Sample momentum
        current_H = -log_p(theta) + 0.5 * np.sum(p**2)
        
        theta_new, p_new = leapfrog(theta, p, grad_log_p, epsilon, L)
        proposed_H = -log_p(theta_new) + 0.5 * np.sum(p_new**2)
        
        if np.random.rand() < np.exp(current_H - proposed_H):
            theta = theta_new  # Accept
        
        samples.append(theta.copy())
    
    return np.array(samples)
```
### Teacher: GE

<img width="1804" height="836" alt="image" src="https://github.com/user-attachments/assets/1cd92d99-e300-4a48-877e-ef4da5ae4e23" />
<img width="1480" height="712" alt="image" src="https://github.com/user-attachments/assets/cce723e0-b3f7-4fd2-b331-380892b785f8" />
<img width="1604" height="956" alt="image" src="https://github.com/user-attachments/assets/05fdcc3a-b39c-450c-b926-6f3a0b793ef3" />
<img width="1510" height="584" alt="image" src="https://github.com/user-attachments/assets/7dd4e43e-a2b9-4c49-8b5a-5689a18e821d" />
<img width="1626" height="710" alt="image" src="https://github.com/user-attachments/assets/dcc196e5-0c45-43a3-b71b-cbd3c94fa42c" />
<img width="1600" height="962" alt="image" src="https://github.com/user-attachments/assets/63cc774f-9d90-46bd-9c97-7944271fb1a0" />

### Teacher D:

<img width="1492" height="820" alt="image" src="https://github.com/user-attachments/assets/1c5c55f0-c671-4186-ab3d-43be0bf56f5b" />
<img width="1424" height="912" alt="image" src="https://github.com/user-attachments/assets/8e0b75c7-5ce1-4257-96e2-5647d8d61a2e" />
<img width="1436" height="1040" alt="image" src="https://github.com/user-attachments/assets/1e13a508-0bf8-4107-9ceb-cf42c94ea99a" />
<img width="1174" height="754" alt="image" src="https://github.com/user-attachments/assets/778e4177-66f9-4227-8a4d-0e6499c6983c" />
<img width="1248" height="944" alt="image" src="https://github.com/user-attachments/assets/eadd8f22-fd7e-4c65-9b11-1d68c1235802" />
<img width="1376" height="622" alt="image" src="https://github.com/user-attachments/assets/fc9cbbfa-ca14-4546-896c-c99a76a31d64" />
<img width="1392" height="860" alt="image" src="https://github.com/user-attachments/assets/3263a721-62dc-49e5-9a0e-a9cdaf4d6219" />
<img width="1372" height="352" alt="image" src="https://github.com/user-attachments/assets/e63f0d13-4d74-4329-99e4-595266b8a8d5" />
<img width="1138" height="422" alt="image" src="https://github.com/user-attachments/assets/c7d8bfa3-f4fc-4e69-a5d9-b65a9b6c5c72" />
<img width="1508" height="946" alt="image" src="https://github.com/user-attachments/assets/02f7da77-839c-49a0-9f47-a3f67d524bbe" />
<img width="1310" height="1180" alt="image" src="https://github.com/user-attachments/assets/d4e191d0-7b53-4c15-b636-8b88a16048b5" />
<img width="1498" height="1172" alt="image" src="https://github.com/user-attachments/assets/12f7793b-3366-4f7a-9bf4-61b6660a3e41" />
<img width="1444" height="830" alt="image" src="https://github.com/user-attachments/assets/e44ab2f5-e9ea-4a6a-bd98-8fd46d1919f4" />
<img width="1440" height="982" alt="image" src="https://github.com/user-attachments/assets/3710c6ac-d430-4a86-8c52-cec42b881d01" />
<img width="1134" height="604" alt="image" src="https://github.com/user-attachments/assets/e6713c02-23e3-490f-9a50-a0913326b261" />
<img width="1408" height="718" alt="image" src="https://github.com/user-attachments/assets/f025e439-18aa-4959-aaa3-97f1ebdb2be5" />
<img width="1394" height="458" alt="image" src="https://github.com/user-attachments/assets/82da5a82-42e5-4f6e-8618-0f71459334eb" />
<img width="1392" height="692" alt="image" src="https://github.com/user-attachments/assets/cc613b85-5b67-41d0-b276-8d59438f8be0" />
<img width="1358" height="1038" alt="image" src="https://github.com/user-attachments/assets/ac3f3178-4b81-4f11-ae51-2fd9828dbbf4" />
<img width="1392" height="780" alt="image" src="https://github.com/user-attachments/assets/edfb72fa-7c17-4a40-908d-8e3b3026fa87" />
<img width="1392" height="780" alt="image" src="https://github.com/user-attachments/assets/e346f4e1-2d6f-4e25-aaed-8d2675569fc1" />
<img width="1408" height="870" alt="image" src="https://github.com/user-attachments/assets/04f6deea-bde4-4a65-a08b-6887daca49ba" />
<img width="1356" height="942" alt="image" src="https://github.com/user-attachments/assets/44c4dcdd-94d9-42d1-9026-10d6a37cbd2c" />
<img width="1430" height="526" alt="image" src="https://github.com/user-attachments/assets/82aa9110-a546-4feb-a137-9a459dad6a44" />
<img width="1422" height="956" alt="image" src="https://github.com/user-attachments/assets/40b299e4-aa12-43ca-ae42-39140cf58bc3" />
<img width="1418" height="954" alt="image" src="https://github.com/user-attachments/assets/113600f2-37b8-4b2f-9789-36f0689da0db" />
<img width="1476" height="510" alt="image" src="https://github.com/user-attachments/assets/02f0a7ba-b80a-45c4-a1d9-a522defa32ac" />
<img width="1696" height="776" alt="image" src="https://github.com/user-attachments/assets/80fcd9c5-2851-4919-9d94-fe6fe717dac4" />
<img width="1616" height="944" alt="image" src="https://github.com/user-attachments/assets/a1fd22c9-0279-4d5b-9a87-5adef1eb2594" />
<img width="1636" height="1122" alt="image" src="https://github.com/user-attachments/assets/e840eebc-f3db-44f3-8d9f-fa5ffff3f954" />
<img width="1424" height="1064" alt="image" src="https://github.com/user-attachments/assets/536a7dcc-a0b5-47f1-aaf0-70e1b541433c" />
<img width="1276" height="680" alt="image" src="https://github.com/user-attachments/assets/73f76237-2874-42ff-b101-c928bc59b9a8" />
<img width="1350" height="518" alt="image" src="https://github.com/user-attachments/assets/50569af4-9e77-48ec-a88d-9dbe640ba724" />
<img width="1224" height="758" alt="image" src="https://github.com/user-attachments/assets/2d5a0b2f-e7e6-4e73-89e4-a18ef61ba6ce" />
<img width="1136" height="650" alt="image" src="https://github.com/user-attachments/assets/cc6fffb2-1c3e-4d78-a07a-87c899f50fc8" />
<img width="1102" height="1068" alt="image" src="https://github.com/user-attachments/assets/d359655e-82d5-413e-8734-82b4d72a2e40" />
<img width="1246" height="1062" alt="image" src="https://github.com/user-attachments/assets/80e3680c-3adb-447f-a949-569d12322d24" />
<img width="1470" height="742" alt="image" src="https://github.com/user-attachments/assets/512f7705-c8e6-4ef5-bfb1-6c7e40c6ed0a" />
<img width="1524" height="760" alt="image" src="https://github.com/user-attachments/assets/83d1686c-5831-4300-9198-45d5daf7dfa8" />
<img width="1360" height="390" alt="image" src="https://github.com/user-attachments/assets/49404392-94c1-4a6c-b1b2-cc79e04e09cc" />

## Student: what is momentum, potential energy and kinetic energy--explain

## Teacher G: 
<img width="1548" height="880" alt="image" src="https://github.com/user-attachments/assets/2c2336ca-2fdd-454c-83bc-3ddaf10d2776" />
<img width="1590" height="874" alt="image" src="https://github.com/user-attachments/assets/7209b541-103b-4a32-92c5-a5023534e47b" />
<img width="1400" height="616" alt="image" src="https://github.com/user-attachments/assets/bf0b311c-7c62-425b-988a-a4defebc7005" />
<img width="1276" height="1008" alt="image" src="https://github.com/user-attachments/assets/c40f37f2-c23d-4bcb-bb19-e3eb263ffdfd" />
<img width="1348" height="610" alt="image" src="https://github.com/user-attachments/assets/4c3479a2-a927-4ef9-bb7e-eee5b8e8e4f9" />
<img width="1320" height="696" alt="image" src="https://github.com/user-attachments/assets/4ee66e54-cd9d-4d94-9f7e-176c64f757f9" />
<img width="1726" height="1246" alt="image" src="https://github.com/user-attachments/assets/b5c23827-88a1-467c-8490-00c152cbe049" />
<img width="972" height="864" alt="image" src="https://github.com/user-attachments/assets/01d94848-681c-42fc-a0eb-808dedad6b01" />
<img width="1470" height="748" alt="image" src="https://github.com/user-attachments/assets/e011db6f-f730-4b87-b2c7-d4afb7f0b241" />
<img width="1160" height="920" alt="image" src="https://github.com/user-attachments/assets/18af3ae6-0065-44d8-91fc-c9849137d035" />

## Student: what is inertia?
## Teacher G:

<img width="1710" height="804" alt="image" src="https://github.com/user-attachments/assets/c5b4a8cc-26ab-425d-bcb0-60c2ac0e01eb" />

<img width="1214" height="424" alt="image" src="https://github.com/user-attachments/assets/9c0efbaf-180a-4039-8149-4e33c063bf8d" />

<img width="1246" height="684" alt="image" src="https://github.com/user-attachments/assets/aa3b365f-cf80-4759-84b7-374de114eefc" />

<img width="1332" height="610" alt="image" src="https://github.com/user-attachments/assets/f05c5c5a-87d1-4ec3-8375-c111afe770fd" />
<img width="1412" height="498" alt="image" src="https://github.com/user-attachments/assets/ecace56a-0e47-4043-a9e5-5b1e1bd04b3d" />
<img width="1130" height="802" alt="image" src="https://github.com/user-attachments/assets/88413cdf-34ef-4d77-be49-d4bcce564374" />
<img width="830" height="562" alt="image" src="https://github.com/user-attachments/assets/fb6b4dad-9122-418c-bcbc-6dc6c547fb84" />
<img width="670" height="342" alt="image" src="https://github.com/user-attachments/assets/e85ef026-0410-42ae-9e26-b7d8a730d8cc" />
<img width="1154" height="604" alt="image" src="https://github.com/user-attachments/assets/6b01f357-0f8b-4558-b0e0-f21752c05010" />
<img width="904" height="672" alt="image" src="https://github.com/user-attachments/assets/cc636700-467d-4374-957e-34add7e4ec58" />
<img width="1644" height="672" alt="image" src="https://github.com/user-attachments/assets/07d9232f-27d7-474c-b91f-9567c72ffd56" />

## StudentL: What is the purpose of using Hamiltonian MCMC: optimisation? Drawing optimal samples? or both?
## Teacher G:
<img width="1746" height="1166" alt="image" src="https://github.com/user-attachments/assets/bf068a54-d122-41d5-b305-428fbb5c7b0f" />
<img width="1930" height="492" alt="image" src="https://github.com/user-attachments/assets/03928605-5a1d-4b1c-8f2b-e964bcffaf0b" />
<img width="1806" height="800" alt="image" src="https://github.com/user-attachments/assets/0a937e11-0563-4392-85ae-6b78f22c753e" />
<img width="1428" height="762" alt="image" src="https://github.com/user-attachments/assets/50291820-b2cc-4f13-958e-696daba22603" />
<img width="1210" height="540" alt="image" src="https://github.com/user-attachments/assets/3f53fc79-970c-4b70-96df-e4185b622089" />
<img width="1088" height="546" alt="image" src="https://github.com/user-attachments/assets/116953c7-310c-4bd1-a5ea-64ec172425eb" />
<img width="888" height="778" alt="image" src="https://github.com/user-attachments/assets/70e6aae3-0535-4277-b5fa-a6aa6ebc2f6a" />
<img width="1138" height="734" alt="image" src="https://github.com/user-attachments/assets/e4ff9ae1-f928-4464-b9e5-a6036576693e" />


## Student: In job interview if I am asked what I know bout Hamiltonian MCMC--how should I say it--explain it simple spoken language
## Teacher G:
<img width="1772" height="1078" alt="image" src="https://github.com/user-attachments/assets/350aa305-42d0-4e15-a119-20e292297e69" />
<img width="1880" height="728" alt="image" src="https://github.com/user-attachments/assets/bb59808c-9ee0-4418-95ee-6a9f96f709e5" />

<img width="1742" height="856" alt="image" src="https://github.com/user-attachments/assets/4203b6e1-0f58-4fdb-9d10-a540cf41b2c6" />
<img width="2142" height="938" alt="image" src="https://github.com/user-attachments/assets/f45a8635-450b-41f4-a8d3-1e9ba1bc8c14" />
<img width="994" height="500" alt="image" src="https://github.com/user-attachments/assets/10fb178f-d8b2-47fa-826f-26df20b29eb9" />
<img width="1898" height="436" alt="image" src="https://github.com/user-attachments/assets/5a7d4b02-29cf-40b3-bb28-9ef77c9f07ed" />

## Student: So I have multiple questions: you said: "Instead of making random, local moves like traditional MCMC, it introduces an auxiliary momentum variable and uses gradients of the log-posterior to simulate Hamiltonian dynamics." My questions: 1) what is auxiliary? 2)what is auxiliary momentum? 3) why log posterior is used instead of just posterior? 4) what is hamiltonian dynamics? 5) Is Hamiltonian goal is to draw a representative sample? 5) you said: "This allows the sampler to move smoothly through high-probability regions and make long-distance proposals with high acceptance, which reduces random-walk behaviour and improves mixing, especially in high-dimensional or correlated parameter spaces."--My question is what is proposal and what is long distance proposal

## Teacher G
<img width="1894" height="1082" alt="image" src="https://github.com/user-attachments/assets/63c2a3d6-1b25-4caa-ada2-7c0e264c7811" />

<img width="1678" height="752" alt="image" src="https://github.com/user-attachments/assets/2529e93e-0881-49f2-87c5-d978937aec74" />

<img width="1720" height="756" alt="image" src="https://github.com/user-attachments/assets/94e8e55c-43bd-4564-a730-dbc542982edc" />

<img width="1312" height="1080" alt="image" src="https://github.com/user-attachments/assets/048510f3-c328-4aa2-8746-8cbb009094df" />

<img width="2028" height="1122" alt="image" src="https://github.com/user-attachments/assets/c8c2312e-ca55-449b-bc13-209932fd2254" />
<img width="1956" height="594" alt="image" src="https://github.com/user-attachments/assets/05ce4acf-216c-47fb-909f-5f4b6495a861" />

<img width="1824" height="982" alt="image" src="https://github.com/user-attachments/assets/b63d15c1-b777-489e-819e-d0f2436d8789" />
<img width="1670" height="1004" alt="image" src="https://github.com/user-attachments/assets/d5102012-6d25-4e2d-8612-c854fd6b6dd2" />
<img width="1578" height="908" alt="image" src="https://github.com/user-attachments/assets/1c71bf4f-749f-4251-af6f-f6c9cbad340e" />

<img width="1932" height="798" alt="image" src="https://github.com/user-attachments/assets/7a4cd9f2-2d19-4c2b-8c25-6bf6621c3c0a" />
<img width="1774" height="552" alt="image" src="https://github.com/user-attachments/assets/3b54773c-76c4-48b5-a924-22813b3bf59e" />

## Student: Now in interview, if I am asked what I understand about leapfrog --why it is used and how it works? Explain in simple spoken language

## Teacher G
<img width="1680" height="1096" alt="image" src="https://github.com/user-attachments/assets/4f2b845b-4269-4fbe-bc6a-48adad8bd1e3" />
<img width="1696" height="628" alt="image" src="https://github.com/user-attachments/assets/44650417-aa67-48c0-b50b-c638038587d6" />

<img width="1916" height="1040" alt="image" src="https://github.com/user-attachments/assets/5c4a8bba-1055-4cfa-812b-4b1f2c98522e" />

<img width="1162" height="968" alt="image" src="https://github.com/user-attachments/assets/bcfe5f56-4fcb-4c64-8685-b02c4b635aaf" />

## Student: Now multiple questions: 1) what is gradient: is it change in error due to change in parameter values? 2) what is analytical methods and what is numerical methods? does analytical methods are calculus (differentiation, integration etc), algebra etc. 3) what is Euler method--explain

## Teacher G:
<img width="1642" height="964" alt="image" src="https://github.com/user-attachments/assets/4e84161b-9c9d-48e1-8662-abfd35f27845" />
<img width="1774" height="926" alt="image" src="https://github.com/user-attachments/assets/c51fe75a-2452-4d34-8925-ca6a6a166f1a" />
<img width="1694" height="824" alt="image" src="https://github.com/user-attachments/assets/16c590fb-8958-4484-a793-abb745908a27" />
<img width="1248" height="894" alt="image" src="https://github.com/user-attachments/assets/147e8e44-9983-4762-b61d-ebabacdab148" />
<img width="1528" height="974" alt="image" src="https://github.com/user-attachments/assets/20317338-eca5-4ceb-b6c2-86ec1e582bfa" />
<img width="1630" height="920" alt="image" src="https://github.com/user-attachments/assets/2000fde2-60ca-44c9-952c-022ed2984fc0" />
<img width="1762" height="776" alt="image" src="https://github.com/user-attachments/assets/d89392b0-b561-4735-a2b5-13d8f92a080e" />
<img width="1232" height="1132" alt="image" src="https://github.com/user-attachments/assets/62811e77-070c-4482-85f1-a8333b8b5f9b" />

<img width="1730" height="464" alt="image" src="https://github.com/user-attachments/assets/fd5d1ba0-7384-4a91-827d-ca665ed669f5" />

<img width="1730" height="750" alt="image" src="https://github.com/user-attachments/assets/c533b6d8-d836-4d71-97eb-a4bc87b8be8a" />
<img width="1704" height="506" alt="image" src="https://github.com/user-attachments/assets/19495042-2ce0-4a73-96b9-9985face9c41" />

## Student: why use negative log posterior distribution
## Teacher G:

<img width="1670" height="652" alt="image" src="https://github.com/user-attachments/assets/7458eefa-7cc2-4d61-ba20-3bccc3319a49" />

<img width="1318" height="882" alt="image" src="https://github.com/user-attachments/assets/93fb0e0f-40fe-4f7c-aa1f-14dbfd617d6b" />
<img width="1416" height="1058" alt="image" src="https://github.com/user-attachments/assets/6aee5d2a-1fea-443d-9765-d40e3d5aaf8f" />
<img width="1268" height="488" alt="image" src="https://github.com/user-attachments/assets/47fba715-8029-4ac9-8d59-39f74a70ff00" />

<img width="1266" height="1058" alt="image" src="https://github.com/user-attachments/assets/7c620788-13bf-441e-b9e9-1cb89ff8940c" />

<img width="1322" height="550" alt="image" src="https://github.com/user-attachments/assets/ea73696a-d759-4689-bc3d-23798b2a1b52" />

<img width="1924" height="680" alt="image" src="https://github.com/user-attachments/assets/ae8c04e5-7f58-4187-9932-684db1d0223e" />

<img width="1710" height="808" alt="image" src="https://github.com/user-attachments/assets/3595bfba-6ba4-4aab-a616-701dd152221c" />

<img width="1714" height="858" alt="image" src="https://github.com/user-attachments/assets/fecd0b3c-2a23-468b-8236-eddad45b2141" />

## Student: so you mean to keep high probability regions low energy we use negative log posterior instead of positive log posterior? 

## Teacher G:
<img width="1908" height="632" alt="image" src="https://github.com/user-attachments/assets/5ef92729-55c4-4eef-abdf-90a085ab17b5" />
<img width="1262" height="932" alt="image" src="https://github.com/user-attachments/assets/6d82801c-19e3-444d-b8f8-a0c639f17619" />

<img width="1656" height="1016" alt="image" src="https://github.com/user-attachments/assets/32bb48f9-0476-46dd-9fd0-9dce66f78d7e" />
<img width="1742" height="850" alt="image" src="https://github.com/user-attachments/assets/6b50bc0d-406a-4966-8639-03c55242475a" />

<img width="1596" height="304" alt="image" src="https://github.com/user-attachments/assets/8be335f1-1ad6-4bc2-9f72-ba3ddb022e40" />

## Student: You said: "“It requires differentiable log-densities and can struggle with badly parameterised hierarchical models, although reparameterisation and NUTS usually help.”" Explain this in simple language. Explain what is NUTs and explain step by step how NUTS work?

## Teacher G:
<img width="1580" height="918" alt="image" src="https://github.com/user-attachments/assets/d3145d10-fce9-4908-87e9-22a8c2f4bf4d" />

<img width="1632" height="836" alt="image" src="https://github.com/user-attachments/assets/d2617c38-7381-49e0-af57-f05e58fca09a" />
<img width="1670" height="778" alt="image" src="https://github.com/user-attachments/assets/ce020291-e7ef-492c-a951-006fb57cebe9" />
<img width="1812" height="870" alt="image" src="https://github.com/user-attachments/assets/fbb8697b-140c-4fd2-bd87-2e85f253ac8d" />

<img width="1640" height="954" alt="image" src="https://github.com/user-attachments/assets/1b642b90-86f4-4c0f-b680-9c72ddd2cc83" />
<img width="1406" height="652" alt="image" src="https://github.com/user-attachments/assets/7c36e521-f9c8-4eb0-8db4-55b9e1e2375e" />

<img width="1694" height="912" alt="image" src="https://github.com/user-attachments/assets/0cbd7fe2-1f89-41ff-937c-7d0cbce7fe11" />
<img width="1690" height="1026" alt="image" src="https://github.com/user-attachments/assets/7a43753d-34e6-461a-a6a5-bef2966f977a" />

<img width="1728" height="714" alt="image" src="https://github.com/user-attachments/assets/38bd0810-eb5e-4e90-9203-c6acb37a7c98" />
<img width="1712" height="480" alt="image" src="https://github.com/user-attachments/assets/4170c25d-8393-471f-9e5d-9403c92dcc72" />

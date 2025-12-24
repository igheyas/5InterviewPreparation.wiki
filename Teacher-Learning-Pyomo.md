<img width="1856" height="926" alt="image" src="https://github.com/user-attachments/assets/4a41266f-7c6b-4f16-93af-78ee9b5a838d" />
<img width="1520" height="354" alt="image" src="https://github.com/user-attachments/assets/ba6b614c-3be6-46c9-bb80-cec614a03643" />
<img width="1652" height="682" alt="image" src="https://github.com/user-attachments/assets/1a521fd6-bc54-464f-ae9f-312e719023ff" />
<img width="1588" height="648" alt="image" src="https://github.com/user-attachments/assets/08ef2084-d3c7-4a36-9cdf-2447d7d8a683" />

```python
model.T = Set(initialize=[1,2,3])

```

<img width="612" height="144" alt="image" src="https://github.com/user-attachments/assets/a71b51ed-069d-4b9d-8889-f89d80eaa6e5" />

```python
model.cost = Param(model.T, initialize={1:2, 2:3, 3:1})
```

<img width="628" height="188" alt="image" src="https://github.com/user-attachments/assets/cbe81be2-b960-46c8-8641-c9b56271149a" />

```python
model.x = Var(model.T, domain=NonNegativeReals)

```

<img width="708" height="190" alt="image" src="https://github.com/user-attachments/assets/fdf4575e-4b23-4b70-8e27-fea29521a8ea" />

```python
model.obj = Objective(
    expr=sum(model.cost[t] * model.x[t] for t in model.T),
    sense=minimize
)

```
<img width="444" height="146" alt="image" src="https://github.com/user-attachments/assets/07a844a2-09a2-4f72-944e-3fecf06a7001" />

```python
model.limit = Constraint(
    expr=sum(model.x[t] for t in model.T) <= 10
)

```
<img width="1228" height="124" alt="image" src="https://github.com/user-attachments/assets/505f47b0-4944-4cd7-8b13-af7d92d86d72" />


<img width="1262" height="204" alt="image" src="https://github.com/user-attachments/assets/5a46452a-1be8-462d-ad47-810ba681558e" />

```python
from pyomo.environ import *

model = ConcreteModel()

model.T = Set(initialize=[1,2,3])
model.cost = Param(model.T, initialize={1:2, 2:3, 3:1})

model.x = Var(model.T, domain=NonNegativeReals)

model.obj = Objective(
    expr=sum(model.cost[t] * model.x[t] for t in model.T),
    sense=minimize
)

model.limit = Constraint(
    expr=sum(model.x[t] for t in model.T) <= 10
)

solver = SolverFactory('glpk')
solver.solve(model)

model.x.display()

```
<img width="2022" height="914" alt="image" src="https://github.com/user-attachments/assets/90259975-b2a1-4f6c-a4b3-72ae080ee5a1" />

<img width="1854" height="660" alt="image" src="https://github.com/user-attachments/assets/7460881a-d9d0-49c7-851e-38711b9bb469" />
<img width="1952" height="752" alt="image" src="https://github.com/user-attachments/assets/25f133d1-e71f-4d45-8f4d-960f4a7413d6" />
<img width="1674" height="500" alt="image" src="https://github.com/user-attachments/assets/28ca1a93-bd79-4ef9-8fd3-6b897a8d9acc" />
<img width="1840" height="762" alt="image" src="https://github.com/user-attachments/assets/e938b381-e459-4dc0-9061-b6e3416755ee" />
<img width="1244" height="550" alt="image" src="https://github.com/user-attachments/assets/731997c3-6128-441e-ad2b-117a70e1c137" />

<img width="1826" height="1066" alt="image" src="https://github.com/user-attachments/assets/7a5cb74d-9994-486b-bc9c-d0bebebf8a09" />
<img width="1636" height="542" alt="image" src="https://github.com/user-attachments/assets/e5d5f462-2025-4a31-9622-7dec842f154f" />
<img width="1578" height="1018" alt="image" src="https://github.com/user-attachments/assets/ae3a1364-8c18-4877-bb15-fb4fd1c8ffb2" />
<img width="1434" height="806" alt="image" src="https://github.com/user-attachments/assets/a5b01d0a-5e8a-42db-8550-2020ac917c82" />
<img width="1652" height="882" alt="image" src="https://github.com/user-attachments/assets/12cf94f1-272c-4319-9f0d-3b46ea9df654" />
<img width="1630" height="964" alt="image" src="https://github.com/user-attachments/assets/1de0e193-ed3a-477e-b6fb-bd0446d9a94e" />
<img width="1840" height="924" alt="image" src="https://github.com/user-attachments/assets/07f65900-0000-4d28-9b3f-1a1d1995b957" />

<img width="1842" height="972" alt="image" src="https://github.com/user-attachments/assets/c620be17-517a-48bb-8a0e-99346045fe9b" />
<img width="1686" height="960" alt="image" src="https://github.com/user-attachments/assets/43f59f40-0ca8-48cb-b560-cd8ba0e9c40f" />
<img width="1294" height="760" alt="image" src="https://github.com/user-attachments/assets/5fabee55-1694-4014-b1ed-04d654b1065a" />

<img width="1642" height="950" alt="image" src="https://github.com/user-attachments/assets/1fb5f995-ad9b-4063-88c3-5478239820c0" />
<img width="1672" height="884" alt="image" src="https://github.com/user-attachments/assets/2ca98bbf-acfe-4eb0-a26d-be8c0af1b0a3" />

<img width="1038" height="960" alt="image" src="https://github.com/user-attachments/assets/228e9f7e-46ed-4030-ab32-adf27f177cc6" />
<img width="1008" height="386" alt="image" src="https://github.com/user-attachments/assets/05e967c3-02b2-41bf-8b81-d7db61b94a85" />
<img width="1508" height="590" alt="image" src="https://github.com/user-attachments/assets/6cd95309-0085-461d-820b-1710adc43315" />
<img width="1238" height="796" alt="image" src="https://github.com/user-attachments/assets/5e1cec73-6243-4033-94da-3371a8166c14" />
<img width="1610" height="766" alt="image" src="https://github.com/user-attachments/assets/a399b0bd-cd8e-47bc-a9cf-bde65d1cfc1c" />
<img width="1092" height="830" alt="image" src="https://github.com/user-attachments/assets/d4157f39-85c9-4684-ba37-bd061909000c" />
<img width="1568" height="726" alt="image" src="https://github.com/user-attachments/assets/0ac369ed-f58b-49fe-bf5f-bf0ae1b39308" />


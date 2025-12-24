[teacher learning pyomo](https://github.com/igheyas/5InterviewPreparation/wiki/Teacher-Learning-Pyomo)

Source:https://www.youtube.com/watch?v=pxCogCylmKs&t=71s

<img width="1904" height="1054" alt="image" src="https://github.com/user-attachments/assets/78d9d0b1-2dcc-42dd-b4ba-0bfacdaf6c46" />
<img width="1700" height="978" alt="image" src="https://github.com/user-attachments/assets/2ce40b17-1433-4d0a-84af-1e75b43e82b4" />

<img width="1426" height="802" alt="image" src="https://github.com/user-attachments/assets/f0ab5f39-7e40-4c9e-9743-3c9cc7819a9c" />

It's cross platform--so you can use it on MAC, windows etc.

<img width="1320" height="720" alt="image" src="https://github.com/user-attachments/assets/87927d8b-2ff4-4f36-a2ec-a9595d9cd255" />

<img width="1272" height="738" alt="image" src="https://github.com/user-attachments/assets/06199d01-af20-41cf-b540-9abdcd193f94" />

you have to set values in the same order

1) set
3) then variables and parameters
4) then constraints and 5) Objective.

<img width="1408" height="710" alt="image" src="https://github.com/user-attachments/assets/3631a2d9-4399-4f62-84d6-9156fe4f6d7b" />

Gurobipy is the user interfaces for accessing Guroby--which is a dolver

# Pyomo is a framework for optimization, not a solver. Gurobipy ships with Guroby solver.  So if you want to install it, you need to acquire the solver package first.

<img width="1304" height="722" alt="image" src="https://github.com/user-attachments/assets/2f5f98e1-3573-47b4-a4b9-729915ced423" />

# Guroby is the only solver of GurobyPy--it can solve limited things like mixed integer variants.

In Guroby there are large number solver parameters --some of them are related to termination criteria. so it will be like in a mixed integer program, you might have the MIP gap which you can define to relative or absolute. You can define objective value threshold for termination or time limits. Or just say "Stop" when we get feasible solution. There are also options to specify how you want to do branching in branch and bound scheme. Which variables to prioritise. And there is whole other sorts of option just for defining how aggressively you try to add cuts whether it is MIR cuts or cover. There are 15 different types of cuts that Guroby will try to add on the fly. 
<img width="1380" height="724" alt="image" src="https://github.com/user-attachments/assets/f54ecc13-94d5-48a8-9c59-8cf04495fe51" />
These are all the dependencies for building gurobipy model.so that said your parameters might be normal python dictionary or a panda's dataframe. Your set might be python list or python set. 

In Pyomo, you can optionally set parameters and set. In gurobipy this option is not possible. But you must attach, variable, constraint and objectives.

<img width="1372" height="552" alt="image" src="https://github.com/user-attachments/assets/ba27a299-7a9b-4eae-a612-3f45b9e7fa10" />

So let's see how to write a code:
<img width="1768" height="1058" alt="image" src="https://github.com/user-attachments/assets/bcf4a609-ba8a-43e9-911a-ea6e5712b540" />

The first example I want to look at:

<img width="1538" height="908" alt="image" src="https://github.com/user-attachments/assets/7f7e70eb-889f-4870-8887-8ec020572873" />

Time: 16:00
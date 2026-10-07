# STEVFNs Tool 
---
## Code and Data for "Least-regrets approach to evaluate inter-hemispheric HVDC connections"

This branch of the original STEVFNs tool contains the code and data used in the modelling for the research paper: "Least-regrets approach to evaluate inter-hemispheric HVDC connections".

## Use

Code and data can be directly viewed via GitHub, and are located in the directories as described in detail below. If the reader/user wishes to use the framework in this branch, they may clone it to use the model locally.

> [!IMPORTANT] 
> 2026 Notice
> The STEVFNs repo has been in development for additional projects since the conception of this paper. It currently contains a large volume of data files in additional branches.
> If cloning for use under assumptions and development for the paper Least-regrets approach to evaluate inter-hemispheric HVDC connections, we recommend cloning the individual branch

### Clone the individual branch

Via CLI, open a console or terminal and navigate to the desired directory for the cloned local branch and run:

`git clone --branch supergrid2 --single-branch https://github.com/OmNomNomzzz/STEVFNs.git`


### Data
The input data may be viewed by going into `Code/Assets` folder and into the relevant system asset.

- Demand - `EL_Demand_UM`: Represents the demand asset where the system is allowed to operate with a reliability constraint of at least 95% of total energy met. 

- `RE_PV`

- `RE_Wind`

- `BESS`

- `EL_Transport`

### Code
The per asset classes are in the relevant asset folders, inside the corresponding `__init__.py` script.

## Case Studies

The network structures and asset parameter inputs per case study and scenario are located in `Data/Case_Study/<relevant_folder>`. A single case study may have more than one scenario folder inside. All scenarios in a case study must have the same Network Structure (same asset options), but may choose different asset types to evaluate different economic assumptions, for example. Running one case study will build the network structure only once, and will solve the parameterised scenarios.







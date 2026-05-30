# Unmapped Profile FRMW Identifier

## Problem
In Tekla Structures → AVEVA E3D interoperability, structural members are imported in E3D using mappings defined in `ProfileMapping.txt`. If a mapping is missing, E3D imports the member as generic geometry (**PANE**), resulting in loss of structural intelligence. This impacts downstream workflows such as pipe support modelling, where connections cannot be made to non-intelligent steel members.

In large EPC projects, hundreds of FRMWs and thousands of members may be affected. While the interoperability utility identifies unmapped profiles, it does **not detect impacted frameworks**, forcing teams to rely on full-project reimports or manual inspection.

---

## Solution
This tool provides a **targeted workflow** to identify frameworks affected by unmapped Tekla profiles.

### Workflow
1. Extract and clean the list of unmapped profiles from the interoperability utility  
2. Pass the profile list to a **PMLFNC** via a **PMLMAC** file  
3. Scan E3D data to locate PANEs where `:TEKLA_PROFILE` matches unmapped profiles  
4. Collect and export a unique list of affected **FRMWs**

---

## How to Use
- Extract UnmappedProfiles.txt from Tekla Interoperability from AVEVA E3D.
- Provide path of this file in PMLMAC file. 
- Drag-and-drop PMLMAC file in E3D Command Window. 
- Get output Text file with affected FRMWs. 

**Important Notes**: 
- PMLFNC file uses :DISC UDA to identify ZONEs with STEEL models in E3D.

---

## Advantages

- **Improved efficiency**  
  Eliminates full-project reimports and reduces manual effort  

- **Higher accuracy**  
  Automated detection minimizes human error  

- **Preserved structural intelligence**  
  Ensures proper mapping of steel members for downstream use  

---

## Context
- Platform: AVEVA E3D  
- Source: Tekla Structures  
- Script: AVEVA PML2 (PMLMAC + PMLFNC)
# Fair Division of Indivisible Goods
 
**B.Tech Final Year Project** · Department of Computer Science and Engineering
 
Implementation of classical algorithms from the fair division literature, accompanying a reading of the survey by Amanatidis et al. (2022). Done as part of a research internship at IIT Delhi under Prof. Rohit Vaish.
 
---
 
## Contents
 
| File | Description |
|------|-------------|
| `Amanatidis_et_al_Fair_Division_Survey.pdf` | Survey paper (Amanatidis et al., 2022) |
| `fair_division.cpp` | C++ implementation of the four algorithms below |
 
---
 
## Algorithms Implemented
 
All algorithms assume **additive valuations** over indivisible goods.
 
**1. Round-Robin**
Sequential allocation where each agent picks her most-valued remaining good in turn. Guarantees **EF1** (Theorem 1, Caragiannis et al. 2019).
 
**2. Envy-Cycle Elimination**
Maintains an envy graph and rotates bundles along directed cycles before allocating each good to an unenvied agent. Guarantees **EF1**, **½-EFX**, and **½-MMS** (Lipton et al. 2004; Chan et al. 2019).
 
**3. EFX for Identical / Ordered Valuations**
Envy-Cycle Elimination on instances where all agents share the same preference ranking over goods. Guarantees **full EFX** (Theorem 3, Plaut & Roughgarden 2020).
 
**4. EFX with Charity**
Greedy partial allocation that preserves EFX throughout; goods that cannot be assigned without violating EFX are donated to a charity pool. Guarantees **partial EFX** with at most *n* − 1 unallocated goods (Chaudhury et al. 2021).
 
---
 
## Building and Running
 
```bash
g++ -std=c++17 -O2 -o fair_division fair_division.cpp
./fair_division
```
 
Requires C++17. No external dependencies.
 
The demo runs all four algorithms on three instances: the survey's Table 2 example, an identical-valuation instance, and an ordered-valuation instance, printing each allocation and verifying EF1/EFX.
 
---
 
## Key Definitions
 
- **EF1** — envy eliminable by removing *one* good from the envied bundle
- **EFX** — envy eliminable by removing *any* good from the envied bundle
- **MMS** — each agent receives at least her maximin share value
- **Ordered instance** — all agents agree on the ranking of goods (possibly with different cardinal values)
---
 
## Reference
 
> G. Amanatidis, H. Aziz, G. Birmpas, A. Filos-Ratsikas, B. Li, H. Moulin, A. A. Voudouris, X. Wu.
> **Fair Division of Indivisible Goods: A Survey.**
> *arXiv:2208.08782*, 2022.
 


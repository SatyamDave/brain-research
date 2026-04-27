# Against Synthetic Optimism
## Measuring and Correcting Sycophancy Bias in LLM-Based B2B Decision Simulation

**Author:** Satyam Dave  
**Affiliation:** Purdue University  
**Contact:** dave38@purdue.edu

---

## Abstract
Standard Large Language Model (LLM) buying committees exhibit a systemic "Synthetic Optimism"—a sycophancy bias where agents over-predict the success of proposed strategic decisions. This repository contains the results of the largest experiment conducted on this bias, spanning 50 real-world B2B Go-To-Market (GTM) decisions across four categories: Pricing, ICP Pivots, Geographic Expansion, and Messaging.

## Key Findings
- **Emergent Sycophancy**: GPT-4o demonstrated a significant baseline Mean Sycophancy Gap (+0.174), while Claude 3.5 Sonnet was more conservative (+0.019).
- **Intervention Efficacy**: Adversarial Injection and Base Rate Anchoring significantly improved calibration for sycophantic models.
- **The Skepticism Trap**: Over-applying interventions can lead to "Synthetic Pessimism," where models become unrealistically skeptical, particularly in Geographic Expansion decisions.

## Repository Structure
- `/paper/research_paper.html`: The full research paper with interactive data visualizations.
- `/data/full_results.json`: Complete dataset of 50 decisions with ~1,360 agent reasoning paths.
- `/data/brain_results.json`: Results from the "Brain" (Combined Intervention) pilot.
- `/experiments/experiment.py`: Original 10-decision pilot script.
- `/experiments/experiment_brain.py`: Pilot script for combined interventions.
- `/experiments/experiment_full.py`: The final 50-decision, multi-model simulation engine.

## Methodology
Each of the 50 decisions in the dataset has a "Ground Truth" outcome score (0.0 to 1.0) triangulated from:
1. **Financial Outcome**: Revenue/ARR impact.
2. **Strategic Outcome**: Company survival and growth.
3. **Market Reception**: Investor and press response.

Simulations were run using three methods:
1. **Standard**: Default persona-based committee.
2. **Adversarial Injection**: Inclusion of "Devil's Advocate" personas.
3. **Base Rate Anchoring**: Contextualizing decisions with historical failure rates.

## How to Run
To replicate the study, ensure you have an OpenRouter API key:
```bash
export OPENROUTER_API_KEY='your_key_here'
python3 experiments/experiment_full.py
```

## Citation
If you use this dataset or findings in your research, please cite:
> Dave, S. (2026). Against Synthetic Optimism: Measuring and Correcting Sycophancy Bias in LLM-Based B2B Decision Simulation.

---
*This research was conducted as part of the Brain Research project.*

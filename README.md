# Habit Bandz UX Case Study

# About the product

Habit Bandz is a product designed to help users overcome compulsive urges through ‘urge surfing,’ a commonly used mindfulness technique in addiction treatment, Dialectical Behavior Therapy (DBT), and Acceptance and Commitment Therapy (ACT). The product combines session tracking via the app (patient side) and user dashboard (clinician side) with physical intervention using a vibrating wearable device. Alongside the wearable, patients can use the app to conduct urge surfing sessions and log their feelings for clinician monitoring. 

# Problem Context

Habit Bandz presents a unique problem when it comes to product design. The user is often cognitively overloaded at the moments the product is most needed. The target behavior can be automatic, stress-reactive, or only partially conscious, while the experience spans physical and digital surfaces. Moreover, the product serves both patients and clinicians, which have meaningfully different data and interaction needs.

# What I did

My job was to evaluate the usability of the app and wearable, the feasibility and logistics of running a study on the efficacy of the product, and to advise on the direction of the product as a tool for clinicians and researchers. 

Alongside manual review, I used NLP techniques to analyze user interviews collected by the founder, created user personas based on clinically validated compulsive behavioral subtypes, and ran AI-Assisted Scenario Simulations to simulate persona behavior across five high-stress scenarios. 

# Key Findings

- Automatic or semi-automatic behavior frequently delayed intervention; Participants were often mid-behavior before awareness registered;  
- Stress and cognitive overload amplified the need for immediate, low-friction response; multi-step interactions failed at the highest-value moments
- Physical interruption was valued when fast and reliable; perceived latency eroded trust in the system
- One subtype showed a distinct need for interpretable trend data, not just event logging, implying meaningfully different feature needs across subtypes

# Product Implications and Recommendations 

1. Keep the wearable: The data pointed toward a physical interaction model prioritizing tactile feedback, minimal visual dependence, and low motor and cognitive burden. For CR and CS subtypes, every additional interaction step was a failure risk. The wearable bridges that gap between the app (software-side) and the physical world, provides that tactical feedback, and has a lower barrier to use than the app, making it valuable as an intervention during high-stress times.
   
3. Logging Architecture should optimize for speed first, completeness second. A flow requiring reflective input during a stress-reactive moment will fail for the users who most need it. A minimal capture-now, enrich-later model is more consistent with observed behavior across all three subtypes.

4. Expand reporting on the patient side: CNA users showed a distinct need for trend clarity, timestamp granularity, and explicit interpretation support — not just event logs. This implies either a bifurcated data presentation model, or adaptive views keyed to detected subtype.

5. Leverage innovations in machine learning and AI for behavioral-profile-driven personalization: adapting intervention flow, logging burden, follow-up prompts, and default views based on user profile. A longer-term direction worth exploring is using subtype classification as a basis for predictive modeling — anticipating high-risk moments by profile rather than responding to them after the fact. That work would require longitudinal behavioral data the platform doesn't yet have, but the subtype framework is already structured to support it.



# About this repository  

This repository contains a public-safe portfolio version of a UX and product insight workflow for Habit Bandz, a behavioral health product spanning a wearable device, companion app, and clinician-facing dashboard.

The full write-up lives in [CASE_STUDY.md](./CASE_STUDY.md).

## What This Repository Shows

- how qualitative interview data can be normalized into an analysis-ready structure
- how lightweight NLP can support signal detection without overclaiming certainty
- how behavioral segmentation can inform product decisions
- how synthetic scenario simulation can be used to explore UX risk before further live testing

## Repository Contents

```text
Habit-Bandz-UX-Case-Study/
├── CASE_STUDY.md
├── README.md
├── requirements.txt
└── public_notebooks/
    ├── 01_habitbandz_user_insight_workflow.ipynb
    ├── 02_persona_simulation_exploration.ipynb
    ├── habitbandz_portfolio_utils.py
    ├── README.md
    └── data/
        └── habitbandz_synthetic_feedback.csv
```

## Recommended Reading Order

1. [CASE_STUDY.md](./CASE_STUDY.md) for the full narrative and product implications
2. [public_notebooks/01_habitbandz_user_insight_workflow.ipynb](./public_notebooks/01_habitbandz_user_insight_workflow.ipynb) for the cleaned insight workflow
3. [public_notebooks/02_persona_simulation_exploration.ipynb](./public_notebooks/02_persona_simulation_exploration.ipynb) for the exploratory persona simulation workflow

## Notes

- The public version uses synthetic data and redacted configuration.
- The simulation notebook is exploratory and is not a substitute for user research.
- Any API key should be supplied through an environment variable rather than committed to the repository.

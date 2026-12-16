# Transportation Modeling with Bentley OpenPaths EMME

A portfolio by **Vahed Barzegari** featuring two independent case studies on the Winnipeg demonstration network. Project 01 uses Python to connect demand and assignment. Project 02 uses native EMME tools to examine how schedules, crowding, and time-dependent road demand affect assignment.

## Project 01 — Python–EMME Multimodal Transportation Modeling

Reconstructed and validated a multimodal network, then automated the exchange of demand and travel impedances between Python and EMME. A binary Logit model and static road and transit assignments formed an iterative supply–demand workflow with explicit convergence checks.

- **Modeling and automation** — Network validation, discrete choice, SOLA, Extended Transit Assignment, and convergence diagnostics.
- **Transit policy** — Compared five targeted frequency increases against a matched control using six objectives, including added ridership and benefits per additional bus-kilometre.

[Project README](01_Python_EMME_Multimodal_Modeling/README.md) · [Download technical portfolio (PDF)](01_Python_EMME_Multimodal_Modeling/docs/Python_EMME_Multimodal_Modeling_Portfolio.pdf?raw=true)

[![Python–EMME feedback workflow, binary Logit model, and convergence results](01_Python_EMME_Multimodal_Modeling/docs/images/portfolio-page-02.png)](01_Python_EMME_Multimodal_Modeling/docs/images/portfolio-page-02.png)

## Project 02 — Advanced Multimodal Transportation Modeling

Built six scenarios in an independent EMME database. Started with static SOLA and frequency-based transit, added BRT and Express schedules, and diagnosed the effects of alternative boarding congestion functions.

- **Scheduled and crowded transit** — Configured run departures and time-dependent demand, tested a capped custom penalty, and compared overload and generalized costs.
- **Time-dependent road assignment** — Ran Space-Time Traffic Assignment independently, assessed numerical stability, and used 2D and 3D Scenes playback to communicate modeled flows.

[Project README](02_Advanced_Multimodal_Assignment/README.md) · [Download technical portfolio (PDF)](02_Advanced_Multimodal_Assignment/docs/Advanced_Multimodal_Assignment_Portfolio.pdf?raw=true)

[![Crowded transit assignment comparison showing the boarding congestion function, overload charts, and trip report](02_Advanced_Multimodal_Assignment/docs/images/portfolio-page-03.png)](02_Advanced_Multimodal_Assignment/docs/images/portfolio-page-03.png)

Both case studies use teaching data and illustrate modeling workflows and interpretation.

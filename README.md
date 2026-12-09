## Hi, I'm David 👋

I'm a control software engineer based in Geneva, Switzerland. I write the software that sits between code and hardware: industrial control, real-time hardware, and the testing and CI/CD that keeps them safe to change.

- 🏭 **Now:** Automation Engineer at [SKAN](https://www.skan.com), building SCADA and data-acquisition software for pharmaceutical filling lines (zenon, C#, SQL) in a GMP-regulated environment.
- ⚛️ **Before:** 5 years at [CERN](https://home.cern) on control systems for the accelerator's power converters. I led a Python CI/CD framework for hardware-in-the-loop testing against Siemens S7-1500 PLCs over OPC-UA.
- 🎓 MSc in Electrical and Computer Engineering (Systems, Decision and Control), Instituto Superior Técnico, Lisbon.
- 🚀 Aerospace nerd and AI enthusiast. Portuguese, English and some French.

### 🏆 Hackathons

| Result | Project | What I built | Stack |
|---|---|---|---|
| 🥉 **3rd of 18** · €2,000 prize<br>[Intel Physical AI Challenge](https://luma.com/d3pjvggt), Zürich, Dec 2026 | [**Brick Inspector**](https://github.com/dcarvalh/physicalAIhack) · [live](https://dcarvalh.github.io/physicalAIhack/) | <details><summary>A robot arm that picks up bricks, inspects them and sorts out the defective ones, on one Intel laptop.</summary><br>It inspects each brick from four angles, with no human in the loop. I calibrated the SO-101 arm and its three cameras, recorded 150+ teleoperated demonstrations and fine-tuned Pi0.5 vision-language-action models to pick and place. A PatchCore anomaly detector, trained only on perfect bricks, spots cracks and marks. Everything runs on one Intel laptop: with OpenVINO I put the policy on the iGPU and the detector on the NPU, compressed the policy to INT8, and had it plan the next moves while the arm was still moving, so it never pauses.</details> | Python, LeRobot, Pi0.5 (VLA), PatchCore, OpenVINO, Intel iGPU/NPU |
| 🏆 **Jury winner**<br>[Energ-IACK](https://www.energ-ia.ch/energ-iack.html), Geneva, Nov 2026 | [**openEDM**](https://github.com/dcarvalh/energiack-edm) · [live](https://openedm.davidcarvalho.work/) | <details><summary>An open-source energy data platform that a commune owns instead of renting, built for the City of Geneva's challenge.</summary><br>I built it end to end: CSV imports that wait in a staging area until 17 automatic quality checks are reviewed, role-based access for technical staff, elected officials and citizens, several municipalities per server, and a 3D map of 10,574 real Geneva buildings from SITG and swisstopo data. It runs as a static site or as a full server.</details> | Python, FastAPI, PostgreSQL, Docker, Caddy, three.js |
| 👨‍💻 **Lead developer**<br>[Swiss {ai} Weeks](https://ai-weeks.ch/events/geneva-hackathon), Geneva, Sep 2026 | **Negotiation simulator**<br>(ICRC challenge) | <details><summary>A training simulator for humanitarian negotiators, where an LLM plays the counterpart and every score is backed by the trainee's own words.</summary><br>One LLM plays the counterpart, a second checks each trainee message against the scenario's criteria, and plain Python rules, not the AI, turn that into the score. Every point must quote the trainee's exact words, so each result can be explained. Trainers steer the scenario live from their own console, and a scenario builder tunes difficulty by running AI trainees through it. It works with local models, so sensitive ICRC material never leaves the machine.</details> | Python, Streamlit, OpenAI / DeepSeek / Ollama, pytest |

### 🔧 Other things I've built

- [**Robot Scheduler**](https://workcell.davidcarvalho.work/): schedules a robotic lab cell (nine instruments, one arm, three workflows, a 12-hour shift). Four solvers, from a greedy dispatcher to OR-Tools CP-SAT, plus a tester that checks every schedule against 12 physical rules. A 3D web replay lets you break an instrument and watch the day reschedule around it. The best solver finishes 41 workflow runs a shift, against 34 for greedy. *Python, OR-Tools, React, TypeScript, three.js*
- [**Fusion Reactor Control Systems**](https://github.com/dcarvalh/FusionReactorControlSystems) · [live](https://dcarvalh.github.io/FusionReactorControlSystems/): an interactive explainer of how a tokamak is controlled, inspired by TCV at EPFL. A 3D cutaway and a clickable cross-section show how each part (plasma, field coils, shaping coils, central solenoid) is controlled, tested and monitored, with block diagrams and sources, plus a plasma-shape morpher. *JavaScript, three.js*
- **Home lab:** a self-hosted server with Docker and NAS storage, where AI agents (Claude Code, Hermes Agent) help manage my workflows.

### 🧰 Toolbox

- **Daily:** Python · Git · Linux · GitLab CI / GitHub Actions · pytest
- **Industrial:** Siemens S7 PLCs · TIA Portal · OPC-UA · SCADA (WinCC OA, zenon) · MODBUS · PROFINET · IEC-104
- **Also:** C/C++ · C# · SQL · Bash · PowerShell · MATLAB · JavaScript

### 📫 Find me

[![Website](https://img.shields.io/badge/davidcarvalho.work-0A0A0A?style=flat&logo=googlechrome&logoColor=white)](https://davidcarvalho.work/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dcarvalh) [![CV](https://img.shields.io/badge/Download_CV-2E7D32?style=flat&logo=readdotcv&logoColor=white)](https://davidcarvalho.work/cv?s=github)

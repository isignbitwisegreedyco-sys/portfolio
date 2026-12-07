# Ankush Kushwaha — Developer Portfolio

A responsive, zero-dependency personal portfolio built with semantic HTML5, modern CSS3, and vanilla JavaScript, designed for **Software Development Engineer (SDE)** and **React.js / Front-End Developer** roles.

- **Live Portfolio:** [isignbitwisegreedyco-sys.github.io/portfolio](https://isignbitwisegreedyco-sys.github.io/portfolio/)
- **Resume:** [View / Download Resume](./Ankush_Kushwaha_Resume.pdf)

---

## About Me

Hi, I'm **Ankush Kushwaha**, a software developer based in **Noida, India**. I am pursuing an **MCA in Computer Software Engineering** at Uttaranchal University (2024–2026), building on a **B.Sc. in Computer Programming** from Chhatrapati Shahu Ji Maharaj University (CSJMU), Kanpur (2020–2023).

My focus is turning complex domain logic into fast, maintainable web interfaces. Alongside my academic projects, I worked as an **Associate Consultant at Policybazaar.ae** (Gurugram, 2026), managing 50+ daily leads at a 60% conversion rate—experience that shapes how I design FinTech and user-facing workflows.

---

## Technologies & Skills Developed

| Category | Technologies & Concepts |
| :--- | :--- |
| **Frontend & UI** | React.js (Hooks), TypeScript, JavaScript (ES6+), HTML5, CSS3 (Grid, Flexbox, Custom Properties), Responsive Web Design |
| **Languages & Core CS** | C, C++, Data Structures, TCP/IP, Computer Networking, `BigInt` Arbitrary-Precision Arithmetic |
| **Tools, Cloud & Security** | Git & GitHub, Vite, Web Audio API (Stereo PCM WAV Synthesis), Google Workspace, Data Privacy, Information Security |
| **Additional Training** | Data Science, Machine Learning, Cloud Administration (UC Santa Cruz, Yonsei University, Google Cloud, IBM, University of Michigan, Northeastern University London) |

---

## Featured Projects

1. **Cloud Sound Studio** (`Audio App`) — Synthesizes stereo PCM WAV audio buffers directly in the browser using the Web Audio API.
2. **Numerica Calc** (`Workbench`) — Orchestrates 35 modular converters powered by arbitrary-precision `BigInt` binary arithmetic.
3. **Medicare Health Insurance UAE** (`FinTech UI`) — Encodes real DHA, DoH, and MOHRE health insurance underwriting rules into an interactive interface.

---

## Portfolio Architecture & Workflow Graph

```mermaid
flowchart TD
    A["Visitor Opens index.html"] --> B["Sticky Header & Category Nav"]
    B --> C["Light / Dark Theme Toggle (data-theme)"]
    B --> D["Scroll Progress Bar (.scroll-progress)"]
    B --> E["Core Portfolio Sections"]

    E --> E1["Overview & Config Card (ankush.config.ts)"]
    E --> E2["About & Target Roles"]
    E --> E3["Projects: Cloud Sound Studio, Numerica Calc, Medicare UAE"]
    E --> E4["Skills, Experience & Certifications"]
    E --> E5["Recruiter Feedback Form (#recruiter-form)"]

    E5 --> F1["Submit via Email"]
    E5 --> F2["Copy Feedback to Clipboard"]
    E2 --> G["View / Download Resume (PDF)"]
```

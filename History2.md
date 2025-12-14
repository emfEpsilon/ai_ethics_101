---
marp: true
theme: default
paginate: true
style: |
  section {
    font-size: 1.3rem;   /* default is ~1rem */
  }
---

# 📜 History of AI Ethics: A Decade-by-Decade Analysis
## 🧠 For Machine Learning Engineers
### 📅 1950s - 2020s

<!-- note:
Welcome everyone. Today we are going to look at the history of AI Ethics.
As ML Engineers, we often think of ethics as a modern constraint, but the philosophical roots go back to the very inception of the field.
We will traverse 8 decades, looking at the specific risks identified in each era and the principles proposed to solve them.
-->

---

# 🤖 1950s: The Imitation Game & Cybernetics

*   **👶 The Birth of AI**: The era of the Turing Test and the Macy Conferences.
*   **💭 Core Question**: Can machines think, and if so, should they deceive us?
*   **📚 Key Sources**:
    *   *Turing, A. M. (1950). "Computing Machinery and Intelligence". Mind.*
    *   *Wiener, N. (1950). "The Human Use of Human Beings".*

| ⚠️ Latent Risks (1950s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Deception**: Machines passing as humans (Turing Test implications). | **Human-Centricity**: Technology must serve human purposes (Wiener). |
| **Loss of Control**: Automation speed outstripping human reaction. | **Feedback Loops**: Cybernetic control mechanisms to maintain stability. |

*   **➡️ Transition**: As we moved from theory to early implementations, the psychological impact on users became apparent.

<!-- note:
In the 1950s, AI was largely theoretical.
Alan Turing introduced the concept of the "Imitation Game."
Norbert Wiener, the father of Cybernetics, warned about "machine worship" and the danger of delegating decisions to systems we don't understand.
The risk here was primarily about deception and the speed of automation.
-->

---

# 🎭 1960s: ELIZA & The Illusion of Understanding

*   **🗣️ NLP Beginnings**: Weizenbaum creates ELIZA, a psychotherapist chatbot.
*   **😲 The ELIZA Effect**: Users attributing human emotions to simple pattern matching.
*   **📚 Key Sources**:
    *   *Weizenbaum, J. (1966). "ELIZA—a computer program for the study of natural language communication between man and machine".*
    *   *Licklider, J. C. R. (1960). "Man-Computer Symbiosis".*

| ⚠️ Latent Risks (1960s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Anthropomorphism**: Users emotionally bonding with scripts. | **Transparency**: Clarifying the machine nature of the agent. |
| **Military Application**: Heavy DARPA funding raising dual-use concerns. | **Symbiosis**: AI as a tool to augment, not replace, human intellect. |

*   **➡️ Transition**: The realization that AI could be superficial led to a critique of what computers *should* not do.

<!-- note:
The 60s gave us ELIZA. Joseph Weizenbaum was shocked that his secretary asked him to leave the room so she could talk to the bot privately.
This birthed the "ELIZA Effect."
The ethical concern shifted to emotional manipulation and the false attribution of intelligence.
Licklider proposed "Symbiosis"—keeping the human in the loop.
-->

---

# ❄️ 1970s: Critique of Pure Reason & AI Winter

*   **📉 The First Winter**: Overpromising leads to funding cuts.
*   **🛑 Limits of Computation**: Philosophers argue that human judgment cannot be fully encoded.
*   **📚 Key Sources**:
    *   *Weizenbaum, J. (1976). "Computer Power and Human Reason".*
    *   *Dreyfus, H. (1972). "What Computers Can't Do".*

| ⚠️ Latent Risks (1970s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Judgment Abdication**: Using logic for decisions requiring empathy/wisdom. | **Moral Responsibility**: Decisions affecting humans require human accountability. |
| **Hype Cycles**: Economic damage from unrealistic expectations. | **Epistemic Humility**: Acknowledging the limitations of symbolic AI. |

*   **➡️ Transition**: As symbolic AI hit walls, the 80s tried to capture human knowledge in "Expert Systems."

<!-- note:
The 70s were a time of critique.
Weizenbaum published his magnum opus, arguing that there are domains (like law and therapy) where computers *ought not* intrude, even if they could.
Hubert Dreyfus argued that human intelligence is embodied and intuitive, not just symbol manipulation.
The ethical principle here is Responsibility: you cannot blame the algorithm.
-->

---

# 👨‍⚕️ 1980s: Expert Systems & The Chinese Room

*   **🏥 Knowledge Engineering**: Systems for medical diagnosis (MYCIN) and geology.
*   **🧠 Understanding vs. Processing**: Searle's argument against "Strong AI."
*   **📚 Key Sources**:
    *   *Searle, J. (1980). "Minds, Brains, and Programs" (Chinese Room Argument).*
    *   *Winograd, T., & Flores, F. (1986). "Understanding Computers and Cognition".*

| ⚠️ Latent Risks (1980s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Brittleness**: Systems failing catastrophically outside narrow domains. | **Reliability**: Rigorous validation before deployment in critical sectors. |
| **Liability**: Who is responsible when a medical expert system kills a patient? | **Professional Ethics**: Rise of software engineering codes of conduct. |

*   **➡️ Transition**: The internet era approached, shifting focus from standalone systems to networked agents.

<!-- note:
In the 80s, AI became commercial via Expert Systems.
John Searle introduced the "Chinese Room" argument: a system can process symbols without understanding meaning.
This is crucial for ML engineers: your model processes syntax, not semantics.
The risk was "brittleness"—these systems broke easily. Liability became a major legal discussion.
-->

---

# 🌐 1990s: Autonomous Agents & Value Sensitive Design

*   **🕷️ The Web Era**: Bots, crawlers, and the first recommendation engines.
*   **🎨 Design Philosophy**: Embedding human values into the architecture itself.
*   **📚 Key Sources**:
    *   *Friedman, B. (1996). "Value-Sensitive Design".*
    *   *Nissenbaum, H. (1996). "Accountability in a Computerized Society".*

| ⚠️ Latent Risks (1990s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Privacy Invasion**: Automated data collection (Cookies/Crawlers). | **Privacy by Design**: Integrating privacy protections at the code level. |
| **Agency Loss**: Autonomous agents acting on behalf of users without consent. | **User Control**: Ensuring users can override agent behaviors. |

*   **➡️ Transition**: The accumulation of web data set the stage for the Big Data explosion of the 2000s.

<!-- note:
The 90s brought the internet.
Batya Friedman introduced "Value Sensitive Design" (VSD).
This is the idea that technology is not neutral; your choice of features encodes values.
Helen Nissenbaum highlighted how accountability diffuses in complex software systems ("The problem of many hands").
-->

---

# 📊 2000s: Big Data & The Black Box

*   **📈 Data Explosion**: Rise of Google, Amazon, and algorithmic curation.
*   **📎 Existential Risk**: Theoretical discussions on Superintelligence begin.
*   **📚 Key Sources**:
    *   *Bostrom, N. (2003). "Ethical Issues in Advanced Artificial Intelligence".*
    *   *Moor, J. H. (2006). "The Nature, Importance, and Difficulty of Machine Ethics".*

| ⚠️ Latent Risks (2000s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Filter Bubbles**: Algorithms reinforcing user biases for engagement. | **Information Diversity**: Designing for serendipity and opposing views. |
| **Misalignment**: The "Paperclip Maximizer" (optimizing wrong metrics). | **Value Alignment**: Ensuring objective functions match human intent. |

*   **➡️ Transition**: Deep Learning breakthroughs in 2012 turned these theoretical risks into immediate societal problems.

<!-- note:
The 2000s were the era of Big Data.
Nick Bostrom introduced the "Paperclip Maximizer" thought experiment—an AI destroying the world simply to optimize a trivial goal.
This decade solidified the risk of "Misalignment": the gap between what we ask the model to do and what we actually want it to do.
-->

---

# ⚖️ 2010s: Deep Learning & Algorithmic Bias

*   **🧠 The Resurgence**: ImageNet, AlphaGo, and widespread deployment.
*   **🚫 Bias Revealed**: ProPublica report, Gender Shades.
*   **📚 Key Sources**:
    *   *Angwin, J., et al. (2016). "Machine Bias" (ProPublica).*
    *   *Buolamwini, J., & Gebru, T. (2018). "Gender Shades: Intersectional Accuracy Disparities".*

| ⚠️ Latent Risks (2010s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Disparate Impact**: Models discriminating against protected groups. | **FAT* (Fairness, Accountability, Transparency)**: Formal metrics for fairness. |
| **Opacity**: "Black Box" neural networks making unexplainable decisions. | **XAI (Explainable AI)**: Techniques (SHAP, LIME) to interpret model weights. |

*   **➡️ Transition**: We solved some perception tasks, but then moved to Generative AI, creating a new class of hazards.

<!-- note:
The 2010s are likely familiar to you.
Deep Learning worked, but it was biased.
The ProPublica investigation into the COMPAS recidivism algorithm showed racial bias.
Buolamwini and Gebru showed facial recognition failed on darker-skinned women.
The industry response was FAT*: Fairness, Accountability, and Transparency.
-->

---

# 🦜 2020s: Generative AI & Stochastic Parrots

*   **📝 LLMs & Diffusion**: GPT-4, Claude, Midjourney.
*   **🌍 Scale & Sustainability**: Environmental costs and copyright wars.
*   **📚 Key Sources**:
    *   *Bender, E. M., et al. (2021). "On the Dangers of Stochastic Parrots".*
    *   *EU AI Act (2024). "Regulation laying down harmonised rules on AI".*

| ⚠️ Latent Risks (2020s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Hallucination**: Plausible-sounding but factually incorrect outputs. | **Grounding & Citations**: RAG (Retrieval-Augmented Generation) systems. |
| **Copyright/Labor**: Training on creative work without compensation. | **Data Provenance**: Tracking training data origins and consent. |

*   **🏁 Conclusion**: History shows us that every technical leap requires a corresponding ethical leap.

<!-- note:
Here we are today.
The "Stochastic Parrots" paper warned us about the dangers of large language models: bias, environmental cost, and the illusion of meaning.
We now face the EU AI Act and legal battles over copyright.
As ML Engineers, your job in this decade is not just accuracy, but safety, alignment, and provenance.
-->
---
marp: true
theme: default
paginate: true
footer: 'Generated with Gemini Pro 3'
style: |
  section {
    font-size: 1.3rem;   /* default is ~1rem */
  }
---

# 📜 History of AI Ethics
## 🧠 From Sci-Fi to Regulation
### 🎓 For Machine Learning Engineers

---

# 1940s-1950s: The Cybernetic Dawn 🌅

*   **🤖 Asimov's Laws (1942):** Isaac Asimov introduces the Three Laws of Robotics. While fiction, it set the baseline for rule-based constraints.
*   **🧠 The Turing Test (1950):** Alan Turing proposes "Computing Machinery and Intelligence," raising the question of machine consciousness.
*   **🕸️ Cybernetics (1948):** Norbert Wiener discusses control and communication, warning about automation's social impact.

| ⚠️ Latent Risks (1940s-50s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Loss of Control:** Literal interpretation of commands. | **Hard-coded Constraints:** Asimov's First Law. |
| **Deception:** Machines indistinguishable from humans. | **Transparency:** Machine identification (Turing). |
| **Labor Displacement:** Automation replacing feedback loops. | **Human-in-the-loop:** Wiener's feedback mechanisms. |

<small>
**📚 Sources:**
*   Asimov, I. (1942). "Runaround". *Astounding Science Fiction*.
*   Turing, A. M. (1950). "Computing Machinery and Intelligence". *Mind*, 59(236).
*   Wiener, N. (1948). "Cybernetics: Or Control and Communication in the Animal and the Machine". *MIT Press*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: As we moved from theory to the first working programs, the optimism of the 60s brought new philosophical challenges.

- Welcome everyone. We are starting at the very beginning.
- Before we had neural networks, we had philosophy and fiction.
- **Asimov:** It is crucial to note that Asimov's stories were actually about how these laws *fail* in edge cases. This is the earliest form of "specification gaming" or "reward hacking" in literature.
- **Turing:** Turing didn't just ask if machines could think; he implicitly asked if we could tell the difference. This is the ancestor of DeepFake concerns.
- **Wiener:** Norbert Wiener is often overlooked, but he was the first to warn that if we ask a machine to achieve a goal without specifying the *means*, it might destroy us to achieve it (the "King Midas" problem).
-->

---

# 1960s-1970s: ELIZA and the Critique of Reason 🗣️

*   **🎭 The ELIZA Effect (1966):** Joseph Weizenbaum creates ELIZA. Users attribute human emotions to a simple pattern-matching script.
*   **🛑 Weizenbaum’s Warning (1976):** Argues that AI should never make decisions requiring empathy (judicial, medical).
*   **📉 The First AI Winter:** Overpromising leads to funding cuts, highlighting the ethics of hype.

| ⚠️ Latent Risks (1960s-70s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Anthropomorphism:** Emotional bonding with scripts. | **Emotional Boundaries:** No simulated empathy. |
| **Decision Delegation:** AI making moral judgments. | **Domain Restriction:** "Off-limits" areas for AI. |
| **Hype Cycles:** Misleading funding bodies. | **Scientific Integrity:** Realistic reporting. |

<small>
**📚 Sources:**
*   Weizenbaum, J. (1966). "ELIZA—a computer program for the study of natural language communication". *CACM*.
*   Weizenbaum, J. (1976). "Computer Power and Human Reason". *W. H. Freeman*.
*   Dreyfus, H. L. (1972). "What Computers Can't Do". *Harper & Row*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: As the hype cooled, the 80s brought expert systems, shifting the focus from "thinking" machines to "liable" machines.

- **ELIZA:** Weizenbaum was horrified that his secretary treated ELIZA like a therapist. This is the first documented instance of the "ELIZA Effect"—attributing consciousness to simple outputs.
- **Moral boundaries:** Weizenbaum is a critical figure for ML engineers. He argued that even if we *could* build a judge AI, we *shouldn't*, because judgment requires human empathy, not just logic.
- **AI Winter:** The ethical failure here was professional dishonesty. Researchers promised General AI to get military funding, failed to deliver, and crashed the field.
-->

---

# 1980s-1990s: Expert Systems & Liability 🏥

*   **💊 Therac-25 (1985-87):** A radiation therapy machine controlled by software killed patients due to race conditions.
*   **📚 Expert Systems:** AI moved to specific domains (medical, loans). Questions of legal liability arose.
*   **🤖 Embodied AI:** Rodney Brooks introduces behavior-based robotics, raising safety issues in physical spaces.

| ⚠️ Latent Risks (1980s-90s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Software Reliability:** Bugs causing physical harm. | **Verification & Validation:** IEEE standards. |
| **Black Box Logic:** Systems failing without explanation. | **Explainability (XAI) v1.0:** Trace-back logic. |
| **Bias in Rules:** Hard-coding discriminatory rules. | **Fairness (Procedural):** Rules match statutes. |

<small>
**📚 Sources:**
*   Leveson, N. G., & Turner, C. S. (1993). "An investigation of the Therac-25 accidents". *Computer*, 26(7).
*   Shortliffe, E. H. (1976). "Computer-Based Medical Consultations: MYCIN". *Elsevier*.
*   Nissenbaum, H. (1994). "Computing and Accountability". *CACM*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: The internet explosion and Big Data in the 2000s changed the game from "logic rules" to "statistical bias".

- **Therac-25:** This is the canonical case study for software ethics. It wasn't "AI" in the modern sense, but it was automated control. The engineer reused code from an older model without testing.
- **Liability:** This era birthed the "Computer Malpractice" debate. If MYCIN (medical AI) misdiagnoses, is the doctor liable for listening to it, or the engineer for coding it?
- **Bias:** In the 80s, bias was explicit (hard-coded rules). In the 2000s, it became implicit (data-driven).
-->

---

# 2000s: Big Data & The Privacy Erosion 👁️

*   **🔍 Search Engines & Ads:** Google/Amazon personalize content. The "Filter Bubble" concept emerges.
*   **🕵️ Surveillance:** Post-9/11 expansion of automated surveillance and facial recognition trials.
*   **📊 Machine Learning takes over:** Shift from rule-based to statistical learning. Bias is learned from data.

| ⚠️ Latent Risks (2000s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Data Privacy:** Scraping behavior without consent. | **Privacy by Design:** Differential privacy concepts. |
| **Algorithmic Bias:** Replicating historical racism/sexism. | **Data Hygiene:** "Garbage in, Garbage out". |
| **Filter Bubbles:** Polarizing user viewpoints. | **Information Diversity:** Injecting randomness. |

<small>
**📚 Sources:**
*   Pariser, E. (2011). "The Filter Bubble: What the Internet Is Hiding from You". *Penguin*.
*   Nissenbaum, H. (2004). "Privacy as Contextual Integrity". *Washington Law Review*.
*   Friedman, B., & Nissenbaum, H. (1996). "Bias in Computer Systems". *ACM TOIS*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: The Deep Learning boom of the 2010s accelerated these risks, leading to the first formal AI Ethics guidelines.

- **The Shift:** This is where we moved from "The computer did exactly what I told it to" to "The computer learned something I didn't intend."
- **Privacy:** Nissenbaum's "Contextual Integrity" became huge here. It's not just about secrecy; it's about appropriate flow of information.
- **Filter Bubbles:** Eli Pariser coined this. We started realizing that optimizing for "engagement" (clicks) was optimizing for outrage and polarization.
-->

---

# 2010s: Deep Learning & The Ethics Boom 💥

*   **🚔 COMPAS & Bias (2016):** ProPublica reveals racial bias in recidivism algorithms.
*   **🚗 Autonomous Vehicles:** The "Trolley Problem" becomes a real engineering specification.
*   **📜 GDPR (2018):** The EU enshrines the "Right to Explanation" regarding automated decision-making.

| ⚠️ Latent Risks (2010s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Disparate Impact:** Models failing protected groups. | **Fairness Metrics:** Demographic Parity, Equalized Odds. |
| **Opacity:** Deep Neural Networks as black boxes. | **Explainable AI (XAI):** LIME, SHAP, saliency maps. |
| **Manipulation:** Psychographics for voting (Cambridge Analytica). | **Accountability:** Auditing algorithms. |

<small>
**📚 Sources:**
*   Angwin, J., et al. (2016). "Machine Bias". *ProPublica*.
*   Mittelstadt, B. D., et al. (2016). "The ethics of algorithms: Mapping the debate". *Big Data & Society*.
*   Jobin, A., Ienca, M., & Vayena, E. (2019). "The global landscape of AI ethics guidelines". *Nature Machine Intelligence*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: Which brings us to the present day—Generative AI and the existential risk debate.

- **COMPAS:** This is mandatory reading for every ML engineer. The model wasn't explicitly told race, but it found proxies (zip code, prior arrests).
- **Trolley Problem:** While philosophical, it forced engineers to code value judgments. Does the car save the passenger or the pedestrian?
- **GDPR:** This changed the industry. You cannot just deploy a black box in Europe for credit scoring anymore.
-->

---

# 2020s-Present: Generative AI & Alignment 🦍

*   **🦜 Stochastic Parrots (2021):** Bender et al. warn about LLMs amplifying bias and environmental costs.
*   **🎨 Generative Copyright:** Stable Diffusion/Midjourney raise questions about artist rights.
*   **🌍 Existential Risk (X-Risk):** Debate splits between "AI Safety" (extinction) and "AI Ethics" (current harms).

| ⚠️ Latent Risks (2020s) | 🛡️ Proposed Principles |
| :--- | :--- |
| **Hallucination:** Generating convincing false info. | **Grounding:** RAG & Watermarking. |
| **Copyright Theft:** Training on IP without consent. | **Data Provenance:** Opt-in training sets. |
| **Alignment:** Superintelligence misaligned with humanity. | **Constitutional AI:** RLHF & Guardrails. |

<small>
**📚 Sources:**
*   Bender, E. M., et al. (2021). "On the Dangers of Stochastic Parrots". *FAccT '21*.
*   Bommasani, R., et al. (2021). "On the Opportunities and Risks of Foundation Models". *Stanford CRFM*.
*   Russell, S. (2019). "Human Compatible". *Viking*.
</small>

<!-- 
SPEAKER NOTES:
➡️ TRANSITION: Conclusion and Q&A.

- **Stochastic Parrots:** This paper got Timnit Gebru fired from Google. It argues LLMs don't understand meaning; they just probabilistically chain words.
- **Alignment:** We are now using AI to police AI (Constitutional AI/RLHF).
- **The Split:** Be aware of the tension between those focusing on "Terminator" scenarios (X-Risk) and those focusing on "Bias/Racism" (Ethics). As engineers, you must handle both.
-->
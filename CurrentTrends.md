---
marp: true
style: |
  section {
    font-size: 1.4rem;   /* default is ~1rem */
  }
---

Here is a slide deck outline for your presentation on "AI Ethics: Current Trends," tailored for ML engineering students.

### Slide 1: Title Slide 🎬

**Title:** AI Ethics: Current Trends & Engineering Challenges 🤖⚖️
**Subtitle:** Navigating the Moral Landscape of Machine Learning
**Presenter:** emfEpsilon
**Date:** December 12, 2025

*   **Speaker Notes:** Welcome everyone. Today we are going to move beyond high-level philosophy and look at the concrete ethical challenges we face as engineers in 2025. We'll discuss bias, explainability, and the environmental cost of our models.
*   **Transition:** Let's start by defining why this matters for your code.

---

### Slide 2: The Shift from "What" to "How" 🛠️

**Key Points:**
*   **2020-2023:** Focus on high-level principles (Fairness, Accountability, Transparency).
*   **2024-2025:** Focus on *operationalization*. How do we implement these in CI/CD pipelines?
*   **The Engineering Gap:** Translating "Do no harm" into unit tests and loss functions.

**Source:**
*   *Mittelstadt, B. (2019). Principles alone cannot guarantee ethical AI. Nature Machine Intelligence.* (Foundational paper on the gap between principles and practice).

*   **Speaker Notes:** For years, we had vague principles. Now, the industry trend is operationalization. As engineers, you aren't just asked to "be fair"; you are asked to implement fairness constraints in your optimization objectives.
*   **Transition:** One of the biggest operational challenges remains bias mitigation.

---

### Slide 3: Algorithmic Bias & Fairness Metrics 📊

**Key Points:**
*   **Beyond Dataset Balancing:** Bias isn't just in the data; it's in the representation and aggregation.
*   **Impossibility Theorems:** You cannot satisfy all definitions of fairness (e.g., Equalized Odds vs. Calibration) simultaneously.
*   **Current Trend:** Context-aware fairness metrics rather than a "one-size-fits-all" metric.

**Source:**
*   *Kleinberg, J., Mullainathan, S., & Raghavan, M. (2016). Inherent Trade-Offs in the Fair Determination of Risk. arXiv preprint.*

*   **Speaker Notes:** You've likely heard of "garbage in, garbage out." But mathematically, we know that satisfying Equalized Odds and Calibration simultaneously is often impossible. The trend now is documenting *which* trade-off you chose and why.
*   **Transition:** Once we address bias, we need to explain our decisions to users.

---

### Slide 4: XAI (Explainable AI) vs. Interpretability 🧠

**Key Points:**
*   **The Black Box Problem:** Deep Learning models (LLMs, Vision Transformers) are opaque.
*   **Post-hoc Explanations (SHAP/LIME):** Explaining the model *after* training.
*   **Interpretability by Design:** Using models that are inherently understandable (e.g., GAMs, Decision Trees) for high-stakes domains (Healthcare, Finance).
*   **Trend:** Moving away from "saliency maps" which can be misleading, toward counterfactual explanations ("If X had been different, Y would have happened").

**Source:**
*   *Rudin, C. (2019). Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead. Nature Machine Intelligence.*

*   **Speaker Notes:** There is a massive debate right now: do we try to explain a black box, or do we refuse to use black boxes for critical decisions? Cynthia Rudin’s work argues strongly for the latter. As engineers, you need to know when an LLM is appropriate and when a linear regression is safer.
*   **Transition:** Speaking of LLMs, let's talk about the massive models dominating the landscape.

---

### Slide 5: Generative AI & Copyright/Consent 🎨📝

**Key Points:**
*   **Data Scraping:** The legal and ethical implications of training on public internet data (The "Common Crawl" debate).
*   **Model Collapse:** The risk of training future models on AI-generated data, leading to degradation.
*   **Machine Unlearning:** The engineering challenge of removing specific data points from a trained model (Right to be Forgotten).

**Source:**
*   *Shumailov, I., et al. (2023). The Curse of Recursion: Training on Generated Data Makes Models Forget. arXiv preprint.*

*   **Speaker Notes:** We are currently facing lawsuits regarding copyright. But the engineering problem is "Machine Unlearning." If a user revokes consent, how do you remove their data from a 175B parameter model without retraining from scratch? This is an active research area.
*   **Transition:** These massive models have another cost besides data: energy.

---

### Slide 6: Green AI & Carbon Footprints 🍃

**Key Points:**
*   **Red AI:** Buying performance with massive compute.
*   **Green AI:** Treating efficiency as a primary evaluation metric alongside accuracy.
*   **Inference vs. Training:** While training is costly, the aggregate cost of inference (millions of queries) often dominates.
*   **Actionable Step:** Reporting CO2e (Carbon Dioxide Equivalent) in model cards.

**Source:**
*   *Schwartz, R., et al. (2020). Green AI. Communications of the ACM.*

*   **Speaker Notes:** We often chase SOTA (State of the Art) by adding parameters. "Green AI" suggests that a lighter model with 98% accuracy is often better engineering than a massive model with 99% accuracy.
*   **Transition:** Finally, how do we document all of this?

---

### Slide 7: Governance & Model Cards 📝

**Key Points:**
*   **Model Cards:** Standardized documentation for models (Intended use, limitations, training data).
*   **Datasheets for Datasets:** Documenting the provenance and composition of data.
*   **EU AI Act (2024/2025):** Compliance is no longer optional; it's becoming law for "High Risk" systems.

**Source:**
*   *Mitchell, M., et al. (2019). Model Cards for Model Reporting. FAT* Conference.*

*   **Speaker Notes:** This is your documentation. Just as you document your API endpoints, you must document your model's limitations. If you don't define what your model *cannot* do, someone will use it for that purpose and fail.
*   **Transition:** Let's wrap up with the engineer's responsibility.

---

### Slide 8: Conclusion: The Engineer's Responsibility 🤝

**Key Points:**
*   Ethics is not a "soft skill"—it is a design constraint.
*   Ask: "Should we build this?" before "Can we build this?"
*   Stay updated: The landscape changes monthly.

*   **Speaker Notes:** As ML engineers, you are the first line of defense. You see the data distribution; you see the loss curves. You have the power to flag issues before a product ships.
*   **Transition:** [End of Presentation]
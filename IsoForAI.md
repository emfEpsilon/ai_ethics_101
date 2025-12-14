---
marp: true
theme: default
paginate: true
transition: slide
footer: "Generated wih Gemini 3.5"
style: |
  section {
    font-size: 1.4rem;   /* default is ~1rem */
  }
---

# 🤖 ISO for AI: Standards for Engineers 📐

## 🎓 A Guide for ML Practitioners

<!-- 
Speaker Notes:
*   **Introduction**: Hello everyone. Today we are going to talk about a topic that sits at the intersection of engineering, law, and ethics: ISO Standards for Artificial Intelligence.
*   **The "Why"**: As ML engineers, we love focusing on architecture, hyperparameter tuning, and getting that SOTA (State of the Art) accuracy. But in the professional world, especially in 2025, building a model is only 20% of the job. The other 80% is governance, safety, and reliability.
*   **The Shift**: We are moving from a "Wild West" era of AI development to a regulated industrial era. Just like civil engineers have building codes, we now have ISO standards.
*   **Goal**: My goal today isn't to bore you with legal text, but to translate these bureaucratic standards into actual engineering practices you can use in your MLOps pipelines and model development lifecycles.
Free-stye:
  Bien, esta industria es muy dinaminca. Hoy estamos en un momento clave, donde la regulacion empieza a tomar mucha mas importancia.
-->

---

# 📋 Agenda

*   🤔 **Why ISO Matters for ML Engineers**
*   🏗️ **ISO/IEC 42001: The AI Management System**
*   ⚠️ **ISO/IEC 23894: AI Risk Management**
*   🧪 **ISO/IEC 25059: Quality Models for AI**
*   🚀 **Practical Implementation**

<!-- 
Speaker Notes:
*   **Overview**: Here is our roadmap for the session.
*   **Why ISO Matters**: We'll start by answering the question, "Why can't I just deploy my Jupyter Notebook and call it a day?"
*   **ISO 42001**: We will look at the flagship standard, 42001, which is basically the "ISO 9001" for AI. It sets the organizational context.
*   **ISO 23894**: Then we'll get into Risk Management. This is crucial for those of you interested in AI Safety and Robustness.
*   **ISO 25059**: We'll discuss Quality Models. This defines what "quality" actually means for a neural network beyond just accuracy metrics.
*   **Implementation**: Finally, we will translate this into code, discussing tools like DVC, MLflow, and Model Cards that help you achieve compliance.

// aiso uai i si 42 thousand and one
// aiso uai i si two three eight nine four
// aiso uai i si 25 zero five nine
-->

---

# 🤔 Why Should You Care?

*   🌍 **Global Compliance**: The EU AI Act and other regulations reference these standards.
*   🤝 **Trust & Reliability**: Proves your model isn't a "black box" of chaos.
*   💼 **Career Growth**: Companies need engineers who understand governance, not just hyperparameters.
*   🛡️ **Liability**: Standards provide a framework for due diligence.

<!-- 
Speaker Notes:
*   **Global Compliance**: The EU AI Act (European Union Artificital INtelligence Act) is now in full force. If you want to deploy a high-risk AI system in Europe, you generally need to conform to harmonized standards. ISO standards are often the blueprint for these laws. Ignoring them means your product is illegal in major markets.
*   **Trust**: Clients don't trust "black boxes" anymore. They want certification. Being able to say "Our development process follows ISO 42001" is a massive competitive advantage.
*   **Career Growth**: Look at job descriptions for Senior and Staff ML Engineers. They are asking for "experience with AI governance" and "responsible AI." Knowing these standards makes you hireable for leadership roles.
*   **Liability**: If your self-driving car crashes or your medical bot misdiagnoses, the first question a court will ask is: "Did you follow standard engineering practices?" If you followed ISO standards, you have a defense. If you just "winged it," you are in trouble.
-->

---

# 🏗️ ISO/IEC 42001: The Big Picture

## 🧠 Artificial Intelligence Management System (AIMS)

*   🔄 **Plan-Do-Check-Act**: The standard lifecycle approach applied to AI.
*   📜 **Policy & Accountability**: Who owns the model? Who approves the training data?
*   🔍 **Impact Assessment**: Evaluating societal and ethical impacts before coding.
*   🛠️ **Resource Management**: Managing data, compute, and human expertise.

<!-- 
Speaker Notes:
*   **The "Container"**: Think of ISO 42001 not as a rule for how to write code, but as the container for your entire AI department. It establishes an AIMS (AI Management System).
*   **Plan-Do-Check-Act**: This is the classic Deming cycle.
    *   *Plan*: Define objectives. Don't just train a model because it's cool. What is the business value? What are the risks?
    *   *Do*: Implement the model. This is where we usually live.
    *   *Check*: Monitor the model in production. Are we drifting? Are there biases we missed?
    *   *Act*: Retrain, patch, or decommission the model.
*   **Accountability**: As engineers, we hate bureaucracy, but we need to know: Who signs off on the dataset? If the model fails, who is responsible? 42001 forces organizations to define these roles clearly so the engineer isn't the scapegoat.
*   **Resource Management**: This covers data provenance. You cannot be 42001 compliant if you don't know where your training data came from or if you don't have the rights to use it.
-->

---

# ⚠️ ISO/IEC 23894: Managing Risk

## 🎯 Specific Risks in ML

*   📊 **Data Bias**: Is your training set representative?
*   👻 **Model Drift**: How do you detect concept drift in production?
*   🔓 **Adversarial Attacks**: Is your model robust against noise injection?
*   📉 **Performance Instability**: Handling edge cases and uncertainty.

<!-- 
Speaker Notes:
*   **Risk vs. Accuracy**: In school, we optimize for Accuracy. In the real world, we optimize for Risk Minimization. ISO 23894 connects generic risk management to AI specifics.
*   **Data Bias**: This isn't just a social issue; it's an engineering failure. If your face recognition model fails on certain lighting conditions or skin tones, that is a technical defect defined as a risk under this standard.
*   **Model Drift**: The standard requires you to have continuous monitoring. You need to define thresholds. If your prediction confidence drops below X%, what happens? Do you fallback to a rule-based system? Do you alert a human?
*   **Adversarial Attacks**: Security is part of risk. Can someone poison your training data? Can someone extract private data from your model via inversion attacks? You need to document your defenses against these.
*   **Uncertainty**: The standard encourages quantifying uncertainty. Don't just output a class; output a confidence interval.
-->

---

# 🧪 ISO/IEC 25059: Quality Models

## 📏 Measuring "Good" AI

*   🎯 **Functional Suitability**: Does the model actually solve the user's problem?
*   🧩 **Compatibility**: Can it integrate with legacy non-AI systems?
*   🛡️ **Freedom from Risk**: Safety constraints and fail-safes.
*   🔦 **Transparency**: Explainability (XAI) and interpretability metrics.

<!-- 
Speaker Notes:
*   **SQuaRE Extension**: This standard is part of the SQuaRE series (Systems and software Quality Requirements and Evaluation). It adds AI-specific quality characteristics.
*   **Functional Suitability**: It's not enough that the model has high accuracy on the test set. Does it actually perform the task correctly in the context of use? Does it generalize?
*   **Compatibility**: AI systems rarely stand alone. They are usually embedded in larger software systems. This standard asks: How well does your AI component interface with the rest of the stack?
*   **Transparency**: This is huge. The standard distinguishes between "Explainability" (can you explain the logic?) and "Interpretability" (can a human understand the cause and effect?). As engineers, this means we need to implement tools like SHAP or LIME values, or use inherently interpretable models like Decision Trees when appropriate, rather than always defaulting to deep black-box networks.
-->

---

# 🚀 Practical Implementation for Engineers

## 💻 From Theory to Code

*   📝 **Model Cards**: Document inputs, outputs, and limitations (standard practice!).
*   🗂️ **Data Versioning (DVC)**: Traceability of data lineage is an ISO requirement.
*   🤖 **MLOps Pipelines**: Automated testing and deployment ensure consistency.
*   🛑 **Human-in-the-loop**: Designing systems that allow human override.

<!-- 
Speaker Notes:
*   **Actionable Advice**: Okay, enough theory. How do you actually do this in VS Code?
*   **Model Cards**: Google popularized this, but it's now essentially an industry standard for compliance. Every model you push to a repo should have a Markdown file explaining: What is this? What data was it trained on? What are its known limitations?
*   **Data Versioning**: You cannot comply with ISO standards if you have folders named `data_final_v2_fixed.csv`. Use tools like DVC (Data Version Control) or Pachyderm. You need to be able to say, "Model version 1.2 was trained on Dataset hash 4a5b..."
*   **MLOps**: CI/CD isn't just for web apps. You need CT (Continuous Training). Your pipeline should automatically run bias checks and regression tests before a model can be promoted to production.
*   **Human-in-the-loop**: If you are building high-risk systems, hard-code a "kill switch" or a review step. The standard often requires that a human can intervene if the AI starts acting weirdly.
-->

---

# 🏁 Conclusion

*   🔑 **Standards are tools, not burdens.**
*   🌐 **ISO compliance = Market Access.**
*   👷 **Better Engineering**: Standards force us to build more robust, explainable, and safe systems.

## ❓ Questions?

<!-- 
Speaker Notes:
*   **Summary**: To wrap up, don't look at ISO standards as just paperwork for managers. Look at them as a framework for engineering excellence.
*   **Market Access**: If you want to work on the coolest, most impactful projects (autonomous vehicles, medical AI, fintech), you will be working under these standards.
*   **Better Engineering**: Ultimately, following these guidelines forces you to be disciplined. It prevents technical debt. It makes your systems safer and more reliable.
*   **Q&A**: I'm happy to take any questions about how to integrate these standards into your current workflow. Thank you!
-->
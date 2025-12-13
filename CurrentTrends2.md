---
marp: true
theme: default
paginate: true
footer: 'AI Ethics: Current Trends | 2025'
style: |
  section {
    font-size: 1.5rem;   /* default is ~1rem */
  }
---

# 🤖 AI Ethics: Current Trends
## 🧭 Navigating the Moral Landscape of Machine Learning

**Presented by:** @emfEpsilon
**Date:** December 12, 2025

---

<!-- 
_class: lead
-->

# 🎯 Agenda

*   🔍 **Explainability & XAI**
*   ⚖️ **Algorithmic Fairness & Bias Mitigation**
*   🛡️ **Privacy-Preserving ML**
*   🌱 **Green AI & Sustainability**
*   📜 **Regulation & Governance (EU AI Act)**

---

# 🔍 1. Explainable AI (XAI) & Interpretability

## 🧠 The "Black Box" Problem
*   🚫 Deep Learning models (DNNs) often lack transparency, making high-stakes decision-making risky.
*   📉 There is often a trade-off between **accuracy** and **interpretability**.
*   🛠️ **Current Trend:** Moving from *post-hoc* explanations (SHAP, LIME) to *interpretable-by-design* architectures (e.g., ProtoPNet).

## 📚 Sources
*   *Rudin, C. (2019). Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead. Nature Machine Intelligence.*
*   *Gunning, D., et al. (2019). XAI—Explainable artificial intelligence. Science Robotics.*

<!-- 
**Speaker Notes:**
*   **Context:** As engineers, we love high accuracy. But in medical diagnosis or loan approval, "the model said so" isn't enough.
*   **The Conflict:** Rudin's famous paper argues that post-hoc explanations (like LIME) can actually be misleading because they approximate the model locally but don't explain the global logic.
*   **The Shift:** We are seeing a trend toward "Glass Box" models. Instead of training a ResNet-50 and slapping a heatmap on it, researchers are building prototype-based networks where the reasoning is baked into the architecture.
*   **Transition:** Speaking of hidden problems, let's talk about what happens when the data itself is flawed.
-->

---

# ⚖️ 2. Algorithmic Fairness

## 📊 Beyond "Accuracy" Metrics
*   🚩 Models trained on historical data often perpetuate historical biases (e.g., gender bias in NLP, racial bias in recidivism prediction).
*   📏 **New Metrics:** We must optimize for *Demographic Parity*, *Equalized Odds*, and *Counterfactual Fairness*, not just F1-score.
*   🔄 **Current Trend:** Causal fairness frameworks that distinguish between correlation and causation to identify discrimination.

## 📚 Sources
*   *Mehrabi, N., et al. (2021). A survey on bias and fairness in machine learning. ACM Computing Surveys.*
*   *Kusner, M. J., et al. (2017). Counterfactual fairness. NeurIPS.*

<!-- 
**Speaker Notes:**
*   **The Engineering Reality:** You can have a model with 99% accuracy that is completely unethical if that 1% error rate falls entirely on a specific demographic group.
*   **Technical Implementation:** It's not just about "cleaning data." It's about the objective function. Are you adding regularization terms to penalize bias?
*   **Causality:** The cutting edge here is Causal Inference. Kusner's work on Counterfactual Fairness asks: "If this applicant were a different race but had the exact same qualifications, would the output change?"
*   **Transition:** While fairness protects groups, we also need to protect the individual's data.
-->

---

# 🛡️ 3. Privacy-Preserving Machine Learning (PPML)

## 🔒 Learning Without Leaking
*   🕵️ **Inference Attacks:** Adversaries can reverse-engineer training data from model weights (Model Inversion).
*   🤝 **Federated Learning:** Training models across decentralized devices without sharing local data.
*   🧮 **Differential Privacy (DP):** Adding statistical noise to gradients (DP-SGD) to mathematically guarantee individual privacy.

## 📚 Sources
*   *Abadi, M., et al. (2016). Deep learning with differential privacy. CCS.*
*   *Kairouz, P., et al. (2021). Advances and open problems in federated learning. Foundations and Trends® in Machine Learning.*

<!-- 
**Speaker Notes:**
*   **The Threat:** It has been proven that Large Language Models can memorize training data, including PII (Personally Identifiable Information).
*   **The Solution:** We are moving away from centralized data lakes.
*   **Federated Learning:** Google uses this for Gboard. Your phone trains a local update, and only the weight update (encrypted) goes to the server.
*   **Differential Privacy:** Abadi's paper is the gold standard here. By clipping gradients and adding noise during backprop, we ensure that the presence or absence of a specific individual in the dataset cannot be detected.
*   **Transition:** Protecting people is crucial, but what about the environment?
-->

---

# 🌱 4. Green AI & Sustainability

## 🔋 The Carbon Footprint of Compute
*   ☁️ Training a single large Transformer model can emit as much carbon as five cars in their lifetimes.
*   🔴 **Red AI:** Buying performance with massive compute power.
*   🟢 **Green AI:** Research that treats computational efficiency as a primary evaluation metric alongside accuracy.
*   📉 **Techniques:** Quantization, Distillation, and Sparse Neural Networks.

## 📚 Sources
*   *Strubell, E., et al. (2019). Energy and policy considerations for deep learning in NLP. ACL.*
*   *Schwartz, R., et al. (2020). Green AI. Communications of the ACM.*

<!-- 
**Speaker Notes:**
*   **The Cost:** Strubell's paper was a wake-up call for the NLP community. The trend of "bigger is better" is ecologically unsustainable.
*   **Engineering Mindset:** As students, you should be proud of efficient code. Can you get 98% of the performance with 10% of the parameters?
*   **Techniques:** We are seeing a massive rise in 4-bit quantization and knowledge distillation (teaching a small student model to mimic a large teacher model).
*   **Transition:** Finally, how are governments reacting to all of this?
-->

---

# 📜 5. Regulation & Governance

## 🏛️ The Era of Compliance
*   🇪🇺 **EU AI Act (2024/2025):** The first comprehensive AI law. Categorizes AI by risk (Unacceptable, High, Limited, Minimal).
*   🇺🇸 **US Executive Order on AI:** Focuses on safety standards and watermarking content.
*   📋 **Impact on Engineers:** Documentation (Model Cards) and auditing are no longer optional; they are legal requirements for high-risk systems.

## 📚 Sources
*   *European Commission. (2021/2024). The Artificial Intelligence Act.*
*   *Mitchell, M., et al. (2019). Model cards for model reporting. FAT*.*

<!-- 
**Speaker Notes:**
*   **The Landscape:** The "Wild West" era of AI is ending.
*   **EU AI Act:** If you deploy a model in Europe that affects employment or credit scoring, it is "High Risk." You need conformity assessments.
*   **Model Cards:** Mitchell's paper introduced the idea of a "nutrition label" for models. You must document intended use, limitations, and training data demographics.
*   **Takeaway:** Ethics is no longer just a philosophy class; it's a compliance requirement for your future jobs.
-->

---

# 🏁 Conclusion

## 🚀 The Responsible Engineer
*   ✅ **Explainability** over blind trust.
*   ✅ **Fairness** as an optimization constraint.
*   ✅ **Privacy** by design.
*   ✅ **Efficiency** for sustainability.

### 🗣️ Q&A
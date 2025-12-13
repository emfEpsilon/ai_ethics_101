---
marp: true
theme: default
paginate: true
style: |
  section {
    font-size: 1.5rem;   /* default is ~1rem */
  }
---

# 🇪🇺 The EU AI Act: A Guide for ML Engineers 🤖

## 🎓 Understanding Regulation in the Age of Deployment

*   👋 **Presenter:** @emfEpsilon
*   📅 **Date:** December 12, 2025
*   🎯 **Goal:** Navigating compliance without sacrificing innovation.

<!-- 
SPEAKER NOTES:
Good morning/afternoon everyone. Today we are going to talk about the European Union Artificial Intelligence Act, commonly known as the EU AI Act. 

As Machine Learning Engineers, we often focus on accuracy, F1 scores, latency, and deployment pipelines. However, the landscape is shifting. Since 2024/2025, the legal requirements for deploying models in the EU have become strict. This isn't just for lawyers; it directly impacts how we design architectures, curate datasets, and monitor models in production.

This presentation will break down the Act into technical implications for us as engineers. We will look at the risk-based approach and what it means for your daily coding workflow.
-->

---

# 🏗️ Agenda: What We Will Cover 🗺️

*   🔍 **The Risk-Based Pyramid:** Classifying your models.
*   🚫 **Prohibited Practices:** What you simply cannot build.
*   ⚠️ **High-Risk Systems:** The core engineering burden.
*   🌫️ **General Purpose AI (GPAI):** LLMs and Foundation Models.
*   🛠️ **MLOps Implications:** Logging, Data Governance, and Human Oversight.

*   ➡️ **Transition:** Let's start by looking at the core philosophy of the legislation.
*   📚 **Source:** EU AI Act, Article 1.

<!-- 
SPEAKER NOTES:
Here is our roadmap. We will start with the "Risk Pyramid," which is the mental model you need to adopt. 
Then we will look at the "Red Lines"—the architectures and use cases that are banned.
We will spend the most time on "High-Risk Systems" because that is where most enterprise ML applications fall (like credit scoring or medical diagnosis).
We will also touch on General Purpose AI, which covers the LLMs and transformers we use daily.
Finally, we will translate this legalese into MLOps tasks.
-->

---

# 🔺 The Risk-Based Approach ⚖️

## 📊 Four Levels of Risk

*   🔴 **Unacceptable Risk:** Banned outright.
*   🟠 **High Risk:** Strict compliance obligations (conformity assessments).
*   🟡 **Limited Risk:** Transparency obligations (e.g., "You are talking to a bot").
*   🟢 **Minimal Risk:** No new obligations (Spam filters, video games).

*   ➡️ **Transition:** As engineers, we need to know which bucket our model falls into before we write a single line of code.
*   📚 **Source:** European Commission, "Regulatory Framework on AI".

<!-- 
SPEAKER NOTES:
The EU AI Act doesn't treat all AI equally. It uses a pyramid structure.
At the top, we have Unacceptable Risk. These are banned.
Below that is High Risk. This is the "heavy lifting" zone. If you build a CV system for hiring or a credit scoring model, you are here.
Limited Risk is mostly about disclosure. If you build a chatbot, the user must know it's a machine. Deepfakes must be labeled.
Minimal Risk covers the vast majority of AI use cases currently in existence, like recommendation engines for movies or spam filters.
-->

---

# 🚫 Unacceptable Risk: The "Red Lines" 🛑

## 🙅‍♂️ Do Not Build These Architectures

*   🧠 **Subliminal Techniques:** Manipulating behavior without awareness.
*   👮 **Social Scoring:** Government-led scoring of trustworthiness.
*   📸 **Real-time Biometric ID:** In public spaces for law enforcement (with narrow exceptions).
*   emotion **Emotion Recognition:** In workplaces or schools.
*   🚔 **Predictive Policing:** Based solely on profiling.

*   ➡️ **Transition:** If your Product Manager asks for these, your answer is "No, that's illegal." Now, let's look at the High-Risk category.
*   📚 **Source:** EU AI Act, Article 5.

<!-- 
SPEAKER NOTES:
These are the absolute bans. 
Subliminal techniques refer to AI designed to distort behavior in a way that causes harm.
Social scoring, similar to systems proposed in other countries, is strictly prohibited for public authorities.
Real-time remote biometric identification (facial recognition in public) is largely banned for law enforcement, though there are exceptions for terrorism or searching for missing children.
Crucially for us: Emotion recognition systems are banned in schools and workplaces. You cannot build a model to track if an employee looks "bored" or "angry."
-->

---

# ⚠️ High-Risk AI Systems: The Engineering Burden 🏋️‍♂️

## 🏥 Critical Sectors

*   🧬 **Biometrics:** Remote identification (non-real-time).
*   🎓 **Education:** Assigning students to schools or grading tests.
*   💼 **Employment:** CV-sorting algorithms (ATS).
*   🏦 **Essential Services:** Credit scoring, insurance, emergency dispatch.
*   ⚖️ **Law Enforcement & Justice:** Risk assessment tools.

*   ➡️ **Transition:** If you are building in these sectors, you have specific technical requirements to meet.
*   📚 **Source:** EU AI Act, Annex III.

<!-- 
SPEAKER NOTES:
This is the most important slide for your career. "High Risk" doesn't mean banned; it means "heavily regulated."
If you are building an Applicant Tracking System (ATS) to filter resumes, you are High Risk.
If you are building a model to determine eligibility for a bank loan, you are High Risk.
If you are building AI for medical devices, you are High Risk.
What does this mean for your code? It means you can't just `model.fit()` and deploy. You need documentation, logging, and robustness guarantees.
-->

---

# 🛠️ Technical Requirements for High-Risk AI 📝

## ⚙️ What You Must Implement

*   💾 **Data Governance:** Training, validation, and testing sets must be relevant, representative, and error-free.
*   📜 **Technical Documentation:** Detailed record of architecture, hyperparameters, and training process.
*   🪵 **Record Keeping (Logging):** Automatic recording of events (traceability).
*   🛡️ **Robustness & Cybersecurity:** Resilient against adversarial attacks.
*   👀 **Human Oversight:** Interfaces designed for human intervention (Human-in-the-loop).

*   ➡️ **Transition:** This sounds like standard MLOps, but now it is a legal requirement. Let's look at GPAI.
*   📚 **Source:** EU AI Act, Articles 10-15.

<!-- 
SPEAKER NOTES:
Here is the checklist for High-Risk systems.
1. Data Governance: You must prove your data is representative to avoid bias. You need to document your data lineage.
2. Documentation: You need to keep version control of not just code, but the model artifacts and the design decisions.
3. Logging: Your system must log its own activity so that if something goes wrong, auditors can trace what happened.
4. Robustness: You must test against adversarial examples.
5. Human Oversight: You must build a UI that allows a human to hit a "stop" button or override the model's decision.
-->

---

# 🌫️ General Purpose AI (GPAI) 🤖

## 🧠 Foundation Models & LLMs

*   📦 **Transparency:** Must publish detailed summaries of training content (copyright).
*   🏷️ **Watermarking:** AI-generated content must be detectable.
*   💥 **Systemic Risk:** Powerful models ( > $10^{25}$ FLOPs) have extra evaluations and adversarial testing requirements.
*   ⚡ **Energy Efficiency:** Reporting on energy consumption during training.

*   ➡️ **Transition:** So, how do we integrate this into our daily workflow?
*   📚 **Source:** EU AI Act, Articles 51-53.

<!-- 
SPEAKER NOTES:
The Act was updated specifically to address the rise of ChatGPT and other Foundation Models.
If you are fine-tuning a massive open-source model or building a GPAI:
You must respect copyright law and publish a summary of training data.
You must ensure outputs are marked as machine-generated.
For the "Systemic Risk" models (the absolute largest models like GPT-4 or Gemini), there are requirements for "Red Teaming" and reporting serious incidents to the AI Office.
-->

---

# 🚀 MLOps & Compliance Integration 🔄

## 💻 From DevOps to "ComplianceOps"

*   🗂️ **Data Versioning:** Use tools like DVC or Pachyderm to track data lineage.
*   🧪 **Model Cards:** Automate the generation of Model Cards (Hugging Face style) for documentation.
*   📉 **Bias Testing:** Integrate libraries like `Fairlearn` or `AIF360` into CI/CD pipelines.
*   🔒 **Adversarial Testing:** Use `Adversarial Robustness Toolbox` (ART) in unit tests.

*   ➡️ **Transition:** Compliance is not just paperwork; it is code.
*   📚 **Source:** Best Practices in MLOps.

<!-- 
SPEAKER NOTES:
How do we survive this? We automate.
Don't do compliance manually.
Use Data Version Control (DVC) so you can prove exactly which dataset trained which model.
Automate your documentation. Generate Model Cards automatically during the build process.
Add bias testing to your CI/CD pipeline. If the model's fairness metric drops below a threshold, the build should fail, just like a syntax error.
Use libraries like ART to test for security vulnerabilities automatically.
-->

---

# 🏁 Conclusion: The Engineer's Responsibility 🤝

## 🌟 Key Takeaways

*   🧐 **Know Your Risk Level:** Is it Prohibited, High, Limited, or Minimal?
*   📝 **Document Everything:** If it isn't documented, it didn't happen.
*   ⚖️ **Bias is a Bug:** Treat unfairness as a critical software defect.
*   🌍 **Global Impact:** The "Brussels Effect" means these standards will likely spread globally.

*   ➡️ **Transition:** Thank you for listening. Questions?
*   📚 **Source:** Summary of Presentation.

<!-- 
SPEAKER NOTES:
To wrap up:
1. Always assess the risk level of your project immediately.
2. Documentation is now as important as code.
3. Treat bias and lack of robustness as bugs, not just "model characteristics."
4. Even if you aren't in Europe, these standards are becoming the global benchmark (The Brussels Effect).
Thank you for your time. I am happy to take questions about specific use cases.
-->
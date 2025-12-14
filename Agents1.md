---
marp: true
theme: default
paginate: true
backgroundColor: #f0f4f8
style: |
  section {
    font-size: 24px;
  }
  h1 {
    color: #2c3e50;
  }
  h2 {
    color: #34495e;
  }
  a {
    color: #2980b9;
    font-size: 0.8em;
  }
---

# 🤖 History of AI Agents
## From Symbolic Logic to Autonomous Reinforcement Learning

**Target Audience:** Machine Learning Engineers
**Date:** December 13, 2025

---

<!-- 
_class: lead
-->

# 🕰️ Part 1: The Symbolic Era (1950s - 1980s)

<!-- 
**Speaker Notes:**
*   **Introduction:** Welcome everyone. Today we aren't just looking at "AI" broadly, but specifically at "Agents"—systems that perceive an environment and act upon it to achieve a goal.
*   **Context:** We start in the 1950s. The hardware was primitive, but the theoretical foundations were incredibly strong.
*   **Transition:** Let's look at the very first concept of a machine that could "think" and "act."
-->

---

## 🧠 The Birth of the "Agent" Concept (1950s)

*   📜 **The Turing Test & Intelligent Machinery:** Alan Turing proposed that an agent is defined by its behavior, not its internal mechanics.
*   ♟️ **Logic Theorist (1956):** Often considered the first AI program, it proved mathematical theorems using heuristics, acting as a reasoning agent.
*   🏗️ **GPS (General Problem Solver) (1959):** Newell and Simon created an agent designed to solve *any* formalized problem using Means-Ends Analysis.

**📚 Sources:**
*   *Turing, A. M. (1950). Computing Machinery and Intelligence. Mind, 59(236), 433–460.*
*   *Newell, A., & Simon, H. A. (1956). The logic theory machine: A complex information processing system. IRE Transactions on Information Theory.*
*   *Russell, S. J., & Norvig, P. (2021). Artificial Intelligence: A Modern Approach (4th ed.). Pearson.*

<!-- 
**Speaker Notes:**
*   **Turing:** Turing didn't use the word "agent" as we do today, but he defined the *boundary* of the agent—the input/output behavior.
*   **Logic Theorist:** This was crucial because it introduced *heuristics*. It didn't just brute force; it searched a tree of possibilities intelligently.
*   **GPS:** The General Problem Solver separated knowledge of the problem from the strategy of solving it. This is the ancestor of the "model-based" agent.
*   **Transition:** However, these agents lived in abstract math worlds. What happened when we tried to put them in a specific domain?
-->

---

## 🏰 Expert Systems & Knowledge-Based Agents (1970s-80s)

*   💊 **MYCIN (1970s):** An agent for diagnosing blood infections. It used ~600 rules and certainty factors (early probabilistic reasoning).
*   💎 **R1/XCON (1980):** A commercial success for configuring VAX computer systems. It demonstrated that agents could have economic value.
*   📉 **The Limitation:** These were **Reflex Agents** with state. They lacked learning capabilities and suffered from the "Knowledge Acquisition Bottleneck."

**📚 Sources:**
*   *Shortliffe, E. H. (1976). Computer-Based Medical Consultations: MYCIN. Elsevier.*
*   *McDermott, J. (1982). R1: A Rule-Based Configurer of Computer Systems. Artificial Intelligence, 19(1), 39-88.*
*   *Feigenbaum, E. A. (1977). The Art of Artificial Intelligence: Themes and Case Studies of Knowledge Engineering. IJCAI.*

<!-- 
**Speaker Notes:**
*   **Shift in Paradigm:** We moved from "General Solvers" to "Expert Systems." The intelligence was in the *data* (the rules), not just the search algorithm.
*   **MYCIN:** Note the use of "certainty factors." This was a precursor to Bayesian networks. It dealt with uncertainty, which is a key requirement for real-world agents.
*   **The Bottleneck:** The problem was you had to interview experts to code the rules. The agent couldn't learn from data. If the environment changed, the agent broke.
*   **Transition:** To fix this brittleness, we needed a new architecture. Enter the "Intelligent Agent" paradigm shift of the 90s.
-->

---

<!-- 
_class: lead
-->

# 🚀 Part 2: The Rise of Learning Agents (1990s - 2010s)

<!-- 
**Speaker Notes:**
*   **Context:** In the 90s, compute power increased, and the "AI Winter" thawed.
*   **Key Change:** We stopped trying to program "knowledge" and started programming "utility functions" and "rewards."
*   **Transition:** Let's look at how we standardized what an agent actually is.
-->

---

## 📐 The AIMA Paradigm & Rational Agents (1995)

*   📘 **The Standard Model:** Russell & Norvig formalized the agent as a function $f: P^* \rightarrow A$ (Percept sequences to Actions).
*   🎯 **Rationality:** An agent is rational if it selects the action that maximizes the **expected value** of the performance measure.
*   🌍 **Environment Types:** Defined the workspace: Fully vs. Partially Observable, Deterministic vs. Stochastic, Static vs. Dynamic.

**📚 Sources:**
*   *Russell, S. J., & Norvig, P. (1995). Artificial Intelligence: A Modern Approach (1st ed.). Prentice Hall.*
*   *Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. The Knowledge Engineering Review.*

<!-- 
**Speaker Notes:**
*   **AIMA:** The publication of "Artificial Intelligence: A Modern Approach" (AIMA) unified the field. Before this, logic, search, and planning were disparate fields.
*   **Rationality:** This is a critical definition for engineers. It's not about "thinking like a human"; it's about maximizing a utility function given the available information.
*   **Environment:** As engineers, you must classify your environment before building the agent. Is it stochastic? Is it adversarial?
*   **Transition:** Once we defined the environment, we needed agents that could navigate it without a map.
-->

---

## 🎮 Reinforcement Learning: Q-Learning (1989-1992)

*   🐕 **Watkins' Q-Learning (1989):** Introduced model-free reinforcement learning. The agent learns the value of an action in a state ($Q(s,a)$) without knowing the transition probabilities.
*   🎲 **TD-Gammon (1992):** Gerald Tesauro used Temporal Difference learning with a neural network to play Backgammon at a master level.
*   🔑 **Significance:** This was the first major proof that an agent could learn complex strategies from self-play and delayed rewards.

**📚 Sources:**
*   *Watkins, C. J. C. H., & Dayan, P. (1992). Q-learning. Machine Learning, 8(3), 279–292.*
*   *Tesauro, G. (1995). Temporal difference learning and TD-Gammon. Communications of the ACM, 38(3).*
*   *Sutton, R. S., & Barto, A. G. (2018). Reinforcement Learning: An Introduction. MIT Press.*

<!-- 
**Speaker Notes:**
*   **Q-Learning:** This is the grandfather of modern RL. The math is elegant: $Q(s,a) \leftarrow Q(s,a) + \alpha [r + \gamma \max Q(s',a') - Q(s,a)]$.
*   **TD-Gammon:** This was ahead of its time. It used a neural net to approximate the Q-function long before "Deep RL" was a buzzword.
*   **Self-Play:** The concept that an agent acts as its own teacher is fundamental to modern systems like AlphaGo.
*   **Transition:** But these systems struggled with high-dimensional inputs (like pixels). We needed Deep Learning.
-->

---

<!-- 
_class: lead
-->

# 🌌 Part 3: The Deep Learning & Generative Era (2013 - Present)

<!-- 
**Speaker Notes:**
*   **Context:** 2012 was the AlexNet moment for Computer Vision. 2013 was the moment for Agents.
*   **Key Change:** End-to-end learning. Pixels in, actions out.
*   **Transition:** The breakthrough that woke the world up to AI agents.
-->

---

## 🕹️ Deep Q-Networks (DQN) & Atari (2013-2015)

*   👾 **The Breakthrough:** DeepMind combined Q-Learning with Deep Convolutional Neural Networks.
*   🧠 **Experience Replay:** Solved the issue of correlated data in RL by storing transitions in a buffer and sampling randomly.
*   👁️ **End-to-End:** The agent learned to play Atari games directly from raw pixels, achieving superhuman performance on Breakout and Pong.

**📚 Sources:**
*   *Mnih, V., et al. (2013). Playing Atari with Deep Reinforcement Learning. NIPS Deep Learning Workshop.*
*   *Mnih, V., et al. (2015). Human-level control through deep reinforcement learning. Nature, 518(7540), 529–533.*

<!-- 
**Speaker Notes:**
*   **DQN:** This is a mandatory study for any ML engineer.
*   **Technical Innovation:** The "Experience Replay" buffer and the "Target Network" were the engineering hacks that made the unstable non-linear function approximation (Neural Nets) work with RL.
*   **Impact:** It proved one architecture could solve multiple different tasks without tweaking the code, just by retraining.
*   **Transition:** If Atari was impressive, the next step was considered "impossible" for another decade.
-->

---

## ♟️ AlphaGo & The Monte Carlo Tree Search (2016)

*   🌳 **MCTS + Deep Learning:** Combined Monte Carlo Tree Search (classic planning) with Policy Networks (to select moves) and Value Networks (to evaluate positions).
*   🤯 **Move 37:** In Game 2 against Lee Sedol, AlphaGo played a move that human experts initially thought was a mistake, demonstrating "machine creativity."
*   🤖 **AlphaZero (2017):** Removed human data entirely. It learned Chess, Shogi, and Go purely from self-play, beating AlphaGo 100-0.

**📚 Sources:**
*   *Silver, D., et al. (2016). Mastering the game of Go with deep neural networks and tree search. Nature, 529(7587), 484–489.*
*   *Silver, D., et al. (2017). Mastering the game of Go without human knowledge. Nature, 550(7676), 354–359.*

<!-- 
**Speaker Notes:**
*   **Hybrid Architecture:** AlphaGo wasn't just a neural net. It was a neural net guiding a search algorithm. This hybrid approach is still state-of-the-art for reasoning.
*   **AlphaZero:** This is the pinnacle of the "Tabula Rasa" (blank slate) approach. No domain knowledge, just the rules of the game.
*   **Transition:** We mastered games. But what about language and open-ended tasks?
-->

---

## 🗣️ LLM-Based Autonomous Agents (2023-Present)

*   🧩 **ReAct Pattern (Reason + Act):** LLMs are used as the "Brain" to generate reasoning traces and task-specific actions.
*   🛠️ **Tool Use:** Agents like AutoGPT or ChatGPT Plugins can invoke external APIs (Search, Python REPL) to solve problems.
*   💾 **Memory Systems:** Integration of Vector Databases (RAG) allows agents to maintain long-term context, moving beyond the context window limit.

**📚 Sources:**
*   *Yao, S., et al. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. ICLR.*
*   *Park, J. S., et al. (2023). Generative Agents: Interactive Simulacra of Human Behavior. UIST.*
*   *Wang, L., et al. (2023). A Survey on Large Language Model based Autonomous Agents. arXiv:2308.11432.*

<!-- 
**Speaker Notes:**
*   **Current Frontier:** This is where we are today. We are moving from "RL Agents" to "Language Agents."
*   **ReAct:** The model outputs a thought: "I need to find the weather," then an action: "Search(Weather)," then observes the output.
*   **Generative Agents:** The Stanford paper (Park et al.) showed agents in a Sims-like world exhibiting emergent social behavior.
*   **Conclusion:** We have moved from hard-coded logic to learning from pixels, and now to reasoning via language.
-->
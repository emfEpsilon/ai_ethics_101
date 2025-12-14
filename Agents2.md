---
marp: true
theme: default
paginate: true
footer: 'History of AI Agents | 2025'
style: |
  section {
    font-size: 1.5rem;   /* default is ~1rem */
  }
---

# 🤖 History of AI Agents: From Logic to LLMs

## 🎓 For Machine Learning Engineers

---

# 🏛️ The Foundations: Symbolic AI & Logic (1950s-1970s)

*   **🧠 The Logic Theorist (1956):** Often considered the first AI program, it proved mathematical theorems using heuristic search.
*   **🏗️ General Problem Solver (GPS) (1959):** Newell & Simon's attempt to create a universal problem-solving machine based on means-ends analysis.
*   **🧊 SHRDLU (1970):** Terry Winograd's natural language understanding program that manipulated blocks in a virtual world.

### 📚 Sources
1.  *Newell, A., & Simon, H. A. (1956). "The Logic Theory Machine--A Complex Information Processing System." IRE Transactions on Information Theory.*
2.  *Winograd, T. (1971). "Procedures as a Representation for Data in a Computer Program for Understanding Natural Language." MIT AI Technical Report.*

<!-- 
**Speaker Notes:**
Welcome everyone. To understand where we are going with modern agents, we must look back at the "Good Old-Fashioned AI" (GOFAI) era. We started with the Logic Theorist in 1956, which was groundbreaking because it demonstrated that machines could perform tasks requiring intelligence, specifically proving theorems in Principia Mathematica. Then came the General Problem Solver, which introduced the concept of means-ends analysis—breaking a problem down into differences between the current state and the goal state. Finally, SHRDLU in 1970 was a massive leap in Natural Language Understanding within a micro-world. It showed us that agents could interact with an environment via language, albeit a very restricted "blocks world." These systems relied heavily on hard-coded rules and symbolic logic, lacking the ability to learn from data, but they established the fundamental concept of an agent: an entity that perceives and acts.

**Transition:** However, pure logic proved brittle in the real world. This led to a shift towards knowledge-intensive systems.
-->

---

# 🕸️ The Era of Expert Systems & Reactive Architectures (1980s-1990s)

*   **👨‍⚕️ MYCIN & DENDRAL:** Rule-based systems that separated the knowledge base from the inference engine.
*   **🐜 Subsumption Architecture (1986):** Rodney Brooks introduced behavior-based robotics. Instead of complex internal modeling, agents reacted directly to sensors.
*   **♟️ Deep Blue (1997):** A brute-force, search-heavy agent that defeated Kasparov, marking a milestone in adversarial search agents.

### 📚 Sources
1.  *Shortliffe, E. H. (1976). "Computer-Based Medical Consultations: MYCIN." Elsevier.*
2.  *Brooks, R. (1986). "A Robust Layered Control System for a Mobile Robot." IEEE Journal of Robotics and Automation.*
3.  *Campbell, M., Hoane, A. J., & Hsu, F. (2002). "Deep Blue." Artificial Intelligence.*

<!-- 
**Speaker Notes:**
In the 80s, we moved to Expert Systems like MYCIN. For you as engineers, the key architectural innovation here was the separation of the *inference engine* from the *knowledge base*. This allowed for modularity. However, these systems were notoriously difficult to update (the knowledge acquisition bottleneck). In reaction to these heavy cognitive models, Rodney Brooks proposed the Subsumption Architecture. He argued that "intelligence is in the eye of the observer" and built robots based on layers of simple behaviors (like "avoid obstacle") rather than complex world modeling. This was the birth of reactive agents. The era culminated with Deep Blue in 1997. While Deep Blue wasn't a "learning" agent in the modern sense, its alpha-beta search capabilities demonstrated that specific, narrow agents could outperform humans in complex domains.

**Transition:** While Deep Blue conquered chess, the real world is stochastic, not deterministic. We needed agents that could handle uncertainty.
-->

---

# 🎲 Probabilistic Agents & Reinforcement Learning (1990s-2010s)

*   **📊 Bayesian Networks:** Agents began modeling uncertainty using directed acyclic graphs (Pearl).
*   **🎮 TD-Gammon (1992):** Gerald Tesauro used temporal-difference learning with a neural network to play Backgammon at a master level.
*   **🧹 Roomba (2002):** The first commercially successful autonomous agent, utilizing simple reactive behaviors and random walk algorithms.

### 📚 Sources
1.  *Pearl, J. (1988). "Probabilistic Reasoning in Intelligent Systems: Networks of Plausible Inference." Morgan Kaufmann.*
2.  *Tesauro, G. (1995). "Temporal Difference Learning and TD-Gammon." Communications of the ACM.*
3.  *Tribelhorn, B., & Dodds, Z. (2007). "Evaluating the Roomba: A low-cost, ubiquitous platform for robotics research and education." IEEE.*

<!-- 
**Speaker Notes:**
This is where things get interesting for ML engineers. We moved away from hard logic to probability. Judea Pearl's work on Bayesian Networks allowed agents to reason under uncertainty—a requirement for the real world. Simultaneously, Reinforcement Learning (RL) began to shine. TD-Gammon was a pivotal moment; it was one of the first successful instances of combining a neural network (as a function approximator) with RL (Temporal Difference learning). It learned by playing against itself, foreshadowing AlphaGo. On the consumer side, the Roomba proved that agents didn't need to be super-intelligent to be useful; they just needed to be autonomous and robust enough to navigate a living room.

**Transition:** But the true explosion of capability came when we combined RL with Deep Learning.
-->

---

# 🧠 Deep Reinforcement Learning Agents (2013-2018)

*   **🕹️ DQN (Deep Q-Network) (2013):** DeepMind showed an agent playing Atari games directly from raw pixels, achieving human-level performance.
*   **⚪ AlphaGo (2016):** Combined Monte Carlo Tree Search (MCTS) with deep neural networks (policy and value networks) to defeat Lee Sedol.
*   **🤝 OpenAI Five (2018):** Demonstrated that agents could cooperate in complex, continuous environments (Dota 2) using LSTM-based PPO.

### 📚 Sources
1.  *Mnih, V., et al. (2015). "Human-level control through deep reinforcement learning." Nature.*
2.  *Silver, D., et al. (2016). "Mastering the game of Go with deep neural networks and tree search." Nature.*
3.  *Berner, C., et al. (2019). "Dota 2 with Large Scale Deep Reinforcement Learning." arXiv preprint.*

<!-- 
**Speaker Notes:**
This era is likely familiar to many of you. The Deep Q-Network (DQN) paper changed everything. It was the first time we successfully stabilized the training of a deep network with Q-learning, using techniques like Experience Replay and Target Networks. Then came AlphaGo. The engineering marvel here was the hybrid architecture: using a Policy Network to narrow the search breadth and a Value Network to reduce search depth within MCTS. Finally, OpenAI Five pushed the boundaries of multi-agent systems. It showed that with massive scale (PPO algorithm and LSTMs for memory), agents could learn long-term strategy and cooperation in a continuous action space, moving far beyond the discrete moves of board games.

**Transition:** These agents were powerful, but they were specialists. They couldn't generalize. Enter the Transformers.
-->

---

# 🗣️ The Rise of LLM-Based Agents (2020-Present)

*   **🧩 Prompt Engineering & Chain-of-Thought (2022):** Discovering that LLMs can reason through intermediate steps (Wei et al.).
*   **🛠️ Tool Use (ReAct) (2022):** Agents that generate reasoning traces *and* task-specific actions (e.g., querying an API).
*   **🤖 AutoGPT & BabyAGI (2023):** Recursive loops where the LLM acts as a controller, creating tasks, executing them, and storing results in vector memory.

### 📚 Sources
1.  *Wei, J., et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models." NeurIPS.*
2.  *Yao, S., et al. (2022). "ReAct: Synergizing Reasoning and Acting in Language Models." ICLR.*
3.  *Wang, L., et al. (2023). "A Survey on Large Language Model based Autonomous Agents." arXiv preprint.*

<!-- 
**Speaker Notes:**
We are now in the current paradigm: The LLM as the cognitive engine. Unlike AlphaGo, which is a specialist, LLM agents are generalists. The breakthrough paper here is "ReAct" (Reason + Act). It formalized the loop where a model thinks about what to do, performs an action (like calling a Python function or a search tool), observes the output, and then thinks again. This allows the agent to interact with the external world. We also saw the rise of autonomous loops like AutoGPT, which utilize vector databases for long-term memory. As engineers, you should note that the "agent" is no longer just the model weights; it is the *system* comprising the LLM, the prompt strategy, the memory store, and the toolset.

**Transition:** So, what does the future architecture look like for us?
-->

---

# 🔮 Future Directions: Multi-Modal & Embodied Agents

*   **👀 VLA (Vision-Language-Action) Models:** Models like RT-2 (Robotic Transformer) that output robot actions directly from visual and text inputs.
*   **🌐 Multi-Agent Orchestration:** Frameworks like MetaGPT or AutoGen where multiple specialized agents (Coder, Reviewer, PM) collaborate.
*   **🧠 System 2 Thinking:** Moving beyond "fast" token prediction to "slow" deliberate search and planning (Q* hypothesis).

### 📚 Sources
1.  *Brohan, A., et al. (2023). "RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control." Google DeepMind.*
2.  *Hong, S., et al. (2023). "MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework." ICLR.*
3.  *LeCun, Y. (2022). "A Path Towards Autonomous Machine Intelligence." OpenReview.*

<!-- 
**Speaker Notes:**
To wrap up, let's look at the frontier. We are moving towards Embodied AI. Google's RT-2 is a prime example of a VLA model—it doesn't just output text; it outputs tokenized robot actions. It transfers semantic knowledge from the web to physical control. Secondly, we are seeing a shift to Multi-Agent Systems (MAS). Instead of one giant model doing everything, we use frameworks like AutoGen to simulate a software company with different agent roles. Finally, the holy grail is "System 2" thinking. Current LLMs are System 1 (instinctive). Future agents will likely incorporate tree-search planning algorithms *during inference* to verify their own logic before acting, bridging the gap between the probabilistic nature of LLMs and the rigorous logic of the 1950s.

**Transition:** Thank you for listening. Let's open the floor for questions.
-->
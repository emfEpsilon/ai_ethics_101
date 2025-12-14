---
marp: true
theme: default
paginate: true
backgroundColor: #fefefe
style: |
  section { font-size: 24px; }
  h1 { color: #2c3e50; }
  h2 { color: #34495e; }
  a { color: #3498db; }
---

# 🤖 AI Agents: From LLMs to Autonomous Systems

**Target Audience:** Machine Learning Engineers
**Date:** December 13, 2025

---

<!-- 
_class: lead
-->

# 🧠 What is an AI Agent?

### 📝 Definition
An AI Agent is a system that uses a Large Language Model (LLM) as a central reasoning engine to perceive its environment, plan actions, and execute those actions using tools to achieve a specific goal.

### 📚 Key Sources
1.  **Weng, L. (2023).** "LLM-powered Autonomous Agents." *Lil'Log*. [Link](https://lilianweng.github.io/posts/2023-06-23-agent/)
2.  **Xi, Z., et al. (2023).** "The Rise and Potential of Large Language Model Based Agents: A Survey." *arXiv preprint arXiv:2309.07864*. [Link](https://arxiv.org/abs/2309.07864)

<!-- 
**Speaker Notes:**
Welcome everyone. Today we are moving beyond standard prompt engineering and RAG to discuss AI Agents. While a standard LLM is a passive engine—waiting for input to generate text—an Agent is an active system. It wraps the LLM in a control loop. As defined by Lilian Weng from OpenAI and surveyed extensively by Xi et al., an agent treats the LLM as a "brain" capable of reasoning. It perceives a state, decides on a course of action, and actually executes code or API calls to change that state. This shift from "Chatbot" to "Agent" is the fundamental transition from generative AI to actionable AI.

**Transition:** Let's look at the architectural breakdown of how this actually works.
-->

---

# 🏗️ The Agent Architecture

### 🧩 Core Components
*   **Profile/Persona:** The specific role and constraints.
*   **Memory:** Short-term (context window) vs. Long-term (Vector DBs).
*   **Planning:** Breaking complex goals into sub-tasks.
*   **Action:** Using tools (APIs, Code Interpreter).

### 📚 Key Sources
1.  **Sumers, T., et al. (2023).** "Cognitive Architectures for Language Agents." *arXiv preprint arXiv:2309.02427*. [Link](https://arxiv.org/abs/2309.02427)
2.  **Park, J. S., et al. (2023).** "Generative Agents: Interactive Simulacra of Human Behavior." *Stanford University*. [Link](https://arxiv.org/abs/2304.03442)

<!-- 
**Speaker Notes:**
When we engineer an agent, we aren't just fine-tuning weights; we are building a cognitive architecture. As described in the famous "Generative Agents" paper from Stanford (the Sims paper), we need distinct modules. First, Memory: The context window is our RAM, but we need Vector Databases (like Pinecone or Milvus) to act as our hard drive for long-term retrieval. Second, Planning: The ability to decompose a user request like "Build a web app" into steps like "Write HTML," "Write CSS," and "Debug." Finally, Action: The interface where the model outputs structured JSON to call functions, rather than just natural language.

**Transition:** The most critical part of this architecture for engineers is the Planning module.
-->

---

# 🗺️ Planning Mechanisms

### 🛠️ Techniques
*   **Chain of Thought (CoT):** Step-by-step reasoning.
*   **ReAct (Reason + Act):** Interleaving reasoning traces with action execution.
*   **Tree of Thoughts (ToT):** Exploring multiple reasoning paths.

### 📚 Key Sources
1.  **Wei, J., et al. (2022).** "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models." *NeurIPS*. [Link](https://arxiv.org/abs/2201.11903)
2.  **Yao, S., et al. (2022).** "ReAct: Synergizing Reasoning and Acting in Language Models." *ICLR 2023*. [Link](https://arxiv.org/abs/2210.03629)
3.  **Yao, S., et al. (2023).** "Tree of Thoughts: Deliberate Problem Solving with Large Language Models." *arXiv*. [Link](https://arxiv.org/abs/2305.10601)

<!-- 
**Speaker Notes:**
How does the agent know what to do next? This is where prompt engineering meets control flow. The baseline is Chain of Thought (CoT), introduced by Google Research, which simply asks the model to "think step by step." However, for agents, we rely heavily on ReAct, proposed by Yao et al. ReAct forces the model to generate a "Thought," then an "Action," then observe the "Observation" from the tool output. If the observation indicates failure, the model loops back to generate a new thought. For complex problems, Tree of Thoughts allows the agent to simulate multiple futures before committing to one, similar to a chess engine's lookahead.

**Transition:** Planning is useless without the ability to interact with the world, which brings us to Tool Use.
-->

---

# 🛠️ Tool Use & Function Calling

### 🔌 Mechanisms
*   **Function Calling (OpenAI/Anthropic):** Fine-tuned capability to output structured JSON.
*   **Gorilla LLM:** Models specifically fine-tuned for API calls.
*   **Code Interpreter:** Executing Python in a sandboxed environment.

### 📚 Key Sources
1.  **Patil, S. G., et al. (2023).** "Gorilla: Large Language Model Connected with Massive APIs." *UC Berkeley*. [Link](https://arxiv.org/abs/2305.15334)
2.  **Schick, T., et al. (2023).** "Toolformer: Language Models Can Teach Themselves to Use Tools." *Meta AI*. [Link](https://arxiv.org/abs/2302.04761)

<!-- 
**Speaker Notes:**
To an LLM, a "tool" is just a function signature described in the system prompt. The "Toolformer" paper by Meta demonstrated that models can learn to invoke external APIs (like a calculator or a calendar) implicitly. In modern production engineering, we use OpenAI's Function Calling or models like Gorilla from UC Berkeley, which are fine-tuned specifically to reduce hallucination in API arguments. When the model outputs a JSON object matching your function schema, your runtime executes the code and feeds the result back. This closes the loop between the probabilistic world of LLMs and the deterministic world of software engineering.

**Transition:** Despite these advancements, agents are far from perfect. Let's discuss the limitations.
-->

---

# 🚧 Challenges & Limitations

### ⚠️ Critical Issues
*   **Infinite Loops:** Agents getting stuck repeating the same failed action.
*   **Context Overflow:** Long chains of thought exceeding token limits.
*   **Hallucination in Planning:** Inventing tools that don't exist.

### 📚 Key Sources
1.  **Liu, N., et al. (2023).** "AgentBench: Evaluating LLMs as Agents." *Tsinghua University*. [Link](https://arxiv.org/abs/2308.03688)
2.  **Kaddour, J., et al. (2023).** "Challenges and Applications of Large Language Models." *arXiv*. [Link](https://arxiv.org/abs/2307.10169)

<!-- 
**Speaker Notes:**
As we build these systems, we encounter significant reliability issues. AgentBench benchmarks show that while GPT-4 performs well, smaller models struggle significantly with multi-step reasoning. A common failure mode is the "Infinite Loop," where an agent tries a tool, gets an error, and tries the exact same tool again without changing parameters. Additionally, as the ReAct loop grows, the history fills the context window, leading to "catastrophic forgetting" of the original instruction. Engineers must implement strict "max_iterations" guards and summarization steps to keep the agent on track.

**Transition:** Finally, let's look at the frameworks you can use to build these today.
-->

---

# 🧰 Frameworks & The Future

### 🚀 Engineering Stack
*   **LangChain / LangGraph:** Orchestration and state management.
*   **AutoGPT:** Autonomous loops.
*   **Microsoft AutoGen:** Multi-agent conversation frameworks.

### 📚 Key Sources
1.  **Wu, Q., et al. (2023).** "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation." *Microsoft Research*. [Link](https://arxiv.org/abs/2308.08155)
2.  **Chase, H. (2022).** "LangChain Documentation." [Link](https://python.langchain.com/docs/get_started/introduction)

<!-- 
**Speaker Notes:**
You don't have to build the control loop from scratch. LangChain is the industry standard for orchestration, and their new LangGraph library specifically handles the cyclic nature of agent loops. Microsoft's AutoGen takes a different approach, allowing you to spawn multiple agents (e.g., a "Coder" agent and a "Reviewer" agent) that converse with each other to solve a task. The future of this field lies in Multi-Agent Systems (MAS), where specialized agents collaborate, rather than one monolithic agent trying to do everything.

**Transition:** Thank you for your attention.
-->
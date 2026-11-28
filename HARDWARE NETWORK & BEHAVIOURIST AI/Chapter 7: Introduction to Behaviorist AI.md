
<div align="center">

# 🤖 Chapter 7: Introduction to Behaviorist AI

## AI Focused on Observable Actions and How Experience Shapes Them

![Chapter](https://img.shields.io/badge/Chapter-7-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Behaviorist_AI-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**OBSERVE → DECIDE → ACT → ADAPT**

*From computational hardware to intelligent behaviour.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Define Behaviorist AI and its main principles.
- Compare behaviorism and cognitivism.
- Identify agents, environments, observations, and actions.
- Explain the agent-environment loop.
- Describe how AI agents perceive, decide, and act.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Introduction to Behaviorist AI"]
    B["Behaviorism versus Cognitivism"]
    C["Understanding AI Agents"]
    D["Agent and Environment"]
    E["Agent-Environment Loop"]
    F["Perception"]
    G["Decision-Making"]
    H["Action"]
    I["Learning from Experience"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
    style I fill:#9333ea,color:#fff
```

---

## 🧠 What Is Behaviorist AI?

Behaviorist AI focuses on observable actions and how experience shapes those actions.

Rather than examining intelligence exclusively through internal reasoning processes, the behaviorist perspective considers how an intelligent system behaves when interacting with its surroundings.

### Fundamental Concepts

| Concept | Explanation |
|---|---|
| Observable behaviour | Actions that can be seen or measured. |
| Environment | The surroundings in which an intelligent system operates. |
| Interaction | The exchange of information and actions between an agent and its environment. |
| Experience | Information obtained through previous interactions. |
| Adaptation | Changing future behaviour based on experience or learning. |

### Basic Behaviorist AI Model

```mermaid
flowchart LR
    A["Environment"]
    B["Observation"]
    C["AI Agent"]
    D["Action"]
    E["Outcome and Feedback"]

    A --> B --> C --> D --> E
    E --> A
    E -.->|"Learning when supported"| C

    style A fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

### Example — Learning to Navigate a Maze

Imagine a robot attempting to find its way through a maze.

During its initial attempts, the robot may choose routes that lead to obstacles or dead ends.

A learning system can use experience and feedback to improve its future decisions.

The robot's behaviour may gradually become more effective as it encounters different situations.

> [!IMPORTANT]
> Behaviorist AI emphasises observable behaviour and the influence of experience. Not every system that performs an action is necessarily capable of learning.

---

## ⚖️ Behaviorism vs. Cognitivism

Behaviorism and cognitivism represent two different perspectives on intelligence.

### Main Comparison

| Perspective | Definition / Focus | Maze Example |
|---|---|---|
| **Behaviorism** | Observable behaviour: actions that can be seen or measured, and how experience shapes them. | How does feedback change the robot's actions? |
| **Cognitivism** | Internal processes such as memory, reasoning, and planning. | How does the robot use a remembered map? |

These are two perspectives on intelligence that can overlap within AI systems.

---

### Behaviorism

The behaviorist perspective focuses on observable actions and how those actions are influenced by experience.

For example, a robot may learn that turning left in a particular situation produces a better outcome than turning right.

```mermaid
flowchart TD
    A["Robot Encounters a Situation"]
    B["Performs an Action"]
    C["Receives Environmental Feedback"]
    D["Learning Process"]
    E["Adjusted Future Behaviour"]

    A --> B --> C --> D --> E
    E --> A

    style B fill:#2563eb,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Key Characteristics

- Focuses on observable actions.
- Examines interactions with the environment.
- Considers how experience influences behaviour.
- Evaluates changes in actions and outcomes.

---

### Cognitivism

The cognitivist perspective focuses on internal processes associated with intelligent behaviour.

These processes may include memory, reasoning, planning and internal representations of the environment.

For example, a robot may store a map of a maze and use it to plan a route towards the exit.

```mermaid
flowchart TD
    A["Environmental Information"]
    B["Internal Representation"]
    C["Memory"]
    D["Reasoning and Planning"]
    E["Selected Action"]

    A --> B
    B <--> C
    B --> D
    C --> D
    D --> E

    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Key Characteristics

- Focuses on internal information processing.
- Uses concepts such as memory and reasoning.
- Considers planning and decision-making.
- May use internal models of the environment.

---

### Extended Comparison

| Characteristic | Behaviorism | Cognitivism |
|---|---|---|
| Main focus | Observable actions | Internal mental or computational processes |
| Central question | How does experience shape behaviour? | How is information processed to produce decisions? |
| Learning emphasis | Behavioural changes through experience | Knowledge, representations and reasoning |
| Maze example | Learning which actions produce better outcomes | Planning a route using a remembered map |
| Evaluation | Observed actions and outcomes | Internal processes and resulting behaviour |

### Two Perspectives, One Intelligent System

```mermaid
flowchart TD
    A["Artificial Intelligence"]

    A --> B["Behaviorist Perspective"]
    A --> C["Cognitivist Perspective"]

    B --> D["Observable Actions"]
    B --> E["Experience and Feedback"]

    C --> F["Memory"]
    C --> G["Reasoning and Planning"]

    D --> H["Intelligent Behaviour"]
    E --> H
    F --> H
    G --> H

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

> [!NOTE]
> Behaviorism and cognitivism are not necessarily mutually exclusive. An intelligent system can learn from environmental feedback while also using memory and planning.

---

## 🕹️ What Is an AI Agent?

An **agent** is a system that observes its environment and chooses actions to achieve a goal.

An agent may operate using predefined programmed rules, a learned strategy or a combination of both.

### Fundamental Components

| Term | Definition | Maze Example |
|---|---|---|
| **Agent** | Decision-making system. | The robot. |
| **Environment** | Surroundings it interacts with. | The maze. |
| **Observation** | Sensor information received. | Nearby walls. |
| **Action** | Operation the agent performs. | Move forward or turn. |
| **Goal** | Intended result. | Reach the exit. |

---

### Agent Architecture

```mermaid
flowchart TD
    E["Environment"]

    subgraph AGENT["INTELLIGENT AGENT"]
        S["Observation"]
        P["Perception"]
        D["Decision-Making"]
        A["Action Mechanism"]

        S --> P --> D --> A
    end

    E -->|"Sensor Information"| S
    A -->|"Action"| E

    G["Goal"] -.-> D
    M["Policy"] -.-> D

    style E fill:#0891b2,color:#fff
    style P fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style A fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

*Conceptual architecture of an intelligent agent interacting with its environment.*

---

### Understanding Each Component

#### 1. Agent

The agent is responsible for selecting and performing actions.

Examples include:

- Autonomous robots
- Game-playing AI systems
- Intelligent software assistants
- Adaptive control systems

#### 2. Environment

The environment is the surrounding system or world with which the agent interacts.

Examples include:

- A physical maze
- A virtual game world
- A smart home
- A simulated warehouse

#### 3. Observation

An observation is information received by the agent about its environment.

An agent may obtain observations through:

- Cameras
- Distance sensors
- Temperature sensors
- Microphones
- Digital system inputs

An observation may provide only partial information about the environment.

#### 4. Action

An action is an operation selected and performed by the agent.

For example:

- Move forward.
- Turn left.
- Turn right.
- Stop moving.
- Pick up an object.

#### 5. Goal

A goal represents the intended result of the agent's behaviour.

For a maze-navigation robot, the goal may be to reach the exit.

---

### Example — Maze Navigation Robot

```text
┌─────┬─────┬─────┬─────┬─────┐
│  S  │     │  █  │     │     │
├─────┼─────┼─────┼─────┼─────┤
│  R  │     │  █  │     │  █  │
├─────┼─────┼─────┼─────┼─────┤
│  █  │     │     │     │     │
├─────┼─────┼─────┼─────┼─────┤
│     │  █  │  █  │     │  E  │
└─────┴─────┴─────┴─────┴─────┘

S = Starting position
R = Robot
E = Exit
█ = Obstacle or wall
```

The robot must observe nearby obstacles, select suitable actions and interact with the maze to reach its intended destination.

### Identifying the Agent Components

| Component | Identification |
|---|---|
| Agent | Maze-navigation robot |
| Environment | Maze and its obstacles |
| Observation | Nearby walls and available paths |
| Action | Move forward, turn left or turn right |
| Goal | Reach the exit |

> [!TIP]
> Whenever analysing an AI system, begin by identifying its agent, environment, observations, actions and goal.

---

## 🔄 The Agent-Environment Loop

An intelligent agent continuously interacts with its environment.

The **agent-environment loop** describes the repeated process of observing the surroundings, selecting an action, performing the action and receiving new information.

### Main Stages

| Stage | Process | Maze Example |
|:---:|---|---|
| 1 | **Observe** | Detect nearby walls. |
| 2 | **Choose** | Select a turn. |
| 3 | **Act** | Motors turn the robot. |
| 4 | **Observe Again** | Receive new sensor information. |

---

### Agent-Environment Interaction Diagram

```mermaid
flowchart LR
    A["Environment"]
    B["Observation"]
    C["AI Agent"]
    D["Choose Action"]
    E["Perform Action"]

    A --> B --> C --> D --> E
    E --> A

    style A fill:#0891b2,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

This cycle continues as the agent receives new information and performs further actions.

---

### Step-by-Step Example

Imagine a robot moving through a maze.

| Interaction | Observation | Selected Action | Outcome |
|:---:|---|---|---|
| 1 | Path ahead is clear | Move forward | Robot changes position |
| 2 | Wall detected ahead | Turn left | Robot changes direction |
| 3 | New path is clear | Move forward | Robot progresses |
| 4 | Another obstacle detected | Turn right | Robot changes direction |
| 5 | Exit detected | Move towards exit | Goal may be achieved |

Each action changes the agent's relationship with the environment and may produce a new observation.

### Sequential Interaction

```mermaid
sequenceDiagram
    participant A as AI Agent
    participant E as Maze Environment

    E-->>A: Observation of nearby walls
    A->>A: Select suitable action
    A->>E: Turn left

    E-->>A: New sensor information
    A->>A: Select next action
    A->>E: Move forward

    E-->>A: Updated observation
    A->>A: Continue decision-making
```

---

### Adding Rewards to the Agent-Environment Loop

During reinforcement learning, the agent also receives numerical rewards.

A reward provides feedback associated with an action or outcome.

```mermaid
flowchart TD
    E["Environment"]
    O["Observation"]
    A["Agent"]
    D["Selected Action"]
    R["Numerical Reward"]
    L["Learning Update"]

    E --> O --> A
    A --> D --> E

    E --> R
    R --> L
    L -->|"Update Strategy"| A

    style E fill:#0891b2,color:#fff
    style A fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style R fill:#ea580c,color:#fff
    style L fill:#16a34a,color:#fff
```

### Illustrative Maze Rewards

| Event | Example Reward |
|---|---:|
| Reach the exit | +10 |
| Move without reaching the exit | -1 |
| Collide with a wall | -5 |

These values are illustrative rather than universal reinforcement learning rules.

A learning algorithm may use this feedback to improve its action-selection strategy over time.

> [!NOTE]
> The general agent-environment loop does not require reinforcement learning. An agent may interact with an environment using fixed rules without updating its behaviour.

---

## 👁️ Perception, Decision & Action

Intelligent agents interact with their surroundings through three important processes:

1. Perception
2. Decision-making
3. Action

These are separate but connected stages.

### Main Processes

| Step | Definition | Maze Example |
|---|---|---|
| **Perception** | Interpreting sensor information. (What is around me?) | Sensors detect a wall ahead. |
| **Decision** | Choosing what to do. (What should I do?) | The policy chooses a left turn. |
| **Action** | An operation affecting the environment. (Carry it out.) | Motors turn the robot left. |

---

### Complete Perception–Decision–Action Pipeline

```mermaid
flowchart LR
    A["Environment"]
    B["Sensor Input"]
    C["Perception"]
    D["Decision"]
    E["Action"]
    F["Environmental Change"]

    A --> B --> C --> D --> E --> F
    F --> A

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

---

### Stage 1 — Perception

**Perception** involves interpreting observations received from the environment.

The agent uses available information to understand relevant aspects of its surroundings.

For example, a distance sensor may measure the distance between a robot and an obstacle.

### Perception Process

```mermaid
flowchart LR
    A["Physical Obstacle"]
    B["Distance Sensor"]
    C["Sensor Measurement"]
    D["Interpret Measurement"]
    E["Wall Detected"]

    A --> B --> C --> D --> E

    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
```

### Illustrative Sensor Readings

| Sensor | Distance Reading | Interpretation |
|---|---:|---|
| Front sensor | 5 cm | Obstacle nearby |
| Left sensor | 40 cm | More open space |
| Right sensor | 8 cm | Obstacle nearby |

These measurements provide information that the agent can use when selecting its next action.

> [!NOTE]
> Receiving a sensor measurement and interpreting that measurement are related but distinct processes.

---

### Stage 2 — Decision-Making

Decision-making involves selecting an action based on available observations, goals and the agent's strategy.

A **policy** is a strategy for choosing actions.

A policy may be represented using:

- Programmed rules
- A lookup table
- A mathematical function
- A trained neural network

### Simple Policy Example

Consider a robot using the following programmed strategy.

| Observation | Selected Action |
|---|---|
| Path ahead is clear | Move forward |
| Front blocked, left clear | Turn left |
| Front blocked, right clear | Turn right |
| All available directions blocked | Stop or perform a suitable recovery action |

### Decision-Making Flowchart

```mermaid
flowchart TD
    A["Receive Environmental Observation"]
    B{"Path Ahead Clear?"}
    C["Move Forward"]
    D{"Left Path Clear?"}
    E["Turn Left"]
    F{"Right Path Clear?"}
    G["Turn Right"]
    H["Stop or Recover"]

    A --> B

    B -->|Yes| C
    B -->|No| D

    D -->|Yes| E
    D -->|No| F

    F -->|Yes| G
    F -->|No| H

    style C fill:#16a34a,color:#fff
    style E fill:#2563eb,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
```

This example represents a fixed programmed policy rather than a learned policy.

---

### Stage 3 — Action

An action is an operation that may affect the environment or the agent's position within it.

In a physical robot, actions may be performed through actuators such as motors.

### Robot Action Process

```mermaid
flowchart LR
    A["Selected Action"]
    B["Controller"]
    C["Motor Commands"]
    D["Robot Movement"]
    E["New Observation"]

    A --> B --> C --> D --> E

    style A fill:#9333ea,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#16a34a,color:#fff
```

### Example — Turning Left

1. The robot detects an obstacle ahead.
2. The agent selects a left-turn action.
3. The controller sends appropriate commands to the motors.
4. The robot turns left.
5. Sensors collect new information about the surroundings.

---

### Comparing the Three Processes

| Process | Main Question | Input | Output |
|---|---|---|---|
| Perception | What is happening around me? | Sensor information | Interpreted observation |
| Decision-making | What should I do? | Observation and policy | Selected action |
| Action | How do I carry it out? | Selected action | Executed operation |

> [!IMPORTANT]
> Detecting, choosing and acting are separate steps. A sensor detecting a wall does not automatically determine which direction the robot should turn.

---

## 📜 Understanding Policies

A **policy** is the strategy an agent uses to choose actions.

A policy helps determine how the agent responds to available information about its environment.

### Basic Policy Representation

```mermaid
flowchart LR
    A["Current Observation or State"]
    B["Policy"]
    C["Selected Action"]

    A --> B --> C

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#16a34a,color:#fff
```

### Policy Example

Suppose a robot observes a wall directly ahead and an open path to its left.

Its policy may select:

**Action: Turn left**

A different policy might select another suitable action depending on the goal and available information.

---

## 🧩 Programmed Rules vs. Learned Behaviour

An agent may use programmed rules or a learned strategy.

Understanding this distinction is important before studying reinforcement learning.

### Programmed Rules

A programmed agent follows instructions defined by its developer.

```mermaid
flowchart LR
    A["Observation"]
    B["Predefined Rule"]
    C["Action"]

    A --> B --> C

    style B fill:#2563eb,color:#fff
```

Example:

> If an obstacle is detected ahead, turn left.

The rule remains unchanged unless it is modified or the system includes a separate adaptation mechanism.

---

### Learned Behaviour

A learning agent can adjust its future decisions based on experience.

```mermaid
flowchart TD
    A["Observation"]
    B["Current Policy"]
    C["Action"]
    D["Outcome and Feedback"]
    E["Learning Algorithm"]

    A --> B --> C --> D --> E
    E -->|"Update Policy"| B

    style B fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

For example, a robot may discover that turning right produces better outcomes in a particular situation and adjust its future action-selection strategy.

### Main Comparison

| Characteristic | Programmed Rules | Learned Behaviour |
|---|---|---|
| Strategy | Defined by a developer | Developed or adjusted through learning |
| Response | Follows existing rules | Uses a learned policy |
| Experience | Does not necessarily change the rules | May influence future behaviour |
| Flexibility | Limited by programmed conditions | Depends on learning and generalisation |
| Example | Always turn left at a wall | Learn which action produces better outcomes |

---

### Worked Example — Learning from Feedback

Consider a simplified maze situation in which a robot can turn left or right.

The robot receives a reward of 1 for a successful outcome and 0 otherwise.

| Trial | Selected Action | Observed Outcome | Reward |
|:---:|---|---|---:|
| 1 | Left | Dead end | 0 |
| 2 | Right | Successful progress | 1 |
| 3 | Left | Dead end | 0 |
| 4 | Right | Successful progress | 1 |
| 5 | Left | Dead end | 0 |
| 6 | Right | Successful progress | 1 |

### Observed Results

| Action | Successful Trials | Total Trials |
|---|---:|---:|
| Left | 0 | 3 |
| Right | 3 | 3 |

A simple learning strategy could use this experience to prefer turning right when encountering the same situation.

However, these limited observations do not prove that turning right is always the best action in every maze.

> [!TIP]
> Learning from experience means using past information to improve future decisions, rather than assuming that one successful action will always work.

---

## 🛠️ Connecting Hardware to Intelligent Behaviour

The previous chapters introduced computer hardware, processors, AI accelerators, memory systems and networking.

An intelligent physical agent uses these technologies to interact with its environment.

### Hardware Supporting an AI Agent

| Hardware Component | Contribution |
|---|---|
| Sensor | Collects information about the environment. |
| Processor | Executes perception and decision-making instructions. |
| Memory | Stores program instructions, model parameters and working data. |
| AI accelerator | Accelerates supported model calculations when required. |
| Controller | Coordinates device operations. |
| Actuator | Performs physical actions. |
| Network interface | Enables communication with other systems when needed. |

### Integrated Intelligent Robot Architecture

```mermaid
flowchart TD
    E["Physical Environment"]

    subgraph ROBOT["INTELLIGENT ROBOT"]
        S["Sensors"]
        P["Processor"]
        M["Memory"]
        D["Decision-Making Policy"]
        C["Motor Controller"]
        A["Actuators"]

        S --> P
        P <--> M
        P --> D
        D --> C --> A
    end

    E --> S
    A --> E

    N["Optional Network Connection"] <--> P

    style S fill:#2563eb,color:#fff
    style P fill:#9333ea,color:#fff
    style M fill:#0891b2,color:#fff
    style D fill:#9333ea,color:#fff
    style C fill:#ea580c,color:#fff
    style A fill:#16a34a,color:#fff
```

### Relationship with Previous Chapters

| Chapter | Contribution to Intelligent Agents |
|:---:|---|
| 1 | Provides the physical foundations of intelligent computing. |
| 2 | Explains how digital circuits perform calculations. |
| 3 | Introduces processor architectures for different workloads. |
| 4 | Explains specialised hardware for AI computations. |
| 5 | Introduces memory, embedded systems and low-power computing. |
| 6 | Explains network communication and digital security. |
| 7 | Introduces intelligent agents and observable behaviour. |

> [!NOTE]
> Not every AI agent requires physical sensors, motors or specialised hardware. Software agents can interact entirely with digital environments.

---

## 🌍 Examples of AI Agents

Intelligent agents can operate in both physical and virtual environments.

| Application | Agent | Environment | Observation | Action |
|---|---|---|---|---|
| Maze navigation | Robot | Physical maze | Nearby walls | Move or turn |
| Gaming | Game-playing AI | Virtual game world | Game information | Select a move |
| Smart home | Intelligent controller | Household | Temperature and occupancy | Adjust settings |
| Industrial robotics | Robotic controller | Factory workspace | Object position | Move or grasp |
| Warehouse automation | Mobile robot | Warehouse | Obstacles and routes | Navigate |

These examples illustrate how agent-environment interactions can be applied to different types of intelligent systems.

Whether a particular agent qualifies as a learning system depends on how its behaviour is developed and adapted.

---

## 🔗 Connecting Everything Together

Behaviorist AI brings together observations, actions, environmental feedback and experience.

### Complete Intelligent Behaviour Framework

```mermaid
flowchart TD
    A["Environment"]
    B["Observation"]
    C["Perception"]
    D["Policy and Decision-Making"]
    E["Action"]
    F["Environmental Outcome"]
    G["Feedback"]
    H["Learning and Adaptation"]

    A --> B --> C --> D --> E --> F
    F --> A

    F --> G --> H
    H -.->|"When learning is supported"| D

    I["Goal"] -.-> D
    J["Hardware and Software"] -.-> C
    J -.-> D
    J -.-> E

    style A fill:#0891b2,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

### Relationships Between Key Concepts

| Concept | Contribution |
|---|---|
| Behaviorism | Focuses on observable behaviour and the influence of experience. |
| Cognitivism | Examines internal processes such as memory and reasoning. |
| Agent | Selects and performs actions. |
| Environment | Provides the surroundings for interaction. |
| Observation | Supplies information about the environment. |
| Perception | Interprets available information. |
| Policy | Provides a strategy for selecting actions. |
| Action | Influences the environment or the agent's situation. |
| Feedback | Provides information about outcomes. |
| Learning | Can improve future behaviour through experience. |

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Behaviorist AI | An approach emphasising observable behaviour and how experience shapes actions. |
| Behaviorism | A perspective focusing on observable behaviour and environmental influences. |
| Cognitivism | A perspective focusing on internal processes such as memory, reasoning and planning. |
| Agent | A system that observes its environment and selects actions. |
| Environment | The surroundings or system with which an agent interacts. |
| Observation | Information received by an agent about its environment. |
| Action | An operation performed by an agent. |
| Goal | The intended result of an agent's behaviour. |
| Perception | The interpretation of received information. |
| Decision-Making | The process of selecting an action. |
| Policy | A strategy for choosing actions. |
| Sensor | A device that measures a physical quantity. |
| Actuator | A component that produces a physical action. |
| Feedback | Information received about an action or outcome. |
| Reward | Numerical feedback used in reinforcement learning. |
| Experience | Information obtained through previous interactions. |
| Adaptation | Adjustment of behaviour or strategies in response to information or learning. |
| Agent-Environment Loop | The repeated interaction between an agent and its environment. |

---

## 📝 Chapter Summary

- Behaviorist AI focuses on observable actions and learning from experience.
- Behaviorism studies actions, while cognitivism focuses on internal thinking processes.
- AI agents observe their environment and take actions to achieve goals.
- The agent-environment loop is a continuous cycle of observing and acting.
- AI agents use perception, decision-making, and action to interact with their surroundings.

### Additional Key Takeaways

- Behaviorism and cognitivism can overlap within intelligent systems.
- Observations may provide incomplete information about the environment.
- A policy determines how an agent selects actions.
- Programmed rules do not necessarily involve learning.
- Learning agents can adapt future decisions using experience.
- Reinforcement learning introduces numerical rewards into the interaction process.
- Hardware and software provide the resources required to implement intelligent agents.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 7))
        Behaviorist AI
            Observable Actions
            Experience
            Feedback
            Adaptation
        Perspectives
            Behaviorism
                Observable Behaviour
                Environmental Interaction
            Cognitivism
                Memory
                Reasoning
                Planning
        AI Agents
            Agent
            Environment
            Observation
            Action
            Goal
        Agent Environment Loop
            Observe
            Choose
            Act
            Observe Again
        Intelligent Interaction
            Perception
            Decision
            Action
        Policies
            Programmed Rules
            Learned Strategies
        Learning
            Experience
            Feedback
            Rewards
            Improved Behaviour
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What is the main focus of Behaviorist AI?

<details>
<summary><strong>Reveal Answer</strong></summary>

Behaviorist AI focuses on observable actions and how experience influences an intelligent system's behaviour.

It examines how agents interact with their environments and how their actions may improve through learning.

</details>

---

### Question 2

What is the difference between behaviorism and cognitivism?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Behaviorism** focuses on observable actions and how experience shapes behaviour.

**Cognitivism** focuses on internal processes such as memory, reasoning and planning.

These perspectives can overlap within intelligent systems.

</details>

---

### Question 3

A robot is attempting to navigate through a maze.

Identify its:

- Agent
- Environment
- Observation
- Action
- Goal

<details>
<summary><strong>Reveal Answer</strong></summary>

| Component | Answer |
|---|---|
| Agent | The robot |
| Environment | The maze |
| Observation | Nearby walls and available paths |
| Action | Moving forward or turning |
| Goal | Reaching the exit |

</details>

---

### Question 4

Arrange the following stages in the correct order:

- Perform an action
- Observe the environment
- Receive new information
- Select an action

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Observe the environment.
2. Select an action.
3. Perform the action.
4. Receive new information.

The process then repeats.

</details>

---

### Question 5

What is a policy in artificial intelligence?

<details>
<summary><strong>Reveal Answer</strong></summary>

A policy is a strategy that determines how an agent selects actions based on available information.

A policy may consist of programmed rules or a learned decision-making strategy.

</details>

---

### Question 6

A robot's sensor detects a wall directly ahead.

The robot decides to turn left, and its motors execute the movement.

Identify the perception, decision and action stages.

<details>
<summary><strong>Reveal Answer</strong></summary>

- **Perception:** Interpreting sensor information and identifying the wall.
- **Decision:** Selecting a left turn.
- **Action:** Executing the left turn using the motors.

</details>

---

### Question 7

Does every intelligent agent learn from experience?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

Some agents follow predefined programmed rules without changing their behaviour through experience.

Other agents use learning algorithms that can adjust their strategies based on previous interactions.

</details>

---

### Question 8

What additional information does an agent receive during reinforcement learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

The agent receives numerical rewards associated with actions or outcomes.

A reinforcement learning algorithm uses this information to improve the agent's decision-making strategy.

</details>

---

### Question 9

A robot stores a map of its surroundings and uses the map to plan a route.

Which perspective primarily examines this internal planning process?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Cognitivism.**

Cognitivism examines internal processes such as memory, reasoning and planning.

The robot's observable actions can also be examined from a behaviorist perspective.

</details>

---

### Question 10

What is the difference between an observation and an action?

<details>
<summary><strong>Reveal Answer</strong></summary>

An observation is information received by an agent about its environment.

An action is an operation selected and performed by the agent.

For example, detecting a wall is associated with observation and perception, while turning left is an action.

</details>

---

## 🛠️ Practical Learning Challenge

### Design an Intelligent Maze-Navigation Robot

Imagine that you are developing a small robot capable of navigating through a maze.

The robot has:

- Three distance sensors.
- A microcontroller.
- Local memory.
- Two motors.
- A decision-making policy.

### Proposed System

```mermaid
flowchart TD
    A["Maze Environment"]

    A --> B["Front Sensor"]
    A --> C["Left Sensor"]
    A --> D["Right Sensor"]

    B --> E["Microcontroller"]
    C --> E
    D --> E

    E <--> F["Memory"]
    E --> G["Decision-Making Policy"]

    G --> H["Motor Controller"]

    H --> I["Left Motor"]
    H --> J["Right Motor"]

    I --> K["Robot Movement"]
    J --> K

    K --> A

    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
    style K fill:#16a34a,color:#fff
```

### Your Task

1. Identify the agent and environment.
2. Identify the available observations.
3. Define three possible actions.
4. State the robot's goal.
5. Design a simple programmed policy.
6. Explain how feedback could be introduced.
7. Describe how the robot might improve its behaviour through learning.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Requirement | Suggested Answer |
|---|---|
| Agent | Maze-navigation robot |
| Environment | Maze containing walls, paths and an exit |
| Observations | Distance readings from front, left and right sensors |
| Actions | Move forward, turn left and turn right |
| Goal | Reach the maze exit |
| Programmed policy | Move forward when clear; otherwise select an available turn |
| Feedback | Provide numerical rewards based on successful or unsuccessful outcomes |
| Learning | Use an appropriate learning algorithm to update the action-selection strategy |

The robot requires both suitable physical hardware and a decision-making strategy.

A reward mechanism alone does not produce learning unless the system also implements a learning algorithm.

</details>

---

## 🔮 From Behaviorist AI to Reinforcement Learning

This chapter introduces the fundamental components of intelligent agents and environmental interaction.

The next chapter develops these concepts further by examining how agents learn through numerical rewards and experience.

### Learning Progression

```mermaid
flowchart LR
    A["Chapter 7<br/>Behaviorist AI"]
    B["Chapter 8<br/>Reinforcement Learning Fundamentals"]
    C["Chapter 9<br/>Reinforcement Learning Algorithms"]
    D["Chapter 10<br/>Real-World Applications"]
    E["Chapter 11<br/>Challenges and Limitations"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

### Concepts Introduced in the Next Chapter

| Concept | Main Question |
|---|---|
| Reward | How does the environment provide numerical feedback? |
| State | How can the agent's situation be represented? |
| Policy | How does an agent select actions? |
| Cumulative reward | How should immediate and future rewards be considered? |
| Reinforcement learning | How can an agent improve through repeated interaction? |

> [!IMPORTANT]
> Understanding agents, observations, actions and policies provides the foundation for understanding reinforcement learning.

---

## 🎮 Continue Learning

Reinforce your understanding using the SINGAM PROMAX interactive learning resources.

<div align="center">

[![Chapter Quest](https://img.shields.io/badge/PLAY-CHAPTER_QUEST-purple?style=for-the-badge)](https://chapter-quest-ai-seven-tk.tklim-sift.chatgpt.site)

[![Study Guide](https://img.shields.io/badge/READ-STUDY_GUIDE-blue?style=for-the-badge)](https://docs.google.com/document/d/1C5ou_L9l0qITpX_DHsPkkj8aQyF72Gkc2rhF9gX0qHg/edit?usp=sharing)

[![Test Bank](https://img.shields.io/badge/PRACTISE-TEST_BANK-green?style=for-the-badge)](https://docs.google.com/document/d/1-rYXKFMB0VTB_mdQYEwPfmufYdDzOL0KmmUuXeQToRc/edit?tab=t.0)

</div>

---

## 📚 End of Chapter

<div align="center">

### 🦁 SINGAM PROMAX

![Chapter](https://img.shields.io/badge/Chapter-07-blue)
![Topic](https://img.shields.io/badge/Topic-Behaviorist_AI-purple)

### Chapter 7 Complete

**OBSERVE → DECIDE → ACT → ADAPT**

*Intelligence through interaction, experience and learning.*

---

**Previous:** Chapter 6 — Networks, Internet & Security

**Next:** Chapter 8 — Fundamentals of Reinforcement Learning

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

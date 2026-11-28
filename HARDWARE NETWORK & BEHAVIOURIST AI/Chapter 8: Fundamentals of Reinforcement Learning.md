
<div align="center">

# 🎯 Chapter 8: Fundamentals of Reinforcement Learning

## Learning Through Experience, Actions and Rewards

![Chapter](https://img.shields.io/badge/Chapter-8-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Reinforcement_Learning-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**OBSERVE → ACT → RECEIVE REWARD → LEARN → IMPROVE**

*Intelligence is developed through experience, feedback and continuous improvement.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Define reinforcement learning and explain how it works.
- Identify the key components of reinforcement learning.
- Explain how rewards and penalties influence learning.
- Understand Markov Decision Processes (MDPs).
- Describe how states, actions, and rewards are connected.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Introduction to Reinforcement Learning"]
    B["Learning Through Experience"]
    C["Rewards and Penalties"]
    D["Key Components of RL"]
    E["States and Actions"]
    F["Markov Decision Processes"]
    G["Cumulative Rewards"]
    H["Improved Decision-Making"]

    A --> B --> C --> D --> E --> F --> G --> H

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#0891b2,color:#fff
    style G fill:#16a34a,color:#fff
    style H fill:#16a34a,color:#fff
```

---

## 🧠 Reinforcement Learning (RL)

**Reinforcement Learning (RL)** is a machine-learning approach in which an agent learns to select actions that increase its total expected reward over time.

Instead of being explicitly told the correct action in every situation, the agent interacts with an environment and receives numerical feedback.

Through experience, an appropriate learning algorithm can improve the agent's decision-making strategy.

### Fundamental Concepts

| Concept | Description |
|---|---|
| Reinforcement Learning | Learning effective actions through environmental interaction and rewards. |
| Training | Adjusting the policy using experience. |
| Experience | Information collected through previous interactions. |
| Policy | The agent's strategy for choosing actions. |
| Reward | Numerical feedback associated with an action or outcome. |
| Learning Objective | Maximising expected cumulative rewards over time. |

---

### How Reinforcement Learning Works

1. Try a route through the maze.
2. Receive rewards based on the outcome.
3. Training updates the action strategy.
4. Repeat over many attempts.

### Reinforcement Learning Cycle

```mermaid
flowchart TD
    A["Observe Environment"]
    B["Select Action"]
    C["Perform Action"]
    D["Receive Reward and New State"]
    E["Update Learning Strategy"]
    F["Use Updated Policy"]

    A --> B --> C --> D --> E --> F
    F --> A

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

The cycle continues as the agent collects additional experience.

> [!IMPORTANT]
> Reinforcement learning does not simply mean receiving rewards. A learning algorithm must use experience to improve future decision-making.

---

### Example — Learning to Navigate a Maze

Imagine a robot that must find the exit of a maze.

Initially, the robot may not know which actions will lead to the exit.

During training, it can attempt different routes and receive feedback about the outcomes.

```text
┌─────┬─────┬─────┬─────┬─────┐
│  S  │     │  █  │     │     │
├─────┼─────┼─────┼─────┼─────┤
│     │     │  █  │     │  █  │
├─────┼─────┼─────┼─────┼─────┤
│  █  │     │     │     │     │
├─────┼─────┼─────┼─────┼─────┤
│     │  █  │  █  │     │  E  │
└─────┴─────┴─────┴─────┴─────┘

S = Starting position
E = Exit
█ = Wall or obstacle
```

The robot may initially:

- Encounter walls.
- Select inefficient routes.
- Take unnecessary movements.
- Discover successful paths.

Over repeated attempts, the learning algorithm can use the received rewards to improve its policy.

---

### Learning Progression

The following table represents an illustrative training progression.

| Training Attempt | Ordinary Steps | Collisions | Exit Reached | Total Reward |
|:---:|---:|---:|:---:|---:|
| 1 | 15 | 3 | Yes | -10 |
| 2 | 12 | 2 | Yes | -2 |
| 3 | 10 | 1 | Yes | +5 |
| 4 | 8 | 0 | Yes | +12 |
| 5 | 6 | 0 | Yes | +14 |

Reward assumptions:

- Reach the exit: +20
- Ordinary step: -1
- Collision: -5

```mermaid
xychart-beta
    title "Illustrative Reinforcement Learning Progress"
    x-axis ["Attempt 1", "Attempt 2", "Attempt 3", "Attempt 4", "Attempt 5"]
    y-axis "Total Reward" -15 --> 20
    line [-10, -2, 5, 12, 14]
```

*The example illustrates possible improvement during training. Actual reinforcement learning performance may fluctuate and is not guaranteed to improve after every attempt.*

---

## 📜 Understanding the Policy

A **policy** is the agent's strategy for choosing actions.

The policy determines how the agent responds to a given state or observation.

### Basic Policy Model

```mermaid
flowchart LR
    A["Current State"]
    B["Policy"]
    C["Selected Action"]

    A --> B --> C

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#16a34a,color:#fff
```

A policy may be represented using:

- Programmed decision rules.
- A table of possible actions.
- A mathematical function.
- A trained neural network.

### Before and After Training

| Situation | Initial Policy | Possible Learned Policy |
|---|---|---|
| Wall ahead | Select a turn without sufficient experience | Prefer an action associated with better outcomes |
| Open route | Explore available movements | Follow a previously successful route |
| Exit nearby | Select actions based on current knowledge | Move towards the exit when beneficial |

### Policy Improvement

```mermaid
flowchart TD
    A["Initial Policy"]
    B["Interact with Environment"]
    C["Collect Experience"]
    D["Evaluate Rewards"]
    E["Learning Algorithm"]
    F["Updated Policy"]

    A --> B --> C --> D --> E --> F
    F --> B

    style A fill:#64748b,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

> [!NOTE]
> Different reinforcement learning algorithms update policies in different ways. These algorithms will be explored in Chapter 9.

---

## 🏆 Rewards and Penalties

Rewards provide numerical feedback that a reinforcement learning agent can use during training.

### Main Definitions

| Term | Definition |
|---|---|
| **Reward** | Numerical feedback used during learning. |
| **Penalty** | A negative reward. |
| **Total Reward** | The sum of rewards received across steps. |

A reward signal communicates which outcomes are desirable according to the designed learning objective.

---

### Maze Reward System

| Outcome | Example Reward | Purpose |
|---|---:|---|
| Reach the exit | +20 | Encourage completing the task. |
| Hit a wall | -5 | Discourage collisions. |
| Take an ordinary step | -1 | Encourage shorter routes. |

These values are illustrative and depend on how the environment is designed.

### Reward Structure Diagram

```mermaid
flowchart TD
    A["Agent Performs Action"]
    B{"Environmental Outcome"}

    A --> B

    B -->|"Reach Exit"| C["Reward: +20"]
    B -->|"Hit Wall"| D["Reward: -5"]
    B -->|"Ordinary Step"| E["Reward: -1"]

    C --> F["Encourage Goal Completion"]
    D --> G["Discourage Collisions"]
    E --> H["Encourage Efficient Routes"]

    style C fill:#16a34a,color:#fff
    style D fill:#dc2626,color:#fff
    style E fill:#ea580c,color:#fff
```

### Reward Magnitude Comparison

```text
Reach Exit       +20   ++++++++++++++++++++

Ordinary Step     -1   -

Hit Wall          -5   -----
```

Positive rewards encourage desirable outcomes, while negative rewards can discourage undesirable outcomes.

However, the agent must consider rewards across the entire journey rather than evaluating each action independently.

---

## ➕ Understanding Cumulative Rewards

The objective of reinforcement learning is not necessarily to maximise the reward received from a single action.

An agent generally aims to maximise its expected cumulative reward over time.

For a finite sequence without discounting:

$$
G = r_1+r_2+r_3+\cdots+r_n
$$

Where:

| Symbol | Meaning |
|---|---|
| G | Total accumulated reward, also called return in this example |
| r₁ | Reward from the first action |
| r₂ | Reward from the second action |
| rₙ | Reward from the final action |

---

### Worked Example — Calculating Total Reward

Suppose a robot receives the following rewards during a maze-navigation attempt.

| Action | Outcome | Reward |
|:---:|---|---:|
| 1 | Move forward | -1 |
| 2 | Move forward | -1 |
| 3 | Hit a wall | -5 |
| 4 | Turn and progress | -1 |
| 5 | Reach the exit | +20 |

The total reward is:

$$
G=(-1)+(-1)+(-5)+(-1)+20
$$

$$
G=12
$$

### Cumulative Reward Progression

| Action | Immediate Reward | Running Total |
|:---:|---:|---:|
| Initial | — | 0 |
| 1 | -1 | -1 |
| 2 | -1 | -2 |
| 3 | -5 | -7 |
| 4 | -1 | -8 |
| 5 | +20 | +12 |

```mermaid
xychart-beta
    title "Accumulated Reward Across Actions"
    x-axis ["Start", "Action 1", "Action 2", "Action 3", "Action 4", "Exit"]
    y-axis "Cumulative Reward" -10 --> 15
    line [0, -1, -2, -7, -8, 12]
```

Although the robot receives several negative rewards, reaching the exit produces a positive overall return.

---

### Comparing Different Routes

Imagine three possible routes through a maze.

For this example, the exit reward is counted separately from ordinary movement steps.

| Route | Ordinary Steps | Wall Collisions | Exit Reward | Total Reward |
|---|---:|---:|---:|---:|
| Route A | 5 | 0 | +20 | +15 |
| Route B | 8 | 1 | +20 | +7 |
| Route C | 10 | 2 | +20 | 0 |

### Route A

$$
G_A=20-5=15
$$

### Route B

$$
G_B=20-8-5=7
$$

### Route C

$$
G_C=20-10-10=0
$$

```mermaid
xychart-beta
    title "Total Reward by Route"
    x-axis ["Route A", "Route B", "Route C"]
    y-axis "Total Reward" 0 --> 20
    bar [15, 7, 0]
```

Under this reward structure, Route A is preferable because it achieves the highest total reward.

> [!IMPORTANT]
> Reaching the goal is not the only consideration. The number of unnecessary movements and collisions also influences the total reward.

---

### Immediate Reward vs Long-Term Reward

A decision that produces the best immediate reward may not produce the best overall outcome.

Consider two possible action sequences.

| Strategy | First Reward | Second Reward | Total Reward |
|---|---:|---:|---:|
| Strategy A | +5 | 0 | +5 |
| Strategy B | -1 | +20 | +19 |

```mermaid
flowchart TD
    A["Current State"]

    A --> B["Strategy A"]
    A --> C["Strategy B"]

    B --> D["Immediate Reward: +5"]
    D --> E["Future Reward: 0"]
    E --> F["Total: +5"]

    C --> G["Immediate Reward: -1"]
    G --> H["Future Reward: +20"]
    H --> I["Total: +19"]

    style F fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

Strategy B initially produces a negative reward but achieves a better overall outcome under undiscounted cumulative rewards.

> [!TIP]
> A reinforcement learning agent must consider how current actions influence future opportunities and rewards.

---

## 🧩 Key Components of Reinforcement Learning

Reinforcement learning involves several fundamental components that work together.

| Term | Definition | Maze Example |
|---|---|---|
| **Agent** | The AI system that makes decisions and learns. | Maze-navigation robot |
| **Environment** | The world in which the agent operates. | Maze |
| **State** | The current situation of the environment. | Robot position and relevant surroundings |
| **Action** | A decision or movement made by the agent. | Move forward or turn |
| **Reward** | Numerical feedback received after an action. | +20 for reaching the exit |
| **Policy** | Strategy used to choose actions. | Preferred navigation strategy |

---

### Complete Reinforcement Learning Framework

```mermaid
flowchart LR
    subgraph AGENT["AI AGENT"]
        P["Policy"]
        L["Learning Algorithm"]

        L -->|"Improve Strategy"| P
    end

    subgraph ENV["ENVIRONMENT"]
        S["Current Situation"]
        T["State Transition"]
        R["Reward Generation"]

        S --> T
        T --> R
    end

    P -->|"Action"| T
    T -->|"Next State"| P
    R -->|"Reward"| L
    T -.->|"Experience"| L

    style P fill:#9333ea,color:#fff
    style L fill:#2563eb,color:#fff
    style T fill:#0891b2,color:#fff
    style R fill:#ea580c,color:#fff
```

---

### 1. Agent

The agent is responsible for selecting actions and learning from experience.

Examples include:

- Maze-navigation robots.
- Game-playing AI systems.
- Autonomous control systems.
- Simulated warehouse robots.

The agent's decisions are influenced by its policy and the information available to it.

---

### 2. Environment

The environment represents the world or system with which the agent interacts.

Examples include:

| Application | Environment |
|---|---|
| Robot navigation | Physical maze |
| Video game | Virtual game world |
| Warehouse automation | Warehouse and obstacles |
| Smart temperature control | Building temperature system |

The environment changes according to its dynamics and the actions performed by the agent.

---

### 3. State

A **state** represents the current situation relevant to decision-making.

For example, the state of a maze-navigation robot may include:

- Current position.
- Direction of movement.
- Relevant obstacle information.

### Example State Representation

```text
State:
Position = (2, 3)
Direction = East
Front path = Blocked
Left path = Clear
```

```mermaid
flowchart TD
    A["Current State"]

    A --> B["Robot Position"]
    A --> C["Robot Direction"]
    A --> D["Relevant Environment Information"]

    B --> E["Decision-Making"]
    C --> E
    D --> E

    style A fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
```

> [!NOTE]
> A state and an observation are not always identical. An observation may provide only part of the information needed to describe the environment's complete state.

---

### 4. Action

An **action** is a decision or movement selected by the agent.

For a maze-navigation robot, possible actions include:

- Move forward.
- Turn left.
- Turn right.
- Stop.

### Action Selection

```mermaid
flowchart TD
    A["Current State"]
    B["Policy"]

    A --> B

    B --> C["Move Forward"]
    B --> D["Turn Left"]
    B --> E["Turn Right"]
    B --> F["Stop"]

    style B fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#2563eb,color:#fff
```

The available actions depend on the agent and its environment.

---

### 5. Reward

A reward is numerical feedback received after an action or environmental transition.

Rewards help define the learning objective.

For example:

| Action Outcome | Reward |
|---|---:|
| Successful delivery | +20 |
| Collision | -5 |
| Unnecessary movement | -1 |

A reward does not automatically explain which action is best in every situation. Its usefulness depends on how the learning algorithm interprets experience over time.

---

## 🔄 Connecting States, Actions and Rewards

A reinforcement learning interaction can be represented using the following sequence:

$$
s_t \rightarrow a_t \rightarrow (r_{t+1},s_{t+1})
$$

Where:

| Symbol | Meaning |
|---|---|
| sₜ | Current state |
| aₜ | Action selected at the current time |
| rₜ₊₁ | Reward received after the action |
| sₜ₊₁ | Next state |

### State Transition Diagram

```mermaid
flowchart LR
    A["Current State"]
    B["Selected Action"]
    C["Environment"]

    A --> B --> C

    C --> D["Next State"]
    C --> E["Reward"]

    D --> F["Next Decision"]
    E --> G["Learning Update"]

    G -.-> F

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#0891b2,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

### Example Interaction

| Current State | Action | Next State | Reward |
|---|---|---|---:|
| Position A | Move forward | Position B | -1 |
| Position B | Move towards wall | Position B | -5 |
| Position B | Turn and move | Position C | -1 |
| Position C | Move towards exit | Exit | +20 |

Each interaction produces experience that can be used during training.

---

## 📐 Markov Decision Process (MDP)

A **Markov Decision Process (MDP)** is a mathematical framework used to model decision-making in situations where actions influence future outcomes.

An MDP describes:

- The possible states.
- The actions available to an agent.
- How actions influence state transitions.
- The rewards associated with outcomes.

### Main Components of an MDP

| Component | Symbol | Definition |
|---|:---:|---|
| **States** | S | Possible situations the agent can be in. |
| **Actions** | A | Choices available to the agent. |
| **Transition** | P | Probability of moving from one state to another. |
| **Rewards** | R | Feedback received after taking an action or transitioning between states. |

The four components introduced in this chapter can be represented as:

$$
MDP=(S,A,P,R)
$$

More advanced formulations may also include a discount factor to determine the relative importance of future rewards.

---

### MDP Conceptual Framework

```mermaid
flowchart TD
    A["Markov Decision Process"]

    A --> B["S — States"]
    A --> C["A — Actions"]
    A --> D["P — Transition Probabilities"]
    A --> E["R — Rewards"]

    B --> F["Describe Current Situation"]
    C --> G["Define Available Choices"]
    D --> H["Describe Possible Next States"]
    E --> I["Evaluate Outcomes"]

    F --> J["Sequential Decision-Making"]
    G --> J
    H --> J
    I --> J

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#ea580c,color:#fff
    style J fill:#16a34a,color:#fff
```

---

### Understanding the Markov Property

The Markov property means that the current state contains the information needed to describe the probability of the next state, given the current action.

When the state is defined appropriately, it is not necessary to separately consider the complete history of earlier states to determine the next-state probability.

The transition probability can be written as:

$$
P(s' \mid s,a)
$$

Where:

- `s` is the current state.
- `a` is the selected action.
- `s'` is a possible next state.

> [!NOTE]
> The Markov property depends on how the state is defined. An incomplete observation may not contain enough information to satisfy this property.

---

### MDP Example — Simplified Maze

Consider a maze with three relevant states.

| State | Description |
|---|---|
| S₁ | Starting position |
| S₂ | Intermediate position |
| S₃ | Exit position |

The robot can move between these positions by selecting suitable actions.

```mermaid
stateDiagram-v2
    [*] --> S1

    S1: Starting Position
    S2: Intermediate Position
    S3: Exit Position

    S1 --> S2: Move forward / Reward -1
    S2 --> S1: Move backward / Reward -1
    S2 --> S2: Hit wall / Reward -5
    S2 --> S3: Reach exit / Reward +20

    S3 --> [*]
```

### Transition Table

| Current State | Action | Next State | Probability | Reward |
|---|---|---|---:|---:|
| S₁ | Move forward | S₂ | 1.0 | -1 |
| S₂ | Move backward | S₁ | 1.0 | -1 |
| S₂ | Hit wall | S₂ | 1.0 | -5 |
| S₂ | Move to exit | S₃ | 1.0 | +20 |

In this simplified deterministic environment, each selected action has a predictable outcome.

---

### Deterministic vs Probabilistic Transitions

Not all environments produce predictable results.

#### Deterministic Transition

A deterministic transition always produces the same next state for a given state and action.

```mermaid
flowchart LR
    A["Current State"]
    B["Move Forward"]
    C["Next State"]

    A --> B
    B -->|"100% Probability"| C

    style C fill:#16a34a,color:#fff
```

#### Probabilistic Transition

A probabilistic transition may produce different outcomes.

For example, a robot moving across a slippery surface may not always reach its intended position.

```mermaid
flowchart TD
    A["Current State"]
    B["Move Forward"]

    A --> B

    B -->|"80% Probability"| C["Intended Position"]
    B -->|"15% Probability"| D["Remain in Current Position"]
    B -->|"5% Probability"| E["Unexpected Position"]

    style C fill:#16a34a,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#dc2626,color:#fff
```

These probabilities are illustrative rather than measured values.

### Comparison

| Characteristic | Deterministic Environment | Probabilistic Environment |
|---|---|---|
| Action outcome | Predictable | May vary |
| Transition probability | One outcome has probability 1 | Multiple outcomes may be possible |
| Example | Idealised grid simulation | Robot operating on a slippery surface |
| Decision-making | Considers predictable transitions | Considers uncertainty in outcomes |

> [!IMPORTANT]
> The MDP transition component describes how actions influence possible future states, including uncertainty in the environment.

---

### Worked Example — Expected Immediate Reward

Suppose an action has two possible outcomes.

| Outcome | Probability | Reward |
|---|---:|---:|
| Successful movement | 0.8 | +10 |
| Unsuccessful movement | 0.2 | -5 |

The expected immediate reward is:

$$
E[R]=(0.8\times10)+(0.2\times(-5))
$$

$$
E[R]=8-1
$$

$$
E[R]=7
$$

This means that the average immediate reward would approach 7 over many repetitions under the stated assumptions.

It does not mean that the agent receives exactly 7 after every action.

---

## 🎮 Reinforcement Learning in a Game Environment

Games provide useful environments for demonstrating reinforcement learning because agents can perform actions, receive feedback and repeat attempts.

### Example — Maze Game

| Component | Game Representation |
|---|---|
| Agent | Game-playing character |
| Environment | Maze and obstacles |
| State | Character position and relevant game information |
| Action | Move in a selected direction |
| Reward | Score associated with outcomes |
| Policy | Strategy for selecting movements |
| Goal | Complete the maze efficiently |

### Game Learning Workflow

```mermaid
flowchart TD
    A["Start Game"]
    B["Observe Current State"]
    C["Select Action"]
    D["Update Game Environment"]
    E["Receive Reward"]
    F["Record Experience"]
    G["Update Policy"]
    H{"Episode Finished?"}

    A --> B --> C --> D --> E --> F --> G --> H

    H -->|No| B
    H -->|Yes| I["Evaluate Total Reward"]

    I --> J["Begin Another Training Episode"]
    J --> A

    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#2563eb,color:#fff
    style I fill:#16a34a,color:#fff
```

An **episode** is a sequence of interactions that ends when a specified terminal condition is reached, such as completing a maze or reaching a maximum number of actions.

---

## 🏗️ Reinforcement Learning and Computer Hardware

Reinforcement learning algorithms require physical computing resources.

The previous chapters introduced the hardware and communication systems that can support intelligent agents.

### Hardware Requirements

| Component | Contribution to Reinforcement Learning |
|---|---|
| CPU | Coordinates program execution and environment interactions. |
| GPU | Accelerates suitable parallel learning calculations. |
| AI Accelerator | Executes supported specialised model operations. |
| Memory | Stores policies, model parameters and training information. |
| Sensors | Collect observations from physical environments. |
| Actuators | Perform physical actions. |
| Network | Enables communication between systems when required. |

### Integrated Reinforcement Learning System

```mermaid
flowchart TD
    E["Physical or Simulated Environment"]

    E --> S["Observation Collection"]

    subgraph SYSTEM["COMPUTING SYSTEM"]
        P["CPU or AI Accelerator"]
        M["Memory"]
        L["Learning Algorithm"]
        C["Policy"]

        S --> P
        P <--> M
        P --> L
        L --> C
    end

    C --> A["Action Execution"]
    A --> E

    E --> R["Reward Feedback"]
    R --> L

    style P fill:#2563eb,color:#fff
    style M fill:#0891b2,color:#fff
    style L fill:#9333ea,color:#fff
    style R fill:#ea580c,color:#fff
    style A fill:#16a34a,color:#fff
```

> [!NOTE]
> Reinforcement learning can be implemented in simulated environments without physical sensors or actuators. Hardware requirements depend on the complexity of the learning algorithm and environment.

---

## 🔗 Connecting Everything Together

Reinforcement learning combines environmental interaction, decision-making, feedback and experience.

### Complete Reinforcement Learning Architecture

```mermaid
flowchart TD
    A["Environment"]
    B["Current State"]
    C["Policy"]
    D["Selected Action"]
    E["Environmental Transition"]
    F["Next State"]
    G["Reward"]
    H["Learning Algorithm"]
    I["Updated Strategy"]
    J["Expected Cumulative Reward"]

    A --> B --> C --> D --> E

    E --> F
    E --> G

    F --> B

    G --> H
    F --> H
    D -.-> H
    B -.-> H

    H --> I
    I --> C

    J -.-> H

    style A fill:#0891b2,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#9333ea,color:#fff
    style I fill:#16a34a,color:#fff
```

### Relationships Between Key Concepts

| Concept | Contribution |
|---|---|
| Agent | Selects actions and learns. |
| Environment | Responds to the agent's actions. |
| State | Represents the relevant current situation. |
| Action | Influences future outcomes. |
| Reward | Provides numerical feedback. |
| Policy | Determines how actions are selected. |
| Transition | Describes movement between states. |
| MDP | Provides a mathematical decision-making framework. |
| Training | Uses experience to improve the learning strategy. |
| Cumulative reward | Represents rewards accumulated over a sequence of interactions. |

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Reinforcement Learning | Learning effective decision-making through interaction and rewards. |
| Agent | The system responsible for selecting actions and learning. |
| Environment | The world or system with which an agent interacts. |
| State | A representation of the current situation. |
| Observation | Information received about the environment. |
| Action | A decision or operation performed by an agent. |
| Reward | Numerical feedback associated with an action or outcome. |
| Penalty | A negative reward. |
| Policy | The agent's strategy for choosing actions. |
| Training | Using experience to improve the learning strategy. |
| Experience | Information collected from interactions with the environment. |
| Cumulative Reward | The reward accumulated across multiple steps. |
| Return | Accumulated rewards, which may be discounted. |
| Transition | Movement from one state to another. |
| Transition Probability | Probability of a particular next state given a state and action. |
| MDP | Markov Decision Process. |
| Markov Property | The current state and action are sufficient to describe the next-state probability. |
| Episode | A sequence of interactions ending at a specified terminal condition. |
| Deterministic | Producing a predictable outcome for a given state and action. |
| Probabilistic | Allowing multiple possible outcomes with associated probabilities. |

---

## 📝 Chapter Summary

- Reinforcement learning allows AI agents to learn through trial and error.
- Agents receive rewards and penalties based on their actions.
- The goal is to maximise cumulative rewards over time.
- States, actions, and rewards are essential components of reinforcement learning.
- Markov Decision Processes provide a framework for understanding sequential decision-making.

### Additional Key Takeaways

- A policy determines how an agent chooses actions.
- Training can improve a policy using experience.
- Immediate rewards do not necessarily represent the best long-term outcomes.
- Reward design influences the behaviour learned by an agent.
- State transitions describe how actions change the environment.
- Deterministic environments produce predictable transitions.
- Probabilistic environments introduce uncertainty.
- An MDP combines states, actions, transitions and rewards.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 8))
        Reinforcement Learning
            Trial and Error
            Experience
            Training
            Policy
        Rewards
            Positive Rewards
            Negative Rewards
            Cumulative Rewards
            Long-Term Outcomes
        Main Components
            Agent
            Environment
            State
            Action
            Reward
        Markov Decision Process
            States
            Actions
            Transition Probabilities
            Rewards
            Markov Property
        Environment
            Deterministic
            Probabilistic
        Learning Process
            Observe
            Act
            Receive Feedback
            Update Strategy
            Repeat
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What is reinforcement learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

Reinforcement learning is a machine-learning approach in which an agent learns effective actions through interaction with an environment and numerical rewards.

Its objective is generally to maximise expected cumulative rewards over time.

</details>

---

### Question 2

What is the difference between a reward and a penalty?

<details>
<summary><strong>Reveal Answer</strong></summary>

A reward is numerical feedback associated with an action or outcome.

A penalty is a negative reward that can discourage undesirable behaviour.

</details>

---

### Question 3

What is a policy?

<details>
<summary><strong>Reveal Answer</strong></summary>

A policy is the agent's strategy for selecting actions based on its state or available information.

Training can improve this strategy through experience.

</details>

---

### Question 4

A maze-navigation robot receives:

- +20 for reaching the exit.
- -1 for each ordinary step.
- -5 for each wall collision.

The robot takes seven ordinary steps, hits one wall and reaches the exit.

Calculate its total reward.

<details>
<summary><strong>Reveal Answer</strong></summary>

Exit reward = +20

Ordinary movement penalties = 7 × (-1) = -7

Collision penalty = -5

Total reward:

20 - 7 - 5 = **+8**

</details>

---

### Question 5

Compare the following routes.

- Route A: Five ordinary steps, no collisions and a successful exit.
- Route B: Eight ordinary steps, two collisions and a successful exit.

Which route produces the higher total reward using the chapter's reward system?

<details>
<summary><strong>Reveal Answer</strong></summary>

Route A:

20 - 5 = **15**

Route B:

20 - 8 - (2 × 5) = **2**

Route A produces the higher cumulative reward.

</details>

---

### Question 6

Identify the five main components of reinforcement learning.

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Agent
2. Environment
3. State
4. Action
5. Reward

The policy also plays an important role by determining how the agent selects actions.

</details>

---

### Question 7

What are the four main components of an MDP introduced in this chapter?

<details>
<summary><strong>Reveal Answer</strong></summary>

| Symbol | Component |
|---|---|
| S | States |
| A | Actions |
| P | Transition probabilities |
| R | Rewards |

Together, these describe a sequential decision-making problem.

</details>

---

### Question 8

What is the difference between a state and an action?

<details>
<summary><strong>Reveal Answer</strong></summary>

A state represents the current situation relevant to decision-making.

An action is a decision or operation performed by the agent.

For example, the robot's current position is part of its state, while moving forward is an action.

</details>

---

### Question 9

Why is maximising immediate reward not always the best strategy?

<details>
<summary><strong>Reveal Answer</strong></summary>

An action may produce a small immediate reward but lead to poor future outcomes.

Another action may initially produce a penalty but enable the agent to receive greater future rewards.

Reinforcement learning therefore considers rewards across a sequence of interactions.

</details>

---

### Question 10

What is the difference between deterministic and probabilistic state transitions?

<details>
<summary><strong>Reveal Answer</strong></summary>

A deterministic transition produces the same next state for a given state and action.

A probabilistic transition may produce multiple possible next states with different probabilities.

</details>

---

### Question 11

An action has:

- A 70% probability of receiving +10.
- A 30% probability of receiving -5.

Calculate the expected immediate reward.

<details>
<summary><strong>Reveal Answer</strong></summary>

Expected reward:

(0.7 × 10) + (0.3 × -5)

= 7 - 1.5

= **5.5**

</details>

---

### Question 12

Does receiving numerical rewards automatically mean that an agent is learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

The system must also contain a learning mechanism that uses experience and rewards to improve its decision-making strategy.

An agent that receives rewards but continues following unchanged programmed rules is not necessarily learning.

</details>

---

## 🛠️ Practical Learning Challenge

### Design a Reinforcement Learning Maze Robot

Imagine that you are designing an intelligent robot that must navigate through a warehouse.

The warehouse contains:

- A starting position.
- Several obstacles.
- Multiple available routes.
- A target delivery location.

### Proposed Environment

```text
┌─────┬─────┬─────┬─────┐
│  S  │     │     │     │
├─────┼─────┼─────┼─────┤
│     │  █  │     │     │
├─────┼─────┼─────┼─────┤
│     │     │  █  │     │
├─────┼─────┼─────┼─────┤
│     │     │     │  G  │
└─────┴─────┴─────┴─────┘

S = Starting position
G = Goal
█ = Obstacle
```

### Reward System

| Event | Reward |
|---|---:|
| Reach delivery location | +20 |
| Ordinary movement | -1 |
| Collision | -5 |

### Your Task

1. Identify the agent.
2. Describe the environment.
3. Define the possible states.
4. Identify the available actions.
5. Explain the reward system.
6. Describe possible state transitions.
7. Compare two valid routes with different numbers of movements.
8. Explain how the agent could improve its policy through repeated training.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Requirement | Suggested Answer |
|---|---|
| Agent | Warehouse-navigation robot |
| Environment | Warehouse grid containing paths and obstacles |
| States | Robot positions and any other information needed for decision-making |
| Actions | Move up, down, left or right |
| Reward | +20 for reaching the goal, -1 for ordinary movement and -5 for collisions |
| Transition | Movement to another valid cell or remaining in place after a collision |
| Policy | A strategy for selecting movements based on the current state |
| Training | Use repeated experience and rewards to improve action selection |

For example:

- Route A reaches the goal after five ordinary movements and one final goal-reaching movement: total reward = 20 - 5 = 15.
- Route B reaches the goal after seven ordinary movements and one final goal-reaching movement: total reward = 20 - 7 = 13.

Route A achieves the higher return under this reward system.

</details>

---

## 🔮 From Reinforcement Learning Fundamentals to Learning Algorithms

This chapter explains the fundamental structure of reinforcement learning.

However, an important question remains:

**How does the agent actually improve its decision-making strategy?**

Chapter 9 introduces several approaches to answering this question.

### Learning Progression

```mermaid
flowchart LR
    A["Chapter 7<br/>Behaviorist AI"]
    B["Chapter 8<br/>RL Fundamentals"]
    C["Chapter 9<br/>RL Algorithms"]
    D["Chapter 10<br/>Applications"]
    E["Chapter 11<br/>Challenges and Limitations"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

### Topics Introduced in Chapter 9

| Topic | Main Question |
|---|---|
| Q-Learning | How can an agent learn the value of different actions? |
| Deep Q-Networks | How can neural networks estimate action values? |
| Policy Gradient Methods | How can a decision-making policy be improved directly? |
| Exploration | How can an agent discover better actions? |
| Exploitation | How can an agent use its existing knowledge? |
| Behavioral Cloning | How can an agent learn from expert demonstrations? |

> [!IMPORTANT]
> Understanding states, actions, policies, rewards and MDPs provides the necessary foundation for studying reinforcement learning algorithms.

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

![Chapter](https://img.shields.io/badge/Chapter-08-blue)
![Topic](https://img.shields.io/badge/Topic-Reinforcement_Learning-purple)

### Chapter 8 Complete

**OBSERVE → ACT → RECEIVE REWARD → LEARN → IMPROVE**

*Learning from the past to make better decisions in the future.*

---

**Previous:** Chapter 7 — Introduction to Behaviorist AI

**Next:** Chapter 9 — Reinforcement Learning Algorithms

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

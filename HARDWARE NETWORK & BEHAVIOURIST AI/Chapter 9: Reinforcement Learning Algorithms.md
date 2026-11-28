
<div align="center">

# 🧠 Chapter 9: Reinforcement Learning Algorithms

## Learning Better Decisions Through Experience and Demonstration

![Chapter](https://img.shields.io/badge/Chapter-9-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-RL_Algorithms-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Advanced-orange?style=for-the-badge)

**EXPLORE → EVALUATE → LEARN → OPTIMISE**

*Transforming environmental feedback into intelligent decision-making.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Explain the purpose of reinforcement learning algorithms.
- Describe how Q-Learning and Deep Q-Networks work.
- Understand policy gradient methods.
- Explain exploration and exploitation.
- Compare reinforcement learning with behavioral cloning.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Introduction to RL Algorithms"]

    A --> B["Q-Learning"]
    A --> C["Deep Q-Networks"]
    A --> D["Policy Gradient Methods"]

    B --> E["Action Values"]
    C --> F["Neural Network Estimation"]
    D --> G["Direct Policy Optimisation"]

    E --> H["Exploration and Exploitation"]
    F --> H
    G --> H

    H --> I["Behavioral Cloning"]
    I --> J["RL versus Behavioral Cloning"]
    J --> K["Algorithm Comparison"]

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#0891b2,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#9333ea,color:#fff
    style K fill:#16a34a,color:#fff
```

---

## 🤖 Introduction to RL Algorithms

A reinforcement learning algorithm helps an AI agent learn which actions to take by interacting with its environment and receiving rewards.

As introduced in Chapter 8, reinforcement learning involves states, actions, rewards and environmental transitions.

However, an agent requires a learning algorithm to transform this experience into an improved decision-making strategy.

### How It Works

1. **Observe:** The agent receives information about its current situation.
2. **Act:** The agent chooses an action and receives feedback.
3. **Learn:** The algorithm updates its strategy to improve future decisions.

### Reinforcement Learning Algorithm Cycle

```mermaid
flowchart TD
    A["Observe Current State"]
    B["Select Action"]
    C["Interact with Environment"]
    D["Receive Reward and Next State"]
    E["Learning Algorithm"]
    F["Update Decision-Making Strategy"]

    A --> B --> C --> D --> E --> F
    F --> A

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

### Example — Maze Navigation

Imagine a robot attempting to reach the exit of a maze.

Initially, the robot may not know which routes are successful.

It explores different paths, receives rewards and penalties, and gradually discovers better actions.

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

### Main Learning Approaches

| Approach | Main Idea |
|---|---|
| Q-Learning | Learn the value of taking actions in different states. |
| Deep Q-Network | Use a neural network to estimate action values. |
| Policy Gradient | Directly improve the action-selection strategy. |
| Behavioral Cloning | Learn actions from expert demonstrations. |

> [!IMPORTANT]
> Reinforcement learning algorithms use experience and rewards to improve decisions. Behavioral cloning uses a different training signal: demonstrated expert actions.

---

## 📊 Q-Learning

**Q-Learning** helps an agent learn the value of taking different actions in different situations.

A **Q-value** estimates the expected future return of taking an action in a particular state and subsequently following a high-value strategy.

The agent can use these estimates to identify actions that are expected to produce better outcomes.

### How Q-Learning Works

1. **Observe:** Identify the current state.
2. **Choose:** Select an action.
3. **Get a Reward:** Receive feedback from the environment.
4. **Update:** Revise the action's Q-value.
5. **Repeat:** Keep learning through experience.

### Q-Learning Cycle

```mermaid
flowchart TD
    A["Observe Current State"]
    B["Consult Q-Values"]
    C["Choose Action"]
    D["Perform Action"]
    E["Receive Reward and Next State"]
    F["Calculate Updated Q-Value"]
    G["Update Q-Table"]

    A --> B --> C --> D --> E --> F --> G
    G --> A

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

---

### What Is a Q-Table?

A **Q-table** stores estimated values for state-action combinations.

Each row represents a state, while each column represents an available action.

### Illustrative Q-Table

| State | Up | Down | Left | Right |
|---|---:|---:|---:|---:|
| S1 | -2 | 4 | -5 | **8** |
| S2 | 3 | -1 | 2 | **9** |
| S3 | -5 | **12** | 4 | 7 |
| S4 | 6 | 2 | -5 | **15** |

The highest Q-value in each row represents the action currently estimated to have the greatest expected return.

For example:

- In State S1, the agent may prefer moving right.
- In State S3, the agent may prefer moving down.

The values are illustrative rather than actual training results.

### Action Selection from a Q-Table

```mermaid
flowchart TD
    A["Current State: S1"]

    A --> B["Up: -2"]
    A --> C["Down: 4"]
    A --> D["Left: -5"]
    A --> E["Right: 8"]

    B --> F["Compare Q-Values"]
    C --> F
    D --> F
    E --> F

    F --> G["Greedy Action: Right"]

    style E fill:#16a34a,color:#fff
    style G fill:#16a34a,color:#fff
```

> [!NOTE]
> The agent does not have to select the highest-valued action every time. It may occasionally explore other actions to discover better strategies.

---

### The Q-Learning Equation

A standard tabular Q-Learning update is:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha
\left[
r+\gamma\max_{a'}Q(s',a')-Q(s,a)
\right]
$$

### Understanding the Symbols

| Symbol | Meaning |
|---|---|
| $s$ | Current state |
| $a$ | Selected action |
| $s'$ | Next state |
| $r$ | Immediate reward |
| $\alpha$ | Learning rate |
| $\gamma$ | Discount factor |
| $Q(s,a)$ | Current estimate of the action value |
| $\max_{a'}Q(s',a')$ | Highest estimated action value in the next state |

### Learning Rate

The **learning rate**, represented by alpha, determines how strongly new experience changes the existing Q-value.

| Learning Rate | General Effect |
|---|---|
| Small | Updates the existing estimate gradually. |
| Large | Gives new experience greater influence. |
| 0 | Leaves the existing estimate unchanged. |
| 1 | Replaces the estimate with the new target. |

### Discount Factor

The **discount factor**, represented by gamma, determines how much future rewards contribute to the estimated return.

| Discount Factor | General Effect |
|---|---|
| 0 | Considers immediate rewards only. |
| Close to 0 | Gives less weight to distant rewards. |
| Close to 1 | Gives greater relative weight to future rewards. |

A suitable discount factor depends on the task and learning objective.

---

### Worked Example — Updating a Q-Value

Suppose a robot currently has the following estimated values.

| Parameter | Value |
|---|---:|
| Current Q-value | 2 |
| Learning rate | 0.5 |
| Immediate reward | 1 |
| Discount factor | 0.5 |
| Maximum next-state Q-value | 6 |

#### Step 1 — Calculate the Learning Target

$$
Target=r+\gamma\max Q(s',a')
$$

$$
Target=1+(0.5\times6)
$$

$$
Target=4
$$

#### Step 2 — Calculate the Difference

$$
Error=4-2=2
$$

#### Step 3 — Apply the Learning Rate

$$
Adjustment=0.5\times2=1
$$

#### Step 4 — Update the Q-Value

$$
Q_{\text{new}}=2+1=3
$$

The updated Q-value is **3**.

### Q-Value Update Diagram

```mermaid
flowchart TD
    A["Current Q-Value = 2"]
    B["Immediate Reward = 1"]
    C["Maximum Next Q-Value = 6"]
    D["Discount Factor = 0.5"]

    B --> E["Learning Target = 4"]
    C --> E
    D --> E

    A --> F["Prediction Error = 4 - 2"]
    E --> F

    F --> G["Error = 2"]
    G --> H["Apply Learning Rate = 0.5"]
    H --> I["Adjustment = 1"]

    A --> J["Updated Q-Value"]
    I --> J

    J --> K["Final Q-Value = 3"]

    style E fill:#2563eb,color:#fff
    style H fill:#9333ea,color:#fff
    style K fill:#16a34a,color:#fff
```

### Before and After Learning

| Estimate | Q-Value |
|---|---:|
| Original estimate | 2 |
| Learning target | 4 |
| Updated estimate | 3 |

The agent adjusts its existing estimate towards the new learning target.

> [!TIP]
> Q-Learning does not simply replace every estimate with the immediate reward. It also considers the estimated value of future actions.

---

### Q-Learning in a Maze

Imagine a robot that receives the following rewards.

| Event | Reward |
|---|---:|
| Reach the exit | +20 |
| Ordinary movement | -1 |
| Hit a wall | -5 |

Through repeated interactions, the robot may learn that some actions lead towards successful outcomes while others produce penalties.

### Conceptual Learning Progression

```mermaid
flowchart LR
    A["Initial Q-Values"]
    B["Explore Maze"]
    C["Receive Rewards"]
    D["Update Q-Values"]
    E["Discover Better Routes"]
    F["Improved Policy"]

    A --> B --> C --> D --> E --> F

    D --> B

    style A fill:#64748b,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

### Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Straightforward tabular implementation | Q-tables can become very large. |
| Suitable for small discrete environments | Difficult to represent complex continuous states directly. |
| Action values are relatively easy to inspect | Requires sufficient experience. |
| Can learn without knowing the environment's transition model | Performance depends on exploration and learning settings. |

> [!IMPORTANT]
> Basic tabular Q-Learning is particularly suitable for relatively small, discrete state-action spaces.

---

## 🧠 Deep Q-Network (DQN)

A **Deep Q-Network**, or **DQN**, uses a neural network to estimate Q-values for different actions.

This approach is useful when the number of possible states becomes too large or complex for a simple Q-table.

Instead of storing a separate table entry for every possible state, the neural network learns a function that estimates action values from input information.

### How DQN Works

1. **Input:** Feed information about the current state into the network.
2. **Estimate:** Predict Q-values for the available actions.
3. **Select:** Choose an action using those values, sometimes exploring.
4. **Learn:** Train the network on experiences and rewards.

---

### Q-Table vs Neural Network

```mermaid
flowchart TD
    A["Action-Value Estimation"]

    A --> B["Tabular Q-Learning"]
    A --> C["Deep Q-Network"]

    B --> D["Current State"]
    D --> E["Look Up Q-Table"]
    E --> F["Stored Action Values"]

    C --> G["State Input"]
    G --> H["Neural Network"]
    H --> I["Estimated Action Values"]

    F --> J["Select Action"]
    I --> J

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style H fill:#9333ea,color:#fff
    style J fill:#16a34a,color:#fff
```

### Main Difference

| Tabular Q-Learning | Deep Q-Network |
|---|---|
| Stores action values in a table. | Estimates action values using a neural network. |
| Suitable for smaller discrete state spaces. | Can process larger or more complex state representations. |
| Updates individual Q-table entries. | Updates neural network parameters. |
| Generally simpler to implement. | Requires more computational resources and training techniques. |

---

### Simplified DQN Architecture

```mermaid
flowchart LR
    subgraph INPUT["STATE INPUT"]
        A["State Information"]
    end

    subgraph NN["NEURAL NETWORK"]
        B["Input Features"]
        C["Hidden Layer 1"]
        D["Hidden Layer 2"]

        B --> C --> D
    end

    subgraph OUTPUT["ESTIMATED Q-VALUES"]
        E["Up: 2.1"]
        F["Down: 5.4"]
        G["Left: 1.8"]
        H["Right: 8.3"]
    end

    A --> B

    D --> E
    D --> F
    D --> G
    D --> H

    E --> I["Action Selection"]
    F --> I
    G --> I
    H --> I

    I --> J["Greedy Action: Right"]

    style C fill:#9333ea,color:#fff
    style D fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
    style J fill:#16a34a,color:#fff
```

*Conceptual DQN architecture for four discrete actions.*

### Example — Predicted Action Values

| Action | Estimated Q-Value |
|---|---:|
| Move up | 2.1 |
| Move down | 5.4 |
| Move left | 1.8 |
| Move right | **8.3** |

If the agent uses a greedy selection strategy, it chooses to move right because that action has the highest estimated Q-value.

---

### Experience Replay

A common DQN training technique is **experience replay**.

The agent stores previous interactions in a replay buffer.

Each stored experience may contain:

- Current state.
- Selected action.
- Received reward.
- Next state.
- Whether the episode has ended.

The learning algorithm samples previous experiences to train the neural network.

### Experience Replay Workflow

```mermaid
flowchart TD
    A["Agent Interacts with Environment"]
    B["Collect Experience"]
    C["Replay Buffer"]
    D["Sample Training Experiences"]
    E["Train Q-Network"]
    F["Update Network Parameters"]

    A --> B --> C --> D --> E --> F
    F --> A

    style C fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

### Example Replay Buffer

| State | Action | Reward | Next State | Terminal |
|---|---|---:|---|---|
| S1 | Right | -1 | S2 | No |
| S2 | Up | -5 | S2 | No |
| S2 | Down | -1 | S3 | No |
| S3 | Right | +20 | Exit | Yes |

Experience replay allows previously collected interactions to contribute to multiple training updates.

---

### Target Network

A common DQN implementation also uses a **target network** to help stabilise training.

The target network provides estimates used to calculate learning targets.

Its parameters are updated from the main Q-network periodically or gradually, depending on the implementation.

```mermaid
flowchart TD
    A["Stored Experience"]

    A --> B["Main Q-Network"]
    A --> C["Target Q-Network"]

    B --> D["Current Q-Value Estimate"]
    C --> E["Learning Target"]

    D --> F["Calculate Training Error"]
    E --> F

    F --> G["Update Main Network"]

    G -.->|"Periodic or gradual update"| C

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style G fill:#16a34a,color:#fff
```

> [!NOTE]
> Experience replay and target networks are supplementary concepts commonly associated with DQN. They are introduced here to explain how practical DQN training can be organised.

---

### Example — Video Game Agent

A video game agent can use screen images or processed game information to estimate which actions may produce better rewards.

```mermaid
flowchart TD
    A["Video Game Screen"]
    B["Prepare Input Image"]
    C["Deep Q-Network"]
    D["Estimate Q-Values"]

    A --> B --> C --> D

    D --> E["Move Left"]
    D --> F["Move Right"]
    D --> G["Jump"]
    D --> H["Other Available Action"]

    E --> I["Select and Perform Action"]
    F --> I
    G --> I
    H --> I

    I --> J["Game Environment"]
    J --> K["Reward and Updated Screen"]

    K --> A

    style C fill:#9333ea,color:#fff
    style I fill:#2563eb,color:#fff
    style K fill:#ea580c,color:#fff
```

### Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Can process complex state representations. | Requires neural network training. |
| Avoids explicitly storing every possible Q-table entry. | May require substantial computational resources. |
| Can use image-based observations. | Training can be unstable without suitable techniques. |
| Supports learning in larger discrete-action environments. | Standard DQN is not directly suited to continuous action spaces. |

> [!IMPORTANT]
> DQN extends action-value learning through neural networks. Its effectiveness depends on suitable representations, training data, reward design and computational resources.

---

## 🎯 Policy Gradient Methods

A **policy** is a strategy for choosing actions.

Policy gradient methods adjust that strategy directly to increase expected rewards.

Unlike Q-Learning methods, which primarily estimate action values, policy gradient methods optimise the parameters of a policy.

### How Policy Gradient Methods Work

1. **Choose an Action:** Use the current policy to select an action.
2. **Get Feedback:** Interact with the environment and receive rewards.
3. **Improve the Policy:** Make rewarding actions more likely in similar situations.

### Policy Gradient Learning Cycle

```mermaid
flowchart TD
    A["Current State"]
    B["Policy Model"]
    C["Action Selection"]
    D["Environment Interaction"]
    E["Rewards and Experience"]
    F["Calculate Policy Gradient"]
    G["Update Policy Parameters"]

    A --> B --> C --> D --> E --> F --> G
    G --> B

    style B fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

---

### Understanding Action Probabilities

Some policies assign probabilities to available actions.

For example, a maze-navigation robot may initially choose among four directions with equal probability.

### Initial Policy

| Action | Probability |
|---|---:|
| Up | 25% |
| Down | 25% |
| Left | 25% |
| Right | 25% |
| **Total** | **100%** |

After training, the policy may assign a higher probability to an action associated with better returns.

### Illustrative Updated Policy

| Action | Before Training | After Training |
|---|---:|---:|
| Up | 25% | 10% |
| Down | 25% | 20% |
| Left | 25% | 10% |
| Right | 25% | 60% |
| **Total** | **100%** | **100%** |

### Policy Probability Comparison

```text
BEFORE TRAINING

Up       █████             25%
Down     █████             25%
Left     █████             25%
Right    █████             25%


AFTER TRAINING

Up       ██                10%
Down     ████              20%
Left     ██                10%
Right    ████████████      60%
```

These probabilities are illustrative and are not the result of an actual policy gradient calculation.

### Policy Adjustment Diagram

```mermaid
flowchart TD
    A["Initial Policy"]

    A --> B["Up: 25%"]
    A --> C["Down: 25%"]
    A --> D["Left: 25%"]
    A --> E["Right: 25%"]

    B --> F["Collect Experience"]
    C --> F
    D --> F
    E --> F

    F --> G["Policy Optimisation"]

    G --> H["Up: 10%"]
    G --> I["Down: 20%"]
    G --> J["Left: 10%"]
    G --> K["Right: 60%"]

    style G fill:#9333ea,color:#fff
    style K fill:#16a34a,color:#fff
```

The improved policy may select the right action more frequently while still allowing other actions.

---

### Policy Gradient Objective

A general policy optimisation objective can be represented as:

$$
J(\theta)=\mathbb{E}_{\pi_\theta}[G]
$$

Where:

| Symbol | Meaning |
|---|---|
| $\theta$ | Parameters of the policy |
| $\pi_\theta$ | Policy defined by those parameters |
| $G$ | Return accumulated through interaction |
| $J(\theta)$ | Expected return under the policy |

The parameters can be adjusted using a gradient-based update:

$$
\theta \leftarrow \theta+\alpha\nabla_\theta J(\theta)
$$

This represents the general idea of adjusting policy parameters in a direction intended to increase expected return.

Different policy gradient algorithms estimate and apply this gradient in different ways.

---

### Example — Robot Balance

Imagine a robot learning to remain balanced.

The robot can adjust its movements according to its current orientation and sensor readings.

```mermaid
flowchart TD
    A["Robot Orientation"]
    B["Sensor Measurements"]
    C["Policy Model"]
    D["Movement Command"]
    E["Robot Balance Outcome"]
    F["Reward"]
    G["Update Policy"]

    A --> B --> C --> D --> E --> F --> G
    G --> C

    style C fill:#9333ea,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

### Possible Reward Design

| Outcome | Example Reward |
|---|---:|
| Remain balanced | +1 |
| Excessive unnecessary movement | -0.1 |
| Fall over | -10 |

These rewards are hypothetical and would require careful evaluation before use.

Through experience, the learning algorithm may improve the policy for maintaining balance.

### Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Directly optimises a policy. | Gradient estimates can be noisy. |
| Can support stochastic action selection. | May require many training experiences. |
| Can support continuous actions, depending on the method. | Sensitive to training settings and reward design. |
| Suitable for selected robotic control problems. | Training may require significant computational resources. |

> [!TIP]
> Q-Learning asks: Which action has the highest estimated value? Policy gradient methods ask: How should the policy itself change to achieve better expected outcomes?

---

## 🧭 Exploration vs. Exploitation

A reinforcement learning agent must balance discovering new information with using its existing knowledge.

- **Exploration:** Trying new actions to discover potentially better rewards.
- **Exploitation:** Choosing actions that already appear to produce good results.

### Main Comparison

| Feature | Exploration | Exploitation |
|---|---|---|
| Purpose | Discover new opportunities. | Use existing knowledge. |
| Action selection | Try unfamiliar or less-tested actions. | Prefer currently successful actions. |
| Advantage | May discover better strategies. | Can achieve good immediate performance. |
| Limitation | May produce unnecessary penalties. | May overlook better alternatives. |
| Maze example | Try a new route. | Follow a previously successful route. |

---

### Exploration–Exploitation Diagram

```mermaid
flowchart TD
    A["Agent Reaches a Decision Point"]
    B{"Select Action Strategy"}

    A --> B

    B -->|"Exploration"| C["Try Another Action"]
    B -->|"Exploitation"| D["Use Best-Known Action"]

    C --> E["Discover New Information"]
    D --> F["Use Existing Knowledge"]

    E --> G["Collect Experience"]
    F --> G

    G --> H["Update Learning Strategy"]
    H --> A

    style C fill:#ea580c,color:#fff
    style D fill:#2563eb,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### Example — Choosing a Maze Route

Suppose a robot has discovered two possible routes.

| Route | Current Knowledge |
|---|---|
| Route A | Previously successful and produces a reward of +12. |
| Route B | Not sufficiently explored; its outcome is uncertain. |

An exploitation strategy chooses Route A because it has a known successful outcome.

An exploration strategy tries Route B to determine whether it can produce an even better reward.

```mermaid
flowchart TD
    A["Robot at Route Junction"]

    A --> B["Route A"]
    A --> C["Route B"]

    B --> D["Known Route"]
    D --> E["Previously Observed Reward: +12"]

    C --> F["Less-Explored Route"]
    F --> G["Potentially Better or Worse Outcome"]

    style B fill:#2563eb,color:#fff
    style C fill:#ea580c,color:#fff
```

Neither approach is always preferable. The agent must balance learning opportunities with current performance.

---

### Epsilon-Greedy Strategy

One common way to balance exploration and exploitation in value-based learning is the **epsilon-greedy strategy**.

The parameter epsilon determines the probability of selecting an exploratory action.

- With probability epsilon, select an action randomly.
- With probability one minus epsilon, select a currently highest-valued action.

### Example Exploration Settings

| Epsilon | Exploratory Selection | Greedy Selection |
|---:|---:|---:|
| 1.0 | 100% | 0% |
| 0.8 | 80% | 20% |
| 0.5 | 50% | 50% |
| 0.2 | 20% | 80% |
| 0.1 | 10% | 90% |
| 0.0 | 0% | 100% |

A randomly selected action may also happen to be the greedy action.

---

### Epsilon-Greedy Decision Process

```mermaid
flowchart TD
    A["Observe State"]
    B["Generate Random Number"]
    C{"Random Number < Epsilon?"}

    A --> B --> C

    C -->|Yes| D["Select Random Action"]
    C -->|No| E["Select Highest Q-Value Action"]

    D --> F["Execute Selected Action"]
    E --> F

    F --> G["Receive Reward"]
    G --> H["Continue Learning"]

    style D fill:#ea580c,color:#fff
    style E fill:#2563eb,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### Worked Example — Exploration Probability

Suppose an agent uses:

$$
\epsilon=0.2
$$

The probability of an exploratory selection is:

$$
0.2\times100=20\%
$$

The probability of a greedy selection is:

$$
(1-0.2)\times100=80\%
$$

Over 100 decisions, the expected number of exploratory selections is 20.

However, the actual number may vary because the selections are probabilistic.

---

### Exploration During Training

Some reinforcement learning implementations gradually reduce exploration during training.

```mermaid
xychart-beta
    title "Illustrative Exploration Schedule"
    x-axis ["Start", "Early", "Middle", "Late", "End"]
    y-axis "Exploration Probability" 0 --> 100
    line [100, 80, 50, 20, 10]
```

*An illustrative schedule rather than a required exploration strategy.*

Early training may involve greater exploration, while later training may use learned knowledge more frequently.

Some applications require continued exploration because environments or available information can change.

> [!IMPORTANT]
> Too much exploration can waste time on poor actions. Too much exploitation can hide better strategies. A suitable balance helps the agent learn while earning rewards.

---

## 👨‍🏫 Behavioral Cloning (BC)

**Behavioral cloning** means learning a policy from expert demonstrations.

A **policy model** is a learned system that selects an action from an observation.

Instead of requiring an agent to discover every useful action through reward-based trial and error, behavioral cloning trains a model using examples of expert behaviour.

Behavioral cloning is a form of imitation learning, commonly implemented using supervised learning.

---

### How Behavioral Cloning Works

1. **Demonstrate:** A skilled demonstrator controls the robot through the maze.
2. **Record:** Save each observation with the expert's action.
3. **Train:** Learn to predict the expert's action from an observation.
4. **Use:** Choose actions in similar situations.

### Behavioral Cloning Pipeline

```mermaid
flowchart TD
    A["Expert Demonstrator"]
    B["Perform Successful Actions"]
    C["Record Observations and Actions"]
    D["Demonstration Dataset"]
    E["Train Policy Model"]
    F["Learned Policy"]
    G["New Observation"]
    H["Predicted Action"]

    A --> B --> C --> D --> E --> F

    G --> F
    F --> H

    style A fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### Example — Expert Maze Demonstration

Imagine a skilled human demonstrator controlling a maze-navigation robot.

During the demonstration, the system records the environmental observations and corresponding expert actions.

### Example Training Dataset

| Observation | Expert Action |
|---|---|
| Path ahead is clear | Move forward |
| Wall ahead and left path clear | Turn left |
| Wall ahead and right path clear | Turn right |
| Exit detected ahead | Move towards exit |
| All available paths blocked | Stop or recover |

The policy model learns relationships between observations and demonstrated actions.

### Learning from Examples

```mermaid
flowchart LR
    A["Observation: Wall Ahead"]
    B["Expert Action: Turn Left"]

    A --> C["Training Dataset"]
    B --> C

    C --> D["Train Policy Model"]

    E["Similar New Observation"] --> D
    D --> F["Predicted Action: Turn Left"]

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

---

### Behavioral Cloning Training and Deployment

```mermaid
flowchart TD
    subgraph TRAINING["TRAINING PHASE"]
        A["Expert Observations"]
        B["Expert Actions"]
        C["Supervised Learning"]
        D["Trained Policy Model"]

        A --> C
        B --> C
        C --> D
    end

    subgraph DEPLOYMENT["DEPLOYMENT PHASE"]
        E["New Environmental Observation"]
        F["Policy Model"]
        G["Predicted Action"]
        H["Environment"]

        E --> F --> G --> H
        H --> E
    end

    D --> F

    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#16a34a,color:#fff
```

During deployment, the trained policy can select actions without requiring a human demonstrator to provide every decision.

---

### Behavioral Cloning Training Objective

Behavioral cloning commonly trains a model to minimise the difference between its predicted actions and demonstrated expert actions.

```mermaid
flowchart LR
    A["Recorded Observation"]
    B["Policy Model"]
    C["Predicted Action"]
    D["Compare with Expert Action"]
    E["Calculate Training Loss"]
    F["Update Model Parameters"]

    A --> B --> C --> D --> E --> F

    G["Expert Action"] --> D

    F --> B

    style B fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style F fill:#16a34a,color:#fff
```

The exact training loss depends on the model and action representation.

---

### Main Challenge — Unfamiliar Situations

A behavioral cloning model may encounter situations that were not included in its training demonstrations.

For example, an expert may demonstrate only successful routes through a maze.

If the trained robot makes a mistake and enters an unfamiliar location, it may not know how to recover.

```mermaid
flowchart TD
    A["Trained Policy"]
    B["Select Action"]
    C{"Situation Similar to Training Data?"}

    A --> B --> C

    C -->|Yes| D["Potentially Accurate Action Prediction"]
    C -->|No| E["Unfamiliar Situation"]

    E --> F["Possible Incorrect Action"]
    F --> G["Further Unfamiliar Situations"]

    G --> F

    style D fill:#16a34a,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#dc2626,color:#fff
```

This problem is related to **distribution shift**, where the observations encountered during deployment differ from those in the training dataset.

Errors may accumulate when incorrect actions lead to further unfamiliar situations.

---

### Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Can learn from existing expert knowledge. | Requires suitable demonstration data. |
| May reduce the need for initial random exploration. | May imitate undesirable expert behaviour. |
| Uses familiar supervised learning techniques. | Can struggle with unfamiliar situations. |
| Can provide an initial policy for further learning. | Does not directly optimise environmental rewards in standard behavioral cloning. |

> [!IMPORTANT]
> Behavioral cloning learns to reproduce demonstrated actions. It does not automatically discover a better strategy than the expert.

---

## ⚖️ RL vs. Behavioral Cloning

A **training signal** is information used to adjust a model during learning.

Reinforcement learning and behavioral cloning use different training signals and pursue different immediate training objectives.

### Main Comparison

| Feature | Reinforcement Learning | Behavioral Cloning |
|---|---|---|
| **Training Signal** | Numerical rewards. | Expert example actions. |
| **Training Goal** | Increase total reward. | Predict demonstrated actions. |
| **Maze Example** | Practise routes and learn from rewards. | Learn from expert-controlled journeys. |
| **Challenge** | Many attempts; careful reward design. | Unfamiliar situations missing from examples. |

---

### Visual Comparison

```mermaid
flowchart TD
    subgraph RL["REINFORCEMENT LEARNING"]
        A["Agent"]
        B["Environment"]
        C["Reward"]
        D["Learning Algorithm"]

        A -->|"Action"| B
        B --> C
        C --> D
        B -->|"Next State"| A
        D -->|"Improve Strategy"| A
    end

    subgraph BC["BEHAVIORAL CLONING"]
        E["Expert"]
        F["Demonstrations"]
        G["Supervised Learning"]
        H["Learned Policy"]

        E --> F --> G --> H
    end

    A --> I["Intelligent Behaviour"]
    H --> I

    style A fill:#2563eb,color:#fff
    style C fill:#ea580c,color:#fff
    style E fill:#9333ea,color:#fff
    style H fill:#9333ea,color:#fff
    style I fill:#16a34a,color:#fff
```

### Extended Comparison

| Characteristic | Reinforcement Learning | Behavioral Cloning |
|---|---|---|
| Main learning source | Environmental experience and rewards | Expert demonstrations |
| Exploration | Often important | Not required for standard supervised training |
| Expert demonstrations | Not necessarily required | Required for standard BC |
| Reward function | Required to define the RL objective | Not required for standard BC |
| Training process | Learn to maximise expected return | Learn to reproduce expert actions |
| Main risk | Poor reward design or unsafe exploration | Limited demonstrations and distribution shift |
| Potential application | Learning new decision-making strategies | Reproducing demonstrated skills |

---

### Example — Learning to Drive a Simulated Vehicle

#### Reinforcement Learning Approach

The agent interacts with a simulated driving environment and receives rewards for suitable outcomes.

```mermaid
flowchart LR
    A["Simulated Vehicle"]
    B["Try Driving Actions"]
    C["Receive Rewards"]
    D["Update Strategy"]
    E["Improved Driving Policy"]

    A --> B --> C --> D --> E
    D --> B

    style C fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

#### Behavioral Cloning Approach

A skilled driver provides demonstrations that are recorded and used to train a policy.

```mermaid
flowchart LR
    A["Expert Driver"]
    B["Record Driving Demonstrations"]
    C["Train Policy Model"]
    D["Predict Driving Actions"]

    A --> B --> C --> D

    style C fill:#9333ea,color:#fff
    style D fill:#16a34a,color:#fff
```

These examples concern conceptual learning methods. Real vehicle deployment requires extensive validation, safety controls and appropriate human oversight.

---

## 🤝 Combining Reinforcement Learning and Behavioral Cloning

Reinforcement learning and behavioral cloning are not mutually exclusive.

They can be combined to take advantage of expert demonstrations and reward-based improvement.

One possible approach is to use behavioral cloning to initialise a policy, followed by reinforcement learning to improve it.

### Combined Learning Workflow

```mermaid
flowchart TD
    A["Expert Demonstrations"]
    B["Behavioral Cloning"]
    C["Initial Learned Policy"]
    D["Environment Interaction"]
    E["Rewards and Experience"]
    F["Reinforcement Learning"]
    G["Updated Policy"]
    H["Evaluation"]

    A --> B --> C --> D --> E --> F --> G --> H

    G --> D

    style B fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style E fill:#ea580c,color:#fff
    style F fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

### Example — Warehouse Robot

| Training Stage | Method | Purpose |
|---|---|---|
| Stage 1 | Expert demonstrations | Collect examples of successful navigation. |
| Stage 2 | Behavioral cloning | Learn an initial navigation policy. |
| Stage 3 | Reinforcement learning | Improve the policy using environmental rewards. |
| Stage 4 | Evaluation | Measure performance and identify failures. |

### Potential Benefits

- Provides an initial strategy based on expert knowledge.
- May reduce unnecessary initial exploration.
- Allows additional improvement through reward-based learning.
- Can combine demonstrated skills with further experience.

### Important Limitations

- Demonstrations must be relevant and of sufficient quality.
- Reward functions must represent the intended objective.
- Further exploration may still introduce risks.
- Combining the methods does not guarantee improved performance.
- The resulting policy must be evaluated before deployment.

> [!TIP]
> RL learns from rewards. BC learns from demonstrated actions. Combining them can provide a useful starting strategy followed by further learning.

---

## 📊 Comparison of RL Algorithms

Different reinforcement learning algorithms organise the learning process in different ways.

### Main Algorithm Comparison

| Feature | Q-Learning | DQN | Policy Gradient |
|---|---|---|---|
| **Main Approach** | Learns action values. | Uses a neural network to estimate Q-values. | Learns a policy directly. |
| **Learning Method** | Updates a Q-table in basic tabular form. | Trains a neural network. | Adjusts policy parameters. |
| **Suitable For** | Small, discrete state-action spaces. | Large or complex state spaces with discrete actions. | Discrete or continuous action spaces, depending on method. |
| **Example** | Solving a simple maze. | Playing video games using screen images. | Controlling robot movements. |

---

### Extended Algorithm Comparison

| Characteristic | Q-Learning | DQN | Policy Gradient |
|---|---|---|---|
| Learning category | Value-based | Value-based | Policy-based |
| Main representation | Q-table in basic form | Neural network | Parameterised policy |
| Primary learning target | Action-value estimates | Predicted action values | Expected policy return |
| Typical action space | Discrete | Discrete | Discrete or continuous |
| Computational requirements | Often relatively low for small tasks | Typically higher | Depends on algorithm and model |
| State representation | Explicit table states | Input features or complex observations | Depends on policy model |
| Example application | Grid-world navigation | Image-based game agent | Continuous robot control |
| Main consideration | Table size and experience | Training stability and resources | Gradient quality and sample efficiency |

---

### Algorithm Architecture Comparison

```mermaid
flowchart TD
    A["Reinforcement Learning Algorithms"]

    A --> B["Value-Based Methods"]
    A --> C["Policy-Based Methods"]

    B --> D["Tabular Q-Learning"]
    B --> E["Deep Q-Network"]

    D --> F["Q-Table"]
    E --> G["Neural Q-Value Estimator"]

    C --> H["Policy Gradient"]
    H --> I["Parameterised Policy"]

    F --> J["Action Selection"]
    G --> J
    I --> J

    J --> K["Environment Interaction"]
    K --> L["Rewards and Learning"]

    L --> B
    L --> C

    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style H fill:#0891b2,color:#fff
    style L fill:#16a34a,color:#fff
```

> [!NOTE]
> This comparison focuses on the three approaches introduced in the chapter. Other reinforcement learning methods, including actor-critic algorithms, can combine elements of value-based and policy-based learning.

---

## 🧩 Choosing a Suitable Learning Algorithm

The appropriate learning algorithm depends on the characteristics of the problem.

### Main Selection Factors

| Factor | Question |
|---|---|
| State space | How many possible situations must the agent handle? |
| Action space | Are actions discrete or continuous? |
| Available demonstrations | Are suitable expert examples available? |
| Computational resources | How much memory and processing power are available? |
| Training environment | Can the agent collect experience safely? |
| Reward design | Can useful and appropriate rewards be defined? |

### Algorithm Selection Framework

```mermaid
flowchart TD
    A["Identify Learning Problem"]
    B{"Expert Demonstrations Available?"}

    A --> B

    B -->|"Yes"| C["Consider Behavioral Cloning"]
    B -->|"No or Additional Improvement Needed"| D["Consider Reinforcement Learning"]

    D --> E{"Action Space"}

    E -->|"Discrete"| F{"State Space Size"}
    E -->|"Continuous"| G["Consider Suitable Policy Gradient Method"]

    F -->|"Small"| H["Consider Tabular Q-Learning"]
    F -->|"Large or Complex"| I["Consider DQN"]

    C --> J["Evaluate Learned Policy"]
    G --> J
    H --> J
    I --> J

    J --> K["Compare Performance and Safety"]

    style C fill:#9333ea,color:#fff
    style H fill:#2563eb,color:#fff
    style I fill:#9333ea,color:#fff
    style G fill:#0891b2,color:#fff
    style K fill:#16a34a,color:#fff
```

This framework provides introductory guidance rather than a universal algorithm-selection rule.

### Practical Examples

| Problem | Possible Approach | Reason |
|---|---|---|
| Small maze with discrete movements | Tabular Q-Learning | Manageable state-action combinations. |
| Video game using screen images | DQN | Neural network can estimate values from complex inputs. |
| Robot arm with continuous movements | Suitable policy gradient method | Can support continuous action selection. |
| Learning from an expert-controlled robot | Behavioral cloning | Uses recorded observation-action pairs. |
| Improving an existing demonstrated skill | BC followed by RL | Combines demonstrations with reward-based improvement. |

---

## 💻 Computational Requirements

Reinforcement learning algorithms depend on the computing hardware introduced in earlier chapters.

More complex models may require additional memory, processing resources and efficient data movement.

### Hardware Contributions

| Hardware Component | Role |
|---|---|
| CPU | Coordinates environment interactions and program execution. |
| GPU | Accelerates suitable neural network calculations. |
| AI Accelerator | Executes supported specialised operations. |
| RAM | Stores training information and working values. |
| Storage | Saves datasets, model parameters and checkpoints. |
| Local Memory | Supports efficient access to frequently used values. |

### Learning Algorithm and Hardware Relationship

```mermaid
flowchart TD
    A["Learning Environment"]
    B["Collect Experiences"]
    C["Training Data or Replay Buffer"]
    D["Learning Algorithm"]

    A --> B --> C --> D

    D --> E["CPU Processing"]
    D --> F["GPU or AI Accelerator"]

    E --> G["Update Values or Parameters"]
    F --> G

    G --> H["Updated Agent Policy"]
    H --> A

    I["Memory and Storage"] <--> C
    I <--> D

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

### Comparison of Computational Needs

| Method | Typical Resource Consideration |
|---|---|
| Tabular Q-Learning | Memory for state-action values. |
| DQN | Neural network parameters, replay data and training computations. |
| Policy Gradient | Policy parameters and collected training experiences. |
| Behavioral Cloning | Demonstration datasets and supervised model training. |

> [!NOTE]
> Computational requirements depend on implementation, model size and environment complexity. No particular processor is mandatory for every reinforcement learning algorithm.

---

## 🔗 Connecting Everything Together

Reinforcement learning algorithms use different mechanisms to improve intelligent behaviour.

Q-Learning and DQN estimate action values, policy gradient methods directly optimise policies, and behavioral cloning learns from demonstrated actions.

### Integrated Learning Framework

```mermaid
flowchart TD
    A["Intelligent Agent"]

    A --> B["Reward-Based Learning"]
    A --> C["Demonstration-Based Learning"]

    B --> D["Reinforcement Learning"]
    C --> E["Behavioral Cloning"]

    D --> F["Q-Learning"]
    D --> G["DQN"]
    D --> H["Policy Gradient"]

    F --> I["Learn Action Values"]
    G --> J["Estimate Values with Neural Networks"]
    H --> K["Optimise Policy Directly"]

    E --> L["Predict Expert Actions"]

    I --> M["Action-Selection Strategy"]
    J --> M
    K --> M
    L --> M

    M --> N["Agent Behaviour"]
    N --> O["Evaluate Outcomes"]

    O -.->|"Reward-Based Improvement"| D
    E -.->|"Possible Policy Initialisation"| D

    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style H fill:#0891b2,color:#fff
    style M fill:#ea580c,color:#fff
    style O fill:#16a34a,color:#fff
```

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Reinforcement Learning Algorithm | A learning method that improves decision-making using experience and rewards. |
| Q-Learning | A value-based reinforcement learning algorithm that estimates action values. |
| Q-Value | Estimated expected return associated with taking an action in a state. |
| Q-Table | A table containing estimated values for state-action combinations. |
| Learning Rate | A parameter controlling the size of learning updates. |
| Discount Factor | A parameter controlling the relative importance of future rewards. |
| Learning Target | A value used to guide the adjustment of an existing estimate. |
| DQN | Deep Q-Network; a neural network-based action-value learning method. |
| Neural Network | A computational model consisting of connected numerical processing layers. |
| Experience Replay | Training using previously collected and stored interactions. |
| Replay Buffer | Storage containing previous learning experiences. |
| Target Network | A network used to provide learning targets in common DQN implementations. |
| Policy | A strategy for choosing actions. |
| Policy Gradient | A method that uses gradient information to optimise policy parameters. |
| Exploration | Trying actions to collect new information. |
| Exploitation | Selecting actions using existing knowledge. |
| Epsilon-Greedy | A strategy combining random exploratory selection with greedy action selection. |
| Behavioral Cloning | Learning a policy from expert demonstrations. |
| Expert Demonstration | An example of an action performed by a skilled demonstrator. |
| Policy Model | A learned model that selects actions from available information. |
| Training Signal | Information used to adjust a model during learning. |
| Distribution Shift | A difference between training data and information encountered during deployment. |
| State Space | The set of possible states. |
| Action Space | The set of actions available to an agent. |
| Continuous Action Space | A set of actions represented by continuously varying values. |

---

## 📝 Chapter Summary

- RL algorithms help agents improve their decisions through experience.
- Q-Learning learns action values to guide decisions.
- Deep Q-Networks use neural networks to estimate action values.
- Policy gradient methods directly improve an agent's policy.
- Exploration and exploitation must be balanced during learning.
- Behavioral cloning learns from expert demonstrations rather than rewards.

### Additional Key Takeaways

- Q-tables represent action values for discrete state-action combinations.
- Learning rates determine how strongly new information changes an estimate.
- Discount factors determine the relative importance of future rewards.
- DQN can process more complex state representations than basic Q-tables.
- Policy gradient methods can support continuous action spaces.
- Epsilon-greedy selection provides one approach to balancing exploration and exploitation.
- Behavioral cloning can struggle with unfamiliar situations.
- Behavioral cloning and reinforcement learning can be combined.
- Algorithm selection depends on the environment, available information and computational resources.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 9))
        RL Algorithms
            Experience
            Actions
            Rewards
            Learning Updates
        Q-Learning
            Q-Values
            Q-Table
            Learning Rate
            Discount Factor
        DQN
            Neural Networks
            Action Value Estimation
            Experience Replay
            Target Network
        Policy Gradient
            Direct Policy Learning
            Action Probabilities
            Expected Return
            Policy Parameters
        Exploration and Exploitation
            Try New Actions
            Use Existing Knowledge
            Epsilon-Greedy
        Behavioral Cloning
            Expert Demonstrations
            Observation Action Pairs
            Supervised Learning
            Distribution Shift
        Algorithm Selection
            State Space
            Action Space
            Demonstrations
            Computing Resources
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What is the purpose of a reinforcement learning algorithm?

<details>
<summary><strong>Reveal Answer</strong></summary>

A reinforcement learning algorithm helps an agent improve its decision-making strategy using environmental interaction, experience and numerical rewards.

</details>

---

### Question 2

What is a Q-value?

<details>
<summary><strong>Reveal Answer</strong></summary>

A Q-value estimates the expected return associated with taking a particular action in a particular state and subsequently following a specified or high-value strategy.

Q-values help agents compare available actions.

</details>

---

### Question 3

Consider the following Q-values.

| Action | Q-Value |
|---|---:|
| Up | 3 |
| Down | 7 |
| Left | 2 |
| Right | 5 |

Which action would a greedy agent select?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Down.**

The down action has the highest Q-value of 7.

</details>

---

### Question 4

Calculate the updated Q-value using the following information:

- Current Q-value = 4
- Learning rate = 0.5
- Immediate reward = 2
- Discount factor = 0.5
- Maximum next-state Q-value = 8

<details>
<summary><strong>Reveal Answer</strong></summary>

Calculate the target:

2 + (0.5 × 8) = 6

Calculate the difference:

6 - 4 = 2

Apply the learning rate:

0.5 × 2 = 1

Updated Q-value:

4 + 1 = **5**

</details>

---

### Question 5

What is the main difference between tabular Q-Learning and DQN?

<details>
<summary><strong>Reveal Answer</strong></summary>

Tabular Q-Learning stores estimated action values in a table.

DQN uses a neural network to estimate action values, making it useful for more complex state representations.

</details>

---

### Question 6

Why can a Q-table become impractical for image-based video games?

<details>
<summary><strong>Reveal Answer</strong></summary>

Images can have an enormous number of possible configurations.

Storing a separate Q-value for every possible image and action combination would require an impractically large table.

A neural network can instead learn a function that estimates action values.

</details>

---

### Question 7

How do policy gradient methods differ from Q-Learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

Q-Learning estimates action values that can guide action selection.

Policy gradient methods directly adjust the parameters of a policy to increase expected return.

</details>

---

### Question 8

What is the difference between exploration and exploitation?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Exploration:** Trying new or less-tested actions to discover useful information.

**Exploitation:** Selecting actions that currently appear to produce good results.

A balance between them can help an agent discover better strategies while achieving rewards.

</details>

---

### Question 9

An agent uses an epsilon-greedy strategy with epsilon equal to 0.3.

What are the probabilities of exploratory and greedy selection?

<details>
<summary><strong>Reveal Answer</strong></summary>

Exploratory selection:

0.3 × 100 = **30%**

Greedy selection:

(1 - 0.3) × 100 = **70%**

A randomly selected action may also happen to be the greedy action.

</details>

---

### Question 10

What is behavioral cloning?

<details>
<summary><strong>Reveal Answer</strong></summary>

Behavioral cloning learns a policy from expert demonstrations.

The training dataset commonly contains observations paired with demonstrated expert actions.

The model learns to predict an action from an observation.

</details>

---

### Question 11

What is the difference between the training signals used in reinforcement learning and behavioral cloning?

<details>
<summary><strong>Reveal Answer</strong></summary>

Reinforcement learning uses numerical rewards associated with environmental outcomes.

Behavioral cloning uses demonstrated expert actions as training targets.

</details>

---

### Question 12

Why might a behavioral cloning agent struggle in an unfamiliar environment?

<details>
<summary><strong>Reveal Answer</strong></summary>

Its training demonstrations may not include the unfamiliar situations encountered during deployment.

The agent may therefore predict unsuitable actions.

These mistakes can lead to additional unfamiliar situations, causing errors to accumulate.

</details>

---

### Question 13

Which approach would you consider for controlling a robot arm with continuously adjustable movement commands?

<details>
<summary><strong>Reveal Answer</strong></summary>

A suitable policy gradient method would be a reasonable candidate because some policy gradient methods support continuous action spaces.

The final choice depends on the environment, reward design, computational resources and safety requirements.

</details>

---

### Question 14

Can reinforcement learning and behavioral cloning be combined?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Yes.**

Behavioral cloning can provide an initial policy learned from expert demonstrations.

Reinforcement learning can subsequently adjust that policy using environmental experience and rewards.

Improvement is not guaranteed and must be evaluated.

</details>

---

### Question 15

A robot always chooses a previously successful maze route and never attempts another route.

What problem might occur?

<details>
<summary><strong>Reveal Answer</strong></summary>

The robot is relying entirely on exploitation.

It may never discover alternative routes that produce better rewards.

Some exploration may help identify improved strategies.

</details>

---

## 🛠️ Practical Learning Challenge

### Train a Warehouse Navigation Agent

Imagine that you are developing an intelligent warehouse robot that must navigate around obstacles and deliver a parcel to a target location.

### Environment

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

### Proposed Learning Architecture

```mermaid
flowchart TD
    A["Warehouse Environment"]
    B["Robot Observation"]
    C["Action-Selection Strategy"]
    D["Robot Movement"]
    E["Reward and Updated State"]

    A --> B --> C --> D --> E
    E --> A

    F["Q-Learning"] --> C
    G["DQN"] --> C
    H["Policy Gradient"] --> C

    I["Expert Demonstrations"]
    J["Behavioral Cloning"]

    I --> J
    J -.->|"Optional Initial Policy"| C

    E --> K["Learning Update"]
    K --> C

    style A fill:#0891b2,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style K fill:#16a34a,color:#fff
```

### Your Task

1. Identify the agent, environment, states and available actions.
2. Explain why tabular Q-Learning could be suitable for this environment.
3. Describe how the agent would update its Q-values.
4. Explain how DQN could be useful if the warehouse became much larger and used camera observations.
5. Describe one situation where a policy gradient method may be useful.
6. Explain how exploration could help discover better routes.
7. Describe how expert demonstrations could be used for behavioral cloning.
8. Explain how reinforcement learning and behavioral cloning could be combined.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Requirement | Suggested Answer |
|---|---|
| Agent | Warehouse-navigation robot |
| Environment | Warehouse grid containing obstacles and a delivery location |
| States | Robot positions and other relevant information |
| Actions | Move up, down, left or right |
| Q-Learning | Suitable for a small grid with discrete states and actions |
| DQN | Can estimate action values from complex observations such as camera images |
| Policy Gradient | May support continuously adjustable motor commands |
| Exploration | Allows the robot to discover alternative routes |
| Behavioral Cloning | Learns a navigation policy from expert-controlled journeys |
| Combined Learning | Use BC to initialise a policy, then apply RL for further improvement |

The robot should first be evaluated in a controlled or simulated environment.

Performance should be measured using successful deliveries, total reward, collisions and other relevant safety criteria.

</details>

---

## 🔮 From Learning Algorithms to Real-World Applications

This chapter has introduced several methods that enable intelligent agents to improve their decision-making strategies.

The next chapter explores how these learning approaches can be applied to practical intelligent systems.

### Learning Progression

```mermaid
flowchart LR
    A["Chapter 7<br/>Behaviorist AI"]
    B["Chapter 8<br/>RL Fundamentals"]
    C["Chapter 9<br/>RL Algorithms"]
    D["Chapter 10<br/>Applications of Behaviorist AI"]
    E["Chapter 11<br/>Challenges and Limitations"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

### Topics Introduced in Chapter 10

| Application | Learning Focus |
|---|---|
| Robotics | Learning useful physical actions. |
| Gaming | Improving strategies through experience. |
| Smart homes | Adapting decisions to environmental feedback. |
| Healthcare | Exploring suitable feedback-based and demonstration-based systems. |
| Autonomous systems | Learning decision-making strategies under appropriate safety constraints. |

> [!IMPORTANT]
> Understanding how learning algorithms work provides the foundation for understanding their practical applications, limitations and responsible deployment.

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

![Chapter](https://img.shields.io/badge/Chapter-09-blue)
![Topic](https://img.shields.io/badge/Topic-RL_Algorithms-purple)

### Chapter 9 Complete

**EXPLORE → EVALUATE → LEARN → OPTIMISE**

*Better experience. Better strategies. Better decisions.*

---

**Previous:** Chapter 8 — Fundamentals of Reinforcement Learning

**Next:** Chapter 10 — Applications of Behaviorist AI

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

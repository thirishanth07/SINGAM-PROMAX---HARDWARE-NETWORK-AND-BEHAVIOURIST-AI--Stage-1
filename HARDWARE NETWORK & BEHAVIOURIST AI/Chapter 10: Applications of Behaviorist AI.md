
<div align="center">

# 🌍 Chapter 10: Applications of Behaviorist AI

## From Learning Algorithms to Real-World Intelligence

![Chapter](https://img.shields.io/badge/Chapter-10-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Behaviorist_AI_Applications-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**OBSERVE → ACT → RECEIVE FEEDBACK → LEARN → IMPROVE**

*Turning experience into practical intelligent behaviour.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

> **Main Goal:** Explore how Behaviorist AI is used in robotics, games, and practical systems that respond to experience.

By the end of this chapter, you should be able to:

- Describe how Behaviorist AI is used in robotics and games.
- Explain how rewards and feedback influence game agents.
- Identify uses in smart homes, healthcare, and driving.
- Describe how robots improve actions through experience.
- Distinguish learned behaviour from fixed-rule responses.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Applications of Behaviorist AI"]

    A --> B["Learning Through Feedback"]
    B --> C["Robotics"]
    B --> D["Game-Playing Agents"]
    B --> E["Adaptive Smart Homes"]
    B --> F["Healthcare"]
    B --> G["Learning-Based Driving"]

    C --> H["Practical Intelligent Systems"]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I["Evaluation and Safety"]

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#ea580c,color:#fff
    style F fill:#ea580c,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

---

## 🚀 Real-World Applications

Behaviorist AI focuses on observable actions and how experience influences behaviour.

The learning approaches introduced in previous chapters can support intelligent systems operating in physical and simulated environments.

Applications include:

- Robotics
- Game-playing systems
- Adaptive smart homes
- Healthcare assistance
- Learning-based driving
- Industrial automation

### Understanding Simulation

A **simulation** is a computer-made environment used for training or testing.

Simulations allow agents to interact with a virtual representation of a task before being introduced to physical environments.

### Simulation-Based Learning

```mermaid
flowchart TD
    A["Physical Application"]
    B["Simulated Environment"]
    C["AI Agent"]
    D["Training and Experience"]
    E["Learned Policy"]
    F["Controlled Evaluation"]
    G{"Safety and Performance Requirements Met?"}
    H["Controlled Real-World Deployment"]
    I["Further Training and Improvement"]

    A --> B
    B <--> C
    C --> D --> E --> F --> G

    G -->|Yes| H
    G -->|No| I
    I --> B

    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style F fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

Simulation can provide a controlled environment for learning, although successful simulated performance does not automatically guarantee reliable real-world performance.

---

### Learning Approaches in Practice

| Task | Possible Approach | Learning Signal |
|---|---|---|
| Playing a game | Reinforcement learning | Scores or win/loss rewards |
| Learning robotic movement | RL, often in simulation | Rewards for task performance |
| Picking up an object | Behavioral cloning | Human operator demonstrations |

### Application and Learning Method Relationship

```mermaid
flowchart TD
    A["Practical AI Task"]

    A --> B["Reinforcement Learning"]
    A --> C["Behavioral Cloning"]

    B --> D["Environmental Interaction"]
    D --> E["Numerical Rewards"]
    E --> F["Learn Effective Actions"]

    C --> G["Expert Demonstrations"]
    G --> H["Observation-Action Examples"]
    H --> I["Learn Demonstrated Actions"]

    F --> J["Intelligent Behaviour"]
    I --> J

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style J fill:#16a34a,color:#fff
```

> [!IMPORTANT]
> The task alone does not tell us which learning method was used. Two systems performing the same task may have been developed using completely different approaches.

---

## 🔄 From Feedback to Learned Behaviour

The fundamental behaviorist learning process involves observing the environment, performing actions, receiving feedback and improving future behaviour.

### Core Learning Loop

```mermaid
flowchart LR
    A["OBSERVE"]
    B["ACT"]
    C["RECEIVE FEEDBACK"]
    D["LEARN"]

    A --> B --> C --> D
    D --> A

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#16a34a,color:#fff
```

### Examples of Learned Behaviour

| Application | Example of Learned Behaviour |
|---|---|
| **Smart Home** | Adjust lighting based on resident feedback. |
| **Care Support** | Learn support tasks from caregiver demonstrations. |
| **Robot** | Practise actions and use success to improve. |
| **Driving** | Learn driving actions from expert examples. |

### Feedback Sources

| Feedback Source | Example |
|---|---|
| Numerical reward | A game agent receives points for completing a task. |
| Success or failure | A robot successfully picks up or drops an object. |
| Human correction | A resident changes an unwanted smart home setting. |
| Expert demonstration | A caregiver demonstrates a suitable assistance movement. |

The type of feedback depends on the learning approach and the application.

---

### Fixed-Rule Automation vs Learned Behaviour

Not every automated system learns from experience.

A fixed-rule system follows instructions that have already been defined by its developer.

A learning-based system uses experience, feedback or demonstrations to develop or adjust its behaviour.

```mermaid
flowchart TD
    A["Automated System"]

    A --> B["Fixed-Rule Automation"]
    A --> C["Learning-Based System"]

    B --> D["Receive Input"]
    D --> E["Apply Predefined Rule"]
    E --> F["Perform Action"]

    C --> G["Receive Input"]
    G --> H["Select Action"]
    H --> I["Receive Feedback"]
    I --> J["Update Learning Strategy"]
    J --> H

    style B fill:#64748b,color:#fff
    style C fill:#9333ea,color:#fff
    style J fill:#16a34a,color:#fff
```

### Main Comparison

| Feature | Fixed-Rule Automation | Learning-Based System |
|---|---|---|
| Strategy | Programmed by a developer | Developed or adjusted through learning |
| Experience | Does not necessarily change behaviour | Can influence future behaviour |
| Response | Follows existing conditions | Uses a learned policy or model |
| Example | Turn on lights when motion is detected | Learn preferred lighting from resident feedback |
| Adaptation | Requires rule changes or another adaptation mechanism | May improve through additional training |

> [!NOTE]
> Fixed-rule automation is not automatically behaviorist AI. Learning requires an appropriate learning mechanism and useful feedback or demonstrations.

---

## 🤖 Robotics & Learning-Based Driving

Robotics provides an important application of behaviorist learning because robots can interact with their surroundings through sensors and physical actions.

Learning-based systems may improve selected behaviours using environmental feedback or expert demonstrations.

### Robotics

A robot can learn gesture responses from examples.

For instance, a robot may be trained to associate particular human gestures with suitable responses.

```mermaid
flowchart LR
    A["Human Gesture"]
    B["Camera or Sensor"]
    C["Observation"]
    D["Learned Policy"]
    E["Robot Response"]

    A --> B --> C --> D --> E

    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

If the response model was trained using demonstrated observation-action pairs, behavioral cloning may be one suitable learning approach.

---

### Learning-Based Driving Assistance

A driving policy can learn from expert examples.

For example, recorded driving demonstrations may contain observations and corresponding steering or braking actions.

### Learning from Expert Driving Examples

```mermaid
flowchart TD
    A["Expert Driver"]
    B["Driving Demonstrations"]

    A --> B

    B --> C["Environmental Observations"]
    B --> D["Expert Driving Actions"]

    C --> E["Training Dataset"]
    D --> E

    E --> F["Behavioral Cloning"]
    F --> G["Learned Driving Policy"]
    G --> H["Controlled Evaluation"]
    H --> I["Safety Validation"]

    style A fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#0891b2,color:#fff
    style I fill:#ea580c,color:#fff
```

### Possible Driving Policy Inputs and Outputs

| Observations | Possible Actions |
|---|---|
| Road position | Steering adjustment |
| Vehicle speed | Acceleration adjustment |
| Distance to other objects | Braking decision |
| Relevant environmental information | Suitable driving response |

These are conceptual examples rather than a complete autonomous driving system.

### Safety Considerations

- Training examples must represent relevant driving situations.
- Performance must be evaluated under varied conditions.
- Unfamiliar situations may require additional safety mechanisms.
- Appropriate monitoring and human oversight remain important.

> [!WARNING]
> Learning-based driving is a possible application, not a feature of every driving assistance system. A learned policy must undergo extensive safety validation before real-world deployment.

---

## 🦾 Robotics: Learning Through Action

Robots can interact with physical environments using sensors, processors, controllers and actuators.

### How a Robot Learns

1. **Observe:** Sensors detect objects, distances, and robot position.
2. **Act:** The robot moves, turns, or controls a gripper.
3. **Improve:** Feedback or demonstrations help refine future actions.

### Robotic Learning Architecture

```mermaid
flowchart TD
    E["Physical Environment"]

    subgraph ROBOT["INTELLIGENT ROBOT"]
        S["Sensors"]
        P["Perception"]
        D["Decision-Making Policy"]
        C["Motor Controller"]
        A["Actuators"]

        S --> P --> D --> C --> A
    end

    E --> S
    A --> E

    E --> F["Task Outcome"]
    F --> L["Learning Algorithm"]
    L -.->|"Update Policy During Training"| D

    style S fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style C fill:#ea580c,color:#fff
    style A fill:#16a34a,color:#fff
```

---

### Example — Picking Up an Object

Imagine a robotic arm attempting to pick up an object from a table.

The robot must identify the object, select an appropriate movement and control its gripper.

### Step-by-Step Process

1. Detect the object and estimate its position.
2. Choose an arm movement and grip.
3. Attempt to pick up the object.
4. Use success or failure to improve.

### Object-Grasping Workflow

```mermaid
flowchart TD
    A["Object on Table"]
    B["Detect Object"]
    C["Estimate Object Position"]
    D["Select Arm Movement"]
    E["Position Gripper"]
    F["Attempt to Grasp"]
    G{"Object Successfully Picked Up?"}

    A --> B --> C --> D --> E --> F --> G

    G -->|Yes| H["Successful Outcome"]
    G -->|No| I["Unsuccessful Outcome"]

    H --> J["Record Experience"]
    I --> J

    J --> K["Improve Policy During Training"]
    K --> B

    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style F fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
    style I fill:#dc2626,color:#fff
```

### Main Robotic Components

| Component | Function |
|---|---|
| Camera or sensor | Detects the object and its surroundings. |
| Processor | Interprets observations and executes instructions. |
| Policy | Selects suitable movements. |
| Robotic arm | Moves towards the object. |
| Gripper | Grasps or releases the object. |
| Feedback mechanism | Records information about the task outcome. |

---

### Learning Through Reinforcement Learning

A robot may receive rewards based on the success of a grasping attempt.

| Outcome | Illustrative Reward |
|---|---:|
| Successfully grasp object | +10 |
| Lift object successfully | +5 |
| Unnecessary movement | -1 |
| Drop object | -5 |

These values are hypothetical examples of a reward structure.

### Illustrative Training Progression

| Training Stage | Observed Behaviour |
|---|---|
| Initial training | Robot attempts different movements. |
| Early learning | Robot begins identifying more effective actions. |
| Continued training | Successful grasping strategies may become more frequent. |
| Evaluation | The learned policy is tested on suitable objects and conditions. |

```mermaid
flowchart LR
    A["Initial Strategy"]
    B["Repeated Attempts"]
    C["Feedback and Rewards"]
    D["Learning Updates"]
    E["Improved Grasping Policy"]

    A --> B --> C --> D --> E
    D --> B

    style A fill:#64748b,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

---

### Learning Through Behavioral Cloning

An experienced human operator may demonstrate how to control a robotic arm.

The system records the observations and corresponding operator actions.

```mermaid
flowchart TD
    A["Expert Operator"]
    B["Demonstrate Object Grasping"]
    C["Record Observations and Actions"]
    D["Demonstration Dataset"]
    E["Train Policy Model"]
    F["Robot Predicts Suitable Actions"]
    G["Evaluate Grasping Performance"]

    A --> B --> C --> D --> E --> F --> G

    style A fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style G fill:#16a34a,color:#fff
```

### Comparing Robotic Learning Methods

| Reinforcement Learning | Behavioral Cloning |
|---|---|
| Learns from environmental rewards. | Learns from expert demonstrations. |
| Can discover effective actions through experience. | Learns to reproduce demonstrated movements. |
| May require many training interactions. | Requires suitable demonstration data. |
| Exploration must be controlled for safety. | May struggle with unfamiliar situations. |

> [!TIP]
> A robot picking up an object is not automatically using reinforcement learning. Its behaviour could come from fixed programming, behavioral cloning, reinforcement learning or another control method.

---

## 🎮 Game-Playing Agents

Game-playing agents can learn through repeated interaction with simulated worlds.

Games provide environments where actions, outcomes and rewards can be defined clearly.

### Fundamental Game Elements

| Element | Definition | Example |
|---|---|---|
| **Agent** | An AI player that chooses actions. | Move, jump, or turn. |
| **Environment** | The game world and its rules. | Maze, opponents, or obstacles. |
| **Reward** | Feedback on the result of an action. | Score, victory, or a penalty. |

The agent learns to select actions that can increase its long-term reward.

---

### Game Agent Architecture

```mermaid
flowchart LR
    A["Game Environment"]
    B["Current Game State"]
    C["AI Agent"]
    D["Selected Action"]
    E["Updated Game State"]

    A --> B --> C --> D --> E
    E --> A

    E --> F["Reward"]
    F --> G["Learning Algorithm"]
    G --> C

    style A fill:#0891b2,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style F fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

### Examples of Game Observations

- Player position.
- Nearby obstacles.
- Opponent movements.
- Available resources.
- Current score.
- Remaining game time.

### Examples of Game Actions

- Move left or right.
- Jump.
- Turn.
- Select a game move.
- Collect an object.
- Navigate towards a target.

The available observations and actions depend on the game.

---

### The Game Learning Loop

1. **Try:** Choose a direction in the maze.
2. **Receive Feedback:** Get a reward or a penalty.
3. **Update:** Improve the action strategy.
4. **Repeat:** Try again and find a better route.

```mermaid
flowchart TD
    A["Start Game"]
    B["Observe Game State"]
    C["Choose Action"]
    D["Perform Action"]
    E["Receive Reward or Penalty"]
    F["Update Strategy"]
    G{"Game Finished?"}

    A --> B --> C --> D --> E --> F --> G

    G -->|No| B
    G -->|Yes| H["Evaluate Total Reward"]

    H --> I["Start Another Training Episode"]
    I --> A

    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style F fill:#2563eb,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### Example — Maze Game

Consider the following simulated maze.

```text
┌─────┬─────┬─────┬─────┐
│  S  │     │     │     │
├─────┼─────┼─────┼─────┤
│     │  █  │     │     │
├─────┼─────┼─────┼─────┤
│     │     │  █  │     │
├─────┼─────┼─────┼─────┤
│     │     │     │  E  │
└─────┴─────┴─────┴─────┘

S = Starting position
E = Exit
█ = Wall or obstacle
```

### Reward System

| Outcome | Reward | Purpose |
|---|---:|---|
| Reach the exit | +20 | Encourage task completion. |
| Hit a wall | -5 | Discourage collisions. |
| Ordinary step | -1 | Encourage efficient routes. |

These rewards are illustrative and can be adjusted according to the intended learning objective.

---

### Worked Example — Comparing Game Strategies

Consider three possible maze-navigation attempts.

| Attempt | Ordinary Steps | Collisions | Exit Reached | Total Reward |
|:---:|---:|---:|:---:|---:|
| A | 12 | 3 | Yes | -7 |
| B | 9 | 1 | Yes | +6 |
| C | 5 | 0 | Yes | +15 |

The exit-reaching action receives +20 instead of the ordinary-step penalty.

#### Attempt A

$$
20-12-(3\times5)=-7
$$

#### Attempt B

$$
20-9-(1\times5)=6
$$

#### Attempt C

$$
20-5=15
$$

### Reward Comparison

```mermaid
xychart-beta
    title "Total Reward by Maze Strategy"
    x-axis ["Attempt A", "Attempt B", "Attempt C"]
    y-axis "Total Reward" -10 --> 20
    bar [-7, 6, 15]
```

Attempt C produces the highest total reward under the given reward structure.

> [!IMPORTANT]
> The objective is not simply to reach the exit. The agent should learn a successful strategy that considers the rewards and penalties accumulated throughout its journey.

---

### Learning Over Multiple Episodes

The following example illustrates how game performance might improve during training.

| Training Episode | Total Reward |
|---:|---:|
| 1 | -15 |
| 2 | -8 |
| 3 | +2 |
| 4 | +9 |
| 5 | +15 |

```mermaid
xychart-beta
    title "Illustrative Game Agent Learning Progress"
    x-axis ["Episode 1", "Episode 2", "Episode 3", "Episode 4", "Episode 5"]
    y-axis "Total Reward" -20 --> 20
    line [-15, -8, 2, 9, 15]
```

*These are illustrative training results, not measured experimental data. Actual reinforcement learning performance may fluctuate.*

---

### Applying Chapter 9 Algorithms to Games

| Algorithm | Possible Game Application |
|---|---|
| Q-Learning | Learning actions in a small maze. |
| DQN | Estimating action values from game-screen observations. |
| Policy Gradient | Improving a game-playing policy directly. |
| Behavioral Cloning | Learning actions from experienced human players. |

Behavioral cloning can be used independently or combined with reward-based learning.

---

## 🏠 Adaptive Smart Home

Adaptive smart home systems may use feedback to learn residents' preferences and improve selected decisions.

Unlike simple automation, a learning-based system can use previous experience to adjust its future behaviour.

### Adaptive Lighting Process

- **Observe:** Occupancy and residents' preferences.
- **Act:** Adjust lighting or temperature.
- **Feedback:** Resident changes an unwanted setting.
- **Learn:** Improve choices for similar situations.

### Smart Home Learning Loop

```mermaid
flowchart TD
    A["Home Environment"]
    B["Occupancy and Sensor Information"]
    C["Learned Preference Model"]
    D["Select Lighting or Temperature Setting"]
    E["Apply Setting"]
    F{"Resident Satisfied?"}

    A --> B --> C --> D --> E --> F

    F -->|"Resident accepts setting"| G["Record Outcome"]
    F -->|"Resident changes setting"| H["Record Correction"]

    G --> I["Learning Mechanism"]
    H --> I

    I --> C

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#0891b2,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

A resident's acceptance or correction may provide useful information, although accepting a setting does not necessarily prove satisfaction.

---

### Example — Adaptive Lighting Preferences

Imagine a smart home that observes how a resident adjusts room lighting.

| Situation | Initial Setting | Resident Correction |
|---|---:|---:|
| Morning | 80% brightness | 60% brightness |
| Afternoon | 70% brightness | 50% brightness |
| Evening | 80% brightness | 35% brightness |
| Before bedtime | 60% brightness | 15% brightness |

A suitable learning mechanism may use repeated observations and corrections to predict settings that better match the resident's preferences.

### Illustrative Learned Preferences

```mermaid
xychart-beta
    title "Example Learned Lighting Preferences"
    x-axis ["Morning", "Afternoon", "Evening", "Bedtime"]
    y-axis "Brightness Percentage" 0 --> 100
    bar [60, 50, 35, 15]
```

These settings are hypothetical and represent one example of personal preferences.

---

### Smart Home System Architecture

```mermaid
flowchart TD
    A["Occupancy Sensor"]
    B["Light Sensor"]
    C["Temperature Sensor"]
    D["Resident Preferences"]

    A --> E["Smart Home Controller"]
    B --> E
    C --> E
    D --> E

    E --> F["Learned Decision Model"]

    F --> G["Lighting Control"]
    F --> H["Temperature Control"]

    G --> I["Home Environment"]
    H --> I

    I --> J["Resident Feedback"]
    J --> K["Learning Updates"]
    K --> F

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style J fill:#ea580c,color:#fff
    style K fill:#16a34a,color:#fff
```

---

### Fixed-Rule vs Adaptive Lighting

| Feature | Fixed-Rule Lighting | Adaptive Lighting |
|---|---|---|
| Motion detected | Turns light on according to a programmed rule. | May consider occupancy and learned preferences. |
| Brightness | Uses predefined values. | May adjust values based on experience. |
| Resident correction | Does not necessarily affect future behaviour. | May contribute to learning future settings. |
| Adaptation | Requires a rule change or additional mechanism. | Uses a learning mechanism to improve decisions. |

### Privacy and User Control

Smart home systems may collect information about occupancy, daily routines and preferences.

Appropriate design should consider:

- Resident consent.
- Protection of personal information.
- Collection of only necessary data.
- Manual controls.
- Secure communication.
- The ability to disable unwanted automation.

> [!IMPORTANT]
> A motion-activated light is not automatically a learning-based AI system. Adaptive behaviour requires a mechanism that learns from information such as feedback or demonstrations.

---

## 🏥 Healthcare: Learning Assistive Tasks

Behaviorist learning approaches may support selected assistive healthcare applications.

Wearable devices can provide information about activity, while assistive robots may learn suitable tasks from caregiver demonstrations.

These systems must operate within appropriate safety and professional oversight requirements.

---

### Wearable Devices and Activity Information

Wearable devices can collect information that may help inform assisted activity.

| Information | Possible Use |
|---|---|
| Movement measurements | Understand activity patterns. |
| Activity duration | Monitor selected daily activities. |
| Motion information | Inform suitable assistance systems. |
| Relevant sensor readings | Provide contextual information for monitoring. |

### Wearable-Assisted Monitoring

```mermaid
flowchart LR
    A["Wearable Device"]
    B["Activity Measurements"]
    C["Monitoring System"]
    D["Relevant Information"]
    E["Caregiver or Healthcare Professional"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

> [!NOTE]
> Collecting wearable data or detecting a fall does not necessarily involve reinforcement learning. The learning method depends on how the system was developed.

---

### Assistive Robots

An assistive robot can learn suitable tasks through expert demonstrations and controlled practice.

### Learning Process

1. **Demonstrate:** Caregiver shows a safe movement.
2. **Practise:** Robot attempts a suitable assistance task.
3. **Feedback:** Success and corrections guide learning.
4. **Improve:** Robot refines its next action.

### Assistive Robot Learning Workflow

```mermaid
flowchart TD
    A["Caregiver Demonstration"]
    B["Record Safe Task Examples"]
    C["Train Assistance Policy"]
    D["Controlled Robot Practice"]
    E["Evaluate Task Performance"]
    F{"Meets Safety Requirements?"}

    A --> B --> C --> D --> E --> F

    F -->|Yes| G["Further Validated Use"]
    F -->|No| H["Correct or Stop Task"]

    H --> I["Revise Training"]
    I --> C

    style A fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
    style H fill:#dc2626,color:#fff
```

---

### Example — Learning an Assistive Object-Handling Task

Imagine an assistive robot learning to deliver a lightweight object to a designated location.

A caregiver demonstrates the appropriate movement.

The system records observations, object positions and corresponding actions.

The robot then practises in a controlled environment and receives corrections when necessary.

| Stage | Process |
|---|---|
| Demonstration | Caregiver demonstrates the intended task. |
| Recording | Capture relevant observations and actions. |
| Training | Learn a suitable policy from examples. |
| Controlled practice | Evaluate the robot's movements. |
| Feedback | Identify errors and provide corrections. |
| Improvement | Refine the policy through additional training. |
| Validation | Evaluate safety and reliability before use. |

### Demonstration-Based Assistance

```mermaid
flowchart TD
    A["Caregiver"]
    B["Demonstrated Movement"]
    C["Recorded Examples"]
    D["Behavioral Cloning"]
    E["Learned Robot Policy"]
    F["Controlled Assistance Task"]
    G["Professional Evaluation"]

    A --> B --> C --> D --> E --> F --> G

    G -.->|"Corrections and additional examples"| C

    style A fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style F fill:#0891b2,color:#fff
    style G fill:#ea580c,color:#fff
```

---

### Healthcare Safety Considerations

Healthcare-related systems have important safety and privacy requirements.

| Consideration | Importance |
|---|---|
| Safe movements | Reduce the risk of physical harm. |
| Human oversight | Ensure appropriate monitoring and intervention. |
| Data privacy | Protect sensitive personal and health information. |
| Reliable operation | Evaluate performance under relevant conditions. |
| User consent | Respect individual choices and preferences. |
| Emergency stopping | Allow unsafe or unexpected operations to be interrupted. |

> [!WARNING]
> An assistive robot should not independently experiment with unsafe movements on patients. Training should use appropriate simulations, controlled environments, expert guidance and safety mechanisms.

---

## ⚖️ Comparing Real-World Applications

Different applications use different observations, actions, learning signals and evaluation methods.

### Application Comparison

| Application | Observation | Action | Possible Learning Signal |
|---|---|---|---|
| Robotics | Object position and sensor readings | Move or grasp | Success, rewards or demonstrations |
| Gaming | Game state | Move, jump or select a game action | Score or game reward |
| Smart home | Occupancy and preferences | Adjust lighting or temperature | Resident feedback |
| Healthcare assistance | Task observations and relevant sensor data | Perform a suitable assistance task | Expert demonstration or correction |
| Learning-based driving | Relevant road and vehicle observations | Steering or other driving decisions | Expert demonstrations or controlled reward-based training |

---

### Choosing a Learning Approach

```mermaid
flowchart TD
    A["Practical Application"]
    B{"What Learning Information Is Available?"}

    A --> B

    B -->|"Numerical Rewards"| C["Consider Reinforcement Learning"]
    B -->|"Expert Demonstrations"| D["Consider Behavioral Cloning"]
    B -->|"Both Available"| E["Consider Combined Learning"]
    B -->|"Only Predefined Rules Needed"| F["Consider Fixed-Rule Automation"]

    C --> G["Train and Evaluate"]
    D --> G
    E --> G

    F --> H["Test Programmed Behaviour"]

    G --> I["Validate Performance and Safety"]
    H --> I

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#0891b2,color:#fff
    style F fill:#64748b,color:#fff
    style I fill:#16a34a,color:#fff
```

This framework provides introductory guidance rather than a universal method-selection rule.

---

### Comparing Training Environments

| Training Environment | Main Advantage | Main Limitation |
|---|---|---|
| Computer simulation | Allows repeated controlled experiments. | May differ from the real world. |
| Physical robot test environment | Provides realistic physical interactions. | Requires time, equipment and safety controls. |
| Expert demonstration dataset | Provides examples of desired actions. | May not cover unfamiliar situations. |
| Controlled user feedback | Provides application-specific information. | Feedback may be incomplete or inconsistent. |

### Potential Benefits of Learning-Based Systems

- Improved task performance.
- Adaptation to selected changing conditions.
- Learning from expert knowledge.
- Reduced need to manually define every possible response.
- More personalised behaviour in suitable applications.

### Potential Limitations

- Training may require substantial experience.
- Poor rewards can encourage unintended behaviour.
- Demonstrations may be incomplete or biased.
- Learned policies may struggle with unfamiliar situations.
- Physical applications require safety validation.

---

## 🛡️ Testing, Safety and Human Oversight

Real-world learning systems require more than successful training.

They must be evaluated to determine whether their behaviour remains appropriate under relevant operating conditions.

### Responsible Deployment Framework

```mermaid
flowchart TD
    A["Define Intended Task"]
    B["Choose Learning Approach"]
    C["Collect Suitable Training Information"]
    D["Train in Controlled Conditions"]
    E["Evaluate Learned Behaviour"]
    F["Test Unfamiliar Situations"]
    G{"Performance and Safety Acceptable?"}

    A --> B --> C --> D --> E --> F --> G

    G -->|Yes| H["Controlled Deployment"]
    G -->|No| I["Improve Training or Design"]

    I --> C

    H --> J["Monitor Performance"]
    J --> K{"Unsafe or Unexpected Behaviour?"}

    K -->|Yes| L["Stop or Intervene"]
    K -->|No| J

    L --> I

    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
    style L fill:#dc2626,color:#fff
```

### Evaluation Criteria

| Criterion | Main Question |
|---|---|
| Task success | Does the agent complete the intended task? |
| Efficiency | Does it avoid unnecessary actions? |
| Reliability | Does it perform consistently? |
| Generalisation | Can it handle relevant unfamiliar situations? |
| Safety | Does it avoid unacceptable outcomes? |
| Privacy | Is personal information appropriately protected? |
| Human oversight | Can authorised people monitor or stop the system? |

> [!IMPORTANT]
> A high training reward does not automatically mean that an intelligent system is safe, reliable or ready for deployment.

---

## 💻 Connecting Applications with AI Hardware

The previous chapters introduced the physical hardware and communication technologies supporting intelligent systems.

Behaviorist AI applications depend on both learning algorithms and suitable computing infrastructure.

### Hardware Contributions

| Hardware Component | Application |
|---|---|
| CPU | Coordinates decisions and program execution. |
| GPU | Accelerates suitable model training calculations. |
| AI accelerator | Supports selected neural network operations. |
| Memory | Stores model parameters and working information. |
| Sensors | Collect environmental observations. |
| Actuators | Perform physical operations. |
| Microcontroller | Supports compact embedded applications. |
| Network interface | Exchanges information with connected systems. |

### Integrated Learning-Based System

```mermaid
flowchart TD
    E["Physical or Simulated Environment"]

    E --> A["Observations"]

    subgraph SYSTEM["INTELLIGENT COMPUTING SYSTEM"]
        B["Sensors or Digital Input"]
        C["Processor"]
        D["Memory"]
        F["Learned Policy"]
        G["Action Controller"]

        B --> C
        C <--> D
        C --> F --> G
    end

    A --> B

    G --> H["Physical or Digital Action"]
    H --> E

    E --> I["Feedback or Outcome"]
    I --> J["Learning Algorithm"]
    J -.->|"Training Updates"| F

    K["Optional Network Connection"] <--> C

    style C fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style I fill:#ea580c,color:#fff
    style J fill:#16a34a,color:#fff
```

---

### Connecting Previous Chapters

| Chapter | Contribution to Real-World Applications |
|:---:|---|
| 1 | Provides the physical foundations of intelligent computing. |
| 2 | Explains digital information and arithmetic operations. |
| 3 | Introduces CPU, GPU and ASIC architectures. |
| 4 | Explains specialised AI acceleration. |
| 5 | Introduces memory, embedded systems and low-power hardware. |
| 6 | Explains networks, Internet communication and security. |
| 7 | Introduces agents and observable behaviour. |
| 8 | Explains reinforcement learning fundamentals. |
| 9 | Introduces learning algorithms and behavioral cloning. |
| 10 | Connects these concepts to practical applications. |

---

## 🔗 Connecting Everything Together

Behaviorist AI applications combine observations, decision-making, actions, feedback and appropriate learning mechanisms.

### Complete Application Framework

```mermaid
flowchart TD
    A["Behaviorist AI"]

    A --> B["Reinforcement Learning"]
    A --> C["Behavioral Cloning"]

    B --> D["Learn from Rewards"]
    C --> E["Learn from Demonstrations"]

    D --> F["Learned Behaviour"]
    E --> F

    F --> G["Robotics"]
    F --> H["Gaming"]
    F --> I["Smart Homes"]
    F --> J["Healthcare"]
    F --> K["Learning-Based Driving"]

    G --> L["Performance Evaluation"]
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M["Testing, Safety and Oversight"]

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style F fill:#9333ea,color:#fff
    style L fill:#ea580c,color:#fff
    style M fill:#16a34a,color:#fff
```

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Behaviorist AI | An approach emphasising observable behaviour and how experience shapes actions. |
| Simulation | A computer-made environment for training or testing. |
| Agent | A system that observes its environment and chooses actions. |
| Environment | The physical or simulated world in which an agent operates. |
| Observation | Information received by an agent about its surroundings. |
| Action | An operation selected and performed by an agent. |
| Feedback | Information about an action or its outcome. |
| Reward | Numerical feedback used in reinforcement learning. |
| Penalty | A negative reward. |
| Policy | A strategy for selecting actions. |
| Reinforcement Learning | Learning effective actions through experience and rewards. |
| Behavioral Cloning | Learning a policy from expert demonstrations. |
| Expert Demonstration | An example of a suitable action performed by a skilled demonstrator. |
| Robotics | The design and application of robotic systems. |
| Gripper | A robotic component used to grasp objects. |
| Actuator | A component that produces a physical action. |
| Adaptive Smart Home | A home system that can adjust selected behaviour using learned information. |
| Assistive Robot | A robot designed to support particular human activities or tasks. |
| Wearable Device | An electronic device worn by a person that may collect measurements. |
| Fixed-Rule Automation | Automation that follows predefined instructions or conditions. |
| Safety Validation | Evaluation of whether a system meets defined safety requirements. |
| Human Oversight | Appropriate human monitoring, control and intervention. |
| Generalisation | The ability of a learned system to perform in relevant unfamiliar situations. |

---

## 📝 Chapter Summary

- Robots can learn navigation, movement, and object handling through feedback.
- Game agents learn by trying actions and receiving rewards or penalties.
- Adaptive smart homes and assistive robots can improve through feedback.
- Learning-based robotics and driving policies may use expert demonstrations.
- Fixed-rule responses alone are not learning; testing and oversight remain essential.

### Additional Key Takeaways

- Reinforcement learning and behavioral cloning use different training signals.
- Simulated environments can support controlled training and testing.
- Learning-based robots may improve selected physical actions through experience.
- Game agents consider cumulative rewards rather than only immediate outcomes.
- Smart home systems may learn residents' preferences from feedback.
- Healthcare applications require suitable safety, privacy and professional oversight.
- Successful simulated training does not guarantee successful real-world deployment.
- Practical intelligent systems require both suitable hardware and learning algorithms.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 10))
        Behaviorist AI Applications
            Observable Behaviour
            Feedback
            Learning
        Robotics
            Navigation
            Object Grasping
            Gesture Responses
            Expert Demonstrations
        Gaming
            Agent
            Environment
            Rewards
            Strategy Improvement
        Smart Homes
            Occupancy
            Preferences
            Adaptive Lighting
            Resident Feedback
        Healthcare
            Wearables
            Assistive Robots
            Caregiver Demonstrations
            Professional Oversight
        Driving
            Expert Examples
            Learned Policies
            Controlled Testing
        Learning Approaches
            Reinforcement Learning
            Behavioral Cloning
            Combined Learning
        Responsible Deployment
            Safety
            Privacy
            Reliability
            Human Oversight
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the final chapter.

### Question 1

What is a simulation, and why is it useful for training AI agents?

<details>
<summary><strong>Reveal Answer</strong></summary>

A simulation is a computer-made environment used for training or testing.

It allows agents to practise actions and collect experience under controlled conditions before being evaluated in physical environments.

</details>

---

### Question 2

Does a robot picking up an object automatically mean that it uses reinforcement learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

The robot may use fixed programming, reinforcement learning, behavioral cloning or another control approach.

The task alone does not identify the learning method.

</details>

---

### Question 3

What are the main stages of the behaviorist learning loop?

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Observe.
2. Act.
3. Receive feedback.
4. Learn.

The cycle can repeat as the agent collects additional experience.

</details>

---

### Question 4

How can a robot improve its object-grasping behaviour?

<details>
<summary><strong>Reveal Answer</strong></summary>

The robot can observe an object, select an arm movement, attempt to grasp it and receive information about the outcome.

An appropriate learning algorithm can use rewards or expert demonstrations to improve future actions.

</details>

---

### Question 5

What is the difference between reinforcement learning and behavioral cloning in robotics?

<details>
<summary><strong>Reveal Answer</strong></summary>

Reinforcement learning uses numerical rewards associated with task outcomes.

Behavioral cloning learns actions from examples demonstrated by an expert operator.

</details>

---

### Question 6

A game agent receives:

- +20 for reaching the exit.
- -1 for each ordinary step.
- -5 for each wall collision.

The agent takes eight ordinary steps, hits two walls and reaches the exit.

Calculate its total reward.

<details>
<summary><strong>Reveal Answer</strong></summary>

Exit reward = +20

Movement penalties = -8

Collision penalties = 2 × (-5) = -10

Total reward:

20 - 8 - 10 = **+2**

</details>

---

### Question 7

Compare two maze routes.

- Route A: Five ordinary steps and no collisions.
- Route B: Seven ordinary steps and one collision.

Both routes reach the exit.

Which route produces the higher total reward?

<details>
<summary><strong>Reveal Answer</strong></summary>

Route A:

20 - 5 = **15**

Route B:

20 - 7 - 5 = **8**

Route A produces the higher total reward.

</details>

---

### Question 8

What are the three main elements of a game-playing agent system introduced in this chapter?

<details>
<summary><strong>Reveal Answer</strong></summary>

- Agent.
- Environment.
- Reward.

The system also uses observations, actions and a decision-making policy.

</details>

---

### Question 9

A smart light switches on whenever it detects movement.

Is this necessarily an example of learning-based AI?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

The system may simply follow a predefined motion-detection rule.

Learning-based behaviour requires an appropriate mechanism that uses experience, feedback or training examples to develop or adjust its decisions.

</details>

---

### Question 10

How can an adaptive smart home learn residents' lighting preferences?

<details>
<summary><strong>Reveal Answer</strong></summary>

The system can observe relevant conditions, select a lighting setting and record resident corrections.

A suitable learning mechanism may use repeated feedback to predict settings that better match residents' preferences.

</details>

---

### Question 11

How can caregiver demonstrations support assistive robot learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

A caregiver demonstrates a suitable task.

The system records relevant observations and corresponding actions.

A policy model can learn from these examples and subsequently be evaluated through controlled practice.

</details>

---

### Question 12

Does collecting information from a wearable device automatically involve reinforcement learning?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

A wearable device may simply collect or process sensor information using fixed rules or other methods.

Reinforcement learning requires an appropriate reward-based learning process.

</details>

---

### Question 13

Why must learning-based driving policies undergo safety validation?

<details>
<summary><strong>Reveal Answer</strong></summary>

Driving involves complex and potentially dangerous situations.

A learned policy may encounter conditions that were not represented in its training information.

Controlled evaluation, safety mechanisms and appropriate oversight are necessary before deployment.

</details>

---

### Question 14

Why is successful simulation performance insufficient to guarantee real-world performance?

<details>
<summary><strong>Reveal Answer</strong></summary>

A simulation may not reproduce every physical condition, sensor error, unexpected event or environmental change encountered in the real world.

A learned policy must therefore undergo additional controlled evaluation and validation.

</details>

---

### Question 15

What is one important difference between fixed-rule automation and learning-based behaviour?

<details>
<summary><strong>Reveal Answer</strong></summary>

Fixed-rule automation follows predefined instructions.

Learning-based behaviour uses a strategy developed or adjusted through learning from experience, rewards, feedback or demonstrations.

</details>

---

## 🛠️ Practical Learning Challenge 01

### Design an Intelligent Warehouse Robot

Imagine that you are developing a robot that must collect objects from a warehouse and transport them to a designated location.

The robot contains:

- Distance sensors.
- A camera.
- A processor.
- Local memory.
- A robotic gripper.
- Motor controllers.
- A learned navigation policy.

### Proposed System Architecture

```mermaid
flowchart TD
    A["Warehouse Environment"]
    B["Sensors and Camera"]
    C["Environmental Observations"]
    D["Navigation and Grasping Policy"]
    E["Robot Movement"]
    F["Object Handling"]
    G["Task Outcome"]

    A --> B --> C --> D

    D --> E
    D --> F

    E --> G
    F --> G

    G --> H["Rewards or Corrections"]
    H --> I["Learning Algorithm"]
    I --> D

    J["Expert Demonstrations"] -.-> D
    K["Safety Controls"] -.-> E
    K -.-> F

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

### Your Task

1. Identify the agent and environment.
2. Describe three possible observations.
3. Identify three possible robot actions.
4. Design a simple reward system.
5. Explain how reinforcement learning could improve navigation.
6. Explain how behavioral cloning could support object handling.
7. Identify two potential safety risks.
8. Suggest suitable performance evaluation criteria.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Requirement | Suggested Answer |
|---|---|
| Agent | Intelligent warehouse robot |
| Environment | Warehouse containing objects, paths and obstacles |
| Observations | Distance readings, object positions and robot location |
| Actions | Move, turn and grasp objects |
| Reward system | Positive reward for successful delivery; penalties for collisions and unnecessary movement |
| Reinforcement learning | Improve navigation using controlled experience and rewards |
| Behavioral cloning | Learn object-handling movements from expert demonstrations |
| Safety risks | Collision with people or dropping objects |
| Evaluation | Successful deliveries, collision frequency, task completion time and safety performance |

The system should first be evaluated under appropriate controlled conditions before operating around people or valuable equipment.

</details>

---

## 🏠 Practical Learning Challenge 02

### Design an Adaptive Smart Room

Imagine that your university wants to develop a smart study room that learns students' preferred lighting and temperature settings.

### Proposed System

```mermaid
flowchart TD
    A["Study Room"]
    B["Occupancy Sensor"]
    C["Light and Temperature Sensors"]
    D["Smart Room Controller"]

    A --> B
    A --> C

    B --> D
    C --> D

    D --> E["Learned Preference Model"]

    E --> F["Lighting Adjustment"]
    E --> G["Temperature Adjustment"]

    F --> H["Student Experience"]
    G --> H

    H --> I["Student Feedback"]
    I --> J["Learning Update"]
    J --> E

    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style I fill:#ea580c,color:#fff
    style J fill:#16a34a,color:#fff
```

### Your Task

- Identify the observations and available actions.
- Explain how students can provide feedback.
- Describe how the system could learn preferences.
- Explain why a fixed lighting schedule is not necessarily learning-based AI.
- Identify privacy concerns.
- Suggest appropriate manual controls.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Requirement | Suggested Answer |
|---|---|
| Observations | Occupancy, light level, temperature and relevant preference information |
| Actions | Adjust lighting brightness and temperature settings |
| Feedback | Students correct unwanted settings |
| Learning | Use suitable recorded corrections to improve future predictions |
| Fixed-rule distinction | A predefined schedule does not necessarily learn from experience |
| Privacy | Avoid unnecessary collection of personal information |
| Manual control | Allow students or authorised staff to override automated settings |

The system should balance comfort, energy efficiency, privacy and user control.

</details>

---

## 🔮 From Applications to Challenges and Limitations

This chapter has explored how behaviorist learning approaches may support practical intelligent systems.

However, learning-based systems also introduce important challenges.

For example:

- What happens when an agent learns an unintended strategy?
- Can exploration cause unsafe outcomes?
- What happens when the environment changes?
- Can expert demonstrations contain bias?
- How should personal information be protected?
- How can learned behaviour be evaluated before deployment?

These questions will be examined in Chapter 11.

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
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#16a34a,color:#fff
    style E fill:#ea580c,color:#fff
```

### Topics Introduced in Chapter 11

| Topic | Main Question |
|---|---|
| Reward design | Can an agent exploit a poorly designed reward? |
| Exploration risk | Can learning through trial and error create unsafe behaviour? |
| Generalisation | Can an agent handle unfamiliar situations? |
| Safety | How can unacceptable actions be prevented? |
| Data bias | How can biased training information affect behaviour? |
| Privacy | How should sensitive information be protected? |
| Human oversight | How can people monitor and intervene when necessary? |

> [!IMPORTANT]
> The value of a learning-based system depends not only on what it can learn, but also on whether its learned behaviour is safe, reliable and appropriate.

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

![Chapter](https://img.shields.io/badge/Chapter-10-blue)
![Topic](https://img.shields.io/badge/Behaviorist_AI-Applications-purple)

### Chapter 10 Complete

**OBSERVE → ACT → LEARN → ADAPT → APPLY**

*From theoretical intelligence to practical real-world solutions.*

---

**Previous:** Chapter 9 — Reinforcement Learning Algorithms

**Next:** Chapter 11 — Challenges and Limitations of Behaviorist AI

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

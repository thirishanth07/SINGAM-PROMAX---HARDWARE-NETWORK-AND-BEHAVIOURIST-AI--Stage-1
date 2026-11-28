
<div align="center">

# 💾 Chapter 5: Memory & Low-Power Hardware

## Memory Hierarchy, Network-on-Chip and Small AI Devices

![Chapter](https://img.shields.io/badge/Chapter-5-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Memory_and_Low_Power_Hardware-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**STORE → MOVE → REUSE → OPTIMISE**

*Intelligent computing is not only about calculating faster, but also about moving less data and consuming less energy.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Explain the memory hierarchy and SRAM versus DRAM.
- Connect data movement to energy and performance.
- Explain reuse, tiling, and communication inside a chip.
- Describe embedded systems and TinyML, then bridge to Chapter 7.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Memory Hierarchy"]
    B["SRAM versus DRAM"]
    C["Data Movement Bottlenecks"]
    D["Data Reuse"]
    E["Matrix Tiling"]
    F["Network-on-Chip"]
    G["Embedded Systems"]
    H["TinyML"]
    I["Low-Power Design"]
    J["Edge AI, Cloud AI and IoT"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#dc2626,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#0891b2,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
    style J fill:#16a34a,color:#fff
```

---

## 🏗️ The Memory Hierarchy

A **memory hierarchy** arranges storage levels with different speed, capacity and cost characteristics.

Computers use multiple levels of memory because no single memory technology provides maximum speed, maximum capacity and minimum cost simultaneously.

### Memory Hierarchy Levels

| Level | Function |
|---|---|
| **Registers** | Hold immediate processor values. |
| **Cache** | Keeps copies of useful data close to a processor. |
| **Main Memory** | Holds active programs and data. |
| **Storage** | Keeps files when power is off. |

### Memory Hierarchy Diagram

```mermaid
flowchart TD
    A["REGISTERS<br/>Immediate processor values"]
    B["CACHE<br/>Frequently accessed data"]
    C["MAIN MEMORY<br/>Active programs and data"]
    D["STORAGE<br/>Persistent files and programs"]

    A <--> B
    B <--> C
    C <--> D

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#16a34a,color:#fff
```

### Understanding the Trade-Off

```text
             REGISTERS
                ▲
              CACHE
                ▲
           MAIN MEMORY
                ▲
             STORAGE

Closer to processor:
• Generally faster
• Smaller capacity
• Higher cost per bit

Further from processor:
• Generally slower
• Larger capacity
• Lower cost per bit
```

### Memory Level Comparison

| Characteristic | Registers | Cache | Main Memory | Storage |
|---|---|---|---|---|
| Typical speed | Fastest | Very fast | Slower | Generally slowest |
| Typical capacity | Very small | Small | Larger | Very large |
| Typical location | Inside processor | On or near processor | System memory | Storage device |
| Main purpose | Immediate calculations | Frequently used information | Active applications | Long-term information |
| Common technology | Register circuits | SRAM | DRAM | Flash or magnetic storage |

*The comparison represents a typical computing system rather than every possible hardware architecture.*

---

### Example — Opening a Computer Program

Imagine opening an image-processing application.

```mermaid
flowchart LR
    A["Storage<br/>Saved Application"]
    B["RAM<br/>Active Application"]
    C["Cache<br/>Frequently Used Data"]
    D["Registers<br/>Current Values"]
    E["Processor<br/>Calculation"]

    A --> B --> C --> D --> E

    style A fill:#16a34a,color:#fff
    style B fill:#0891b2,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
```

1. The application is stored on persistent storage.
2. Required instructions and data are loaded into main memory.
3. Frequently accessed information may be copied into cache.
4. Immediate working values are placed into registers.
5. The processor performs calculations.

> [!IMPORTANT]
> Memory levels closer to the processor are generally smaller and faster. The hierarchy balances speed, capacity and cost.

---

## 🔬 SRAM vs DRAM

Two important types of memory used in modern computing systems are SRAM and DRAM.

Both are volatile memory technologies, meaning that stored information is lost when power is removed.

However, their internal structures and operating requirements differ.

### SRAM — Static Random-Access Memory

SRAM retains its stored bits without requiring periodic refresh, as long as power remains available.

Common applications include:

- Processor caches
- Local accelerator buffers
- High-speed temporary memory

### DRAM — Dynamic Random-Access Memory

DRAM commonly stores information using electrical charge in capacitors.

Because this charge gradually leaks away, the stored information requires periodic refresh.

Common applications include:

- Computer main memory
- Large working-memory systems
- Memory for computational workloads

### Conceptual Memory Cell Comparison

```mermaid
flowchart TD
    A["Random-Access Memory"]

    A --> B["SRAM"]
    A --> C["DRAM"]

    B --> D["Bistable Circuit"]
    D --> E["Retains Bit While Powered"]

    C --> F["Stored Electrical Charge"]
    F --> G["Requires Periodic Refresh"]

    E --> H["Cache and Local Buffers"]
    G --> I["Main Memory"]

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
    style I fill:#0891b2,color:#fff
```

### SRAM vs DRAM Comparison

| Feature | SRAM | DRAM |
|---|---|---|
| **Full name** | Static Random-Access Memory | Dynamic Random-Access Memory |
| **Definition** | Powered memory that retains bits without periodic refresh. | Memory whose stored charge needs periodic refresh. |
| **Common use** | Cache and local buffers. | Main memory. |
| **Typical speed** | Faster. | Slower. |
| **Density** | Less dense. | More dense. |
| **Cost per bit** | Higher. | Lower. |
| **Refresh requirement** | No periodic refresh while powered. | Periodic refresh required. |
| **Volatility** | Volatile. | Volatile. |

### Why Computers Use Both

```mermaid
flowchart LR
    A["Processor"]
    B["SRAM Cache"]
    C["DRAM Main Memory"]

    A <--> B
    B <--> C

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
```

SRAM provides fast access to frequently required information, while DRAM provides larger working-memory capacity at a lower cost per bit.

> [!TIP]
> Remember: SRAM does not require periodic refresh, while DRAM does. However, both require power to retain their contents.

---

## 🚧 Data Movement Can Be the Bottleneck

A fast processor does not guarantee a fast computer system.

Computational units must continuously receive the information required for their calculations.

If memory cannot deliver data quickly enough, processing units may remain idle while waiting for information.

### Memory Bandwidth and Memory Latency

| Concept | Definition |
|---|---|
| **Memory bandwidth** | The amount of data a memory connection can transfer per unit of time. |
| **Memory latency** | The delay before requested data becomes available. |

### Understanding Bandwidth and Latency

Imagine transporting water through a pipe.

- **Bandwidth:** How much water can flow through the pipe each second.
- **Latency:** How long it takes for water to reach the destination after a request.

The same distinction applies to computer memory.

```mermaid
flowchart LR
    A["Memory"]
    B["Data Transfer Connection"]
    C["Processor"]

    A -->|"Data"| B
    B -->|"Data"| C

    D["Bandwidth<br/>Amount transferred per second"] -.-> B
    E["Latency<br/>Time before data becomes available"] -.-> B

    style A fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
```

### Memory Bottleneck Diagram

```mermaid
flowchart LR
    A["Memory"]
    B["Limited Bandwidth"]
    C["Fast Processor"]
    D["Idle Computational Units"]

    A --> B --> C --> D

    style B fill:#dc2626,color:#fff
    style D fill:#ea580c,color:#fff
```

A processor may be capable of performing many calculations per second, but insufficient memory bandwidth can prevent it from reaching its maximum performance.

This is an example of a **memory bottleneck**.

---

### Worked Example — Memory Transfer Time

Suppose an AI accelerator needs to transfer 4 GB of data.

The available memory bandwidth is 2 GB/s.

The ideal transfer time is:

$$
\text{Transfer Time}
=
\frac{\text{Data Size}}{\text{Bandwidth}}
$$

$$
\frac{4}{2}=2\text{ seconds}
$$

If memory bandwidth increases to 4 GB/s:

$$
\frac{4}{4}=1\text{ second}
$$

| Memory Bandwidth | Data Size | Ideal Transfer Time |
|---:|---:|---:|
| 2 GB/s | 4 GB | 2 seconds |
| 4 GB/s | 4 GB | 1 second |
| 8 GB/s | 4 GB | 0.5 seconds |

Actual transfer times may also include memory latency, communication overhead and other limitations.

---

### Energy Cost of Data Movement

Moving information between hardware components consumes energy.

In many computing systems, accessing distant memory can consume more energy than performing a simple arithmetic operation.

```mermaid
flowchart TD
    A["AI Computation"]

    A --> B["Arithmetic Operations"]
    A --> C["Data Movement"]

    C --> D["Register Access"]
    C --> E["Local Memory Access"]
    C --> F["Distant Memory Access"]

    D --> G["Generally Lower Transfer Cost"]
    E --> H["Intermediate Transfer Cost"]
    F --> I["Generally Higher Transfer Cost"]

    style G fill:#16a34a,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#dc2626,color:#fff
```

*The relative energy costs depend on the hardware technology and memory architecture.*

### Why This Matters for AI

AI workloads frequently access:

- Model weights
- Input data
- Intermediate calculations
- Activation values
- Output results

Repeatedly transferring these values can limit performance and increase power consumption.

> [!IMPORTANT]
> Efficient AI hardware must optimise both arithmetic operations and the movement of information.

---

## ♻️ Data Reuse: Keep Useful Values Close

A **buffer** is temporary storage used while data is processed or transferred.

**Data reuse** means keeping a value nearby for several calculations before replacing it.

Instead of repeatedly fetching the same information from distant memory, hardware can store it locally and reuse it.

### Without Data Reuse

```mermaid
flowchart TD
    M["Distant Memory"]

    M -->|"Read Weight"| A["Calculation 1"]
    M -->|"Read Same Weight"| B["Calculation 2"]
    M -->|"Read Same Weight"| C["Calculation 3"]
    M -->|"Read Same Weight"| D["Calculation 4"]

    style M fill:#dc2626,color:#fff
```

Each calculation requires another transfer of the same value.

### With Data Reuse

```mermaid
flowchart TD
    M["Distant Memory"]
    L["Local Buffer"]

    M -->|"Load Weight Once"| L

    L --> A["Calculation 1"]
    L --> B["Calculation 2"]
    L --> C["Calculation 3"]
    L --> D["Calculation 4"]

    style M fill:#2563eb,color:#fff
    style L fill:#16a34a,color:#fff
```

The value is loaded into local memory once and reused for several calculations.

---

### Worked Example — Reusing a Learned Weight

A learned weight is required for 16 different inputs.

Without local reuse, the same weight may need to be fetched from distant memory 16 times.

With ideal local reuse, it can be loaded once and used repeatedly.

| Approach | Distant Memory Reads |
|---|---:|
| Without reuse | 16 |
| With reuse | 1 |
| **Reads avoided** | **15** |

### Reduction in Distant Memory Reads

$$
\frac{16-1}{16}\times100
=
93.75\%
$$

Under these assumptions, the number of distant-memory reads for that weight is reduced by 93.75%.

```mermaid
flowchart LR
    A["Load Model Weight"]
    B["Store in Local Buffer"]
    C["Reuse Across 16 Inputs"]
    D["Complete Calculations"]

    A --> B --> C --> D

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#16a34a,color:#fff
```

This reduction does not necessarily represent an equivalent reduction in total system energy consumption or runtime.

### Benefits of Data Reuse

| Benefit | Explanation |
|---|---|
| Reduced memory traffic | Fewer repeated transfers from distant memory. |
| Improved efficiency | Less time may be spent retrieving repeated values. |
| Reduced energy consumption | Avoids some energy-intensive data transfers. |
| Improved hardware utilisation | Computational units may spend less time waiting for information. |

> [!TIP]
> The best memory transfer is often the one that does not need to happen again.

---

## 🧩 Tiling

**Tiling** is a computational technique that divides large calculations into smaller blocks.

For matrix multiplication, small blocks of matrix values are loaded into local memory and reused for several multiply-accumulate operations.

Intermediate results can be retained or saved before processing the next blocks.

### Why Tiling Is Necessary

Large matrices may not fit completely inside an accelerator's local memory.

Instead of transferring the entire matrix at once, the computation can be divided into smaller sections called **tiles**.

### Conceptual Matrix Tiling

Consider a 4 × 4 matrix divided into four 2 × 2 tiles.

```text
        COLUMN BLOCK 1    COLUMN BLOCK 2

        ┌───────┬───────┐
        │ A  A  │ B  B  │
ROW 1   │ A  A  │ B  B  │
        ├───────┼───────┤
        │ C  C  │ D  D  │
ROW 2   │ C  C  │ D  D  │
        └───────┴───────┘

        A, B, C, D = Individual tiles
```

Each tile can be transferred into local memory when needed.

### Tiled Computation Workflow

```mermaid
flowchart TD
    A["Large Input Matrices"]
    B["Divide Matrices into Tiles"]
    C["Load Required Tiles"]
    D["Store Tiles in Local Memory"]
    E["Perform MAC Operations"]
    F["Accumulate Partial Results"]
    G{"More Tiles Required?"}
    H["Save Completed Output"]

    A --> B --> C --> D --> E --> F --> G

    G -->|Yes| C
    G -->|No| H

    style B fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### What Is a Partial Result?

A **partial result** is an unfinished output total.

When a large calculation is divided into smaller parts, the results from each part must be combined.

### Worked Example — Partial Accumulation

Consider the following row-column multiplication:

$$
(1\times5)+(2\times6)+(3\times7)+(4\times8)
$$

Instead of processing all values together, divide the calculation into two parts.

**Part 1:**

$$
(1\times5)+(2\times6)=17
$$

**Part 2:**

$$
(3\times7)+(4\times8)=53
$$

**Final result:**

$$
17+53=70
$$

### Partial Result Flow

```mermaid
flowchart TD
    A["Input Block 1"]
    B["Input Block 2"]

    A --> C["MAC Operations"]
    B --> D["MAC Operations"]

    C --> E["Partial Result = 17"]
    D --> F["Partial Result = 53"]

    E --> G["Combine Partial Results"]
    F --> G

    G --> H["Final Result = 70"]

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

This simplified example illustrates the principle of dividing a computation into smaller parts and accumulating the results.

---

### Choosing an Appropriate Tile Size

Tile size must fit the available local memory together with:

- Input values
- Model weights
- Intermediate calculations
- Partial output values
- Additional working storage

| Tile Size | Possible Advantage | Possible Limitation |
|---|---|---|
| Small tiles | Easier to fit in local memory | May require additional transfers and coordination |
| Large tiles | May enable greater data reuse | May exceed available local memory |
| Suitable tiles | Balance memory usage and reuse | Depends on the workload and architecture |

> [!IMPORTANT]
> A larger tile is not always better. The appropriate tile size depends on available local memory, workload shape and the computational architecture.

---

## 🌐 Network-on-Chip: Communication Inside

**NoC** means **Network-on-Chip**.

A Network-on-Chip is a communication network connecting components within one chip.

Modern chips may contain multiple processor cores, memory controllers and AI accelerators that need to exchange information.

A NoC provides a structured mechanism for this communication.

### Main NoC Components

| Component | Definition |
|---|---|
| **Link** | Carries data between connected components. |
| **Router** | Forwards data towards its destination. |
| **Packet** | A unit of transferred data containing routing information. |
| **Core** | A processing engine that performs computational tasks. |
| **Memory Controller** | Coordinates access to memory. |
| **Accelerator** | Executes supported specialised computational operations. |

Some NoCs use packets to connect cores, memory controllers and accelerators.

---

### Simplified Network-on-Chip Architecture

```mermaid
flowchart TD
    subgraph CHIP["SYSTEM ON CHIP"]
        C1["CPU Core 1"]
        C2["CPU Core 2"]
        NPU["AI Accelerator"]
        MEM["Memory Controller"]

        R1["Router 1"] <--> R2["Router 2"]
        R3["Router 3"] <--> R4["Router 4"]

        R1 <--> R3
        R2 <--> R4

        C1 <--> R1
        C2 <--> R2
        NPU <--> R3
        MEM <--> R4
    end

    style C1 fill:#2563eb,color:#fff
    style C2 fill:#2563eb,color:#fff
    style NPU fill:#9333ea,color:#fff
    style MEM fill:#16a34a,color:#fff

    style R1 fill:#ea580c,color:#fff
    style R2 fill:#ea580c,color:#fff
    style R3 fill:#ea580c,color:#fff
    style R4 fill:#ea580c,color:#fff
```

*Conceptual mesh-based NoC architecture. Actual Network-on-Chip designs may use different topologies.*

### How a Packet Travels

Suppose CPU Core 1 needs information from the memory controller.

```mermaid
flowchart LR
    A["CPU Core 1"]
    B["Router 1"]
    C["Router 2"]
    D["Router 4"]
    E["Memory Controller"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#ea580c,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

The request may pass through several routers before reaching the memory controller.

The requested information can then be returned through the on-chip network.

---

### Conceptual Packet Structure

```text
┌──────────────────────────────────────┐
│              DATA PACKET             │
├──────────────┬───────────────────────┤
│ Header       │ Payload               │
│ Routing Info │ Transferred Data      │
└──────────────┴───────────────────────┘
```

| Packet Component | Purpose |
|---|---|
| Header | May contain destination and routing information. |
| Payload | Contains the information being transferred. |

Exact packet structures depend on the NoC implementation.

---

### Shared Bus vs Network-on-Chip

```mermaid
flowchart TD
    subgraph BUS["SHARED BUS"]
        A["CPU"]
        B["Memory"]
        C["Accelerator"]
        D["Shared Communication Bus"]

        A <--> D
        B <--> D
        C <--> D
    end

    subgraph NOC["NETWORK-ON-CHIP"]
        E["CPU"]
        F["Router 1"]
        G["Router 2"]
        H["Memory"]
        I["Accelerator"]

        E <--> F
        F <--> G
        G <--> H
        F <--> I
    end
```

| Characteristic | Shared Bus | Network-on-Chip |
|---|---|---|
| Communication structure | Shared connection | Network of interconnected components |
| Scalability | May become limited as components increase | Can support more complex communication structures |
| Concurrent transfers | Depends on bus architecture | Independent paths may support concurrent communication |
| Design complexity | Often simpler for smaller systems | May require more complex routing and control |
| Main consideration | Shared communication capacity | Routing, latency, congestion and energy |

### Why NoCs Matter for AI

AI hardware may contain many computational units that require continuous access to data.

An efficient NoC can help coordinate:

- Communication between processor cores.
- Access to memory controllers.
- Transfers between accelerators.
- Movement of intermediate computational results.

> [!NOTE]
> A Network-on-Chip connects components inside a chip. It is different from an external computer network such as Wi-Fi or the Internet.

---

## 🔧 Embedded Systems and Microcontrollers

An **embedded system** is a computer built into a larger product for a specific purpose.

Unlike a general-purpose desktop computer, an embedded system is designed to support particular product functions.

Examples include:

- Industrial monitoring systems
- Washing machines
- Smart thermostats
- Wearable devices
- Automotive control systems
- Smart sensors

### Embedded System Architecture

```mermaid
flowchart LR
    A["Sensor Input"]
    B["Embedded Processor"]
    C["Control Decision"]
    D["Output or Actuator"]

    A --> B --> C --> D

    E["Memory"] <--> B
    F["Power Supply"] -.-> B

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style D fill:#16a34a,color:#fff
```

---

### What Is a Microcontroller?

A **microcontroller** is a small chip integrating a CPU, memory and input/output interfaces for controlling a device.

Microcontrollers are widely used in embedded systems because they can combine several essential computing functions into one compact device.

### Simplified Microcontroller Architecture

```mermaid
flowchart TD
    subgraph MCU["MICROCONTROLLER"]
        CPU["CPU"]
        RAM["Working Memory"]
        FLASH["Program Memory"]
        IO["Input/Output Interfaces"]
        T["Timers"]
        COM["Communication Interfaces"]

        CPU <--> RAM
        CPU <--> FLASH
        CPU <--> IO
        CPU <--> T
        CPU <--> COM
    end

    S["External Sensors"] --> IO
    IO --> A["Actuators or Outputs"]
    COM <--> N["Other Devices"]

    style CPU fill:#9333ea,color:#fff
    style RAM fill:#2563eb,color:#fff
    style FLASH fill:#2563eb,color:#fff
    style IO fill:#ea580c,color:#fff
```

### Main Components

| Component | Function |
|---|---|
| CPU | Executes program instructions. |
| RAM | Stores temporary working values. |
| Program memory | Stores instructions and other persistent information. |
| Input/output interfaces | Connect to sensors, buttons and output devices. |
| Timers | Support timing-related operations. |
| Communication interfaces | Exchange information with other components. |

---

### Sensors

A **sensor** measures a physical quantity.

Sensors allow embedded systems to obtain information about their environment.

| Sensor | Measured Quantity | Example Application |
|---|---|---|
| Temperature sensor | Temperature | Machine monitoring |
| Vibration sensor | Mechanical vibration | Equipment fault detection |
| Light sensor | Light intensity | Automatic lighting |
| Pressure sensor | Pressure | Industrial monitoring |
| Accelerometer | Acceleration | Motion detection |
| Distance sensor | Distance | Obstacle detection |

### Example — Industrial Machine Monitoring

A vibration sensor supplies measurements to a machine-monitoring device.

```mermaid
flowchart LR
    A["Industrial Machine"]
    B["Vibration Sensor"]
    C["Microcontroller"]
    D["Analyse Measurements"]
    E["Monitoring Result"]

    A --> B --> C --> D --> E

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

The embedded system can analyse the sensor measurements and produce information about the machine's operating condition.

---

### Microcontroller vs General-Purpose Computer

| Characteristic | Microcontroller | General-Purpose Computer |
|---|---|---|
| Primary purpose | Device-specific control | Wide range of applications |
| Processing resources | Typically limited | Typically greater |
| Memory capacity | Usually smaller | Usually larger |
| Power consumption | Often designed for low power | Generally higher for comparable device classes |
| Physical size | Compact | Usually larger system |
| Common applications | Sensors, controllers and embedded devices | Desktop computing, development and larger workloads |

> [!TIP]
> A microcontroller is particularly useful when a product needs a compact computer to perform a defined set of tasks.

---

## 🧠 TinyML: Small Models, Small Devices

**TinyML** means **Tiny Machine Learning**.

TinyML involves running machine-learning workloads, commonly inference, on highly resource-constrained devices.

These devices may have limited:

- Processing performance
- Memory capacity
- Storage capacity
- Battery power
- Communication resources

Despite these constraints, appropriately designed machine-learning models can support useful local intelligence.

### Training vs TinyML Inference

```mermaid
flowchart TD
    subgraph TRAIN["MORE CAPABLE COMPUTING SYSTEM"]
        A["Collect Training Data"]
        B["Train Machine Learning Model"]
        C["Evaluate Model"]
        D["Optimise Model"]

        A --> B --> C --> D
    end

    D --> E["Deploy Trained Model"]

    subgraph DEVICE["RESOURCE-CONSTRAINED DEVICE"]
        F["Sensor Input"]
        G["TinyML Inference"]
        H["Prediction or Decision"]

        F --> G --> H
    end

    E --> G

    style B fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

**Inference** uses a trained model to produce an output from new data.

Training usually happens on a more capable computing system, while the trained model is deployed to a smaller device.

---

### Example — TinyML Machine Fault Detection

Imagine an industrial machine equipped with a vibration sensor.

A small machine-learning model can analyse short vibration samples and identify patterns associated with potential equipment faults.

### System Workflow

```mermaid
flowchart TD
    A["Machine Operating"]
    B["Vibration Sensor"]
    C["Collect Short Samples"]
    D["Prepare Input Data"]
    E["Microcontroller"]
    F["TinyML Model Inference"]
    G{"Possible Fault Detected?"}

    A --> B --> C --> D --> E --> F --> G

    G -->|No| H["Continue Monitoring"]
    G -->|Yes| I["Generate Warning"]

    H --> B

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
    style I fill:#dc2626,color:#fff
```

### Step-by-Step Explanation

| Step | Process |
|:---:|---|
| 1 | A vibration sensor collects measurements from the machine. |
| 2 | Short samples are prepared for the machine-learning model. |
| 3 | The microcontroller executes the trained model. |
| 4 | The model produces an output indicating the recognised condition. |
| 5 | The system flags a possible fault when appropriate. |
| 6 | Monitoring continues according to the device's operating requirements. |

### Advantages of Local TinyML Inference

| Advantage | Explanation |
|---|---|
| Reduced communication | Raw sensor data may not need to be sent continuously to a server. |
| Potentially lower latency | Predictions can be generated near the sensor. |
| Offline operation | Suitable models may run without an Internet connection. |
| Potential energy efficiency | Small models can operate within constrained power budgets. |
| Privacy benefits | Some information can remain on the local device. |

### Limitations of TinyML

- Limited memory and processing capacity.
- Restricted model size.
- Possible accuracy reductions after optimisation.
- Hardware and software compatibility requirements.
- Challenges when environmental conditions change.
- Battery life and response-time trade-offs.

> [!IMPORTANT]
> TinyML does not mean running every AI model on a small device. The model must fit the device's memory, computation and energy constraints.

---

## 🔋 Low-Power Design Techniques

Low-power hardware design aims to perform useful computational tasks while minimising unnecessary energy consumption.

This is particularly important for:

- Battery-powered devices
- Wireless sensors
- Wearable technology
- Embedded systems
- Industrial monitoring devices
- Resource-constrained AI applications

### Main Low-Power Techniques

| Technique | Definition |
|---|---|
| **Quantisation** | Represents values using a lower-precision numeric format; it can reduce storage and arithmetic cost on supported hardware. |
| **Duty cycling** | Keeps a component active only when needed and idle or asleep at other times. |

---

## 🔢 Quantisation

**Quantisation** reduces the numerical precision used to represent values.

Machine-learning models may use high-precision numerical formats, but resource-constrained devices often benefit from smaller representations.

### Conceptual Quantisation Process

```mermaid
flowchart LR
    A["Original Model"]
    B["Higher-Precision Values"]
    C["Quantisation"]
    D["Lower-Precision Values"]
    E["Optimised Model"]

    A --> B --> C --> D --> E

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Worked Example — Model Weight Storage

Assume an AI model contains 1,000 weights.

Compare their storage requirements using 32-bit and 8-bit representations.

#### 32-Bit Representation

$$
1000\times32=32000\text{ bits}
$$

$$
32000\div8=4000\text{ bytes}
$$

#### 8-Bit Representation

$$
1000\times8=8000\text{ bits}
$$

$$
8000\div8=1000\text{ bytes}
$$

### Storage Comparison

| Numeric Representation | Bytes per Weight | Total Storage |
|---|---:|---:|
| 32-bit | 4 | 4,000 bytes |
| 16-bit | 2 | 2,000 bytes |
| 8-bit | 1 | 1,000 bytes |

```text
32-bit  ████████████████████  4,000 bytes

16-bit  ██████████            2,000 bytes

 8-bit  █████                 1,000 bytes
```

### Storage Reduction

$$
\frac{4000-1000}{4000}\times100
=
75\%
$$

The 8-bit representation requires 75% less storage for these weights, before additional model metadata or quantisation overhead.

---

### Advantages and Trade-Offs

| Potential Benefit | Important Consideration |
|---|---|
| Reduced weight storage | Additional quantisation parameters may be required. |
| Reduced memory traffic | Depends on implementation and supported operations. |
| Faster computation | Requires appropriate lower-precision hardware support. |
| Lower energy consumption | Actual savings must be measured. |
| Smaller model representation | Reduced precision may affect accuracy. |

### Quantisation Evaluation Workflow

```mermaid
flowchart TD
    A["Original Trained Model"]
    B["Apply Quantisation"]
    C["Evaluate Model Accuracy"]
    D["Measure Memory Requirements"]
    E["Measure Runtime and Energy"]
    F{"Meets Requirements?"}

    A --> B --> C --> D --> E --> F

    F -->|Yes| G["Deploy Optimised Model"]
    F -->|No| H["Adjust Optimisation Strategy"]

    H --> B

    style G fill:#16a34a,color:#fff
    style H fill:#ea580c,color:#fff
```

> [!IMPORTANT]
> Quantisation is a trade-off between numerical precision and resource efficiency. Accuracy should be evaluated before deploying an optimised model.

---

## 🌙 Duty Cycling

**Duty cycling** keeps a component active only when required and idle or asleep at other times.

Instead of operating continuously, a device may periodically wake up, perform a task and return to a low-power state.

### Duty Cycling Workflow

```mermaid
flowchart LR
    A["Sleep Mode"]
    B["Wake Up"]
    C["Collect Sensor Data"]
    D["Process Information"]
    E["Return to Sleep"]

    A --> B --> C --> D --> E
    E --> A

    style A fill:#64748b,color:#fff
    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Continuous Operation vs Duty Cycling

```text
CONTINUOUS OPERATION

ACTIVE  ██████████████████████████████
TIME    ─────────────────────────────►


DUTY-CYCLED OPERATION

ACTIVE  ███       ███       ███
SLEEP      ░░░░░░░   ░░░░░░░   ░░░░
TIME    ─────────────────────────────►
```

### Worked Example — Duty Cycle Percentage

A wireless sensor operates for 2 seconds and sleeps for 8 seconds.

The complete operating cycle is 10 seconds.

$$
\text{Duty Cycle}
=
\frac{\text{Active Time}}{\text{Total Cycle Time}}
\times100
$$

$$
\frac{2}{10}\times100=20\%
$$

Therefore:

| Operating State | Duration | Percentage |
|---|---:|---:|
| Active | 2 seconds | 20% |
| Sleep | 8 seconds | 80% |
| **Total** | **10 seconds** | **100%** |

---

### Worked Example — Average Power Consumption

Assume an illustrative embedded device consumes:

| Operating State | Power Consumption |
|---|---:|
| Active | 100 mW |
| Sleep | 1 mW |

With a 20% active duty cycle:

$$
P_{\text{average}}
=
(0.2\times100)+(0.8\times1)
$$

$$
P_{\text{average}}=20.8\text{ mW}
$$

Compared with continuous operation at 100 mW:

$$
\frac{100-20.8}{100}\times100
=
79.2\%
$$

Under these simplified assumptions, average power consumption is reduced by 79.2%.

This calculation excludes wake-up overhead, transition energy and other device-specific factors.

### Duty Cycling Trade-Offs

| Advantage | Limitation |
|---|---|
| Reduces unnecessary active operation | Sleeping may delay responses. |
| Can extend battery life | Events may be missed between sampling periods. |
| Reduces average power consumption | Wake-up transitions may consume additional energy. |
| Suitable for periodic monitoring | May be unsuitable for applications requiring continuous observation. |

> [!WARNING]
> A device that sleeps for too long may respond slowly or miss important events. Low-power design must consider both energy efficiency and application requirements.

---

## ⚙️ Combining Low-Power Design Techniques

An efficient embedded AI system may combine multiple optimisation techniques.

```mermaid
flowchart TD
    A["Low-Power AI System"]

    A --> B["Efficient Model"]
    A --> C["Quantisation"]
    A --> D["Data Reuse"]
    A --> E["Duty Cycling"]
    A --> F["Local Inference"]

    B --> G["Reduced Computational Requirements"]
    C --> H["Reduced Storage Requirements"]
    D --> I["Reduced Memory Transfers"]
    E --> J["Reduced Active Operating Time"]
    F --> K["Reduced Communication Requirements"]

    G --> L["Efficient Embedded AI"]
    H --> L
    I --> L
    J --> L
    K --> L

    style A fill:#9333ea,color:#fff
    style L fill:#16a34a,color:#fff
```

### Optimisation Comparison

| Technique | Primary Objective | Main Trade-Off |
|---|---|---|
| Efficient models | Reduce computation | Model capability |
| Quantisation | Reduce numerical precision and storage | Potential accuracy changes |
| Data reuse | Reduce repeated transfers | Local memory requirements |
| Tiling | Fit computations into local storage | Transfer and coordination overhead |
| Duty cycling | Reduce active operating time | Response delay |
| TinyML | Enable inference on small devices | Resource limitations |
| Local inference | Reduce dependence on remote processing | Limited local computational capacity |

> [!NOTE]
> Low-power design combines efficient models, data reuse and careful measurement. Optimisation decisions should be evaluated using actual workload requirements.

---

## 🌍 From Inside the Chip to Chapter 7

So far, this chapter has examined communication within computing hardware.

Intelligent systems can also communicate with external devices, local networks and remote computing services.

### Network-on-Chip

A Network-on-Chip connects components within one chip.

### Edge AI

**Edge AI** processes information near where it is collected.

For example, a smart camera may analyse images locally rather than continuously transmitting all images to a remote server.

### Cloud AI

**Cloud AI** uses remote computing services to perform AI-related tasks.

Cloud systems may provide access to greater computational resources and larger memory capacities.

### Internet of Things

**IoT** means **Internet of Things**.

It refers to physical devices connected to exchange data through networks.

---

### From Chip-Level to System-Level Communication

```mermaid
flowchart TD
    subgraph CHIP["LEVEL 1 — INSIDE THE CHIP"]
        A["CPU"]
        B["Network-on-Chip"]
        C["Memory"]
        D["AI Accelerator"]

        A <--> B
        B <--> C
        B <--> D
    end

    subgraph EDGE["LEVEL 2 — EDGE DEVICE"]
        E["Sensor"]
        F["Embedded AI Device"]
        G["Local Inference"]

        E --> F --> G
    end

    subgraph NETWORK["LEVEL 3 — CONNECTED SYSTEMS"]
        H["Local Network"]
        I["Internet"]
        J["Cloud Computing Services"]

        H <--> I
        I <--> J
    end

    D -.-> F
    G <--> H

    style B fill:#9333ea,color:#fff
    style G fill:#2563eb,color:#fff
    style J fill:#16a34a,color:#fff
```

### Comparison of Computing and Communication Concepts

| Concept | Main Scope | Purpose |
|---|---|---|
| Network-on-Chip | Inside a chip | Communication between internal components |
| Embedded system | Inside a product | Device-specific computation and control |
| TinyML | Resource-constrained devices | Small machine-learning workloads |
| Edge AI | Near the data source | Local or nearby intelligent computation |
| Cloud AI | Remote computing infrastructure | AI computation using remote resources |
| IoT | Connected physical devices | Information exchange through networks |

---

### Edge AI vs Cloud AI

| Characteristic | Edge AI | Cloud AI |
|---|---|---|
| Processing location | Near the data source | Remote computing services |
| Communication requirement | Some workloads can operate locally | Usually requires network connectivity |
| Latency | Can avoid network round-trip delay | Includes communication delay |
| Computational resources | Depends on local hardware | Can provide larger computing resources |
| Data privacy | Some data can remain local | Requires appropriate remote data protection |
| Energy considerations | Local computation consumes device energy | Communication and remote computation consume energy |

### Example — Smart Industrial Monitoring

```mermaid
flowchart TD
    A["Industrial Machine"]
    B["Vibration Sensor"]
    C["Edge AI Device"]
    D["Local Fault Detection"]

    A --> B --> C --> D

    D --> E["Local Warning"]
    D --> F["Selected Monitoring Data"]

    F --> G["Network Connection"]
    G --> H["Cloud Server"]
    H --> I["Historical Analysis and Monitoring"]

    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

In this illustrative system, local inference provides immediate monitoring while selected information can be exchanged with remote computing services.

> [!NOTE]
> Chapter 7 explains how devices connect and share work beyond the chip, according to the chapter sequence referenced in the original content.

---

## 🔗 Connecting Everything Together

Efficient artificial intelligence requires more than powerful arithmetic hardware.

Memory organisation, communication, energy consumption and software must work together.

### Complete Embedded AI Architecture

```mermaid
flowchart TD
    A["Physical Environment"]
    B["Sensor"]

    A --> B

    subgraph SYSTEM["LOW-POWER INTELLIGENT DEVICE"]
        C["Microcontroller"]
        D["Memory Hierarchy"]
        E["Local Buffers"]
        F["AI Computation"]
        G["TinyML Inference"]

        C <--> D
        D <--> E
        E --> F
        F --> G
    end

    B --> C
    G --> H["Prediction or Decision"]
    H --> I["Output or Warning"]

    J["Quantisation"] -.-> G
    K["Data Reuse"] -.-> E
    L["Duty Cycling"] -.-> C

    H <--> M["Optional Network Connection"]

    style C fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#9333ea,color:#fff
    style I fill:#16a34a,color:#fff
    style J fill:#ea580c,color:#fff
    style K fill:#ea580c,color:#fff
    style L fill:#ea580c,color:#fff
```

### Relationships Between Key Concepts

| Concept | Contribution to Efficient AI |
|---|---|
| Memory hierarchy | Balances speed, capacity and cost. |
| SRAM | Provides fast local memory. |
| DRAM | Provides larger working-memory capacity. |
| Memory bandwidth | Determines data transfer capacity. |
| Memory latency | Determines delay before data availability. |
| Data reuse | Reduces repeated distant-memory transfers. |
| Tiling | Divides computations into manageable blocks. |
| Network-on-Chip | Coordinates internal component communication. |
| Microcontroller | Provides compact embedded computing. |
| TinyML | Enables machine learning on constrained devices. |
| Quantisation | Reduces numerical precision and potential resource usage. |
| Duty cycling | Reduces unnecessary active operation. |
| Edge AI | Processes information near the source. |
| Cloud AI | Provides remote computational capabilities. |

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Memory Hierarchy | Organisation of storage levels with different speed, capacity and cost characteristics. |
| Register | Fast processor storage for immediate working values. |
| Cache | Small, fast memory containing frequently accessed information. |
| Main Memory | Working storage for active programs and data. |
| Storage | Persistent memory used to retain information. |
| SRAM | Static Random-Access Memory. |
| DRAM | Dynamic Random-Access Memory. |
| Volatile Memory | Memory that loses stored information without power. |
| Memory Bandwidth | Amount of data transferred per unit of time. |
| Memory Latency | Delay before requested information becomes available. |
| Buffer | Temporary storage used during processing or transfers. |
| Data Reuse | Using the same locally available information for multiple calculations. |
| Tiling | Dividing a large computation into smaller blocks. |
| Partial Result | An unfinished computational output. |
| NoC | Network-on-Chip. |
| Link | A connection carrying information between components. |
| Router | A component that forwards information towards its destination. |
| Packet | A unit of transferred information. |
| Embedded System | A computer integrated into a product for a specific purpose. |
| Microcontroller | A compact chip integrating processing, memory and input/output functions. |
| Sensor | A device that measures a physical quantity. |
| TinyML | Machine learning on highly resource-constrained devices. |
| Inference | Using a trained model to generate an output from new information. |
| Quantisation | Representing numerical values using reduced precision. |
| Duty Cycling | Alternating between active and inactive operating states. |
| Edge AI | AI processing near the data source. |
| Cloud AI | AI processing using remote computing services. |
| IoT | Internet of Things. |

---

## 📝 Chapter Recap

- Memory levels balance speed, capacity and cost.
- SRAM and DRAM serve different roles; both need power to retain data.
- Reuse and tiling can reduce costly data transfers.
- NoCs connect chip components; embedded systems and TinyML bring AI into small devices.

### Additional Key Takeaways

- Faster computational units may remain idle when memory cannot provide information quickly enough.
- Memory bandwidth and memory latency describe different aspects of memory performance.
- Data movement can consume significant energy.
- Local buffers allow information to be reused.
- Matrix tiling helps computations fit within available local memory.
- Network-on-Chip architectures support communication within a chip.
- Microcontrollers integrate computing resources into compact devices.
- TinyML enables suitable models to run on constrained hardware.
- Quantisation may reduce storage requirements but can affect accuracy.
- Duty cycling may reduce power consumption but can delay responses.
- Edge AI and Cloud AI offer different approaches to processing and communication.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 5))
        Memory Hierarchy
            Registers
            Cache
            Main Memory
            Storage
        Memory Technologies
            SRAM
            DRAM
            Volatility
            Refresh
        Data Movement
            Bandwidth
            Latency
            Energy Cost
            Bottlenecks
        Optimisation
            Data Reuse
            Local Buffers
            Tiling
            Partial Results
        Network-on-Chip
            Routers
            Links
            Packets
            Internal Communication
        Embedded Systems
            Microcontrollers
            Sensors
            Device Control
        TinyML
            Small Models
            Local Inference
            Resource Constraints
        Low-Power Design
            Quantisation
            Duty Cycling
            Energy Efficiency
        Connected Intelligence
            Edge AI
            Cloud AI
            IoT
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

Arrange the following memory levels from generally fastest to slowest:

- Storage
- Main memory
- Registers
- Cache

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Registers
2. Cache
3. Main memory
4. Storage

Memory closer to the processor is generally smaller and faster.

</details>

---

### Question 2

What is the main difference between SRAM and DRAM?

<details>
<summary><strong>Reveal Answer</strong></summary>

SRAM retains its stored information without periodic refresh while power is available.

DRAM requires periodic refresh because its stored electrical charge gradually leaks away.

Both are volatile memory technologies.

</details>

---

### Question 3

What is the difference between memory bandwidth and memory latency?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Memory bandwidth:** The amount of information that can be transferred per unit of time.

**Memory latency:** The delay before requested information becomes available.

A memory system may provide high bandwidth while still having significant latency.

</details>

---

### Question 4

An accelerator needs to transfer 12 GB of data using a memory connection with a bandwidth of 4 GB/s.

Calculate the ideal transfer time.

<details>
<summary><strong>Reveal Answer</strong></summary>

Transfer time:

12 ÷ 4 = **3 seconds**

This calculation assumes the stated bandwidth is fully available and excludes additional overhead.

</details>

---

### Question 5

A learned weight is required for 16 calculations.

If the value is loaded once into local memory and reused, how many distant-memory reads are avoided?

<details>
<summary><strong>Reveal Answer</strong></summary>

Original reads = 16

Reads with reuse = 1

Reads avoided:

16 - 1 = **15**

The reduction for this weight is 93.75%.

</details>

---

### Question 6

Why is tiling useful for matrix multiplication?

<details>
<summary><strong>Reveal Answer</strong></summary>

Tiling divides large computations into smaller blocks that can fit within local memory.

These blocks can be reused for multiple MAC operations, potentially reducing repeated data transfers.

Partial results are accumulated to produce completed outputs.

</details>

---

### Question 7

What is the purpose of a Network-on-Chip?

<details>
<summary><strong>Reveal Answer</strong></summary>

A Network-on-Chip provides communication between components within a chip, such as processor cores, memory controllers and AI accelerators.

Some NoCs use routers, links and packets to transfer information.

</details>

---

### Question 8

Why are microcontrollers suitable for TinyML applications?

<details>
<summary><strong>Reveal Answer</strong></summary>

Microcontrollers integrate processing, memory and input/output resources into compact devices.

Appropriately optimised machine-learning models can run inference on these devices while operating within limited memory and energy budgets.

</details>

---

### Question 9

An AI model contains 10,000 weights.

Calculate the storage required using:

1. 32-bit weights.
2. 8-bit weights.

<details>
<summary><strong>Reveal Answer</strong></summary>

**32-bit representation:**

10,000 × 32 ÷ 8 = **40,000 bytes**

**8-bit representation:**

10,000 × 8 ÷ 8 = **10,000 bytes**

The weight storage is reduced by 75%, before additional overhead.

</details>

---

### Question 10

A sensor operates for 3 seconds and sleeps for 12 seconds.

Calculate its active duty cycle.

<details>
<summary><strong>Reveal Answer</strong></summary>

Total cycle time:

3 + 12 = 15 seconds

Active duty cycle:

3 ÷ 15 × 100 = **20%**

The sensor is active for 20% of the operating cycle.

</details>

---

### Question 11

What is one potential disadvantage of quantisation and one potential disadvantage of duty cycling?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Quantisation:** Reduced numerical precision may affect model accuracy.

**Duty cycling:** Sleeping may delay responses or cause important events to be missed.

Both techniques require evaluation against application requirements.

</details>

---

### Question 12

Explain the difference between Network-on-Chip, Edge AI and Cloud AI.

<details>
<summary><strong>Reveal Answer</strong></summary>

- **Network-on-Chip:** Connects hardware components within one chip.
- **Edge AI:** Processes information near where it is collected.
- **Cloud AI:** Uses remote computing services to perform artificial intelligence workloads.

These concepts address different aspects of intelligent computing and communication.

</details>

---

## 🛠️ Practical Learning Challenge

### Design a Low-Power Machine Monitoring Device

Imagine that you are designing a battery-powered industrial device that detects unusual machine vibrations.

Your system should contain:

- Vibration sensor
- Microcontroller
- Local memory
- TinyML model
- Warning system
- Optional network connection

### Your Task

Explain how the following techniques could improve the device:

1. Quantisation.
2. Data reuse.
3. Duty cycling.
4. Local inference.

Identify one possible limitation associated with each technique.

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Technique | Possible Improvement | Possible Limitation |
|---|---|---|
| Quantisation | Reduces model weight storage | May reduce model accuracy |
| Data reuse | Reduces repeated memory transfers | Requires sufficient local memory |
| Duty cycling | Reduces average power consumption | May delay fault detection |
| Local inference | Reduces dependence on remote communication | Limited computational resources |

The system should balance fault-detection accuracy, response time, memory requirements and battery life.

</details>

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

![Chapter](https://img.shields.io/badge/Chapter-05-blue)
![Topic](https://img.shields.io/badge/Memory-Low_Power_Hardware-purple)

### Chapter 5 Complete

**STORE → MOVE → REUSE → OPTIMISE**

*Smarter memory. Efficient communication. Intelligent devices.*

---

**Previous:** Chapter 4 — AI Accelerators

**Next:** Chapter 6

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

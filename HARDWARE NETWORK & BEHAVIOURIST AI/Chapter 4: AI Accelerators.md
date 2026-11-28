
<div align="center">

# ⚡ Chapter 4: AI Accelerators

## Specialised Hardware for Repeated AI Calculations

![Chapter](https://img.shields.io/badge/Chapter-4-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-AI_Accelerators-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**MAC → ARRAY → ACCELERATOR → EFFICIENCY**

*Specialised computation for faster and more efficient artificial intelligence.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Explain MAC units and systolic arrays.
- Define NPUs, TPUs, and FPGAs.
- Compare fixed circuit structures with reconfigurable hardware.
- Recognise why memory and software affect accelerator performance.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Introduction to AI Accelerators"]
    B["Multiply-Accumulate Units"]
    C["Systolic Arrays"]
    D["Data Reuse and Local Memory"]
    E["Neural Processing Units"]
    F["Tensor Processing Units"]
    G["Field-Programmable Gate Arrays"]
    H["Accelerator Selection"]
    I["Efficient AI Computation"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G

    E --> H
    F --> H
    G --> H

    H --> I

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

---

## 🚀 What Is an AI Accelerator?

An **AI accelerator** is hardware designed to speed up selected AI operations or improve their energy efficiency.

An **operation** is a basic computation, such as addition or multiplication.

Artificial intelligence models frequently perform large numbers of repeated mathematical operations. Specialised hardware can execute supported calculations more efficiently than general-purpose hardware in suitable situations.

### Main Components of an AI Accelerator

| Component | Function |
|---|---|
| **Arithmetic Units** | Perform mathematical calculations such as multiplication and addition. |
| **Local Memory** | Stores frequently required values close to the calculation units. |
| **Control Logic** | Coordinates computational operations and data movement. |
| **Input and Output Interfaces** | Transfer information between the accelerator and other system components. |

### Simplified AI Accelerator Architecture

```mermaid
flowchart TD
    A["Input Data"]

    subgraph ACC["AI ACCELERATOR"]
        B["Input Buffer"]
        C["Arithmetic Units"]
        D["Local Memory"]
        E["Control Logic"]
        F["Output Buffer"]

        B --> C
        C <--> D
        E -.-> C
        E -.-> D
        C --> F
    end

    A --> B
    F --> G["Model Output"]

    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

*Conceptual accelerator architecture showing computation, memory and control.*

### Why AI Accelerators Are Useful

- They can increase computational throughput.
- They can reduce energy consumption for supported operations.
- They can perform repeated arithmetic efficiently.
- They can reduce unnecessary data movement through local storage.
- They can improve inference latency for suitable workloads.

> [!IMPORTANT]
> An AI accelerator does not operate independently of the rest of the computer. It still requires input data, sufficient memory bandwidth and compatible software.

---

## 🧮 MAC Units

**MAC** means **Multiply-Accumulate**.

A MAC operation multiplies two values and then adds their product to a running total.

An **accumulator** is storage that holds this running total.

### Basic MAC Equation

$$S_{\text{new}} = S_{\text{old}} + (A \times B)$$

Where:

| Symbol | Meaning |
|---|---|
| A | First input value |
| B | Second input value |
| S old | Previous accumulated value |
| S new | Updated accumulated value |

### MAC Unit Architecture

```mermaid
flowchart LR
    A["Input A"]
    B["Input B"]

    A --> M["Multiplier"]
    B --> M

    M -->|"Product"| S["Adder"]

    S --> R["Accumulator Register"]
    R -->|"Previous Total"| S

    R --> O["Current Result"]

    style M fill:#2563eb,color:#fff
    style S fill:#9333ea,color:#fff
    style R fill:#ea580c,color:#fff
    style O fill:#16a34a,color:#fff
```

The multiplier calculates the product of two values. The adder combines that product with the previous accumulated value.

---

### Worked Example — Multiply and Accumulate

Start with an accumulator value of zero.

#### First MAC Operation

$$2 \times 3 = 6$$

$$0 + 6 = 6$$

#### Second MAC Operation

$$4 \times 5 = 20$$

$$6 + 20 = 26$$

### Step-by-Step Calculation

| Step | Operation | Product | Accumulator |
|:---:|---|---:|---:|
| 0 | Initialise accumulator | — | 0 |
| 1 | 2 × 3 | 6 | 6 |
| 2 | 4 × 5 | 20 | 26 |

### MAC Operation Flow

```mermaid
flowchart TD
    A["Accumulator = 0"]
    B["Multiply: 2 × 3 = 6"]
    C["Accumulate: 0 + 6 = 6"]
    D["Multiply: 4 × 5 = 20"]
    E["Accumulate: 6 + 20 = 26"]
    F["Final Result = 26"]

    A --> B --> C --> D --> E --> F

    style B fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

---

### Relationship Between MAC and Matrix Multiplication

As introduced in Chapter 2, matrix multiplication combines rows and columns through repeated multiplication and addition.

For example:

$$
\begin{bmatrix}
2 & 4
\end{bmatrix}
\begin{bmatrix}
3 \\
5
\end{bmatrix}
= 26
$$

A MAC unit can accumulate the required products.

```mermaid
flowchart LR
    A["Matrix Multiplication"]
    B["Row-Column Calculation"]
    C["Repeated Multiplication"]
    D["Accumulation"]
    E["Output Value"]

    A --> B --> C --> D --> E

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Why MAC Units Matter for AI

Many neural network computations involve repeated multiply-accumulate operations.

By implementing numerous MAC units, AI accelerators can potentially execute many calculations in parallel.

> [!TIP]
> Remember: a MAC unit multiplies two numbers and adds the result to a running total.

---

## 🔲 Systolic Arrays: An Organised Flow

A **systolic array** is a grid of processing units that passes data between neighbouring units in timed steps.

Each processing unit can perform multiply-accumulate work and reuse values as they move through the grid.

Rather than retrieving every input independently from distant memory, processing units can pass values directly to neighbouring units.

### Simplified 3 × 3 Systolic Array

```mermaid
flowchart TD
    W1["Weight Stream 1"] --> P11
    W2["Weight Stream 2"] --> P12
    W3["Weight Stream 3"] --> P13

    A1["Input Stream 1"] --> P11
    A2["Input Stream 2"] --> P21
    A3["Input Stream 3"] --> P31

    P11["PE 1,1"] --> P12["PE 1,2"]
    P12 --> P13["PE 1,3"]

    P21["PE 2,1"] --> P22["PE 2,2"]
    P22 --> P23["PE 2,3"]

    P31["PE 3,1"] --> P32["PE 3,2"]
    P32 --> P33["PE 3,3"]

    P11 --> P21
    P21 --> P31

    P12 --> P22
    P22 --> P32

    P13 --> P23
    P23 --> P33

    style P11 fill:#2563eb,color:#fff
    style P12 fill:#2563eb,color:#fff
    style P13 fill:#2563eb,color:#fff
    style P21 fill:#2563eb,color:#fff
    style P22 fill:#2563eb,color:#fff
    style P23 fill:#2563eb,color:#fff
    style P31 fill:#2563eb,color:#fff
    style P32 fill:#2563eb,color:#fff
    style P33 fill:#2563eb,color:#fff
```

**PE** stands for Processing Element.

In this illustrative arrangement, one stream of values moves horizontally while another moves vertically. Each processing element performs its assigned calculations as the values arrive.

### Inside a Processing Element

```mermaid
flowchart TD
    A["Horizontal Input"]
    B["Vertical Input"]

    A --> C["MAC Unit"]
    B --> C

    C <--> D["Local Accumulator"]

    A --> E["Next Horizontal Neighbour"]
    B --> F["Next Vertical Neighbour"]

    D --> G["Partial or Final Result"]

    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

A processing element can:

1. Receive input values.
2. Multiply the values.
3. Accumulate the product.
4. Pass values to neighbouring processing elements.
5. Continue processing as new values arrive.

The exact arrangement depends on the systolic array design.

---

### What Is a Clock Cycle?

A **clock cycle** is one timing step of a clocked digital circuit.

Systolic arrays coordinate data movement and computation across multiple clock cycles.

### Conceptual Data Movement

| Clock Cycle | Processing Activity |
|:---:|---|
| 1 | Initial values enter the first processing element. |
| 2 | Values advance to neighbouring processing elements. |
| 3 | Additional processing elements receive data and perform calculations. |
| 4 | Computation and data movement continue. |
| Later cycles | Remaining partial results are accumulated and completed. |

### Processing Progression

```mermaid
flowchart LR
    A["Cycle 1<br/>Initial Input"]
    B["Cycle 2<br/>Neighbouring Units"]
    C["Cycle 3<br/>More Units Active"]
    D["Later Cycles<br/>Continued Accumulation"]
    E["Completed Results"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#0891b2,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

> [!IMPORTANT]
> A systolic array does not complete an entire matrix multiplication instantly. Values must enter, move through the array and contribute to results over multiple clock cycles.

---

### Worked Example — 2 × 2 Matrix Multiplication

Consider the following two matrices:

$$
A =
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
$$

$$
B =
\begin{bmatrix}
5 & 6 \\
7 & 8
\end{bmatrix}
$$

The resulting matrix is:

$$
C =
\begin{bmatrix}
19 & 22 \\
43 & 50
\end{bmatrix}
$$

### Calculating Each Output

| Output | Calculation | Result |
|---|---|---:|
| C₁₁ | (1 × 5) + (2 × 7) | 19 |
| C₁₂ | (1 × 6) + (2 × 8) | 22 |
| C₂₁ | (3 × 5) + (4 × 7) | 43 |
| C₂₂ | (3 × 6) + (4 × 8) | 50 |

### Conceptual Output Assignment

```mermaid
flowchart TD
    A["Matrix A"]
    B["Matrix B"]

    A --> C["2 × 2 Processing Array"]
    B --> C

    C --> D["PE 1,1<br/>Result: 19"]
    C --> E["PE 1,2<br/>Result: 22"]
    C --> F["PE 2,1<br/>Result: 43"]
    C --> G["PE 2,2<br/>Result: 50"]

    D --> H["Output Matrix"]
    E --> H
    F --> H
    G --> H

    style D fill:#2563eb,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#2563eb,color:#fff
    style H fill:#16a34a,color:#fff
```

This example illustrates how different processing elements can be assigned to accumulate different output values.

It is a conceptual output-stationary arrangement rather than a complete clock-by-clock hardware simulation.

### Advantages of Systolic Arrays

| Advantage | Explanation |
|---|---|
| Parallel computation | Multiple processing elements can perform calculations concurrently. |
| Data reuse | Values can be reused as they move through the array. |
| Regular structure | Repeated processing units simplify certain hardware designs. |
| Reduced memory traffic | Suitable dataflow can reduce repeated transfers from distant memory. |

### Limitations

- Performance depends on the workload shape.
- Small or irregular workloads may leave processing elements unused.
- Data must arrive at the correct time.
- Memory bandwidth can restrict overall performance.
- Filling and draining the array requires time.

---

## ♻️ Why Reusing Data Helps

**Data reuse** means using a value several times after bringing it into nearby storage or a processing array.

**Local memory** is storage located close to the calculation units.

Reusing information can reduce repeated transfers from more distant memory.

### Without Data Reuse

```mermaid
flowchart TD
    M["Distant Memory"]

    M -->|"Read Value"| A["Calculation 1"]
    M -->|"Read Same Value"| B["Calculation 2"]
    M -->|"Read Same Value"| C["Calculation 3"]
    M -->|"Read Same Value"| D["Calculation 4"]

    style M fill:#dc2626,color:#fff
```

The same value is repeatedly retrieved from distant memory.

This can increase communication overhead and energy consumption.

### With Data Reuse

```mermaid
flowchart TD
    M["Distant Memory"]

    M -->|"Load Value Once"| L["Local Memory"]

    L --> A["Calculation 1"]
    L --> B["Calculation 2"]
    L --> C["Calculation 3"]
    L --> D["Calculation 4"]

    style M fill:#2563eb,color:#fff
    style L fill:#16a34a,color:#fff
```

The value is transferred into local storage and reused for multiple computations.

### Worked Example — Reusing a Model Weight

Assume one model weight is required for 16 calculations.

| Approach | Distant Memory Reads |
|---|---:|
| Without reuse | 16 |
| With ideal local reuse | 1 |
| **Reads avoided** | **15** |

The reduction in distant-memory reads is:

$$\frac{16-1}{16}\times100 = 93.75\%$$

Under these simplified assumptions, distant-memory reads for that weight are reduced by 93.75%.

This does not mean that total energy consumption or runtime will decrease by the same percentage.

### Factors Affecting Data Reuse

| Factor | Effect |
|---|---|
| Array size | Determines how many processing elements are available. |
| Workload shape | Influences how effectively processing elements are utilised. |
| Local memory capacity | Determines how much information can remain close to the processor. |
| Memory bandwidth | Determines how quickly new data can arrive. |
| Dataflow design | Determines how values are transferred and reused. |

### Memory and Computation Relationship

```mermaid
flowchart LR
    A["Distant Memory"]
    B["Local Memory"]
    C["Processing Elements"]
    D["Computed Results"]

    A -->|"Load Data"| B
    B <-->|"Reuse Data"| C
    C --> D

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#16a34a,color:#fff
```

> [!TIP]
> Moving information can consume significant energy. Keeping frequently used values close to the calculation units can improve overall efficiency.

---

## 🧠 NPU: Neural Processing Unit

**NPU** means **Neural Processing Unit**.

An NPU is hardware designed to accelerate neural network computations.

It processes input data using learned model parameters to produce model outputs.

### Main Characteristics

- Designed for neural network operations.
- Handles learned parameters such as weights.
- Supports selected mathematical operations.
- Translates input information into model outputs.
- Can improve energy efficiency for supported AI workloads.

### Simplified NPU Architecture

```mermaid
flowchart TD
    A["Input Data"]

    subgraph NPU["NEURAL PROCESSING UNIT"]
        B["Input Buffer"]
        C["Model Weights"]
        D["Neural Network Compute Units"]
        E["Local Memory"]
        F["Supported Activation Operations"]

        B --> D
        C --> D
        D <--> E
        D --> F
    end

    A --> B
    F --> G["Model Prediction"]

    style D fill:#9333ea,color:#fff
    style E fill:#2563eb,color:#fff
    style G fill:#16a34a,color:#fff
```

### Example — Smartphone Image Recognition

A smartphone may use an NPU to accelerate a supported image recognition model.

```mermaid
flowchart LR
    A["Camera Image"]
    B["Prepare Input"]
    C["NPU Inference"]
    D["Model Output"]
    E["Recognised Object"]

    A --> B --> C --> D --> E

    style C fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Possible NPU Applications

| Application | Example |
|---|---|
| Image recognition | Identifying objects in photographs |
| Audio processing | Detecting selected audio patterns |
| Smartphones | Performing supported on-device AI tasks |
| Embedded systems | Running small neural network models |
| Smart cameras | Processing images with local AI inference |

### Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Optimised for supported neural network operations | May not support every neural network operation |
| Potentially efficient local inference | Performance varies between devices |
| Reduced dependence on general-purpose processing | Requires compatible deployment tools |
| Suitable for some power-constrained applications | Limited by memory and supported model formats |

> [!NOTE]
> NPU capabilities, supported operations and software tools vary by device. Not every model can run efficiently on every NPU.

---

## 🔷 TPU: Google's AI Accelerator

**TPU** means **Tensor Processing Unit**.

A TPU is Google's custom accelerator for machine learning.

TPUs are designed to accelerate supported mathematical operations used in machine learning workloads.

---

### What Is a Tensor?

A **tensor** is an array of numbers.

Different tensor dimensions describe different arrangements of numerical information.

| Tensor Type | Dimensions | Example |
|---|:---:|---|
| Scalar | 0 | A single number |
| Vector | 1 | A list of numbers |
| Matrix | 2 | A rectangular table of numbers |
| Higher-dimensional tensor | 3 or more | Multiple numerical dimensions |

### Examples of Tensor Structures

**Scalar**

$$x = 5$$

**Vector**

$$v = [2,4,6,8]$$

**Matrix**

$$
M =
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
$$

### Tensor Organisation

```mermaid
flowchart TD
    A["Tensor"]

    A --> B["0D: Scalar"]
    A --> C["1D: Vector"]
    A --> D["2D: Matrix"]
    A --> E["3D or Higher"]

    B --> F["Single Number"]
    C --> G["List of Numbers"]
    D --> H["Rows and Columns"]
    E --> I["Multiple Dimensions"]

    style A fill:#9333ea,color:#fff
```

Neural networks frequently represent input data, model parameters and intermediate results using tensors.

---

### Simplified TPU Architecture

Cloud TPU matrix units use systolic arrays to perform supported matrix calculations.

```mermaid
flowchart TD
    A["Input Tensors"]

    subgraph TPU["CONCEPTUAL TPU COMPUTATION"]
        B["Input Data and Weights"]
        C["Matrix Multiply Unit"]
        D["Systolic Array"]
        E["Local Memory and Buffers"]
        F["Additional Processing Units"]

        B --> C
        C --> D
        D <--> E
        D --> F
    end

    A --> B
    F --> G["Output Tensors"]

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

*This diagram illustrates the relationship between tensor inputs, matrix computation and output generation. It is not the physical layout of a particular TPU generation.*

### TPU Computational Workflow

```mermaid
flowchart LR
    A["Machine Learning Model"]
    B["Software Compilation"]
    C["Supported Tensor Operations"]
    D["TPU Matrix Computation"]
    E["Model Results"]

    A --> B --> C --> D --> E

    style B fill:#ea580c,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
```

### Factors Influencing TPU Performance

| Factor | Importance |
|---|---|
| Tensor shape | Suitable shapes can improve hardware utilisation. |
| Data type | Supported numerical formats affect computation and memory requirements. |
| Software compilation | Helps map model operations onto available hardware resources. |
| Memory bandwidth | Determines how efficiently data can reach computational units. |
| Model compatibility | Unsupported operations may limit acceleration. |

> [!IMPORTANT]
> A TPU does not automatically accelerate every machine learning workload. Performance depends on supported operations, tensor shapes, numerical data types and software compilation.

---

## 🛠️ FPGA: Reconfigurable Hardware

**FPGA** means **Field-Programmable Gate Array**.

An FPGA is a chip whose logic blocks and connections can be reconfigured after manufacture.

Unlike an ASIC with a fixed physical circuit structure, an FPGA allows developers to configure available hardware resources for different applications.

### Main FPGA Components

| Component | Function |
|---|---|
| Configurable Logic Blocks | Implement selected digital logic functions. |
| Programmable Interconnections | Connect logic blocks into custom circuits. |
| Memory Blocks | Store information and intermediate values. |
| Arithmetic Resources | Support selected mathematical operations. |
| Input/Output Interfaces | Communicate with external devices and components. |

### Simplified FPGA Architecture

```mermaid
flowchart TD
    A["Hardware Design Configuration"]

    A --> B["Programmable Connections"]

    subgraph FPGA["RECONFIGURABLE LOGIC FABRIC"]
        C1["Logic Block"]
        C2["Logic Block"]
        C3["Logic Block"]
        C4["Logic Block"]
        D["Memory Block"]
        E["Arithmetic Unit"]

        C1 <--> C2
        C3 <--> C4

        C1 <--> C3
        C2 <--> C4

        C2 <--> D
        C4 <--> E
    end

    B -.-> C1
    B -.-> C2
    B -.-> C3
    B -.-> C4

    E --> F["Custom Hardware Output"]

    style C1 fill:#2563eb,color:#fff
    style C2 fill:#2563eb,color:#fff
    style C3 fill:#2563eb,color:#fff
    style C4 fill:#2563eb,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#9333ea,color:#fff
```

*Conceptual representation of configurable logic and programmable connections.*

---

### Fixed Circuits vs Reconfigurable Circuits

```mermaid
flowchart TD
    A["Specialised Hardware"]

    A --> B["ASIC"]
    A --> C["FPGA"]

    B --> D["Fixed Physical Circuit"]
    D --> E["Supported Applications"]

    C --> F["Programmable Logic"]
    F --> G["Custom Circuit A"]
    F --> H["Custom Circuit B"]
    F --> I["Custom Circuit C"]

    style B fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
```

| Characteristic | ASIC | FPGA |
|---|---|---|
| Circuit structure | Fixed after manufacture | Reconfigurable after manufacture |
| Flexibility | Limited by hardware design | Can implement different circuit configurations |
| Development effort | Significant custom chip design effort | Hardware configuration and verification effort |
| Efficiency | Potentially high for targeted operations | Depends on the configured circuit |
| Changes after manufacture | Physical circuits cannot be redesigned | Available logic resources can be reconfigured |

> [!NOTE]
> Reconfiguring an FPGA changes how its existing hardware resources are connected and used. It does not physically manufacture a new chip.

---

### Understanding Pipelines

A **pipeline** divides a task into stages so that different inputs can occupy different stages at the same time.

### Example — AI Processing Pipeline

```mermaid
flowchart LR
    A["Input Data"]
    B["Stage 1<br/>Preprocessing"]
    C["Stage 2<br/>Multiplication"]
    D["Stage 3<br/>Accumulation"]
    E["Stage 4<br/>Output Processing"]
    F["Final Result"]

    A --> B --> C --> D --> E --> F

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#0891b2,color:#fff
    style F fill:#16a34a,color:#fff
```

### Pipeline Timing Example

Assume each processing stage requires one clock cycle.

| Clock Cycle | Stage 1 | Stage 2 | Stage 3 | Stage 4 |
|:---:|---|---|---|---|
| 1 | Input A | — | — | — |
| 2 | Input B | Input A | — | — |
| 3 | Input C | Input B | Input A | — |
| 4 | Input D | Input C | Input B | Input A |
| 5 | Input E | Input D | Input C | Input B |
| 6 | Input F | Input E | Input D | Input C |

After the pipeline fills, different inputs can be processed simultaneously at different stages.

Under ideal conditions, this pipeline can complete one result per clock cycle after the initial filling period.

### Pipeline Advantages

- Improves throughput for suitable workloads.
- Allows different processing stages to operate concurrently.
- Supports customised hardware dataflows.
- Can reduce idle time between repeated operations.

### Pipeline Limitations

- Initial inputs must pass through all stages.
- Dependencies and resource limitations may interrupt the flow.
- Unequal processing stages may constrain throughput.
- Design and verification require technical effort.

> [!TIP]
> Pipelining can improve throughput without necessarily reducing the latency of an individual input.

---

### FPGA Applications in AI

| Application | Possible Hardware Function |
|---|---|
| Industrial monitoring | Custom sensor-processing circuits |
| Image processing | Specialised image-processing pipelines |
| Embedded AI | Configured neural network inference operations |
| Research and prototyping | Testing new hardware accelerator designs |
| Real-time systems | Implementing application-specific processing stages |

### Advantages and Limitations of FPGAs

| Advantages | Limitations |
|---|---|
| Reconfigurable hardware | Requires hardware design knowledge |
| Custom computational pipelines | Limited by available logic and memory resources |
| Adaptable to changing requirements | Development and verification can take time |
| Useful for specialised prototypes | Software and toolchain support varies |

> [!IMPORTANT]
> An FPGA offers hardware flexibility, but its effectiveness depends on design effort, available resources and compatible development tools.

---

## ⚖️ Choosing an Accelerator

Different AI accelerators are suitable for different applications.

Hardware selection should consider the intended workload, available resources, energy requirements and software compatibility.

### Accelerator Comparison

| Type | Main Idea | Check Before Use |
|---|---|---|
| **NPU** | Neural-network processing hardware | Supported operations and deployment tools |
| **TPU** | Google tensor processing hardware | Model shapes and software support |
| **FPGA** | Reconfigurable logic and connections | Design effort and available resources |

### Extended Comparison

| Characteristic | NPU | TPU | FPGA |
|---|---|---|---|
| Primary purpose | Neural network acceleration | Machine learning and tensor computation | Custom hardware implementation |
| Circuit flexibility | Depends on hardware design | Fixed custom hardware with programmable execution | Reconfigurable logic |
| Typical workload | Supported neural networks | Supported tensor-based workloads | Custom computational pipelines |
| Main advantage | Potential neural network efficiency | Efficient supported matrix computations | Hardware adaptability |
| Development requirement | Compatible model deployment tools | Compatible frameworks and compilation | Hardware design and verification |
| Main limitation | Operation compatibility | Workload and software compatibility | Resource limits and design complexity |

### Conceptual Technology Comparison

```mermaid
flowchart TD
    A["AI Accelerators"]

    A --> B["NPU"]
    A --> C["TPU"]
    A --> D["FPGA"]

    B --> B1["Neural Network Operations"]
    B --> B2["Supported Model Inference"]

    C --> C1["Tensor Computation"]
    C --> C2["Systolic Matrix Units"]

    D --> D1["Programmable Logic"]
    D --> D2["Custom Hardware Pipelines"]

    B1 --> E["Efficient AI Computation"]
    C1 --> E
    D1 --> E

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

> [!NOTE]
> These hardware categories are not completely separate. A TPU is a specialised machine learning ASIC, while an NPU may also be implemented as an ASIC. An FPGA can be configured to implement neural network accelerator circuits.

---

### Hardware Selection Factors

#### 1. Computational Workload

- What mathematical operations are required?
- Are the operations repeated frequently?
- Can the operations be parallelised?
- Does the accelerator support the model?

#### 2. Memory Requirements

- How much memory is required?
- How frequently must data move?
- Can intermediate values be stored locally?
- Is sufficient memory bandwidth available?

#### 3. Energy Efficiency

- Is the device battery-powered?
- Are there thermal constraints?
- How much energy is consumed per completed task?
- Can data movement be reduced?

#### 4. Hardware Flexibility

- Will the computational workload change?
- Is a fixed circuit sufficient?
- Does the application require a custom pipeline?
- Is reconfiguration beneficial?

#### 5. Software Compatibility

- Are the required operations supported?
- Are suitable development tools available?
- Can the model be compiled or deployed?
- Does the software efficiently utilise the hardware?

### Accelerator Selection Framework

```mermaid
flowchart TD
    A["Identify AI Workload"]

    A --> B["Analyse Required Operations"]
    B --> C["Evaluate Memory and Power"]
    C --> D["Check Software Compatibility"]
    D --> E{"Application Requirements"}

    E -->|"Supported Neural Networks"| F["Consider NPU"]
    E -->|"Supported Tensor Workloads"| G["Consider TPU"]
    E -->|"Custom Reconfigurable Circuit"| H["Consider FPGA"]

    F --> I["Benchmark Complete Application"]
    G --> I
    H --> I

    I --> J["Compare Performance and Efficiency"]
    J --> K["Select Suitable Hardware"]

    style F fill:#2563eb,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
    style K fill:#16a34a,color:#fff
```

---

### Practical Hardware Selection Examples

| Application | Possible Hardware | Reason |
|---|---|---|
| Smartphone object recognition | NPU | Supported on-device neural network inference |
| Large tensor-based machine learning workload | TPU | Specialised matrix and tensor operations |
| Custom industrial sensor processing | FPGA | Reconfigurable application-specific pipeline |
| Experimental AI hardware research | FPGA | Ability to test different circuit configurations |
| Battery-powered neural network device | NPU or other suitable accelerator | Potential energy efficiency for supported operations |

These examples represent possible choices rather than universal requirements.

---

## ⏱️ Why Memory and Software Matter

A powerful AI accelerator can still perform poorly if it does not receive data quickly enough or if software cannot use its computational capabilities efficiently.

### Memory Bottleneck

```mermaid
flowchart LR
    A["Main Memory"]
    B["Limited Data Transfer"]
    C["AI Accelerator"]
    D["Processing Units Waiting"]

    A --> B --> C --> D

    style B fill:#dc2626,color:#fff
    style D fill:#ea580c,color:#fff
```

When memory bandwidth is insufficient, computational units may remain idle while waiting for data.

### Software Compatibility Bottleneck

```mermaid
flowchart TD
    A["AI Model"]
    B["Software Framework"]
    C{"Operation Supported?"}

    A --> B --> C

    C -->|Yes| D["Accelerator Execution"]
    C -->|No| E["Alternative Processing or Failure"]

    D --> F["Model Results"]
    E --> F

    style D fill:#16a34a,color:#fff
    style E fill:#ea580c,color:#fff
```

Depending on the software implementation, unsupported operations may require execution on another processor or prevent the model from being deployed.

---

### Worked Example — Whole-System Performance

Consider an illustrative AI workload with the following runtime.

| Processing Stage | Original Runtime |
|---|---:|
| Data preparation | 10 ms |
| Memory transfers | 30 ms |
| AI computation | 60 ms |
| **Total** | **100 ms** |

Suppose an accelerator makes AI computation three times faster.

New computation time:

$$60 \div 3 = 20\text{ ms}$$

New total runtime:

$$10 + 30 + 20 = 60\text{ ms}$$

### Performance Comparison

| Processing Stage | Original | Accelerated |
|---|---:|---:|
| Data preparation | 10 ms | 10 ms |
| Memory transfers | 30 ms | 30 ms |
| AI computation | 60 ms | 20 ms |
| **Total** | **100 ms** | **60 ms** |

Overall system speedup:

$$\text{Speedup} = \frac{100}{60} \approx 1.67$$

Although the computational component becomes three times faster, the entire sequential system becomes approximately 1.67 times faster.

> [!IMPORTANT]
> AI accelerator performance must be evaluated across the complete system, not only the mathematical calculation units.

---

## 🔗 Connecting Everything Together

AI accelerators combine specialised mathematical computation, efficient data movement and compatible software.

### From Mathematical Operations to AI Acceleration

```mermaid
flowchart TD
    A["AI Model"]
    B["Tensor and Matrix Operations"]
    C["Multiply-Accumulate Operations"]
    D["Processing Elements"]
    E["Systolic Arrays or Custom Pipelines"]
    F["Specialised AI Hardware"]

    A --> B --> C --> D --> E --> F

    F --> G["NPU"]
    F --> H["TPU"]
    F --> I["FPGA-Based Accelerator"]

    J["Memory and Data Reuse"] -.-> F
    K["Compatible Software"] -.-> F

    G --> L["Efficient AI Computation"]
    H --> L
    I --> L

    style A fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style E fill:#0891b2,color:#fff
    style F fill:#ea580c,color:#fff
    style L fill:#16a34a,color:#fff
```

### Relationships Between Key Concepts

| Concept | Contribution to AI Acceleration |
|---|---|
| MAC Unit | Performs repeated multiplication and accumulation. |
| Processing Element | Executes local computations and may exchange data with neighbouring units. |
| Systolic Array | Coordinates processing elements and data movement. |
| Local Memory | Keeps frequently required values close to computation. |
| Data Reuse | Reduces repeated transfers from distant memory. |
| NPU | Accelerates supported neural network computations. |
| TPU | Accelerates supported machine learning tensor operations. |
| FPGA | Enables custom reconfigurable hardware implementations. |
| Software | Maps computational workloads onto supported hardware resources. |

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| AI Accelerator | Hardware designed to speed up selected AI operations or improve energy efficiency. |
| Operation | A basic computational task, such as addition or multiplication. |
| MAC | Multiply-Accumulate. |
| Accumulator | Storage that holds a running computational total. |
| Processing Element | A computational unit within a processing architecture. |
| Systolic Array | A grid of processing units that passes data between neighbouring units in timed steps. |
| Clock Cycle | One timing step of a clocked digital circuit. |
| Data Reuse | Using a value multiple times after transferring it into nearby storage. |
| Local Memory | Storage located close to computational units. |
| Memory Bandwidth | Amount of data transferred per unit of time. |
| NPU | Neural Processing Unit. |
| TPU | Tensor Processing Unit. |
| FPGA | Field-Programmable Gate Array. |
| Tensor | A multidimensional arrangement of numerical values. |
| Scalar | A single numerical value. |
| Vector | A one-dimensional array of numbers. |
| Matrix | A two-dimensional arrangement of numbers. |
| Pipeline | A sequence of processing stages that can handle different inputs concurrently. |
| Reconfigurable Hardware | Hardware whose available logic resources and connections can be configured. |
| Throughput | Amount of work completed per unit of time. |
| Hardware Utilisation | The extent to which available computational resources are used. |

---

## 📝 Chapter Recap

- MAC units build results through repeated multiplication and accumulation.
- Systolic arrays coordinate neighbouring units and reuse moving data.
- NPUs and TPUs specialise AI computation; FPGAs allow circuit reconfiguration.
- An accelerator needs sufficient memory bandwidth and compatible software to stay useful.

### Additional Key Takeaways

- AI accelerators target selected computational operations.
- Processing elements can perform calculations concurrently.
- Systolic array computations progress over multiple clock cycles.
- Data reuse can reduce unnecessary memory transfers.
- Tensors represent numerical information in different dimensions.
- FPGA pipelines can improve throughput through concurrent processing stages.
- Hardware flexibility and specialisation involve different trade-offs.
- Complete system performance depends on computation, memory, data movement and software.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 4))
        AI Accelerators
            Specialised Hardware
            Arithmetic Units
            Local Memory
            Control Logic
        MAC Units
            Multiplication
            Addition
            Accumulator
        Systolic Arrays
            Processing Elements
            Neighbouring Units
            Clock Cycles
            Coordinated Dataflow
        Data Reuse
            Local Storage
            Memory Bandwidth
            Reduced Transfers
        NPU
            Neural Networks
            Supported Operations
            Local Inference
        TPU
            Tensors
            Matrix Units
            Machine Learning
        FPGA
            Programmable Logic
            Reconfiguration
            Custom Pipelines
        Hardware Selection
            Workload
            Memory
            Power
            Flexibility
            Software
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What does MAC stand for, and what does a MAC unit do?

<details>
<summary><strong>Reveal Answer</strong></summary>

MAC stands for **Multiply-Accumulate**.

It multiplies two input values and adds their product to a running total stored in an accumulator.

</details>

---

### Question 2

An accumulator starts at zero.

Calculate its final value after performing the following operations:

- 3 × 4
- 2 × 5
- 1 × 6

<details>
<summary><strong>Reveal Answer</strong></summary>

First operation:

0 + (3 × 4) = 12

Second operation:

12 + (2 × 5) = 22

Third operation:

22 + (1 × 6) = 28

**Final accumulator value: 28**

</details>

---

### Question 3

Why are systolic arrays useful for matrix multiplication?

<details>
<summary><strong>Reveal Answer</strong></summary>

Systolic arrays organise processing elements into a grid.

Multiple processing elements can perform multiply-accumulate calculations while passing and reusing values between neighbouring units.

This can improve parallel computation and reduce repeated transfers from distant memory.

</details>

---

### Question 4

Does a systolic array complete an entire matrix multiplication in one clock cycle?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

Values must enter the array, travel between processing elements and contribute to accumulated results across multiple clock cycles.

</details>

---

### Question 5

A model weight must be used for eight calculations.

Without data reuse, it is retrieved from distant memory eight times.

If the weight is loaded once into local memory and reused, how many distant-memory reads are avoided?

<details>
<summary><strong>Reveal Answer</strong></summary>

Original reads = 8

Reads with reuse = 1

Reads avoided:

8 - 1 = **7**

This represents an 87.5% reduction in distant-memory reads for that weight.

</details>

---

### Question 6

What is the difference between a vector and a matrix?

<details>
<summary><strong>Reveal Answer</strong></summary>

A vector is a one-dimensional array of numbers.

A matrix is a two-dimensional arrangement of numbers containing rows and columns.

Both are examples of tensors.

</details>

---

### Question 7

What is the main difference between an ASIC and an FPGA?

<details>
<summary><strong>Reveal Answer</strong></summary>

An ASIC has a fixed physical circuit structure designed for particular applications.

An FPGA contains configurable logic resources and programmable connections that can be reconfigured after manufacture.

</details>

---

### Question 8

Why does a processing pipeline improve throughput?

<details>
<summary><strong>Reveal Answer</strong></summary>

A pipeline divides computation into stages.

Different inputs can occupy different stages simultaneously, allowing several inputs to be processed concurrently.

This can increase the number of completed results per unit of time.

</details>

---

### Question 9

Which hardware would you consider when developing a custom AI circuit that may need to be reconfigured later?

<details>
<summary><strong>Reveal Answer</strong></summary>

An **FPGA** would be a suitable candidate because its available logic blocks and connections can be reconfigured after manufacture.

However, available hardware resources, development effort and software support must also be considered.

</details>

---

### Question 10

An AI system spends:

- 80 ms on computation.
- 20 ms on data movement.

An accelerator makes computation four times faster.

Calculate the new total runtime and overall speedup.

<details>
<summary><strong>Reveal Answer</strong></summary>

Original runtime:

80 + 20 = 100 ms

New computation time:

80 ÷ 4 = 20 ms

New total runtime:

20 + 20 = **40 ms**

Overall speedup:

100 ÷ 40 = **2.5×**

The computation becomes four times faster, but the complete system becomes only 2.5 times faster.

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

![Chapter](https://img.shields.io/badge/Chapter-04-blue)
![Topic](https://img.shields.io/badge/Topic-AI_Accelerators-purple)

### Chapter 4 Complete

**MULTIPLY → ACCUMULATE → REUSE → ACCELERATE**

*Turning repeated mathematical operations into efficient intelligent computation.*

---

**Previous:** Chapter 3 — CPU, GPU & ASIC Architectures

**Next:** Chapter 5

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

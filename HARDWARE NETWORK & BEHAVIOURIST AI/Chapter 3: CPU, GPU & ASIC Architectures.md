
<div align="center">

# 🚀 Chapter 3: CPU, GPU & ASIC Architectures

## Choosing How to Organise Computation

![Chapter](https://img.shields.io/badge/Chapter-3-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Processor_Architectures-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge)

**CPU → GPU → ASIC → INTELLIGENT COMPUTATION**

*Different architectures. Different strengths. Different possibilities.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Define the three processor categories.
- Compare serial and parallel execution.
- Explain SIMD and SIMT with simple examples.
- Choose hardware using workload, memory, power, and software needs.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["CPU: General Computing"]
    B["Serial and Parallel Processing"]
    C["GPU: Parallel Computing"]
    D["SIMD Execution"]
    E["SIMT Execution"]
    F["ASIC: Specialised Computing"]
    G["Hardware Selection"]
    H["Processor Cooperation"]

    A --> B --> C --> D --> E --> F --> G --> H

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style D fill:#16a34a,color:#fff
    style E fill:#16a34a,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#0891b2,color:#fff
```

---

## 🖥️ CPU: Flexible General Computing

**CPU** means **Central Processing Unit**: a general-purpose processor that executes program instructions.

CPUs are designed to handle a wide variety of computational tasks, making them suitable for operating systems, applications and complex decision-making.

### What Is a Core?

A **core** is a processing engine within a chip.

Modern CPUs commonly contain multiple cores, allowing them to execute multiple tasks in parallel when the workload supports it.

### Simplified Multi-Core CPU Architecture

```mermaid
flowchart TD
    M["Main Memory"]

    subgraph CPU["CENTRAL PROCESSING UNIT"]
        C["Shared Cache"]

        C <--> A["Core 1"]
        C <--> B["Core 2"]
        C <--> D["Core 3"]
        C <--> E["Core 4"]
    end

    M <--> C

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
```

*Illustrative four-core CPU with shared cache.*

### Control Flow

**Control flow** refers to the order in which instructions run, including decisions and repeated steps.

CPUs handle varied tasks and complex control flow well.

### Example — Decision-Making

Imagine a program that checks whether a student has passed an examination.

```mermaid
flowchart TD
    A["Read Student Marks"]
    B{"Marks ≥ 50?"}
    C["Display PASS"]
    D["Display FAIL"]
    E["Continue Program"]

    A --> B
    B -->|Yes| C
    B -->|No| D

    C --> E
    D --> E

    style C fill:#16a34a,color:#fff
    style D fill:#dc2626,color:#fff
```

The processor must evaluate a condition before deciding which instructions to execute next.

### Main Strengths of CPUs

| Strength | Explanation |
|---|---|
| Flexibility | Supports a wide variety of instructions and applications. |
| Complex control flow | Handles decisions, branches and repeated steps efficiently. |
| Multi-core processing | Multiple cores can execute tasks concurrently. |
| General-purpose computing | Suitable for operating systems and everyday applications. |

> [!NOTE]
> CPUs are not limited to serial processing. Modern CPUs also support multiple forms of parallel execution, including multi-core processing and SIMD instructions.

---

## ⚖️ Serial vs Parallel Processing

Computational performance depends partly on how tasks are organised.

| Concept | Definition |
|---|---|
| **Serial processing** | Performs tasks one after another. |
| **Parallel processing** | Performs multiple tasks at the same time when their dependencies allow it. |
| **Dependency** | One step needs another step's result. More workers cannot remove this requirement. |

---

### Serial Processing

Serial processing executes operations sequentially.

```mermaid
flowchart LR
    A["Task 1"]
    B["Task 2"]
    C["Task 3"]
    D["Task 4"]
    E["Complete"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#16a34a,color:#fff
```

Each task finishes before the next task begins.

### Parallel Processing

Independent tasks may be executed simultaneously.

```mermaid
flowchart TD
    A["Start"]

    A --> B["Task 1"]
    A --> C["Task 2"]
    A --> D["Task 3"]
    A --> E["Task 4"]

    B --> F["Combine Results"]
    C --> F
    D --> F
    E --> F

    F --> G["Complete"]

    style B fill:#9333ea,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#9333ea,color:#fff
    style G fill:#16a34a,color:#fff
```

### Worked Example — Execution Time

Assume four independent tasks each require 2 seconds.

#### Serial Execution

| Task | Execution Time |
|---|---:|
| Task 1 | 2 seconds |
| Task 2 | 2 seconds |
| Task 3 | 2 seconds |
| Task 4 | 2 seconds |
| **Total** | **8 seconds** |

#### Ideal Parallel Execution

| Worker | Assigned Task | Execution Time |
|---|---|---:|
| Worker 1 | Task 1 | 2 seconds |
| Worker 2 | Task 2 | 2 seconds |
| Worker 3 | Task 3 | 2 seconds |
| Worker 4 | Task 4 | 2 seconds |
| **Total elapsed time** | | **2 seconds** |

The ideal speedup is:

$$\text{Speedup} = \frac{\text{Serial Time}}{\text{Parallel Time}}$$

$$\text{Speedup} = \frac{8}{2} = 4$$

In this simplified example, parallel execution achieves a theoretical 4× speedup.

Actual speedup may be lower because of communication, synchronisation and other overheads.

---

### Understanding Dependencies

Not every operation can be executed in parallel.

Consider the calculation:

$$A = 2 + 3$$

$$B = A \times 4$$

The second calculation requires the result of the first.

```mermaid
flowchart LR
    A["2 + 3"]
    B["A = 5"]
    C["5 × 4"]
    D["B = 20"]

    A --> B --> C --> D

    style B fill:#ea580c,color:#fff
    style D fill:#16a34a,color:#fff
```

Even if additional processors are available, the second operation still needs to wait for the first result.

### Serial and Parallel Comparison

| Characteristic | Serial Processing | Parallel Processing |
|---|---|---|
| Task execution | One after another | Multiple tasks concurrently |
| Independent tasks | Processed sequentially | Can run simultaneously |
| Dependencies | Naturally follows sequence | Must respect dependencies |
| Coordination | Generally simpler | May require synchronisation |
| Potential throughput | Limited by sequential execution | Higher for suitable workloads |

> [!IMPORTANT]
> Adding more processing units does not automatically make every program faster. Dependencies and communication overhead can limit parallel performance.

---

## 🎮 GPU: Many Calculations Together

**GPU** means **Graphics Processing Unit**: a processor designed for high throughput across many parallel tasks.

GPUs were originally developed for graphics-related computations, but their parallel processing capabilities also make them suitable for many artificial intelligence workloads.

### What Is Throughput?

**Throughput** is the amount of work completed per unit of time.

For example, a processor that handles more independent calculations per second achieves higher computational throughput for that workload.

### Simplified GPU Architecture

```mermaid
flowchart TD
    M["GPU Memory"]
    C["Work Distribution"]

    M <--> C

    subgraph GPU["GPU PARALLEL PROCESSING"]
        direction LR

        P1["Processing Group 1"]
        P2["Processing Group 2"]
        P3["Processing Group 3"]
        P4["Processing Group 4"]
        P5["Processing Group 5"]
        P6["Processing Group 6"]
    end

    C --> P1
    C --> P2
    C --> P3
    C --> P4
    C --> P5
    C --> P6

    P1 --> R["Computed Results"]
    P2 --> R
    P3 --> R
    P4 --> R
    P5 --> R
    P6 --> R

    style P1 fill:#16a34a,color:#fff
    style P2 fill:#16a34a,color:#fff
    style P3 fill:#16a34a,color:#fff
    style P4 fill:#16a34a,color:#fff
    style P5 fill:#16a34a,color:#fff
    style P6 fill:#16a34a,color:#fff
```

*Conceptual illustration of parallel processing groups, rather than a specific GPU chip layout.*

### Why GPUs Are Useful for AI

Artificial intelligence often repeats similar arithmetic across many numbers.

Examples include:

- Matrix multiplication
- Neural network calculations
- Image processing
- Parallel vector operations

### Example — Image Processing

Imagine applying a brightness adjustment to multiple pixels.

```mermaid
flowchart TD
    A["Original Image"]

    A --> B["Pixel 1"]
    A --> C["Pixel 2"]
    A --> D["Pixel 3"]
    A --> E["Pixel 4"]

    B --> F["Adjust Brightness"]
    C --> G["Adjust Brightness"]
    D --> H["Adjust Brightness"]
    E --> I["Adjust Brightness"]

    F --> J["Processed Image"]
    G --> J
    H --> J
    I --> J

    style F fill:#16a34a,color:#fff
    style G fill:#16a34a,color:#fff
    style H fill:#16a34a,color:#fff
    style I fill:#16a34a,color:#fff
```

If each pixel can be processed independently, many operations can occur in parallel.

### CPU vs GPU: Conceptual Architecture

| CPU | GPU |
|---|---|
| Relatively fewer, sophisticated general-purpose cores | Many arithmetic execution units organised into processing groups |
| Strong support for varied instructions | Optimised for high-throughput parallel computation |
| Suitable for complex control flow | Suitable for large, regular workloads |
| Supports serial and parallel execution | Emphasises parallel execution |

> [!TIP]
> Think of a CPU as a small team of versatile specialists and a GPU as a large team performing many similar calculations.

The analogy is simplified, but it illustrates their different architectural priorities.

---

## ➕ SIMD: One Instruction, Many Values

**SIMD** means **Single Instruction, Multiple Data**.

One instruction applies the same operation to several data values.

### SIMD Execution Model

```mermaid
flowchart TD
    I["Single Instruction: ADD 1"]

    I --> A["Input 2"]
    I --> B["Input 4"]
    I --> C["Input 6"]
    I --> D["Input 8"]

    A --> E["Output 3"]
    B --> F["Output 5"]
    C --> G["Output 7"]
    D --> H["Output 9"]

    style I fill:#2563eb,color:#fff
    style E fill:#16a34a,color:#fff
    style F fill:#16a34a,color:#fff
    style G fill:#16a34a,color:#fff
    style H fill:#16a34a,color:#fff
```

### Worked Example — Vector Addition

Given the vector:

$$A = [2,4,6,8]$$

Apply the same operation to every element:

$$A + 1 = [3,5,7,9]$$

| Data Lane | Input | Instruction | Output |
|:---:|---:|---|---:|
| 1 | 2 | Add 1 | 3 |
| 2 | 4 | Add 1 | 5 |
| 3 | 6 | Add 1 | 7 |
| 4 | 8 | Add 1 | 9 |

### Scalar vs SIMD Execution

**Scalar-style execution:**

```text
ADD 1 to 2 → 3
ADD 1 to 4 → 5
ADD 1 to 6 → 7
ADD 1 to 8 → 9
```

**SIMD-style execution:**

```text
Input:        [2, 4, 6, 8]

Instruction:      ADD 1

Output:       [3, 5, 7, 9]
```

### SIMD Applications

| Application | Repeated Operation |
|---|---|
| Image processing | Applying similar operations to multiple pixels |
| Scientific computing | Performing arithmetic across vectors |
| Audio processing | Processing multiple audio samples |
| Artificial intelligence | Executing repeated numerical calculations |

> [!NOTE]
> CPUs can also support SIMD instructions. SIMD is not a technology exclusive to GPUs.

---

## 🧵 SIMT: Single Instruction, Multiple Threads

**SIMT** means **Single Instruction, Multiple Threads**.

Groups of threads execute instructions together on different data.

A **thread** is one sequence of program execution.

NVIDIA GPUs organise threads into groups called **warps**, which conventionally contain 32 threads.

### SIMT Execution Model

```mermaid
flowchart TD
    A["Instruction Execution"]

    subgraph W["Simplified Thread Group"]
        T1["Thread 1"]
        T2["Thread 2"]
        T3["Thread 3"]
        T4["Thread 4"]
    end

    A --> T1
    A --> T2
    A --> T3
    A --> T4

    T1 --> D1["Data 1"]
    T2 --> D2["Data 2"]
    T3 --> D3["Data 3"]
    T4 --> D4["Data 4"]

    style T1 fill:#16a34a,color:#fff
    style T2 fill:#16a34a,color:#fff
    style T3 fill:#16a34a,color:#fff
    style T4 fill:#16a34a,color:#fff
```

*Four threads are shown for illustration. This is not the full size of an NVIDIA warp.*

### Example — Thread-Based Computation

Each thread receives a separate input value and performs the same operation.

| Thread | Input | Operation | Output |
|:---:|---:|---|---:|
| Thread 1 | 2 | Multiply by 2 | 4 |
| Thread 2 | 4 | Multiply by 2 | 8 |
| Thread 3 | 6 | Multiply by 2 | 12 |
| Thread 4 | 8 | Multiply by 2 | 16 |

When threads follow the same execution path, the hardware can execute their work efficiently together.

---

### Branch Divergence

**Branch divergence** occurs when threads within a group take different execution paths.

For example, consider the following rule:

```text
IF value is even:
    Multiply by 2
ELSE:
    Add 1
```

Suppose four threads receive the values 2, 3, 4 and 5.

| Thread | Input | Selected Operation | Output |
|---|---:|---|---:|
| Thread 1 | 2 | Multiply by 2 | 4 |
| Thread 2 | 3 | Add 1 | 4 |
| Thread 3 | 4 | Multiply by 2 | 8 |
| Thread 4 | 5 | Add 1 | 6 |

### Branch Divergence Diagram

```mermaid
flowchart TD
    A["Thread Group"]

    A --> B{"Evaluate Condition"}

    B -->|"Even Inputs"| C["Thread 1 and Thread 3"]
    B -->|"Odd Inputs"| D["Thread 2 and Thread 4"]

    C --> E["Multiply by 2"]
    D --> F["Add 1"]

    E --> G["Continue Execution"]
    F --> G

    style C fill:#2563eb,color:#fff
    style E fill:#2563eb,color:#fff
    style D fill:#ea580c,color:#fff
    style F fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

### Simplified Execution Sequence

| Execution Phase | Thread 1 | Thread 2 | Thread 3 | Thread 4 |
|---|---|---|---|---|
| Even branch | Active | Inactive | Active | Inactive |
| Odd branch | Inactive | Active | Inactive | Active |
| Continue | Active | Active | Active | Active |

Different execution paths may run while some lanes remain inactive, reducing hardware utilisation.

> [!WARNING]
> GPUs are highly effective for many regular parallel workloads. However, irregular control flow and branch divergence can reduce their efficiency.

---

### SIMD vs SIMT

| Characteristic | SIMD | SIMT |
|---|---|---|
| Full name | Single Instruction, Multiple Data | Single Instruction, Multiple Threads |
| Basic concept | One instruction operates on multiple data values | Multiple threads execute instructions together |
| Programming view | Vector-based operations | Thread-based operations |
| Data handling | Multiple data elements | Separate data for individual threads |
| Control flow | Vector instructions may use masks | Threads may follow different branches |
| Example | CPU vector instructions | NVIDIA GPU thread execution |

### Visual Comparison

```mermaid
flowchart TD
    A["Parallel Execution Models"]

    A --> B["SIMD"]
    A --> C["SIMT"]

    B --> D["One Vector Instruction"]
    D --> E["Multiple Data Elements"]

    C --> F["Group of Threads"]
    F --> G["Individual Thread Data"]

    E --> H["Parallel Computation"]
    G --> H

    style B fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style H fill:#9333ea,color:#fff
```

> [!TIP]
> SIMD describes operations across multiple data elements, while SIMT provides a thread-based execution model that can map onto parallel hardware lanes.

---

## 🧩 ASIC: Hardware for a Specific Purpose

**ASIC** means **Application-Specific Integrated Circuit**: a chip designed for a particular application or set of tasks.

Unlike general-purpose processors, ASICs are designed around specific computational requirements.

Specialised AI ASICs can dedicate more hardware resources to supported AI operations.

### Simplified AI ASIC Architecture

```mermaid
flowchart TD
    A["Input Data"]

    subgraph ASIC["SPECIALISED AI ASIC"]
        B["Input Buffer"]
        C["Dedicated Computational Units"]
        D["Local Memory"]
        E["Control Logic"]
        F["Output Buffer"]

        B --> C --> F
        C <--> D
        E -.-> C
    end

    A --> B
    F --> G["Computed Result"]

    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#16a34a,color:#fff
```

### General-Purpose vs Specialised Hardware

```mermaid
flowchart LR
    A["CPU"]
    A --> B["Operating System"]
    A --> C["Applications"]
    A --> D["Varied Calculations"]

    E["AI ASIC"]
    E --> F["Supported AI Operations"]

    style A fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

### Advantages of AI ASICs

- Potentially high efficiency for supported operations.
- Dedicated computational structures.
- Hardware optimisation for targeted workloads.
- Potentially lower energy consumption per supported operation.

### Limitations of AI ASICs

- Reduced hardware flexibility.
- Significant development and design effort.
- Dependence on supported software and operations.
- Potential compatibility limitations when workloads change.

### Example — Specialised Sensor Processing

Imagine a device that continuously processes sensor information to detect unusual machine behaviour.

If the computational task remains stable and is deployed in sufficiently large quantities, a specialised ASIC may offer efficiency advantages.

However, a general-purpose processor may be preferable if the application frequently changes.

> [!IMPORTANT]
> An ASIC is not automatically faster or more efficient for every workload. Its advantages depend on how closely the application matches the hardware's supported operations.

---

## ⚖️ Which Processor Fits the Work?

Selecting the correct processor requires understanding the application rather than simply choosing the hardware with the highest theoretical performance.

### Processor Comparison

| Processor | Useful For | Key Trade-Off |
|---|---|---|
| **CPU** | Varied tasks and complex decisions | Less specialised for bulk arithmetic |
| **GPU** | Many similar parallel calculations | Data transfers and irregular control flow |
| **AI ASIC** | Supported specialised operations | Narrower hardware flexibility |

### Extended Architecture Comparison

| Characteristic | CPU | GPU | AI ASIC |
|---|---|---|---|
| Primary design goal | General computing | Parallel throughput | Specialised computation |
| Flexibility | High | Programmable parallel computing | Application-specific |
| Complex control flow | Strong | May experience divergence | Depends on design |
| Bulk arithmetic | Supported | Strong for suitable workloads | Strong for supported operations |
| Energy efficiency | Workload-dependent | Workload-dependent | Potentially high for targeted operations |
| Software compatibility | Broad | Requires suitable software support | Depends on supported models and tools |
| Hardware design effort for a new application | Uses existing processor | Uses existing accelerator | May require substantial custom development |

### Conceptual Comparison

```mermaid
flowchart TD
    A["Processor Architectures"]

    A --> B["CPU"]
    A --> C["GPU"]
    A --> D["AI ASIC"]

    B --> B1["Flexibility"]
    B --> B2["Complex Control"]
    B --> B3["General Applications"]

    C --> C1["Parallelism"]
    C --> C2["High Throughput"]
    C --> C3["Regular Computation"]

    D --> D1["Specialisation"]
    D --> D2["Targeted Efficiency"]
    D --> D3["Supported Operations"]

    style B fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style D fill:#9333ea,color:#fff
```

---

### Hardware Selection Factors

#### 1. Workload

What types of calculations must the processor perform?

- Varied instructions
- Repeated matrix calculations
- Complex decisions
- Specialised operations

#### 2. Memory

How much memory is required, and how frequently must data be transferred?

- Memory capacity
- Memory bandwidth
- Data access patterns
- Data transfer overhead

#### 3. Power Consumption

What are the energy and thermal constraints?

- Battery-powered devices
- Embedded systems
- Desktop computers
- Data centres

#### 4. Software Compatibility

Can the software and model operate efficiently on the selected hardware?

- Supported operations
- Programming tools
- Model compatibility
- Drivers and software frameworks

### Hardware Selection Framework

```mermaid
flowchart TD
    A["Identify Application"]

    A --> B["Analyse Workload"]
    A --> C["Evaluate Memory Requirements"]
    A --> D["Consider Power Constraints"]
    A --> E["Check Software Compatibility"]

    B --> F["Compare Available Hardware"]
    C --> F
    D --> F
    E --> F

    F --> G{"Suitable Architecture?"}

    G -->|"General Computing"| H["CPU Candidate"]
    G -->|"Large Parallel Workload"| I["GPU Candidate"]
    G -->|"Stable Specialised Workload"| J["ASIC Candidate"]

    H --> K["Benchmark Complete System"]
    I --> K
    J --> K

    K --> L["Select Appropriate Hardware"]

    style H fill:#2563eb,color:#fff
    style I fill:#16a34a,color:#fff
    style J fill:#9333ea,color:#fff
    style L fill:#ea580c,color:#fff
```

---

### Practical Hardware Selection Examples

| Application | Possible Processor | Reason |
|---|---|---|
| Running an operating system | CPU | Flexible execution and varied instructions |
| Processing thousands of independent pixels | GPU | High-throughput parallel computation |
| AI model training | GPU or suitable AI ASIC | Repeated large-scale numerical calculations |
| Dedicated high-volume sensor application | AI ASIC | Potential efficiency through specialisation |
| General desktop applications | CPU | Broad software compatibility and flexible control |
| AI image recognition | CPU, GPU or AI ASIC | Depends on model complexity, latency, power and software support |

> [!NOTE]
> These examples represent potential hardware choices rather than absolute requirements. Multiple architectures may support the same application.

---

## 🔗 How Processors Work Together

Modern intelligent systems often combine multiple processor architectures.

Instead of relying on one processor for every operation, different computational tasks may be assigned to hardware suited to their requirements.

### Three Main Processing Stages

| Stage | Description | Possible Hardware |
|---|---|---|
| **Preprocessing** | Prepares raw input, such as resizing an image. | CPU or GPU |
| **Calculate** | Executes supported AI model calculations. | CPU, GPU or AI accelerator |
| **Postprocessing** | Converts model outputs into useful results. | CPU or accelerator |

### Integrated AI Processing Pipeline

```mermaid
flowchart LR
    A["Raw Input"]
    B["Preprocessing"]
    C["Model Computation"]
    D["Postprocessing"]
    E["Final Result"]

    A --> B --> C --> D --> E

    style B fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#9333ea,color:#fff
```

---

### Real-World Example — AI Image Recognition

Imagine an intelligent camera that identifies objects within an image.

#### Stage 1 — Preprocessing

The image must first be prepared for the AI model.

Possible operations include:

- Loading the image.
- Resizing the image.
- Converting pixel values into a suitable numerical format.

The CPU can coordinate this process.

#### Stage 2 — Model Calculation

The AI model performs numerical calculations to identify patterns within the image.

A GPU or specialised AI accelerator can execute supported model operations.

#### Stage 3 — Postprocessing

The model produces numerical outputs that must be converted into a useful result.

For example, the CPU may select the most likely object label and display it to the user.

### Complete Image Recognition Workflow

```mermaid
flowchart TD
    A["Camera Captures Image"]

    subgraph PRE["PREPROCESSING"]
        B["Load Image"]
        C["Resize Image"]
        D["Prepare Numerical Input"]

        B --> C --> D
    end

    subgraph CALC["MODEL COMPUTATION"]
        E["GPU or AI Accelerator"]
        F["Neural Network Calculations"]

        E --> F
    end

    subgraph POST["POSTPROCESSING"]
        G["Interpret Model Output"]
        H["Select Object Label"]

        G --> H
    end

    A --> B
    D --> E
    F --> G
    H --> I["Detected Object"]

    style E fill:#16a34a,color:#fff
    style F fill:#16a34a,color:#fff
    style I fill:#9333ea,color:#fff
```

### Processor Responsibilities

| Processor | Example Responsibility |
|---|---|
| CPU | Coordinate the application and prepare input data. |
| GPU | Perform suitable parallel model calculations. |
| AI ASIC | Accelerate supported specialised AI operations. |
| CPU or accelerator | Interpret outputs and produce final results. |

---

## ⏱️ Data Transfer and Synchronisation Overhead

Although multiple processors can cooperate to improve performance, transferring information between them requires time and energy.

### Data Transfer

Information may need to move between:

- Main memory
- CPU
- GPU memory
- AI accelerators
- Output devices

### Synchronisation

Synchronisation ensures that a processing stage does not begin before the required information becomes available.

```mermaid
flowchart LR
    A["CPU Preprocessing"]
    B["Transfer Input Data"]
    C["GPU or ASIC Computation"]
    D["Transfer Results"]
    E["CPU Postprocessing"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style E fill:#2563eb,color:#fff
    style B fill:#ea580c,color:#fff
    style D fill:#ea580c,color:#fff
```

### Worked Example — Complete Pipeline Runtime

Consider the following illustrative execution times.

| Processing Stage | Duration |
|---|---:|
| CPU preprocessing | 10 ms |
| Input data transfer | 5 ms |
| GPU computation | 20 ms |
| Output data transfer | 5 ms |
| CPU postprocessing | 10 ms |
| **Total Runtime** | **50 ms** |

Even though the GPU calculation requires only 20 milliseconds, the complete sequential pipeline requires 50 milliseconds.

$$10 + 5 + 20 + 5 + 10 = 50\text{ ms}$$

If the GPU computation becomes twice as fast:

| Processing Stage | Original | Improved |
|---|---:|---:|
| Preprocessing | 10 ms | 10 ms |
| Input transfer | 5 ms | 5 ms |
| GPU computation | 20 ms | 10 ms |
| Output transfer | 5 ms | 5 ms |
| Postprocessing | 10 ms | 10 ms |
| **Total** | **50 ms** | **40 ms** |

The computational stage becomes twice as fast, but the entire pipeline achieves a speedup of only:

$$\frac{50}{40} = 1.25$$

This demonstrates the importance of evaluating complete system performance.

> [!IMPORTANT]
> Practical performance depends on computation, memory access, data transfers, synchronisation and software efficiency—not processor speed alone.

---

## 🔍 Connecting Everything Together

The three processor architectures represent different approaches to organising computation.

```mermaid
flowchart TD
    A["Computational Workload"]

    A --> B["CPU"]
    A --> C["GPU"]
    A --> D["AI ASIC"]

    B --> E["Flexible Control"]
    C --> F["Parallel Arithmetic"]
    D --> G["Specialised Operations"]

    E --> H["Integrated AI System"]
    F --> H
    G --> H

    H --> I["Performance"]
    H --> J["Energy Efficiency"]
    H --> K["Practical Application"]

    style B fill:#2563eb,color:#fff
    style C fill:#16a34a,color:#fff
    style D fill:#9333ea,color:#fff
    style H fill:#ea580c,color:#fff
```

The effectiveness of an AI system depends on how appropriately these architectures are selected and integrated.

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| CPU | Central Processing Unit; a general-purpose processor. |
| GPU | Graphics Processing Unit; designed for high-throughput parallel computation. |
| ASIC | Application-Specific Integrated Circuit. |
| Core | A processing engine within a chip. |
| Control Flow | The order in which program instructions execute. |
| Serial Processing | Executing tasks one after another. |
| Parallel Processing | Executing multiple tasks simultaneously. |
| Dependency | A requirement for another operation's result. |
| Throughput | Amount of work completed per unit of time. |
| SIMD | Single Instruction, Multiple Data. |
| SIMT | Single Instruction, Multiple Threads. |
| Thread | One sequence of program execution. |
| Warp | A group of threads organised for execution on an NVIDIA GPU. |
| Branch Divergence | Threads within a group following different execution paths. |
| Preprocessing | Preparing raw information for computation. |
| Postprocessing | Converting computational outputs into useful results. |
| Synchronisation | Coordinating operations so required information is available. |
| Data Transfer Overhead | Time and resources required to move information between components. |
| Speedup | The ratio of original execution time to improved execution time. |

---

## 📝 Chapter Recap

- CPUs combine flexibility with several forms of parallelism.
- GPUs suit many large, regular parallel workloads.
- AI ASICs specialise hardware for a supported set of tasks.
- Workload, memory, software, and data movement determine practical performance.

### Additional Key Takeaways

- Serial processing performs tasks sequentially.
- Parallel processing can execute independent tasks simultaneously.
- Dependencies limit achievable parallelism.
- SIMD applies one instruction across multiple data elements.
- SIMT organises parallel execution around groups of threads.
- Branch divergence may reduce GPU utilisation.
- Multiple processor architectures can cooperate within an AI system.
- The fastest individual processor does not necessarily produce the fastest complete system.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 3))
        CPU
            General Computing
            Multiple Cores
            Control Flow
            Flexibility
        GPU
            Parallel Processing
            High Throughput
            Repeated Arithmetic
        ASIC
            Specialisation
            Targeted Efficiency
            Limited Flexibility
        Processing
            Serial
            Parallel
            Dependencies
        Execution Models
            SIMD
                Multiple Data
            SIMT
                Multiple Threads
                Warps
                Branch Divergence
        Processor Cooperation
            Preprocessing
            Calculation
            Postprocessing
        Hardware Selection
            Workload
            Memory
            Power
            Software
            Data Movement
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What are the main differences between CPU, GPU and ASIC architectures?

<details>
<summary><strong>Reveal Answer</strong></summary>

- A CPU supports flexible general-purpose computing and complex control flow.
- A GPU supports high-throughput parallel calculations.
- An ASIC is designed for a particular application or set of specialised operations.

</details>

---

### Question 2

Four independent tasks each require 3 seconds.

Calculate the total execution time when:

1. All four tasks run serially.
2. Four workers execute the tasks simultaneously under ideal conditions.

<details>
<summary><strong>Reveal Answer</strong></summary>

**Serial execution:**

3 + 3 + 3 + 3 = 12 seconds

**Ideal parallel execution:**

3 seconds

**Theoretical speedup:**

12 ÷ 3 = 4×

Actual speedup may be lower due to overhead.

</details>

---

### Question 3

Can a CPU support SIMD operations?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Yes.**

Modern CPUs can support SIMD instructions that apply the same operation to multiple data elements.

SIMD is not exclusive to GPUs.

</details>

---

### Question 4

Apply a SIMD multiplication by 3 to the following vector:

`[2, 4, 6, 8]`

<details>
<summary><strong>Reveal Answer</strong></summary>

- 2 × 3 = 6
- 4 × 3 = 12
- 6 × 3 = 18
- 8 × 3 = 24

**Output:** `[6, 12, 18, 24]`

</details>

---

### Question 5

What is branch divergence, and why can it reduce GPU efficiency?

<details>
<summary><strong>Reveal Answer</strong></summary>

Branch divergence occurs when threads within a group follow different execution paths.

The hardware may execute the different paths while some lanes remain inactive, reducing overall computational utilisation.

</details>

---

### Question 6

Which processor would you initially consider for thousands of independent image-processing calculations?

<details>
<summary><strong>Reveal Answer</strong></summary>

A **GPU** would be a suitable candidate because the workload contains many similar, independent calculations that can potentially be executed in parallel.

However, memory requirements, software compatibility and transfer overhead must also be considered.

</details>

---

### Question 7

Why might a specialised AI ASIC be less suitable when an application changes frequently?

<details>
<summary><strong>Reveal Answer</strong></summary>

An ASIC is designed for particular operations or workloads.

If the application changes significantly, the existing hardware may not efficiently support the new requirements.

This creates a trade-off between specialisation and flexibility.

</details>

---

### Question 8

An AI pipeline requires:

- Preprocessing: 15 ms
- Data transfer: 5 ms
- Model calculation: 30 ms
- Postprocessing: 10 ms

Calculate the total sequential runtime.

<details>
<summary><strong>Reveal Answer</strong></summary>

15 + 5 + 30 + 10 = **60 ms**

The total system runtime includes all processing and communication stages.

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

![Chapter](https://img.shields.io/badge/Chapter-03-blue)
![Topic](https://img.shields.io/badge/Topic-Processor_Architectures-purple)

### Chapter 3 Complete

**FLEXIBILITY → PARALLELISM → SPECIALISATION**

*Different processors, working together towards intelligent computation.*

---

**Previous:** Chapter 2 — Digital Logic & Computer Organisation

**Next:** Chapter 4 — AI Accelerators

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

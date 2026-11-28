
<div align="center">

# ⚙️ Chapter 2: Digital Logic & Computer Organisation

## From Binary Information to Instructions and AI Calculations

![Chapter](https://img.shields.io/badge/Chapter-2-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Digital_Logic-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge)

**BITS → GATES → CIRCUITS → PROCESSOR → AI**

*Discover how simple binary operations become complex AI computations.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Learning Objectives

By the end of this chapter, readers should be able to:

- Represent different kinds of information using bits.
- Explain gates, circuits, and processor components.
- Follow an instruction from memory to its result.
- Connect matrix multiplication to digital hardware.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Binary Information"]
    B["Encoding Information"]
    C["Logic Gates"]
    D["Digital Circuits"]
    E["Processor Components"]
    F["Instruction Set Architecture"]
    G["Program Execution"]
    H["Matrix Multiplication and MAC"]
    I["AI Computation"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

---

## 🔢 Binary: Counting with Two Digits

A number system is a way of writing numbers using digits and place values.

- **Binary** uses only 0 and 1. A bit is one binary digit; eight bits form one byte.
- **Decimal** uses ten digits.
- Example: Binary `1010` represents the decimal number `10`.

### Binary vs Decimal

| Characteristic | Binary | Decimal |
|---|---|---|
| Number system base | Base 2 | Base 10 |
| Available digits | 0, 1 | 0–9 |
| Place values | Powers of 2 | Powers of 10 |
| Common usage | Digital computers | Everyday calculations |

### Understanding Bits and Bytes

```mermaid
flowchart TD
    A["Digital Information"]
    A --> B["Bits"]
    B --> C["0"]
    B --> D["1"]
    B --> E["8 Bits"]
    E --> F["1 Byte"]

    style B fill:#2563eb,color:#fff
    style F fill:#16a34a,color:#fff
```

### Example — Binary to Decimal Conversion

Convert binary `1010` into decimal.

| Binary Place Values | 8 | 4 | 2 | 1 |
|---|:---:|:---:|:---:|:---:|
| Binary digits | 1 | 0 | 1 | 0 |
| Calculated values | 8 | 0 | 2 | 0 |

**Calculation:**

$$1 \times 8 + 0 \times 4 + 1 \times 2 + 0 \times 1 = 10$$

Therefore:

$$1010_2 = 10_{10}$$

### Binary Number Reference

| Decimal | Binary |
|---:|:---:|
| 0 | 0000 |
| 1 | 0001 |
| 2 | 0010 |
| 3 | 0011 |
| 4 | 0100 |
| 5 | 0101 |
| 6 | 0110 |
| 7 | 0111 |
| 8 | 1000 |
| 9 | 1001 |
| 10 | 1010 |

> [!NOTE]
> Computers use binary representations because digital electronic circuits can reliably distinguish between two logical states.

---

## 💾 Encoding Information

Encoding means choosing rules that represent information as bit patterns.

Although humans recognise numbers, letters, images and sounds as different forms of information, computers represent all of them using bits.

### How Different Information Becomes Bits

```mermaid
flowchart LR
    A["Numbers"] --> F["Encoding"]
    B["Text"] --> F
    C["Images"] --> F
    D["Sound"] --> F
    E["Video"] --> F

    F --> G["Binary Representation"]

    G --> H["01001101"]

    style F fill:#9333ea,color:#fff
    style G fill:#2563eb,color:#fff
```

### Types of Digital Information

| Information Type | Representation |
|---|---|
| **Numbers** | Numeric formats representing numerical values. |
| **Text** | Character codes such as ASCII. |
| **Images** | Grids of pixels whose colours are stored as numbers. |
| **Sound** | Numerical samples of a sound signal. |
| **Video** | Sequences of image frames, usually accompanied by audio. |

---

### 🔤 Encoding Text

Computers use character encoding standards to represent letters, numbers and symbols.

**ASCII** is a coding standard that assigns numerical codes to characters.

For example, uppercase `A` has the decimal ASCII code `65`.

| Character | ASCII Decimal | Binary |
|:---:|---:|:---:|
| A | 65 | 01000001 |
| B | 66 | 01000010 |
| C | 67 | 01000011 |

```mermaid
flowchart LR
    A["Character: A"]
    B["ASCII Code: 65"]
    C["Binary: 01000001"]

    A --> B --> C
```

> [!TIP]
> Computers do not store the letter A directly. They store its encoded numerical representation.

---

### 🖼️ Encoding Images

A digital image consists of a grid of **pixels**, or picture elements.

Each pixel contains numerical information representing its colour.

For a common RGB image, each pixel contains three colour components.

```mermaid
flowchart TD
    A["Digital Image"]
    A --> B["Pixel Grid"]
    B --> C["Individual Pixel"]

    C --> D["Red"]
    C --> E["Green"]
    C --> F["Blue"]

    D --> G["Numerical Values"]
    E --> G
    F --> G

    G --> H["Binary Data"]

    style D fill:#dc2626,color:#fff
    style E fill:#16a34a,color:#fff
    style F fill:#2563eb,color:#fff
```

### Example — RGB Colour Representation

| Colour | Red | Green | Blue |
|---|---:|---:|---:|
| Red | 255 | 0 | 0 |
| Green | 0 | 255 | 0 |
| Blue | 0 | 0 | 255 |
| White | 255 | 255 | 255 |
| Black | 0 | 0 | 0 |

In a standard 8-bit-per-channel RGB representation, each colour component uses 8 bits.

Therefore, one RGB pixel requires:

$$8 + 8 + 8 = 24\text{ bits}$$

This is equivalent to 3 bytes per pixel before compression or additional information.

---

### 🎵 Encoding Sound

Audio sampling measures a sound signal at regular time intervals.

Each measurement becomes a numerical value that can be represented digitally.

```mermaid
flowchart LR
    A["Original Sound"]
    B["Microphone"]
    C["Audio Sampling"]
    D["Numerical Measurements"]
    E["Binary Data"]

    A --> B --> C --> D --> E
```

### Sound Representation Process

1. A microphone captures the sound signal.
2. The signal is sampled at regular intervals.
3. Each sampled measurement is represented numerically.
4. The numerical values are stored as bits.

---

### 🎬 Encoding Video

Video represents changing images as a sequence of frames, usually with audio.

```mermaid
flowchart LR
    A["Frame 1"]
    B["Frame 2"]
    C["Frame 3"]
    D["Frame 4"]

    A --> B --> C --> D
    D --> E["Continuous Video"]
```

Displaying image frames in rapid succession creates the appearance of continuous movement.

---

### 📦 Data Compression

**Compression** reduces the number of bits needed to represent information.

There are two major categories of compression.

| Characteristic | Lossless Compression | Lossy Compression |
|---|---|---|
| Original data | Fully preserved | Some detail discarded |
| Data recovery | Exact reconstruction | Approximate reconstruction |
| Typical compression | Depends on data redundancy | Often allows smaller files |
| Common examples | ZIP, PNG | JPEG, MP3 |

```mermaid
flowchart TD
    A["Original Data"]
    A --> B["Lossless Compression"]
    A --> C["Lossy Compression"]

    B --> D["Smaller Representation"]
    C --> E["Reduced Detail"]

    D --> F["Exact Reconstruction"]
    E --> G["Approximate Reconstruction"]

    style F fill:#16a34a,color:#fff
    style G fill:#ea580c,color:#fff
```

> [!IMPORTANT]
> Lossless compression preserves the original data, while lossy compression sacrifices some detail to reduce storage requirements.

---

## 🔌 Logic Gates: Rules for Bits

A logic gate is a circuit that produces an output bit from input bits using a rule.

Boolean logic works with two logical values, represented here by:

- `0` — False
- `1` — True

Logic gates are fundamental building blocks of digital computing systems.

### Main Logic Gates

| Gate | Operation | Output Rule |
|---|---|---|
| AND | Logical conjunction | Output is 1 only when both inputs are 1. |
| OR | Logical disjunction | Output is 1 when at least one input is 1. |
| XOR | Exclusive OR | Output is 1 when the two inputs differ. |
| NOT | Logical negation | Reverses the input value. |

---

### AND Gate

The AND gate produces an output of 1 only when both input values are 1.

```mermaid
flowchart LR
    A["Input A: 1"] --> G["AND"]
    B["Input B: 1"] --> G
    G --> C["Output: 1"]

    style G fill:#2563eb,color:#fff
```

**Example:** A security system requires both a valid access card and supervisor approval before allowing entry.

---

### OR Gate

The OR gate produces an output of 1 when at least one input is 1.

```mermaid
flowchart LR
    A["Input A: 1"] --> G["OR"]
    B["Input B: 0"] --> G
    G --> C["Output: 1"]

    style G fill:#16a34a,color:#fff
```

**Example:** An alarm is activated when either a door sensor or a window sensor detects an intrusion.

---

### XOR Gate

The XOR gate produces an output of 1 when its two input bits differ.

```mermaid
flowchart LR
    A["Input A: 0"] --> G["XOR"]
    B["Input B: 1"] --> G
    G --> C["Output: 1"]

    style G fill:#9333ea,color:#fff
```

XOR is particularly useful in binary arithmetic.

---

### NOT Gate

The NOT gate reverses one input.

```mermaid
flowchart LR
    A["Input: 1"] --> G["NOT"]
    G --> B["Output: 0"]

    style G fill:#ea580c,color:#fff
```

### NOT Gate Truth Table

| Input | Output |
|:---:|:---:|
| 0 | 1 |
| 1 | 0 |

---

### Combined Logic Gate Truth Table

| Input A | Input B | AND | OR | XOR |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

### Easy Way to Remember

| Gate | Memory Aid |
|---|---|
| AND | Both must be true. |
| OR | At least one must be true. |
| XOR | Exactly one must be true. |
| NOT | Reverse the input. |

> [!TIP]
> Understanding logic gate truth tables makes it easier to understand how processors perform calculations and make logical decisions.

---

## 🏗️ From Gates to a Digital Circuit

A digital circuit connects logic gates to process or store bit values.

Individual gates perform simple logical operations, while combinations of gates can perform increasingly complex computational tasks.

### From Simple Gates to Complex Computing

```mermaid
flowchart TD
    A["Binary Inputs"]
    A --> B["Logic Gates"]
    B --> C["Digital Circuits"]
    C --> D["Arithmetic Circuits"]
    C --> E["Storage Circuits"]

    D --> F["Processor"]
    E --> F

    F --> G["Computational Operations"]

    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#16a34a,color:#fff
```

---

### Half Adder

A **half adder** is a digital circuit that adds two binary input bits.

It produces two outputs:

- **SUM:** The resulting bit.
- **CARRY:** The extra value passed to the next binary position.

The half adder uses two logic gates:

| Gate | Function |
|---|---|
| XOR | Produces the sum bit. |
| AND | Produces the carry bit. |

### Half Adder Circuit Diagram

```mermaid
flowchart LR
    A["Input A"]
    B["Input B"]

    A --> X["XOR Gate"]
    B --> X

    A --> Y["AND Gate"]
    B --> Y

    X --> S["SUM"]
    Y --> C["CARRY"]

    style X fill:#9333ea,color:#fff
    style Y fill:#2563eb,color:#fff
    style S fill:#16a34a,color:#fff
    style C fill:#ea580c,color:#fff
```

### Half Adder Truth Table

| Input A | Input B | Sum (XOR) | Carry (AND) |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### Worked Example — Adding 1 + 1

When both inputs are 1:

```text
    1
  + 1
  ---
   10
```

The circuit produces:

- **SUM:** 0
- **CARRY:** 1

```mermaid
flowchart LR
    A["A = 1"]
    B["B = 1"]

    A --> X["XOR"]
    B --> X

    A --> Y["AND"]
    B --> Y

    X --> S["SUM = 0"]
    Y --> C["CARRY = 1"]

    S --> R["Binary Result = 10"]
    C --> R

    style R fill:#16a34a,color:#fff
```

> [!IMPORTANT]
> Binary 1 + 1 equals 10, which represents the decimal value 2.

### Why Half Adders Matter

Half adders demonstrate how arithmetic operations can be implemented using simple logic gates.

More complex arithmetic circuits combine multiple gates and adders to process larger binary numbers.

---

## 🖥️ Processor Components

A processor consists of several interconnected components that work together to execute program instructions.

### Main Processor Components

| Component | Definition |
|---|---|
| **CPU** | Central Processing Unit: a processor that executes program instructions. |
| **ALU** | Arithmetic Logic Unit: performs arithmetic and logical comparisons. |
| **Registers** | Small, fast storage locations inside a processor. |
| **Control Unit** | Directs the steps needed to execute instructions. |

### Simplified Processor Architecture

```mermaid
flowchart TD
    M["Main Memory"]

    subgraph CPU["CENTRAL PROCESSING UNIT"]
        CU["Control Unit"]
        R["Registers"]
        ALU["Arithmetic Logic Unit"]

        CU -. "Control Signals" .-> R
        CU -. "Control Signals" .-> ALU

        R -->|"Input Values"| ALU
        ALU -->|"Results"| R
    end

    M -->|"Instructions"| CU
    M <-->|"Data"| R

    style CU fill:#2563eb,color:#fff
    style R fill:#9333ea,color:#fff
    style ALU fill:#ea580c,color:#fff
```

### Responsibilities of Each Component

#### Control Unit

- Interprets program instructions.
- Coordinates processor operations.
- Directs the movement of information.

#### Arithmetic Logic Unit (ALU)

- Performs arithmetic operations.
- Performs logical operations.
- Produces computational results.

#### Registers

- Temporarily hold numerical values.
- Store intermediate calculation results.
- Provide fast access to frequently needed information.

### Processor Cooperation

```mermaid
flowchart LR
    A["Instruction from Memory"]
    B["Control Unit"]
    C["Registers"]
    D["ALU"]
    E["Result"]

    A --> B --> C --> D --> E
```

> [!NOTE]
> The Control Unit directs the operation, the registers hold the working values, and the ALU performs the calculation.

---

## 📜 ISA: The Instructions Hardware Understands

**ISA** means **Instruction Set Architecture**.

It defines the software-visible rules for:

- Instructions
- Registers
- Memory access

The ISA provides an interface between software and processor hardware.

### Software-to-Hardware Relationship

```mermaid
flowchart TD
    A["Application Software"]
    B["Machine Instructions"]
    C["Instruction Set Architecture"]
    D["Processor Implementation"]
    E["Digital Circuits"]

    A --> B --> C --> D --> E

    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
```

### Common Instructions

| Instruction | Purpose | Operation |
|---|---|---|
| `LOAD` | Read data | Copies data from memory into a register. |
| `ADD` | Perform arithmetic | Adds numerical values. |
| `STORE` | Save data | Copies data from a register into memory. |

### LOAD and STORE Operations

```mermaid
flowchart LR
    A["Main Memory"]
    B["Processor Register"]

    A -->|"LOAD"| B
    B -->|"STORE"| A

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
```

### ADD Operation

```mermaid
flowchart LR
    A["Register 1"]
    B["Register 2"]

    A --> C["ALU: ADD"]
    B --> C

    C --> D["Result Register"]

    style C fill:#ea580c,color:#fff
    style D fill:#16a34a,color:#fff
```

> [!IMPORTANT]
> The ISA defines the instructions that software can use, while the processor's internal architecture determines how those instructions are executed.

---

## 🔄 A Simple Computer Executes 2 + 3

A program is a sequence of instructions.

The **program counter (PC)** is a register that tracks the address of an instruction.

A processor repeatedly follows the instruction cycle:

1. **Fetch:** Retrieves an instruction from memory.
2. **Decode:** Identifies what the instruction requests.
3. **Execute:** Performs the requested work.

### Fetch–Decode–Execute Cycle

```mermaid
flowchart LR
    A["FETCH"]
    B["DECODE"]
    C["EXECUTE"]

    A --> B --> C
    C -->|"Next Instruction"| A

    style A fill:#2563eb,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#16a34a,color:#fff
```

### Worked Example — Calculate 2 + 3

The processor performs the calculation using a sequence of instructions.

The following instructions are simplified illustrations rather than the exact assembly syntax of a particular processor.

```text
LOAD R1, [A]
LOAD R2, [B]
ADD R3, R1, R2
STORE [RESULT], R3
```

Assume that memory location A contains 2 and memory location B contains 3.

### Step-by-Step Execution

| Step | Instruction | Operation | Result |
|:---:|---|---|---|
| 1 | `LOAD R1, [A]` | Load 2 into Register 1 | R1 = 2 |
| 2 | `LOAD R2, [B]` | Load 3 into Register 2 | R2 = 3 |
| 3 | `ADD R3, R1, R2` | Add the two values | R3 = 5 |
| 4 | `STORE [RESULT], R3` | Store the result in memory | Result = 5 |

### Data Movement Diagram

```mermaid
flowchart TD
    A["Memory: Value 2"]
    B["Memory: Value 3"]

    A -->|"LOAD"| C["Register R1 = 2"]
    B -->|"LOAD"| D["Register R2 = 3"]

    C --> E["ALU: 2 + 3"]
    D --> E

    E --> F["Register R3 = 5"]
    F -->|"STORE"| G["Memory: Result = 5"]

    style E fill:#ea580c,color:#fff
    style F fill:#16a34a,color:#fff
    style G fill:#16a34a,color:#fff
```

### Program Counter and Instruction Sequence

```mermaid
flowchart TD
    A["Program Counter"]
    A --> B["Instruction 1: LOAD"]
    B --> C["Instruction 2: LOAD"]
    C --> D["Instruction 3: ADD"]
    D --> E["Instruction 4: STORE"]
    E --> F["Calculation Complete"]
```

### Final Result

$$2 + 3 = 5$$

Although this calculation appears simple, it demonstrates the fundamental process used by computers to execute more complex programs.

---

## 🧠 Matrix Multiplication and MAC

Artificial intelligence systems often require large numbers of mathematical calculations.

Matrix multiplication is particularly important in many neural network architectures.

### What Is a Matrix?

A **matrix** is a rectangular table of numbers.

For example:

$$
A =
\begin{bmatrix}
2 & 4 \\
1 & 3
\end{bmatrix}
$$

A matrix contains rows and columns.

### Matrix Multiplication

Matrix multiplication combines a row from one matrix with a column from another.

Each output element is calculated by multiplying corresponding values and adding their products.

### Worked Example — Row × Column

Given the row:

$$
\begin{bmatrix}
2 & 4
\end{bmatrix}
$$

And the column:

$$
\begin{bmatrix}
3 \\
5
\end{bmatrix}
$$

The calculation is:

$$(2 \times 3) + (4 \times 5)$$

$$= 6 + 20$$

$$= 26$$

### Visualising the Calculation

```mermaid
flowchart TD
    A["Row: 2, 4"]
    B["Column: 3, 5"]

    A --> C["2 × 3"]
    B --> C

    A --> D["4 × 5"]
    B --> D

    C --> E["6"]
    D --> F["20"]

    E --> G["Addition"]
    F --> G

    G --> H["Result = 26"]

    style C fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#9333ea,color:#fff
    style H fill:#16a34a,color:#fff
```

---

### Multiply-Accumulate (MAC)

**MAC** means **Multiply-Accumulate**.

A MAC operation multiplies two values and adds their product to a running total.

The basic operation is:

$$Accumulator \leftarrow Accumulator + (A \times B)$$

### MAC Architecture

```mermaid
flowchart LR
    A["Input A"]
    B["Input B"]

    A --> M["Multiplier"]
    B --> M

    M --> S["Adder"]

    S --> R["Accumulator Register"]
    R -->|"Previous Total"| S

    R --> O["Current Result"]

    style M fill:#2563eb,color:#fff
    style S fill:#9333ea,color:#fff
    style R fill:#ea580c,color:#fff
    style O fill:#16a34a,color:#fff
```

### Step-by-Step MAC Calculation

| Step | Operation | Product | Running Total |
|:---:|---|---:|---:|
| 0 | Initialise accumulator | — | 0 |
| 1 | 2 × 3 | 6 | 6 |
| 2 | 4 × 5 | 20 | 26 |

### MAC Calculation Flow

```mermaid
flowchart TD
    A["Initial Accumulator = 0"]
    B["Multiply 2 × 3 = 6"]
    C["Accumulate: 0 + 6 = 6"]
    D["Multiply 4 × 5 = 20"]
    E["Accumulate: 6 + 20 = 26"]
    F["Final Result = 26"]

    A --> B --> C --> D --> E --> F

    style B fill:#2563eb,color:#fff
    style D fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

The same process is repeated for other row-column pairs during matrix multiplication.

---

### Why MAC Operations Matter for AI

Many AI models perform repeated matrix and vector calculations.

These computations can be broken down into multiplication and accumulation operations.

```mermaid
flowchart TD
    A["Artificial Intelligence Model"]
    B["Neural Network Layers"]
    C["Matrix and Vector Operations"]
    D["Multiply-Accumulate Operations"]
    E["Digital Arithmetic Circuits"]
    F["Logic Gates"]
    G["Binary Information"]

    A --> B --> C --> D --> E --> F --> G

    style A fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#ea580c,color:#fff
    style F fill:#0891b2,color:#fff
```

> [!IMPORTANT]
> Complex AI calculations ultimately depend on fundamental digital operations. Multiply-accumulate operations provide an important connection between neural network mathematics and physical computing hardware.

---

## 🔗 Connecting Everything Together

This chapter demonstrates how simple binary information becomes meaningful computational results.

### From Bits to Artificial Intelligence

```mermaid
flowchart TD
    A["BITS<br/>Represent Information"]
    B["LOGIC GATES<br/>Apply Logical Rules"]
    C["DIGITAL CIRCUITS<br/>Perform Computation"]
    D["PROCESSOR<br/>Execute Instructions"]
    E["ISA<br/>Software-Hardware Interface"]
    F["MAC OPERATIONS<br/>Multiply and Accumulate"]
    G["AI COMPUTATION<br/>Process Model Calculations"]

    A --> B --> C --> D
    E -. "Defines Instructions" .-> D
    D --> F --> G

    style A fill:#2563eb,color:#fff
    style B fill:#0891b2,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#9333ea,color:#fff
    style F fill:#ea580c,color:#fff
    style G fill:#16a34a,color:#fff
```

| Level | Main Function |
|---|---|
| Binary information | Represents data using 0 and 1. |
| Logic gates | Process individual bits. |
| Digital circuits | Combine logical operations. |
| Processor components | Coordinate and execute computations. |
| Instruction Set Architecture | Defines software-visible instructions and rules. |
| MAC operations | Perform repeated mathematical calculations. |
| AI systems | Use computational operations to process models and information. |

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Bit | A binary digit represented by 0 or 1. |
| Byte | A collection of eight bits. |
| Binary | A base-2 number system. |
| Encoding | Representing information using agreed rules. |
| ASCII | A character encoding standard. |
| Pixel | An individual picture element in a digital image. |
| Sampling | Measuring a signal at regular time intervals. |
| Compression | Reducing the number of bits needed to represent data. |
| Boolean Logic | Logic based on two logical values. |
| Logic Gate | A circuit that performs a logical operation. |
| Half Adder | A digital circuit that adds two binary bits. |
| CPU | Central Processing Unit. |
| ALU | Arithmetic Logic Unit. |
| Register | A small, fast storage location inside a processor. |
| Control Unit | The processor component that directs instruction execution. |
| ISA | Instruction Set Architecture. |
| Program Counter | A register that tracks an instruction address. |
| Matrix | A rectangular table of numbers. |
| MAC | Multiply-Accumulate operation. |
| Accumulator | A storage location that holds a running computational total. |

---

## 📝 Chapter Recap

- Bits represent numbers and other data through agreed encodings.
- Gates combine into circuits that calculate and store information.
- The control unit, registers, and ALU cooperate to execute ISA instructions.
- AI matrix calculations reduce to repeated multiply-accumulate operations.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 2))
        Binary Information
            Bits
            Bytes
            Place Values
        Encoding
            Numbers
            Text
            Images
            Sound
            Video
            Compression
        Logic Gates
            AND
            OR
            XOR
            NOT
        Digital Circuits
            Half Adder
            Sum
            Carry
        Processor
            CPU
            ALU
            Registers
            Control Unit
        ISA
            LOAD
            ADD
            STORE
        Instruction Cycle
            Fetch
            Decode
            Execute
        AI Computation
            Matrix Multiplication
            MAC Operations
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

Convert binary `1101` into decimal.

<details>
<summary><strong>Reveal Answer</strong></summary>

1 × 8 + 1 × 4 + 0 × 2 + 1 × 1 = **13**

</details>

### Question 2

What is the output of an XOR gate when both inputs are 1?

<details>
<summary><strong>Reveal Answer</strong></summary>

**0.**

An XOR gate produces an output of 1 only when its two inputs differ.

</details>

### Question 3

Which two logic gates are used in a half adder?

<details>
<summary><strong>Reveal Answer</strong></summary>

- XOR produces the sum bit.
- AND produces the carry bit.

</details>

### Question 4

What is the difference between LOAD and STORE?

<details>
<summary><strong>Reveal Answer</strong></summary>

- LOAD copies data from memory into a register.
- STORE copies data from a register into memory.

</details>

### Question 5

Calculate the result of the following row-column multiplication:

Row: `[3, 2]`

Column: `[4, 5]`

<details>
<summary><strong>Reveal Answer</strong></summary>

(3 × 4) + (2 × 5)

= 12 + 10

= **22**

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

![Chapter](https://img.shields.io/badge/Chapter-02-blue)
![Topic](https://img.shields.io/badge/Digital_Logic-Computer_Organisation-purple)

### Chapter 2 Complete

**BITS → GATES → CIRCUITS → INTELLIGENCE**

*From simple binary operations to the foundations of artificial intelligence.*

---

**Previous:** Chapter 1 — Introduction to Computer Hardware for AI

**Next:** Chapter 3 — CPU, GPU & ASIC Architectures

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

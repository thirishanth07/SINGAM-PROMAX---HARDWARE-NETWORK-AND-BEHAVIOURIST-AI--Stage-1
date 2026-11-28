
<div align="center">

# 🌐 Chapter 6: Networks, Internet & Security

## Connecting Devices, Exchanging Information and Establishing Digital Trust

![Chapter](https://img.shields.io/badge/Chapter-6-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Networks_and_Security-purple?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-3-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-green?style=for-the-badge)

**CONNECT → COMMUNICATE → PROTECT → TRUST**

*Understanding how intelligent systems communicate in a connected world.*

### 🦁 SINGAM PROMAX

</div>

---

## 📌 Overview

This chapter explores three fundamental areas of modern computer communication.

| Module | Learning Area | Main Focus |
|:---:|---|---|
| 01 | Network Fundamentals | Network classifications, devices and topologies |
| 02 | Internet Fundamentals | TCP/IP, DNS and the World Wide Web |
| 03 | Security Essentials | Privacy, authentication, integrity and digital trust |

---

## 🎯 Learning Objectives

By the end of this chapter, readers should be able to:

- Explain the purpose and fundamental components of computer networks.
- Distinguish between PAN, LAN, MAN and WAN.
- Identify the functions of common networking devices.
- Compare star, mesh and bus network topologies.
- Explain the relationship between the Internet and the World Wide Web.
- Describe the four layers of the TCP/IP model.
- Explain how IP addresses, packets, routers and DNS support communication.
- Trace a web request from a browser to a server.
- Understand fundamental cybersecurity goals and protection mechanisms.
- Identify common cybersecurity threats and appropriate defensive measures.

---

## 🗺️ Chapter Roadmap

```mermaid
flowchart TD
    A["Networks, Internet and Security"]

    A --> B["MODULE 01: Network Fundamentals"]
    A --> C["MODULE 02: Internet Fundamentals"]
    A --> D["MODULE 03: Security Essentials"]

    B --> B1["Network Classifications"]
    B1 --> B2["Network Devices"]
    B2 --> B3["Network Topologies"]

    C --> C1["TCP/IP Model"]
    C1 --> C2["IP, Packets and Routers"]
    C2 --> C3["DNS and Web Requests"]

    D --> D1["Security Goals"]
    D1 --> D2["Digital Trust"]
    D2 --> D3["Threats and Defences"]

    B3 --> E["Connected Intelligent Systems"]
    C3 --> E
    D3 --> E

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

---

# 📡 MODULE 01 — NETWORK FUNDAMENTALS

<div align="center">

![Module](https://img.shields.io/badge/Module-01-blue?style=for-the-badge)

*How devices connect and exchange information.*

</div>

---

## 🔗 What Is a Network?

A **network** consists of connected devices that share data and resources.

These devices communicate through physical or wireless connections using agreed communication rules.

- **Links** may be wired, wireless or both.
- **Protocols** define the rules of communication.

### Basic Network Architecture

```mermaid
flowchart TD
    A["Desktop Computer"]
    B["Laptop"]
    C["Smartphone"]
    D["Printer"]
    E["Network"]

    A <--> E
    B <--> E
    C <--> E
    D <--> E

    E <--> F["Shared Resources"]
    E <--> G["Internet"]

    style E fill:#2563eb,color:#fff
    style F fill:#16a34a,color:#fff
    style G fill:#9333ea,color:#fff
```

### Why Networks Are Important

| Function | Example |
|---|---|
| Data sharing | Transferring files between computers |
| Resource sharing | Multiple users accessing a network printer |
| Communication | Sending messages and conducting video calls |
| Remote access | Accessing information stored on another computer |
| Connected intelligence | Sensors exchanging information with AI systems |

> [!IMPORTANT]
> A network requires more than connected devices. Communication protocols are necessary to ensure that devices exchange and interpret information correctly.

---

## 🌍 Network Classifications

Networks can be classified according to their geographical coverage and intended purpose.

### Main Network Categories

| Type | Full Name | Definition | Example |
|:---:|---|---|---|
| **PAN** | Personal Area Network | Devices near one person. | Bluetooth earbuds |
| **LAN** | Local Area Network | Devices in a home, school or office. | Home Wi-Fi network |
| **MAN** | Metropolitan Area Network | Connections across a city or large urban area. | City-wide broadband |
| **WAN** | Wide Area Network | Links across countries or long distances. | The Internet as a global network of networks |

### Network Coverage Progression

```mermaid
flowchart LR
    A["PAN<br/>Personal Devices"]
    B["LAN<br/>Home or Building"]
    C["MAN<br/>City or Urban Area"]
    D["WAN<br/>Countries and Global Connections"]

    A --> B --> C --> D

    style A fill:#0891b2,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
```

*Conceptual progression from small personal networks to large geographical networks.*

---

### Personal Area Network (PAN)

A PAN connects devices within an individual's immediate surroundings.

Common examples include:

- Smartphones
- Bluetooth earbuds
- Smartwatches
- Wireless accessories

```mermaid
flowchart TD
    A["Smartphone"]

    A <-->|"Bluetooth"| B["Wireless Earbuds"]
    A <-->|"Bluetooth"| C["Smartwatch"]
    A <-->|"Bluetooth"| D["Wireless Speaker"]

    style A fill:#2563eb,color:#fff
```

---

### Local Area Network (LAN)

A LAN connects devices within a limited local area, such as a home, school or office.

```mermaid
flowchart TD
    A["Local Network"]

    A <--> B["Desktop Computer"]
    A <--> C["Laptop"]
    A <--> D["Network Printer"]
    A <--> E["Smartphone"]

    style A fill:#2563eb,color:#fff
```

A LAN can operate without an Internet connection, although many LANs are connected to the Internet through a router.

---

### Metropolitan Area Network (MAN)

A MAN connects networks across a city or large urban area.

```mermaid
flowchart TD
    A["Metropolitan Network"]

    A <--> B["University Network"]
    A <--> C["Office Network"]
    A <--> D["Government Network"]
    A <--> E["Other Local Networks"]

    style A fill:#9333ea,color:#fff
```

A MAN may connect several local networks through shared metropolitan communication infrastructure.

---

### Wide Area Network (WAN)

A WAN connects networks across large geographical distances.

```mermaid
flowchart LR
    A["Local Network A"]
    B["Wide Area Network"]
    C["Local Network B"]
    D["Local Network C"]

    A <--> B
    B <--> C
    B <--> D

    style B fill:#ea580c,color:#fff
```

The Internet is a global interconnected collection of networks spanning many geographical regions.

### Quick Comparison

| Characteristic | PAN | LAN | MAN | WAN |
|---|---|---|---|---|
| Typical coverage | Personal | Local | Metropolitan | Long-distance |
| Example | Bluetooth | School network | City network | Global communication |
| Common purpose | Personal connectivity | Resource sharing | Connecting local networks | Connecting distant networks |

> [!TIP]
> Remember the geographical progression: Personal → Local → Metropolitan → Wide Area.

---

## 🧱 Network Building Blocks

A functioning network needs nodes, links and communication rules.

### Main Network Components

| Component | Description | Examples |
|---|---|---|
| **Endpoints** | Devices that send or receive information. | Computers, phones, printers and servers |
| **Media** | Physical or wireless methods of carrying signals. | Ethernet cables, fibre optics and radio waves |
| **Networking devices** | Equipment that connects devices or network segments. | Switches, routers and access points |
| **Protocols** | Rules that define how communication occurs. | IP, TCP, HTTP |

### Communication Model

```mermaid
flowchart LR
    A["Sender"]
    B["Networking Device"]
    C["Communication Medium"]
    D["Networking Device"]
    E["Receiver"]

    A --> B --> C --> D --> E

    F["Communication Protocols"] -.-> A
    F -.-> E

    style A fill:#2563eb,color:#fff
    style E fill:#16a34a,color:#fff
    style F fill:#9333ea,color:#fff
```

---

### Wired vs Wireless Communication

| Characteristic | Wired Communication | Wireless Communication |
|---|---|---|
| Transmission medium | Physical cables | Radio waves |
| Examples | Ethernet and fibre optics | Wi-Fi and Bluetooth |
| Mobility | Limited by physical connections | Supports mobile devices |
| Installation | Requires physical cabling | Requires wireless coverage |
| Performance | Depends on cable and equipment | Depends on signal and interference |

Both wired and wireless communication can be used within the same network.

---

## ⚙️ Know Your Devices

Different networking devices perform different communication functions.

### Network Device Comparison

| Device | Main Function |
|---|---|
| **Modem** | Provides access to a service-provider link in many setups. |
| **Switch** | Connects devices within a local network and forwards frames. |
| **Router** | Forwards packets between IP networks, often connecting a LAN to the Internet. |
| **Access Point** | Connects wireless clients to a network using Wi-Fi. |

---

### Modem

A modem provides access to a service-provider connection in many network installations.

```mermaid
flowchart LR
    A["Service Provider"]
    B["Modem"]
    C["Router"]
    D["Local Network"]

    A <--> B <--> C <--> D

    style B fill:#2563eb,color:#fff
```

The exact equipment required depends on the access technology. For example, fibre networks may use an optical network terminal rather than a conventional modem.

---

### Switch

A switch connects devices within a local network.

It forwards Ethernet frames towards their appropriate destinations.

```mermaid
flowchart TD
    S["Network Switch"]

    A["Computer A"] <--> S
    B["Computer B"] <--> S
    C["Printer"] <--> S
    D["Server"] <--> S

    style S fill:#2563eb,color:#fff
```

---

### Router

A router forwards IP packets between different networks.

```mermaid
flowchart LR
    A["Local Network"]
    B["Router"]
    C["External IP Network"]

    A <--> B <--> C

    style B fill:#9333ea,color:#fff
```

A home router commonly connects a household LAN to an Internet service.

---

### Wireless Access Point

An access point connects wireless clients to a network using Wi-Fi.

```mermaid
flowchart TD
    A["Wired Local Network"]
    B["Wireless Access Point"]

    A <--> B

    B <-->|"Wi-Fi"| C["Smartphone"]
    B <-->|"Wi-Fi"| D["Laptop"]
    B <-->|"Wi-Fi"| E["Tablet"]

    style B fill:#0891b2,color:#fff
```

---

### Complete Home Network Example

```mermaid
flowchart TD
    A["Internet"]
    B["Modem or Provider Access Device"]
    C["Router"]
    D["Network Switch"]
    E["Wireless Access Point"]

    A <--> B <--> C

    C <--> D
    C <--> E

    D <--> F["Desktop Computer"]
    D <--> G["Network Printer"]

    E <-->|"Wi-Fi"| H["Laptop"]
    E <-->|"Wi-Fi"| I["Smartphone"]
    E <-->|"Wi-Fi"| J["IoT Device"]

    style A fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#ea580c,color:#fff
```

> [!NOTE]
> Many home networking products combine modem, router, switch and wireless access-point functions into a single device. These functions remain conceptually different.

---

## 🕸️ Network Topologies

A **network topology** describes how devices and communication links are arranged.

Different topologies influence network reliability, cost, complexity and performance.

---

### ⭐ Star Topology

In a star topology, devices connect to a central switch or hub.

```mermaid
flowchart TD
    A["Central Switch"]

    A <--> B["Device 1"]
    A <--> C["Device 2"]
    A <--> D["Device 3"]
    A <--> E["Device 4"]
    A <--> F["Device 5"]

    style A fill:#2563eb,color:#fff
```

| Advantages | Limitations |
|---|---|
| Easy to manage | Central equipment is important |
| Individual devices can be added easily | Requires separate connections to the central device |
| Failure of one individual link usually affects only that device | Central switch failure may disrupt the entire network |

---

### 🕸️ Mesh Topology

In a mesh topology, nodes use multiple communication links.

These links can provide alternative routes when a connection becomes unavailable.

```mermaid
flowchart TD
    A["Node A"] <--> B["Node B"]
    A <--> C["Node C"]
    A <--> D["Node D"]

    B <--> C
    B <--> D
    C <--> D

    style A fill:#9333ea,color:#fff
    style B fill:#9333ea,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#9333ea,color:#fff
```

*Illustration of a fully connected four-node mesh.*

| Advantages | Limitations |
|---|---|
| Alternative communication paths | Greater design complexity |
| Potentially improved reliability | Additional communication resources |
| Can support resilient connectivity | More difficult configuration and management |

---

### 🚌 Bus Topology

In a bus topology, devices share a common communication line.

```mermaid
flowchart TD
    subgraph DEVICES["Connected Devices"]
        direction LR
        A["Device 1"]
        B["Device 2"]
        C["Device 3"]
        D["Device 4"]
    end

    A <--> E["Shared Communication Bus"]
    B <--> E
    C <--> E
    D <--> E

    style E fill:#ea580c,color:#fff
```

| Advantages | Limitations |
|---|---|
| Simple basic structure | Shared communication capacity |
| Can require less cabling in certain designs | Backbone failures may affect many devices |
| Suitable for selected simple systems | Contention can reduce performance |

---

### Network Topology Comparison

| Topology | Description | Main Advantage | Main Limitation |
|---|---|---|---|
| **Star** | Devices connect to a central switch or hub. | Easy management | Dependence on central equipment |
| **Mesh** | Nodes communicate through multiple links. | Alternative communication paths | Complexity |
| **Bus** | Devices share a common communication line. | Simple structure | Shared capacity and backbone failures |

### Topology Selection Framework

```mermaid
flowchart TD
    A["Network Requirements"]

    A --> B["Management and Simplicity"]
    A --> C["Reliability and Alternate Paths"]
    A --> D["Shared Communication Structure"]

    B --> E["Consider Star"]
    C --> F["Consider Mesh"]
    D --> G["Consider Bus"]

    E --> H["Evaluate Cost and Performance"]
    F --> H
    G --> H

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style H fill:#16a34a,color:#fff
```

> [!IMPORTANT]
> No single network topology is ideal for every application. The choice depends on reliability, communication requirements, available resources and design complexity.

---

### ✅ Module 01 Checkpoint

- Networks connect devices to share information and resources.
- Protocols define communication rules.
- PAN, LAN, MAN and WAN represent different geographical scopes.
- Switches, routers, modems and access points perform different functions.
- Network topologies determine how devices and links are organised.

---

# 🌍 MODULE 02 — INTERNET FUNDAMENTALS

<div align="center">

![Module](https://img.shields.io/badge/Module-02-purple?style=for-the-badge)

*Understanding how information travels across interconnected networks.*

</div>

---

## 🖥️ Internet vs World Wide Web

Although the terms are often used interchangeably, the Internet and the World Wide Web are different concepts.

### Internet

The **Internet** is a global system of interconnected networks.

It supports many communication services, including:

- Email
- Online games
- File transfers
- Video communication
- Web services

### World Wide Web

The **World Wide Web** is a service operating on the Internet.

It consists of linked pages and resources that users commonly access through web browsers.

### Internet Services Architecture

```mermaid
flowchart TD
    A["THE INTERNET"]

    A --> B["World Wide Web"]
    A --> C["Email"]
    A --> D["Online Gaming"]
    A --> E["File Transfers"]
    A --> F["Video Communication"]

    B --> G["Websites"]
    B --> H["Web Applications"]
    B --> I["Online Resources"]

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
```

### Internet vs Web Comparison

| Characteristic | Internet | World Wide Web |
|---|---|---|
| Definition | Global interconnected network infrastructure | A service operating on the Internet |
| Purpose | Supports communication between networks | Provides access to linked pages and resources |
| Technologies | IP, TCP, UDP and networking infrastructure | HTTP, HTTPS, browsers and web servers |
| Examples | Email, gaming and web communication | Websites and web applications |

> [!TIP]
> Think of the Internet as the communication infrastructure and the Web as one of the services that uses it.

---

## 📚 The TCP/IP Model

The **TCP/IP model** organises network communication into four layers.

Each layer has a different responsibility.

### Four-Layer TCP/IP Architecture

```mermaid
flowchart TD
    A["LAYER 4 — APPLICATION<br/>HTTP, DNS, Email"]
    B["LAYER 3 — TRANSPORT<br/>TCP, UDP"]
    C["LAYER 2 — INTERNET<br/>IP Addressing and Routing"]
    D["LAYER 1 — LINK<br/>Ethernet, Wi-Fi"]

    A <--> B
    B <--> C
    C <--> D

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#16a34a,color:#fff
```

### TCP/IP Layer Functions

| Layer | Main Responsibility | Examples |
|:---:|---|---|
| **Application** | Provides communication services to applications. | HTTP, DNS, email protocols |
| **Transport** | Supports communication between applications. | TCP, UDP |
| **Internet** | Provides IP addressing and routing between networks. | IP |
| **Link** | Transfers information across the local network link. | Ethernet, Wi-Fi |

---

### Application Layer

The application layer contains protocols that support network services.

Examples include:

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web resources. |
| HTTPS | Supports encrypted and authenticated web communication. |
| DNS | Retrieves information associated with domain names. |
| SMTP | Supports sending email. |

---

### Transport Layer

The transport layer supports communication between applications.

Two important transport protocols are TCP and UDP.

#### TCP — Transmission Control Protocol

TCP provides reliable, ordered byte streams between applications.

It supports mechanisms that detect missing information and retransmit data when necessary.

#### UDP — User Datagram Protocol

UDP sends individual datagrams without itself guaranteeing delivery or ordering.

Applications can implement additional reliability mechanisms when required.

### TCP vs UDP

| Characteristic | TCP | UDP |
|---|---|---|
| Communication model | Reliable byte stream | Datagram-based |
| Delivery guarantees | Provides reliable delivery while the connection operates successfully | No built-in delivery guarantee |
| Ordering | Maintains byte order | No built-in ordering guarantee |
| Retransmission | Supported by the protocol | Not provided by UDP itself |
| Example applications | Traditional web connections, file transfers | Selected real-time applications and DNS queries |

```mermaid
flowchart TD
    A["Transport Layer"]

    A --> B["TCP"]
    A --> C["UDP"]

    B --> D["Reliable Ordered Stream"]
    B --> E["Retransmission Mechanisms"]

    C --> F["Independent Datagrams"]
    C --> G["No Built-in Delivery Guarantee"]

    style B fill:#2563eb,color:#fff
    style C fill:#ea580c,color:#fff
```

---

### Internet Layer

The Internet layer uses IP addressing and routing to support communication across different networks.

Its main responsibilities include:

- Identifying packet destinations.
- Forwarding information between networks.
- Supporting communication through interconnected routers.

---

### Link Layer

The link layer transfers information over local communication links.

Examples include:

- Ethernet
- Wi-Fi

The link-layer technology determines how devices exchange information across a particular local connection.

---

### How the Layers Work Together

```mermaid
flowchart TB
    subgraph S["SENDER"]
        A1["Application Data"]
        A2["Transport Information"]
        A3["IP Packet"]
        A4["Link Frame"]

        A1 --> A2 --> A3 --> A4
    end

    subgraph R["RECEIVER"]
        B4["Link Frame"]
        B3["IP Packet"]
        B2["Transport Information"]
        B1["Application Data"]

        B4 --> B3 --> B2 --> B1
    end

    A4 -->|"Network Communication"| B4

    style A1 fill:#9333ea,color:#fff
    style B1 fill:#9333ea,color:#fff
    style A3 fill:#2563eb,color:#fff
    style B3 fill:#2563eb,color:#fff
```

The sender prepares information for transmission through the network layers. The receiver processes the received information through the corresponding layers.

This process is commonly described using the concepts of **encapsulation** and **decapsulation**.

> [!NOTE]
> The TCP/IP model is a conceptual framework. Actual communication mechanisms depend on the protocols and technologies used.

---

## 📦 IP, Packets & Routers

Internet communication depends on addressing information and forwarding packets between networks.

### IP Address

An **IP address** is a logical address that helps identify where an IP packet should go.

Examples include:

- IPv4: `192.0.2.10`
- IPv6: `2001:db8::10`

These example addresses are reserved for documentation.

### IP Packet

Information can be carried in IP packets containing addressing information and a payload.

Packets may travel through different paths across interconnected networks.

### Router

A router forwards packets towards their destinations across networks.

---

### Conceptual IP Packet Structure

```text
┌───────────────────────────────────────┐
│              IP PACKET                │
├───────────────────────────────────────┤
│ IP HEADER                             │
│ • Source IP address                   │
│ • Destination IP address              │
│ • Other control information           │
├───────────────────────────────────────┤
│ PAYLOAD                               │
│ • Information being transported      │
└───────────────────────────────────────┘
```

The exact structure depends on the IP version and associated protocols.

---

### How Packets Travel

```mermaid
flowchart LR
    A["Source Device"]
    B["Router 1"]
    C["Router 2"]
    D["Router 3"]
    E["Destination Server"]

    A --> B --> C --> D --> E

    style A fill:#2563eb,color:#fff
    style B fill:#ea580c,color:#fff
    style C fill:#ea580c,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

Each router determines an appropriate next hop using available routing information.

---

### Alternative Packet Routes

```mermaid
flowchart LR
    A["Sender"]
    B["Router A"]
    C["Router B"]
    D["Router C"]
    E["Router D"]
    F["Receiver"]

    A --> B

    B --> C
    B --> D

    C --> E
    D --> E

    E --> F

    linkStyle 0,1,3,5 stroke:#2563eb,stroke-width:3px
    linkStyle 2,4 stroke:#16a34a,stroke-width:3px

    style A fill:#2563eb,color:#fff
    style F fill:#16a34a,color:#fff
```

This conceptual example demonstrates how different routes may connect the same source and destination.

Packets are not guaranteed to take the same path, and IP itself does not guarantee their delivery or ordering.

> [!IMPORTANT]
> IP addresses identify network destinations, while routers forward packets through interconnected networks.

---

## 🔍 How DNS Works

**DNS** means **Domain Name System**.

DNS translates human-readable domain names into address records and retrieves other information associated with those names.

Instead of remembering numerical IP addresses, users can access services using readable domain names such as:

`example.com`

### Basic DNS Process

1. **Enter name:** The user enters a domain name.
2. **Look up:** A DNS resolver finds the relevant address record.
3. **Get address:** The resolver returns an IP address to the client.
4. **Connect:** The browser can connect to the destination service.

### DNS Resolution Diagram

```mermaid
flowchart TD
    A["User Enters example.com"]
    B["Browser or Operating System"]
    C["DNS Resolver"]
    D{"Address Available in Cache?"}

    A --> B --> C --> D

    D -->|Yes| H["Return IP Address"]
    D -->|No| E["Root DNS Server"]

    E --> F["Top-Level Domain Server"]
    F --> G["Authoritative DNS Server"]
    G --> H

    H --> I["Client Receives Address"]
    I --> J["Connect to Destination Service"]

    style C fill:#9333ea,color:#fff
    style G fill:#2563eb,color:#fff
    style H fill:#16a34a,color:#fff
    style J fill:#16a34a,color:#fff
```

*Simplified resolution process. The resolver may use cached records or obtain referrals from multiple DNS servers.*

---

### DNS Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant D as DNS Resolver
    participant S as Destination Server

    U->>B: Enter domain name
    B->>D: Request address record
    D-->>B: Return IP address
    B->>S: Establish connection
    S-->>B: Respond to request
    B-->>U: Display content
```

### Why DNS Is Important

| Without DNS Name Resolution | With DNS Name Resolution |
|---|---|
| Users may need to know a service's IP address. | Users can enter readable domain names. |
| Address changes may require manual updates by users. | DNS records can be updated independently of the domain name. |
| Services are harder to locate by name. | Applications can retrieve relevant address information. |

> [!NOTE]
> DNS is often compared to a phonebook for the Internet. However, modern DNS provides more than simple name-to-address mappings.

---

## 🌐 A Web Request

When a user opens a website, several networking processes work together.

### Main Steps

| Step | Process |
|:---:|---|
| 1 | The browser identifies the requested resource. |
| 2 | DNS obtains an IP address for the host when needed. |
| 3 | HTTPS establishes or uses a secure connection and sends a request. |
| 4 | The server returns a response. |
| 5 | The browser processes and displays the received content. |

### Complete Web Request Workflow

```mermaid
flowchart TD
    A["User Enters Website Address"]
    B["Browser Identifies Resource"]
    C["DNS Resolution"]
    D["Destination IP Address"]
    E["Secure HTTPS Communication"]
    F["Web Server"]
    G["Server Response"]
    H["Browser Processes Content"]
    I["Web Page Displayed"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    style C fill:#9333ea,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

---

### Example — Opening a Website

Suppose a learner enters:

`https://example.com`

The browser may perform the following operations:

1. Identify the requested host and resource.
2. Obtain an IP address through DNS.
3. Establish a secure connection using supported protocols.
4. Send an HTTP request through the encrypted connection.
5. Receive a response from the web server.
6. Process the returned content and display the page.

### Request and Response Sequence

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS Resolver
    participant S as Web Server

    B->>D: Resolve example.com
    D-->>B: IP address

    B->>S: Establish secure connection
    S-->>B: Connection established

    B->>S: HTTP request
    S-->>B: HTTP response

    Note over B: Process and display content
```

### Common Web Technologies

| Technology | Function |
|---|---|
| DNS | Resolves names and retrieves associated records. |
| IP | Supports packet addressing and routing. |
| TCP or QUIC | Supports transport mechanisms used by different HTTP versions. |
| HTTP | Defines web request and response semantics. |
| TLS | Provides encryption, integrity and authentication mechanisms for HTTPS. |
| HTML | Defines the structure of web content. |
| Browser | Requests, processes and presents web resources. |

> [!IMPORTANT]
> Opening a web page involves several cooperating technologies. DNS, network transport, routing, secure communication and application protocols all contribute to the process.

---

### ✅ Module 02 Checkpoint

- The Internet is a global system of interconnected networks.
- The World Wide Web is a service operating on the Internet.
- TCP/IP divides communication into four conceptual layers.
- IP addresses and routers support packet delivery across networks.
- DNS retrieves address records associated with domain names.
- Browsers communicate with web servers using web protocols.

---

# 🛡️ MODULE 03 — SECURITY ESSENTIALS

<div align="center">

![Module](https://img.shields.io/badge/Module-03-orange?style=for-the-badge)

*Protecting information, verifying identities and establishing digital trust.*

</div>

---

## 🔐 Four Security Goals

Network communication introduces important security and privacy considerations.

Systems must protect sensitive information, verify identities and detect unauthorised modifications.

### Fundamental Security Goals

| Security Goal | Definition |
|---|---|
| **Privacy** | Limits inappropriate exposure or use of personal information. |
| **Authentication** | Verifies the identity of a user, device or service. |
| **Integrity** | Detects unauthorised changes to data or messages. |
| **Nonrepudiation** | Provides credible evidence of who approved or sent an action. |

### Digital Security Framework

```mermaid
flowchart TD
    A["Digital Trust"]

    A --> B["Privacy"]
    A --> C["Authentication"]
    A --> D["Integrity"]
    A --> E["Nonrepudiation"]

    B --> F["Appropriate Information Protection"]
    C --> G["Verified Identity"]
    D --> H["Trustworthy Data"]
    E --> I["Credible Evidence of Actions"]

    style A fill:#9333ea,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0891b2,color:#fff
    style D fill:#16a34a,color:#fff
    style E fill:#ea580c,color:#fff
```

---

### Privacy

Privacy involves limiting inappropriate exposure, collection or use of personal information.

Examples of sensitive information include:

- Personal identification information
- Medical records
- Financial information
- Private messages
- Location information

Encryption can support privacy by protecting information against unauthorised reading.

However, privacy also requires appropriate rules for collecting, using and retaining information.

---

### Authentication

Authentication verifies the claimed identity of a user, device or service.

```mermaid
flowchart TD
    A["User Claims Identity"]
    B["Provide Authentication Evidence"]
    C["System Verifies Evidence"]
    D{"Identity Verified?"}

    A --> B --> C --> D

    D -->|Yes| E["Authentication Successful"]
    D -->|No| F["Authentication Failed"]

    style E fill:#16a34a,color:#fff
    style F fill:#dc2626,color:#fff
```

Authentication may involve passwords, security keys, authenticator applications or other verification methods.

---

### Integrity

Integrity mechanisms help detect unauthorised modifications to information.

```mermaid
flowchart TD
    A["Original Message"]
    B["Protected Integrity Information"]
    C["Message Transmission"]
    D["Received Message"]
    E["Integrity Verification"]
    F{"Verification Successful?"}

    A --> B --> C --> D --> E --> F

    F -->|Yes| G["No Detected Modification"]
    F -->|No| H["Reject or Investigate"]

    style G fill:#16a34a,color:#fff
    style H fill:#dc2626,color:#fff
```

Integrity protection is particularly important for:

- Financial transactions
- Software updates
- Medical information
- Official documents
- Communication between intelligent devices

---

### Nonrepudiation

Nonrepudiation provides credible evidence that an action or message originated from a particular party.

Digital signatures and trusted records may support nonrepudiation when appropriate identity verification, key protection and record-management processes are in place.

### Example — Electronic Approval

A digitally signed electronic document can provide evidence that the holder of a particular signing key approved its contents.

The strength of that evidence depends on how the key and signer identity are verified.

> [!NOTE]
> These four goals reflect the security framework used in this chapter. Other cybersecurity frameworks also identify goals such as confidentiality and availability.

---

## 🔑 Tools for Digital Trust

Three important technologies supporting secure communication are:

- Encryption
- Multi-Factor Authentication
- Digital signatures

### Security Tools Overview

| Technology | Main Purpose |
|---|---|
| **Encryption** | Protects data from unauthorised reading. |
| **MFA** | Uses multiple authentication factors to verify identity. |
| **Digital Signatures** | Support signer verification and detection of tampering. |

---

## 🔒 Encryption

Encryption transforms readable information into a protected representation using cryptographic algorithms and keys.

Readable information is commonly called **plaintext**.

Encrypted information is commonly called **ciphertext**.

### Basic Encryption Process

```mermaid
flowchart LR
    A["Plaintext"]
    B["Encryption"]
    C["Ciphertext"]
    D["Decryption"]
    E["Recovered Plaintext"]

    A --> B --> C --> D --> E

    K1["Encryption Key"] -.-> B
    K2["Decryption Key"] -.-> D

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#16a34a,color:#fff
```

### Example — HTTPS Communication

HTTPS protects communication between a browser and a web server using TLS.

```mermaid
flowchart LR
    A["Browser"]
    B["Encrypted Communication"]
    C["Web Server"]

    A <-->|"Protected Request"| B
    B <-->|"Protected Response"| C

    D["Network Observer"] -.-> B

    style B fill:#16a34a,color:#fff
    style D fill:#dc2626,color:#fff
```

A network observer may be able to observe some connection metadata, but properly protected HTTPS content is not normally readable without the appropriate cryptographic secrets.

### Encryption Applications

| Application | Protected Information |
|---|---|
| HTTPS | Web requests and responses |
| Secure messaging | Message contents |
| Device encryption | Stored files and information |
| Secure backups | Backup contents |
| Connected devices | Sensitive network communication |

> [!IMPORTANT]
> Encryption protects information from unauthorised reading, but it does not automatically guarantee that every website, application or recipient is trustworthy.

---

## 👤 MFA — Multi-Factor Authentication

**MFA** means **Multi-Factor Authentication**.

MFA requires verification using two or more distinct authentication factor categories.

It provides additional protection beyond a password alone.

### Authentication Factor Categories

| Factor | Meaning | Example |
|---|---|---|
| Something you know | Information known by the user | Password or PIN |
| Something you have | An item controlled by the user | Security key or authenticator device |
| Something you are | A biometric characteristic | Fingerprint |

### MFA Verification Process

```mermaid
flowchart TD
    A["User Attempts Sign-In"]
    B["Enter Password"]
    C{"Password Valid?"}

    A --> B --> C

    C -->|No| G["Authentication Failed"]
    C -->|Yes| D["Provide Additional Factor"]

    D --> E{"Additional Factor Valid?"}

    E -->|Yes| F["Authentication Successful"]
    E -->|No| G

    style F fill:#16a34a,color:#fff
    style G fill:#dc2626,color:#fff
```

### Password-Only vs MFA

| Characteristic | Password Only | Multi-Factor Authentication |
|---|---|---|
| Verification factors | One | Two or more distinct factors |
| Password theft risk | Stolen password may be sufficient for access | Additional factor may prevent access |
| User effort | Generally simpler | Additional verification may be needed |
| Protection | Depends heavily on password security | Additional protection against certain account attacks |

> [!TIP]
> MFA can reduce the risk of account compromise, although different authentication methods provide different levels of protection.

---

## ✍️ Digital Signatures

Digital signatures use cryptographic mechanisms to support:

- Verification of a signer through a trusted public key.
- Detection of unauthorised changes to signed information.
- Credible evidence associating a signature with a signing key.

### Digital Signature Workflow

```mermaid
flowchart TD
    subgraph S["SIGNER"]
        A["Original Document"]
        B["Signing Operation"]
        C["Digital Signature"]

        A --> B --> C
        K["Private Signing Key"] -.-> B
    end

    A --> D["Document and Signature"]
    C --> D

    subgraph R["RECIPIENT"]
        E["Signature Verification"]
        F{"Signature Valid?"}

        E --> F
        P["Trusted Public Key"] -.-> E
    end

    D --> E

    F -->|Yes| G["Signature Verification Successful"]
    F -->|No| H["Reject or Investigate"]

    style B fill:#9333ea,color:#fff
    style E fill:#2563eb,color:#fff
    style G fill:#16a34a,color:#fff
    style H fill:#dc2626,color:#fff
```

### Encryption vs Digital Signatures

| Characteristic | Encryption | Digital Signature |
|---|---|---|
| Primary purpose | Protect information from unauthorised reading | Support authenticity and integrity |
| Readability | Converts information into protected ciphertext | Does not inherently hide the signed content |
| Modification detection | Depends on encryption scheme and integrity mechanisms | Detects changes to signed content during verification |
| Identity evidence | Depends on protocol and key management | Associates a signature with a signing key |

> [!IMPORTANT]
> Digital signatures depend on trusted keys. A mathematically valid signature alone does not establish a person's real-world identity without appropriate key verification.

---

## ⚠️ Threats and Defences

Connected systems face a variety of cybersecurity threats.

Understanding these threats helps users and developers choose suitable protection mechanisms.

### Common Cybersecurity Threats

| Threat | Description | Defence |
|---|---|---|
| **Phishing** | Deceptive messages attempt to steal credentials or manipulate users. | Verify senders and links. |
| **Malware** | Malicious code can disrupt or compromise systems. | Update software and maintain backups. |
| **Interception** | Attackers may observe network traffic. | Use HTTPS and secured Wi-Fi. |

---

### 🎣 Phishing

Phishing attempts to deceive individuals into revealing sensitive information or performing unsafe actions.

A phishing message may pretend to originate from:

- A bank
- A university
- A familiar company
- A colleague
- A trusted online service

### Defensive Response

```mermaid
flowchart TD
    A["Receive Unexpected Message"]
    B{"Requests Sensitive Information or Urgent Action?"}

    A --> B

    B -->|Yes| C["Avoid Unfamiliar Links"]
    C --> D["Verify Through Trusted Channel"]
    D --> E{"Request Confirmed?"}

    E -->|Yes| F["Use Official Service"]
    E -->|No| G["Report or Delete Message"]

    B -->|No| H["Remain Cautious and Evaluate"]

    style F fill:#16a34a,color:#fff
    style G fill:#dc2626,color:#fff
    style C fill:#ea580c,color:#fff
```

### Warning Signs

- Unexpected requests for passwords.
- Unusual urgency or pressure.
- Suspicious website addresses.
- Requests for verification codes.
- Unexpected attachments.
- Messages that impersonate trusted organisations.

> [!WARNING]
> Never provide passwords or authentication codes through an unexpected message. Verify suspicious requests independently using a trusted website or contact method.

---

### 🦠 Malware

Malware refers to malicious software designed to compromise, damage or disrupt computing systems.

Possible consequences include:

- Data loss
- Unauthorised access
- System disruption
- Information theft

### Defensive Measures

```mermaid
flowchart TD
    A["Malware Protection"]

    A --> B["Keep Software Updated"]
    A --> C["Use Trusted Software Sources"]
    A --> D["Maintain Secure Backups"]
    A --> E["Use Appropriate Security Tools"]

    B --> F["Reduced Security Risk"]
    C --> F
    D --> F
    E --> F

    style A fill:#9333ea,color:#fff
    style F fill:#16a34a,color:#fff
```

Backups can help recover information following an incident, while software updates can address known vulnerabilities.

---

### 👁️ Network Interception

Interception occurs when an unauthorised party observes or captures network communication.

Sensitive information may be exposed when communication lacks appropriate protection.

### Unprotected vs Protected Communication

```mermaid
flowchart TD
    subgraph U["UNPROTECTED COMMUNICATION"]
        A["Sender"]
        B["Readable Network Data"]
        C["Receiver"]
        D["Network Observer"]

        A --> B --> C
        D -.-> B
    end

    subgraph P["PROTECTED COMMUNICATION"]
        E["Sender"]
        F["Encrypted Network Data"]
        G["Receiver"]
        H["Network Observer"]

        E --> F --> G
        H -.-> F
    end

    style B fill:#dc2626,color:#fff
    style F fill:#16a34a,color:#fff
```

### Defensive Measures

| Measure | Purpose |
|---|---|
| HTTPS | Protects web communication in transit. |
| Secured Wi-Fi | Protects appropriate local wireless communication. |
| Certificate verification | Helps authenticate the destination service. |
| Software updates | Addresses known software vulnerabilities. |

> [!IMPORTANT]
> Secure communication requires appropriate encryption, trustworthy endpoints and correct implementation. A secure connection cannot compensate for every security weakness.

---

## 💳 One Secure Transaction

A secure digital transaction combines several security objectives and protection mechanisms.

Consider a user approving an online transaction.

### Security Requirements

| Goal | Example Protection |
|---|---|
| Privacy | Encrypt sensitive information in transit. |
| Authentication | Verify the account using MFA. |
| Integrity | Use mechanisms that detect unauthorised modification. |
| Nonrepudiation | Maintain trusted approval records or appropriate digital signatures. |

### Secure Transaction Workflow

```mermaid
flowchart TD
    A["User Opens Online Service"]
    B["Establish HTTPS Connection"]
    C["Verify Account Credentials"]
    D["Complete MFA"]
    E["Enter Transaction Details"]
    F["Review and Confirm"]
    G["Verify and Process Transaction"]
    H["Generate Trusted Record"]
    I["Display Confirmation"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    style B fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style G fill:#ea580c,color:#fff
    style I fill:#16a34a,color:#fff
```

### Connecting Security Goals to Technologies

```mermaid
flowchart LR
    A["Privacy"] --> E["Encryption"]
    B["Authentication"] --> F["MFA"]
    C["Integrity"] --> G["Integrity Checks"]
    D["Nonrepudiation"] --> H["Trusted Records and Signatures"]

    E --> I["Secure Digital Transaction"]
    F --> I
    G --> I
    H --> I

    style I fill:#16a34a,color:#fff
```

Security is achieved through complementary mechanisms rather than a single technology.

---

### ✅ Module 03 Checkpoint

- Privacy limits inappropriate exposure or use of personal information.
- Authentication verifies identities.
- Integrity mechanisms detect unauthorised changes.
- Nonrepudiation provides credible evidence of actions.
- Encryption, MFA and digital signatures support digital trust.
- Phishing, malware and interception require appropriate defensive measures.

---

## 🤖 Connecting Networks with Artificial Intelligence

The previous chapters introduced computer hardware, AI accelerators, memory systems and low-power devices.

Networking allows these intelligent devices to communicate with other systems.

An AI-enabled device may perform local inference, exchange selected information through a network and receive information from remote computing services.

### Integrated Edge-to-Cloud AI Architecture

```mermaid
flowchart TD
    A["Physical Environment"]
    B["Sensor"]
    C["Embedded Device"]
    D["Local AI Inference"]

    A --> B --> C --> D

    D --> E["Local Decision"]
    D --> F["Selected Information"]

    F --> G["Local Network"]
    G --> H["Router"]
    H --> I["Internet"]
    I --> J["Cloud AI Service"]

    J --> K["Remote Analysis"]
    K --> L["Updated Information"]

    L -.-> C

    M["Encryption and Authentication"] -.-> G
    M -.-> I
    M -.-> J

    style C fill:#2563eb,color:#fff
    style D fill:#9333ea,color:#fff
    style E fill:#16a34a,color:#fff
    style J fill:#0891b2,color:#fff
    style M fill:#ea580c,color:#fff
```

### Example — Intelligent Industrial Monitoring

A vibration sensor collects information from an industrial machine.

An embedded device can perform local AI inference to detect a possible fault.

The device may then send selected monitoring information to a remote system for further analysis.

| System Component | Responsibility |
|---|---|
| Sensor | Collects physical measurements. |
| Embedded device | Processes sensor information. |
| AI accelerator or processor | Executes supported model calculations. |
| Local network | Connects the monitoring device to other systems. |
| Router | Supports communication between networks. |
| Cloud service | Performs remote storage or analysis. |
| Security mechanisms | Protect information and verify authorised communication. |

### Relationship with Previous Chapters

| Chapter | Contribution |
|:---:|---|
| 1 | Introduces physical computing hardware. |
| 2 | Explains digital information and computation. |
| 3 | Compares processor architectures. |
| 4 | Introduces specialised AI accelerators. |
| 5 | Explains memory, embedded systems and low-power AI. |
| 6 | Explains connectivity, Internet communication and digital security. |

> [!NOTE]
> An intelligent device does not always require an Internet connection. Local inference can operate offline when the necessary hardware, model and information are available.

---

## 🔗 Connecting Everything Together

Modern intelligent systems combine computation, communication and security.

```mermaid
flowchart TD
    A["Connected Intelligent Systems"]

    A --> B["COMPUTATION"]
    A --> C["COMMUNICATION"]
    A --> D["SECURITY"]

    B --> B1["Processors"]
    B --> B2["Memory"]
    B --> B3["AI Accelerators"]

    C --> C1["Networks"]
    C --> C2["TCP/IP"]
    C --> C3["DNS and Web Services"]

    D --> D1["Encryption"]
    D --> D2["Authentication"]
    D --> D3["Integrity"]

    B1 --> E["Reliable Intelligent Applications"]
    B2 --> E
    B3 --> E

    C1 --> E
    C2 --> E
    C3 --> E

    D1 --> E
    D2 --> E
    D3 --> E

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style D fill:#ea580c,color:#fff
    style E fill:#16a34a,color:#fff
```

The effectiveness of a connected AI system depends on more than computational performance. Reliable communication and appropriate security mechanisms are also essential.

---

## 📖 Key Terminology

| Term | Definition |
|---|---|
| Network | Connected devices that share data and resources. |
| Node | A device or connection point within a network. |
| Link | A communication connection between devices. |
| Protocol | Agreed rules governing communication. |
| Endpoint | A device that sends or receives information. |
| PAN | Personal Area Network. |
| LAN | Local Area Network. |
| MAN | Metropolitan Area Network. |
| WAN | Wide Area Network. |
| Modem | Equipment providing access to a service-provider link in many setups. |
| Switch | Device that connects local network devices and forwards frames. |
| Router | Device that forwards packets between IP networks. |
| Access Point | Device connecting wireless clients to a network using Wi-Fi. |
| Topology | Arrangement of devices and communication links. |
| Star Topology | Network arrangement using a central connection point. |
| Mesh Topology | Network arrangement with multiple connections between nodes. |
| Bus Topology | Network arrangement using a shared communication line. |
| Internet | Global system of interconnected networks. |
| World Wide Web | Linked pages and resources accessed through web technologies. |
| TCP/IP | A framework and family of protocols supporting network communication. |
| TCP | Transmission Control Protocol. |
| UDP | User Datagram Protocol. |
| IP | Internet Protocol. |
| IP Address | A logical address used in IP communication. |
| Packet | A unit of information transported through a network. |
| DNS | Domain Name System. |
| HTTP | Hypertext Transfer Protocol. |
| HTTPS | HTTP communication protected using TLS. |
| Encryption | Cryptographic transformation protecting information from unauthorised reading. |
| Privacy | Limiting inappropriate exposure or use of personal information. |
| Authentication | Verification of a claimed identity. |
| Integrity | Protection against undetected unauthorised modification. |
| Nonrepudiation | Credible evidence of who performed or approved an action. |
| MFA | Multi-Factor Authentication. |
| Digital Signature | Cryptographic mechanism supporting authenticity and integrity verification. |
| Phishing | Deceptive attempts to obtain information or manipulate users. |
| Malware | Malicious software. |
| Interception | Unauthorised observation or capture of communication. |

---

## 📝 Key Takeaways

- Networks connect devices using shared rules.
- TCP/IP, IP addresses and DNS power Internet use.
- Security protects privacy, identity and data integrity.

### Additional Key Takeaways

- PAN, LAN, MAN and WAN describe different geographical network scopes.
- Switches, routers, modems and access points perform different communication functions.
- Star, mesh and bus topologies have different advantages and limitations.
- The Internet supports multiple services, including the World Wide Web.
- TCP and UDP provide different transport communication models.
- DNS allows applications to retrieve information associated with domain names.
- HTTPS provides protected web communication.
- Encryption, MFA and digital signatures address different security needs.
- Connected AI systems require appropriate computation, communication and security mechanisms.

---

## ✅ Quick Recap

```mermaid
mindmap
    root((Chapter 6))
        Network Fundamentals
            Network Types
                PAN
                LAN
                MAN
                WAN
            Network Devices
                Modem
                Switch
                Router
                Access Point
            Topologies
                Star
                Mesh
                Bus
        Internet Fundamentals
            Internet
            World Wide Web
            TCP/IP
                Application
                Transport
                Internet
                Link
            IP Addresses
            Packets
            DNS
            HTTPS
        Security Essentials
            Privacy
            Authentication
            Integrity
            Nonrepudiation
            Encryption
            MFA
            Digital Signatures
        Cybersecurity Threats
            Phishing
            Malware
            Interception
        Connected AI
            Edge Devices
            Network Communication
            Cloud Services
            Digital Trust
```

---

## 🎯 Knowledge Check

Test your understanding before proceeding to the next chapter.

### Question 1

What is the main difference between a PAN and a WAN?

<details>
<summary><strong>Reveal Answer</strong></summary>

A PAN connects devices within an individual's immediate surroundings.

A WAN connects networks across large geographical distances.

For example, Bluetooth earbuds may form part of a PAN, while international network connections form part of a WAN.

</details>

---

### Question 2

Which networking device connects devices within a local network and forwards Ethernet frames?

<details>
<summary><strong>Reveal Answer</strong></summary>

A **network switch**.

A switch forwards frames between devices within a local network.

</details>

---

### Question 3

What is the difference between a switch and a router?

<details>
<summary><strong>Reveal Answer</strong></summary>

- A switch commonly forwards frames within a local network.
- A router forwards IP packets between different IP networks.

</details>

---

### Question 4

Which topology provides multiple communication paths between nodes?

<details>
<summary><strong>Reveal Answer</strong></summary>

**Mesh topology.**

Multiple links can provide alternative routes when an individual connection becomes unavailable.

</details>

---

### Question 5

What is one disadvantage of a star topology?

<details>
<summary><strong>Reveal Answer</strong></summary>

The network depends on its central switch or hub.

If the central equipment fails, communication between connected devices may be disrupted.

</details>

---

### Question 6

Explain the difference between the Internet and the World Wide Web.

<details>
<summary><strong>Reveal Answer</strong></summary>

The Internet is the global infrastructure of interconnected networks.

The World Wide Web is a service that operates on the Internet and provides access to linked pages and resources.

</details>

---

### Question 7

Arrange the four TCP/IP layers from highest to lowest.

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Application Layer
2. Transport Layer
3. Internet Layer
4. Link Layer

Each layer performs different communication responsibilities.

</details>

---

### Question 8

What is the main difference between TCP and UDP?

<details>
<summary><strong>Reveal Answer</strong></summary>

TCP provides reliable, ordered byte streams.

UDP sends datagrams without providing built-in delivery or ordering guarantees.

</details>

---

### Question 9

What is the purpose of DNS?

<details>
<summary><strong>Reveal Answer</strong></summary>

DNS retrieves information associated with domain names, including IP address records.

It allows users and applications to locate services using readable domain names.

</details>

---

### Question 10

Does HTTPS automatically mean that a website is trustworthy?

<details>
<summary><strong>Reveal Answer</strong></summary>

**No.**

HTTPS protects communication with the authenticated destination service.

However, deceptive or malicious websites can also use HTTPS. Users must still evaluate the website's identity and legitimacy.

</details>

---

### Question 11

What are the four security goals introduced in this chapter?

<details>
<summary><strong>Reveal Answer</strong></summary>

1. Privacy
2. Authentication
3. Integrity
4. Nonrepudiation

Each goal addresses a different aspect of information protection and digital trust.

</details>

---

### Question 12

What is the difference between encryption and a digital signature?

<details>
<summary><strong>Reveal Answer</strong></summary>

Encryption protects information from unauthorised reading.

A digital signature supports authenticity and integrity verification using a trusted public key.

A digital signature does not inherently hide the signed information.

</details>

---

### Question 13

Why is Multi-Factor Authentication useful?

<details>
<summary><strong>Reveal Answer</strong></summary>

MFA requires two or more distinct authentication factors.

Even if an attacker obtains a password, another verification factor may prevent unauthorised access.

</details>

---

### Question 14

You receive an unexpected email claiming that your university account will be suspended unless you immediately enter your password through a link.

What should you do?

<details>
<summary><strong>Reveal Answer</strong></summary>

- Avoid clicking the unfamiliar link.
- Do not provide passwords or verification codes.
- Visit the official university website independently.
- Verify the request using a trusted university contact.
- Report the suspicious message when appropriate.

This is a possible phishing attempt.

</details>

---

### Question 15

Why are networking and security important for AI-enabled devices?

<details>
<summary><strong>Reveal Answer</strong></summary>

Networking enables intelligent devices to communicate with other devices and remote computing services.

Security mechanisms protect sensitive information, verify identities and help detect unauthorised modifications.

Both contribute to reliable and responsible connected AI applications.

</details>

---

## 🛠️ Practical Learning Challenge

### Design a Secure Smart Campus Network

Imagine that your university wants to develop an intelligent campus monitoring system.

The system contains:

- Classroom computers
- Student smartphones
- Wireless access points
- Network switches
- Routers
- Environmental sensors
- Edge AI devices
- A remote cloud service

### Proposed System Architecture

```mermaid
flowchart TD
    A["Environmental Sensors"]
    B["Edge AI Device"]
    C["Campus Network"]

    A --> B --> C

    D["Classroom Computers"] --> C
    E["Student Smartphones"] --> F["Wireless Access Point"]
    F --> C

    C --> G["Network Switch"]
    G --> H["Router"]
    H --> I["Internet"]
    I --> J["Cloud Monitoring Service"]

    K["Secure Communication"] -.-> H
    K -.-> J

    L["Authorised Staff"] --> M["MFA"]
    M --> J

    style B fill:#9333ea,color:#fff
    style C fill:#2563eb,color:#fff
    style H fill:#ea580c,color:#fff
    style J fill:#16a34a,color:#fff
```

### Your Task

Answer the following questions:

1. Which network classification best describes the local campus network?
2. What is the function of the switch?
3. Why is a router needed?
4. How do wireless devices connect?
5. What is the role of DNS?
6. How can sensor information be protected during transmission?
7. How can authorised staff verify their identities?
8. What should users do when receiving suspicious emails?

<details>
<summary><strong>Reveal Suggested Solution</strong></summary>

| Question | Suggested Answer |
|---|---|
| Network classification | A LAN or collection of interconnected campus LANs. |
| Switch | Connects local network devices and forwards frames. |
| Router | Forwards packets between the campus network and external IP networks. |
| Wireless connectivity | Wireless access points connect Wi-Fi clients. |
| DNS | Retrieves address information for named network services. |
| Information protection | Use appropriate encrypted communication protocols, such as HTTPS. |
| Identity verification | Apply suitable Multi-Factor Authentication. |
| Suspicious emails | Avoid unfamiliar links and verify requests through trusted channels. |

An effective smart campus network must balance communication reliability, performance, accessibility, privacy and security.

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

![Chapter](https://img.shields.io/badge/Chapter-06-blue)
![Network](https://img.shields.io/badge/Networks-Connectivity-purple)
![Security](https://img.shields.io/badge/Security-Digital_Trust-green)

### Chapter 6 Complete

**CONNECT → COMMUNICATE → PROTECT → TRUST**

*Building the communication foundations of intelligent systems.*

---

**Previous:** Chapter 5 — Memory & Low-Power Hardware

**Next:** Chapter 7 — Introduction to Behaviorist AI

---

**Understand the Hardware. Explore the Architecture. Develop the Intelligence.**

*Stage 3 — Final Project Submission | 2026*

</div>

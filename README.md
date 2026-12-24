<div align="center">

![Byte Lab — Linux Systems Programming Handbook](assets/engineering-banner.svg)

**Linux Systems Programming Handbook**

[Start here](#start-here) · [Repository structure](#repository-structure) · [Curriculum](#curriculum-overview) · [Quick start](#quick-start)

</div>

## Start here

| Track | Focus |
| :--- | :--- |
| [Linux systems programming](00-linux-systems-programming/) | Linux APIs and system-level programming practice |
| [C programming](01-c-programming/) | Pointers, memory, bitwise operations, data structures |
| [Modern C++](02-cpp-programming/) | OOP, STL, concurrency, templates and language versions |
| [POSIX networking](03-tcp-ip/) | TCP/UDP sockets and client-server programs |

[Embedded Linux Handbook](https://github.com/nilprajapati97/embedded-linux-handbook) · [Silicon Decoded](https://github.com/nilprajapati97/silicon-decoded) · [Byte Lab](https://github.com/nilprajapati97/byte-lab)

## About

> A **structured, hands-on curriculum** for mastering systems programming — from C fundamentals and modern C++ to POSIX socket networking. Each module pairs theory with code examples, interview prep, and deep-dive explorations.

---

## Repository structure

```
byte-lab/
├── 00-linux-systems-programming/            # Linux systems programming
├── 01-c-programming/          # C language fundamentals
│   ├── Class/                  # Topic-based lessons with exercises
│   ├── CodeOptimization/       # Bit ops, string algorithms, reverse algos
│   ├── Explore/                # Linked list variants & advanced data structures
│   ├── Practice/               # Assignment-style practice programs
│   └── Topics/                 # Function pointers, macros, memory layout
│
├── 02-cpp-programming/        # Modern C++ (C++14/17/20)
│   ├── Class/                  # OOP, templates, virtual functions, namespaces
│   ├── Explore/                # Advanced feature exploration
│   ├── InDepth/                # Deep-dives into complex concepts
│   ├── Interviews/             # Interview problems and solutions
│   ├── Practice/               # 19 structured modules (basics → STL → patterns)
│   └── Version/                # C++14 / C++17 / C++20 feature showcase
│
├── 03-tcp-ip/                  # POSIX socket programming
│   └── client_server/          # TCP, UDP, TFTP, multi-client, database servers
│
└── 04-portfolio/                    # GitHub profile & portfolio
```

---

## Curriculum overview

### 🔵 [Programming in C](01-c-programming/README.md)

> Foundation-first approach to the C language — every concept is reinforced with real code.

| Module | Topics Covered |
|:---|:---|
| **[Class](01-c-programming/Class/README.md)** | Arrays, pointers, strings, files, bitwise ops, linked lists, recursion, type casting, control flow, patterns |
| **[Code Optimization](01-c-programming/CodeOptimization/README.md)** | Counting set bits, reversing bits, string operations, ADC register reads |
| **[Explore](01-c-programming/Explore/README.md)** | Singly/doubly linked lists, circular lists, advanced data structures |
| **[Practice](01-c-programming/Practice/README.md)** | Problem-solving assignments — from basics to mini-projects |
| **[Topics](01-c-programming/Topics/README.md)** | Function pointers, conditional compilation (`#ifdef`), C memory model & code layout |

---

### 🟠 [Programming in C++](02-cpp-programming/README.md)

> Modern C++ across all major standards — OOP to concurrency to design patterns.

| Module | Topics Covered |
|:---|:---|
| **[Class](02-cpp-programming/Class/README.md)** | Classes, inheritance, virtual functions, operator overloading, templates, namespaces, static, mutable |
| **[Practice](02-cpp-programming/Practice/README.md)** | 19 modules: Basics → Constructors → Operator Overloading → Virtual → Threading → Smart Pointers → STL → Design Patterns → Templates → Strings |
| **[Version](02-cpp-programming/Version/README.md)** | C++14 features, C++17 additions, C++20 concepts & ranges |
| **[InDepth](02-cpp-programming/InDepth/README.md)** | Advanced internals and nuanced language behavior |
| **[Interviews](02-cpp-programming/Interviews/README.md)** | Curated interview problems with idiomatic C++ solutions |
| **[Explore](02-cpp-programming/Explore/README.md)** | Experimental programs exploring edge cases and new features |

<details>
<summary><b>📋 Practice Module Breakdown (click to expand)</b></summary>

| # | Module |
|:---:|:---|
| 01 | Basics |
| 02 | Default Members |
| 03 | Constructors |
| 04 | Operator Overloading |
| 05 | Virtual Functions |
| 06 | Threading |
| 07 | Data Structures |
| 08 | Lambda Expressions |
| 09 | Smart Pointers |
| 10 | STL |
| 11 | Design Patterns |
| 12 | Templates |
| 13 | Strings |
| 14 | Default Arguments |
| 15 | Mutable Keyword |
| 16 | Interview Prep |
| 17 | Extra Utilities |
| 18 | Build Outputs |
| 19 | Strings (Advanced) |

</details>

---

### 🌐 [TCP/IP Networking](03-tcp-ip/README.md)

> Hands-on POSIX socket programming — build real clients and servers from scratch.

| Module | What You'll Build |
|:---|:---|
| **[client_server](03-tcp-ip/client_server/README.md)** | TCP client & server, UDP client & server, TFTP implementation, multi-client `select()`-based server, database server, command-line socket tools |

**Key concepts:** `socket()` · `bind()` · `listen()` · `accept()` · `connect()` · `select()` · TCP vs UDP · TFTP protocol · concurrent server design

---

## 🛠️ Tech Stack

<div align="center">

| Technology | Usage |
|:---:|:---|
| ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) | Core systems programming language |
| ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) | Object-oriented & modern systems programming |
| ![GCC](https://img.shields.io/badge/GCC-A42E2B?style=flat-square&logo=gnu&logoColor=white) | Compiler toolchain |
| ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) | POSIX APIs, socket programming |
| ![Make](https://img.shields.io/badge/Make-6D00CC?style=flat-square&logo=cmake&logoColor=white) | Build automation |

</div>

---

## Quick start

```bash
# Clone the repository
git clone https://github.com/nilprajapati97/byte-lab.git
cd byte-lab

# Compile a C example (e.g., array separation exercise)
gcc -Wall -o arraysep \
    01-c-programming/Class/AsArrays/ArraySeparation/Arraysep.c

# Compile a C++ example (e.g., constructors module)
g++ -std=c++17 -Wall -o constructors \
    02-cpp-programming/Practice/03_Constructors/01_Default.cpp

# Build and run the TCP server/client example
gcc -o server 03-tcp-ip/client_server/server.c
gcc -o client 03-tcp-ip/client_server/client.c
./server &   # start server in background
./client     # connect with client
```

---

## 📖 Learning Path

```
Beginner                    Intermediate                  Advanced
────────────────────────────────────────────────────────────────────
C Basics          →    Pointers & Memory     →    Linked Lists & Recursion
                              │
                              ▼
C++ OOP           →    Templates & STL       →    Threading & Smart Pointers
                              │
                              ▼
POSIX Sockets     →    TCP/UDP Servers       →    Multi-client & Protocol Impl.
```

---

<div align="center">

<sub>📍 <code>Workspace / Classes</code> &nbsp;·&nbsp; Built for learners who love <b>systems programming</b></sub>

</div>

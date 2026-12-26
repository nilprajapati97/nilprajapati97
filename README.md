<div align="center">

![Anil Prajapati — Senior Software Engineer, Embedded Linux and Android Automotive](assets/systems-engineering-banner.svg)

### Senior Software Engineer | Embedded Linux & Android Automotive

**10+ Years of Experience · Linux Kernel · Device Drivers · BSP · Display Systems**

[Featured Repositories](#featured-repositories) · [Technical Expertise](#technical-expertise) · [Engineering Interests](#engineering-interests)

</div>

## 👨‍💻 About Me

I'm **Anil Prajapati**, a Senior Software Engineer with 10+ years of experience in embedded software development, Linux kernel engineering, device drivers and automotive platforms.

My work spans hardware bring-up, kernel development, board support packages and Android Automotive integration, with a particular interest in understanding how hardware and software interact across the entire system.

I enjoy investigating complex system failures, tracing execution across software layers and translating engineering experience into practical technical resources.

- 🔧 Developing and debugging Linux kernel and device drivers.
- 🚘 Working on Android Automotive and embedded platform integration.
- 🖥️ Investigating display pipelines, graphics composition and system performance.
- 🔬 Exploring processor architecture, kernel internals and virtualization.
- 📚 Building technical resources for embedded systems engineers.
- 🌱 Expanding my expertise into new domains of low-level software engineering.

<a name="featured-repositories"></a>

## 🚀 Featured Repositories

### [Embedded Linux Handbook](https://github.com/nilprajapati97/embedded-linux-handbook)

A comprehensive engineering reference covering embedded Linux development, from board initialization to kernel debugging and peripheral integration.

**Key areas**

- Board bring-up, bootloaders and BSP development
- Linux kernel internals and memory management
- Device drivers and device tree
- Interrupt handling and kernel synchronization
- Display, camera and multimedia subsystems
- Kernel debugging and troubleshooting

**Recommended reading**

- [Custom Linux Board Bring-up](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/01-board-bringup/01_Custom_Linux_Board_Bringup/README.md)
- [Debugging I²C Driver Probe Failures](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/04-device-drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md)
- [DRM/KMS Graphics Stack](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/04-device-drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/README.md)

---

### [Silicon Decoded](https://github.com/nilprajapati97/silicon-decoded)

An exploration of computer architecture and operating system design, connecting processor behavior with low-level software execution.

**Key areas**

- CPU architecture and instruction execution
- Instruction decoding and processor datapaths
- Memory models and ALU design
- Operating system scheduling
- Interrupt handling and kernel design

[Explore Instruction Decoder Architecture →](https://github.com/nilprajapati97/silicon-decoded/blob/main/01-single-threaded-cpu/Architecture/04_Decoder.md)

---

### [Byte Lab](https://github.com/nilprajapati97/byte-lab)

A hands-on collection of systems programming concepts, implementation examples and exercises for developing strong low-level programming fundamentals.

**Key areas**

- C and modern C++ programming
- Pointers, memory management and data structures
- Bit manipulation and code optimization
- Multithreading and concurrency
- Linux system programming and POSIX networking

[Explore Code Optimization Techniques →](https://github.com/nilprajapati97/byte-lab/blob/main/01-c-programming/CodeOptimization/README.md)

<a name="technical-expertise"></a>

## 🛠️ Technical Expertise

| Domain | Technologies & Expertise |
|---|---|
| **Programming** | C, C++, Embedded C, Shell scripting |
| **Operating Systems** | Embedded Linux, Android Automotive, AOSP |
| **Linux Kernel** | Memory management, interrupts, synchronization, power management |
| **Device Drivers** | Platform drivers, character drivers, GPIO, I²C, SPI |
| **BSP & Bring-up** | Bootloaders, device tree, kernel configuration, hardware initialization |
| **Processor Architecture** | ARM, ARM64, Qualcomm automotive SoCs |
| **Graphics & Display** | DRM/KMS, MIPI DSI, GMSL, HWC2, SurfaceFlinger |
| **Android Platform** | HAL, AIDL, VHAL, Composer HAL, SELinux |
| **Virtualization** | Automotive virtualization, PVM/GVM integration |
| **Build Systems** | Yocto, BitBake, Make, Android build system |
| **Debugging** | Kernel logs, ADB, Logcat, DRM diagnostics, root-cause analysis |
| **Development Tools** | Git, Gerrit, Docker, Linux development environments |
| **Validation** | VTS, functional testing, regression testing, performance analysis |

## 🧩 System Architecture

My engineering work spans multiple layers of an embedded automotive platform.

```mermaid
flowchart TD
    A["Android Automotive Applications"]
    B["Android Framework and Native Services"]
    C["SurfaceFlinger and Vehicle Services"]
    D["Hardware Abstraction Layer"]
    E["Linux Kernel and Device Drivers"]
    F["BSP and Device Tree"]
    G["Bootloader and Firmware"]
    H["ARM SoC and Peripheral Hardware"]

    A --> B
    B --> C
    C --> D
    D --> E
    F --> E
    G --> E
    E --> H
    G --> H

    style A fill:#16324F,color:#ffffff
    style D fill:#175D65,color:#ffffff
    style E fill:#176B57,color:#ffffff
    style H fill:#253858,color:#ffffff
```

## 🖥️ Display & Graphics Engineering

One of my primary technical interests is understanding and debugging the complete display pipeline, from Android graphics composition to physical display output.

```mermaid
flowchart TD
    A["Android Applications"]
    B["SurfaceFlinger"]
    C["Hardware Composer HAL"]
    D["Linux DRM and KMS"]
    E["Display Processing Unit"]
    F["MIPI DSI"]
    G["GMSL Serializer"]
    H["GMSL Deserializer"]
    I["Display Panel"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    style B fill:#16324F,color:#ffffff
    style C fill:#175D65,color:#ffffff
    style D fill:#176B57,color:#ffffff
    style I fill:#253858,color:#ffffff
```

*Illustrative automotive display pipeline using a GMSL connection.*

### Areas of focus

- SurfaceFlinger and Hardware Composer interaction
- Graphics composition and layer management
- DRM/KMS atomic display configuration
- Display initialization and panel bring-up
- MIPI DSI and SerDes integration
- Frame presentation and UI responsiveness
- Suspend, resume and display recovery
- Graphics HAL regression validation

## 🔍 Engineering & Debugging Approach

I approach debugging by following the evidence across system boundaries and identifying where observed behavior first deviates from expectations.

| Phase | Approach |
|---|---|
| **01 — Reproduce** | Establish a repeatable failure scenario and capture the operating conditions. |
| **02 — Observe** | Collect kernel logs, Android logs, traces and hardware state. |
| **03 — Isolate** | Narrow the issue to the responsible subsystem or interface. |
| **04 — Analyze** | Trace execution paths, state transitions and data flow. |
| **05 — Resolve** | Implement a focused correction and review its impact. |
| **06 — Validate** | Perform functional, regression and performance testing. |
| **07 — Document** | Record the root cause, supporting evidence and verification results. |

<a name="engineering-interests"></a>

## 🎯 Engineering Interests

I'm continuously exploring opportunities to deepen and broaden my expertise in the following areas.

- Linux kernel architecture and subsystem design
- Advanced device-driver development
- Automotive software architecture
- Embedded virtualization and hypervisors
- Graphics, multimedia and display technologies
- ARM processor architecture and performance optimization
- Embedded security and platform reliability
- Open-source contributions and technical knowledge sharing

I'm also interested in applying my embedded engineering experience to emerging domains, exploring new hardware platforms and collaborating on challenging systems software projects.

## 🤝 Let's Connect

I'm open to technical discussions, knowledge sharing and collaboration in embedded Linux, automotive software, kernel development and low-level systems engineering.

[**GitHub Profile**](https://github.com/nilprajapati97) · [**Explore My Repositories**](https://github.com/nilprajapati97?tab=repositories)

---

<div align="center">

**Anil Prajapati**

*Senior Software Engineer · Embedded Linux & Android Automotive*

**Understanding hardware. Engineering software. Debugging systems.**

</div>

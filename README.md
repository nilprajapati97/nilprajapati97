<div align="center">

![Anil Prajapati — Associate Architect, Embedded Linux and Android Automotive](assets/systems-engineering-banner.svg)

**[Portfolio](https://nilprajapati97.github.io/) · [ATS Résumé (PDF)](https://nilprajapati97.github.io/Anil-Prajapati-Resume.pdf) · [Linux Architect Résumé (PDF)](https://nilprajapati97.github.io/Anil-Prajapati-Linux-Architect-Resume.pdf) · [Interactive case studies](https://nilprajapati97.github.io/#cases)**

</div>

## Embedded Linux & Android Automotive

I'm **Anil Prajapati**, an Associate Architect at KPIT Technologies, Pune, with **9+ years of experience**. I bring up ARM boards, write Linux device drivers and investigate display issues across Android and the kernel. My current assignment is Linux-side automotive platform integration for Panasonic.

One question I like to ask when a screen wakes up late is *which step actually took longer?* In [this trace comparison](https://github.com/nilprajapati97/kernel-debugging-lab), the first frame arrives 41 ms late even though the final presentation step takes exactly the same time.

## Selected projects

These self-contained labs use original examples and synthetic traces. You can run the host tests without a development board.

| Project | What to explore | Checks |
| :--- | :--- | :--- |
| [**Linux Driver Lab**](https://github.com/nilprajapati97/linux-driver-lab) | A character device, an I²C temperature sensor and a GPIO interrupt counter, with a Yocto image recipe. | [Module build](https://github.com/nilprajapati97/linux-driver-lab/actions) |
| [**Automotive Display Stack**](https://github.com/nilprajapati97/automotive-display-stack) | Follow a buffer count error through a C reproducer, compare frame timing and inspect DRM connectors. | [Display tests](https://github.com/nilprajapati97/automotive-display-stack/actions) |
| [**Kernel Debugging Lab**](https://github.com/nilprajapati97/kernel-debugging-lab) | Find the first change in a resume trace, diagnose a deferred probe and map a symbol to source. | [Trace tests](https://github.com/nilprajapati97/kernel-debugging-lab/actions) |

## Technical writing

- [**Embedded Linux Handbook**](https://github.com/nilprajapati97/embedded-linux-handbook) · [Board bring-up](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/01-board-bringup/01_Custom_Linux_Board_Bringup/README.md) · [I²C probe failures](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/04-device-drivers/06_I2C_Driver/00_I2C_Protocol/03_Failure_During_Probe.md) · [DRM/KMS](https://github.com/nilprajapati97/embedded-linux-handbook/blob/main/04-device-drivers/03_Peripheral/01_DisplayInternal/03_DRM_KMS_GraphicStack/README.md)
- [**Silicon Decoded**](https://github.com/nilprajapati97/silicon-decoded) · [How an instruction decoder works](https://github.com/nilprajapati97/silicon-decoded/blob/main/01-single-threaded-cpu/Architecture/04_Decoder.md)
- [**Byte Lab**](https://github.com/nilprajapati97/byte-lab) · [Bit operations and optimization in C](https://github.com/nilprajapati97/byte-lab/blob/main/01-c-programming/CodeOptimization/README.md)

<details>
<summary><strong>Technical expertise, architecture diagrams and debugging approach</strong></summary>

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

</details>

## Contact

- **Email:** [nil.prajapati091130@gmail.com](mailto:nil.prajapati091130@gmail.com)
- **Phone:** [+91 72046 80206](tel:+917204680206)
- **Location:** Pune, India

---

[Engineering portfolio](https://nilprajapati97.github.io/) · [Professional experience](https://nilprajapati97.github.io/#experience) · [All public repositories](https://github.com/nilprajapati97?tab=repositories)

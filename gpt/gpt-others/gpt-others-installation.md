# Development Environment Setup & Audit

This document outlines the audit of the existing development environment, the architectural decisions made for this project, and the installation steps for the Flutter SDK to build a custom `yt-dlp` GUI for Windows.

## 1. Project Context
The goal of this project is to build a lightweight, ad-free GUI wrapper for `yt-dlp` to replace paid/quota-restricted software (like Save4k). This repository serves as both a functional tool and a portfolio piece demonstrating cross-platform development skills.

## 2. Tech Stack Decisions
*   **Backend Engine:** `yt-dlp` (Chosen over `youtube-dl` for active maintenance, faster updates, and better bypassing of modern YouTube throttling).
*   **GUI Framework:** **Flutter** (Chosen over Python and React Native. Flutter compiles to native Windows, macOS, and mobile from a single codebase, offers excellent UI components, and handles background processes efficiently).
*   **IDE:** **VS Code** (Chosen over Android Studio. It is significantly lighter on system resources and perfectly suited for desktop-first development).

## 3. Existing System Audit
A deep scan of the `C:\` and `D:\` drives was conducted to locate existing development tools and prevent redundant installations.

*   **System Drive (C: - NVMe):**
    *   VS Code: `AppData\Local\Programs\Microsoft VS Code\`
    *   Python (Base): `AppData\Roaming\uv\python\...`
    *   Python (College Env): `C:\dev\python311` *(Intentionally left untouched; venvs are not relocatable).*
    *   Node.js & Git: `C:\Program Files\`
    *   C++ Compilers / MSYS2: `C:\msys64\`
    *   **Visual Studio Build Tools 2022:** `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools`
*   **Storage Drive (D: - SATA/NVMe):**
    *   Java JDK: `D:\Program Files\Eclipse Adoptium\`
    *   Engineering Tools (KiCad, Eplan, etc.): `D:\Program Files\`

## 4. Flutter Installation Strategy
*   **Location:** `C:\dev\flutter`
    *   *Reasoning:* Flutter requires write access to its own directory to manage caches, builds, and updates. Installing in protected folders like `C:\Program Files` causes permission errors. `C:\dev` keeps it parallel to other custom environments without admin restrictions.
*   **Dependencies:** Flutter will **not** auto-install Visual Studio or the Windows SDK. It detects and utilizes the existing **Visual Studio Build Tools 2022** and **Windows 10 SDK** already present on the system, saving gigabytes of disk space.

## 5. Environment Verification (`flutter doctor -v`)
The environment is successfully configured. Android tooling is intentionally omitted as the initial target is Windows Desktop.

```text
[✓] Flutter (Channel stable, 3.50.1, on Microsoft Windows [Version 10.0.26300.9974])
    • Flutter version 3.50.1 on channel stable at C:\dev\flutter
[✓] Windows Version (Windows 11 or higher, 26H2, 2009)
[✗] Android toolchain - develop for Android devices
    X Unable to locate Android SDK. (Intentionally skipped for Windows target)
[✓] Chrome - develop for the web
[✓] Visual Studio - develop Windows apps (Visual Studio Build Tools 2022 17.14.13)
    • Visual Studio at C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools
    • Windows 10 SDK version 10.0.26100.0
[✓] Connected device (3 available)
    • Windows (desktop) • windows • windows-x64
[✓] Network resources
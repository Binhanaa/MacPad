<div align="center">

<img src="docs/logo.png" width="116" height="116" alt="MacPad Native macOS Code Editor Icon" />

# MacPad — محرر الأكواد الأصيل للماك

### **Fast, Zero-Telemetry Native Code & RTL Text Editor for macOS**  
### **محرر نصوص وأكواد برمجية أصيل ومجاني فائق السرعة لنظام الماك**

[![Platform: macOS 11+ Universal](https://img.shields.io/badge/macOS-11.0%2B%20Universal-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://github.com/Binhanaa/MacPad/releases)
[![Engine: C++ & Objective-C++](https://img.shields.io/badge/Core-Objective--C%2B%2B%20%2B%20Scintilla-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#build--test-from-source)
[![RTL Support](https://img.shields.io/badge/Arabic%20%26%20RTL-First--Class%20Native-0EA5E9?style=flat-square)](#key-capabilities)
[![Telemetry: Zero](https://img.shields.io/badge/Privacy-Zero%20Telemetry-22C55E?style=flat-square)](#privacy-guarantee)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-10B981?style=flat-square)](./LICENSE)

[Download Latest DMG](https://github.com/Binhanaa/MacPad/releases/latest) · [Capabilities](#key-capabilities) · [الشرح بالعربية](#-محرر-macpad-لنظام-الماك) · [Privacy](#privacy-guarantee) · [Build from Source](#build--test-from-source)

</div>

---

![MacPad Native macOS Code Editor Overview Banner](docs/social-preview.png)

## Overview

**MacPad** is a fast, native macOS source-code and plain-text editor built in **Objective-C++** and **C++** atop **Scintilla** and **Lexilla** — designed for developers and writers who want instantaneous startup, multi-tab session persistence, regex search/replace, and **first-class Arabic & Right-to-Left (`RTL`) text editing** with zero subscriptions and zero telemetry.

---

## Key Capabilities

- **Instant Native Performance (`Scintilla` + `Lexilla`):** Syntax highlighting across Swift, C, C++, Objective-C, Rust, Python, JavaScript, TypeScript, PHP, HTML, CSS, SQL, JSON, XML, YAML, and Shell scripts.
- **First-Class Bidirectional (`Arabic RTL` / `LTR`) Editing:** Writing direction adapts seamlessly — scrollbars, word selection, and code-folding margins remain clean and readable in both Arabic (`RTL`) and English (`LTR`).
- **Multi-Tab Session Persistence:** Keeps open tabs, unsaved drafts, and per-tab zoom levels intact across restarts.
- **Fast Regular Expression Find & Replace:** Full regex search, multi-occurrence highlighting, and bidirectional code folding.

---

<div dir="rtl">

## محرر MacPad لنظام الماك

**MacPad** هو محرر أكواد ونصوص أصيل ومجاني بالكامل لنظام `macOS` (يدعم معالجات `Apple Silicon` و`Intel`) مبني بلغات `C++` و`Objective-C++` مع محركي `Scintilla` و`Lexilla` لتقديم سرعة استجابة فورية بدون استهلاك موارد أو اشتراكات.

### أبرز المميزات:
- **دعم أصيل ومتقن للغة العربية (`RTL`):** محاذاة صحيحة للنصوص العربية مع انتقال شريط التمرير لليسار وتحديد دقيق للكلمات وطيّ الأكواد في كلا الاتجاهين.
- **تلوين الصياغة البرمجية لعشرات اللغات** مع استعادة الجلسات والتبويبات المفتوحة والبحث والاستبدال بالتعبيرات النمطية (`Regex`).
- **خصوصية مطلقة (`0` تتبع):** تبقى جميع ملفاتك وإعداداتك محلياً على جهازك دون أي حسابات أو رفع سحابي.

</div>

---

## Installation

1. Download the latest **`MacPad.dmg`** from **[Releases](https://github.com/Binhanaa/MacPad/releases/latest)**.
2. Open the disk image and drag **MacPad** to `/Applications`.
3. Supports **macOS 11 Big Sur** or later (`Apple Silicon` & `Intel`).

---

## Privacy Guarantee

MacPad requires no account and never transmits document contents anywhere. Preferences, backups, and session state remain strictly local in `~/Library/Application Support/Nextpad++`.

---

## Build & Test from Source

Requires **CMake 3.20+** and **Xcode**:

```bash
# Build Release Application Bundle (build/MacPad.app)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target NotepadPlusPlusMac -j 8

# Run Headless Search & Editor Verification Suite
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --target npp_tests -j 8
ctest --test-dir build-release --output-on-failure
```

---

## License & Credits

Distributed under the **[GNU General Public License v3.0](./LICENSE)**, Maintained by **[Abdallah (`@Binhanaa`)](https://github.com/Binhanaa)**.
- **Don Ho** — original author of Notepad++.
- **Andrey Letov** — macOS port lineage.
- **Scintilla & Lexilla** — native editing component and lexers.

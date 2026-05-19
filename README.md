# YABAL Custom Fork - Yet Another BPMN Auto Layout

**Automated, intelligent layout for BPMN diagrams**

This repository is a custom fork of the original **YABAL - Yet Another BPMN Auto Layout** project, created by **Ivan Tulaev**.

The purpose of this fork is to study, adapt, and modify the original codebase according to specific needs related to BPMN diagram visualization, layout improvement, and process documentation.

The original project provides automated layout algorithms that transform BPMN XML files into more organized, readable, and visually structured diagrams. In this fork, I am making my own modifications to the code in order to test improvements, adjust layout behavior, and explore new possibilities for BPMN auto layout.

[![Live Demo](https://img.shields.io/badge/demo-live-green)](https://ivantulaev.github.io/yet-another-bpmn-auto-layout/)
[![npm version](https://img.shields.io/npm/v/yet-another-bpmn-auto-layout)](https://www.npmjs.com/package/yet-another-bpmn-auto-layout)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

## 🔀 About This Fork

This repository was forked from the original project:

```bash
https://github.com/IvanTulaev/yet-another-bpmn-auto-layout
```

This fork keeps the original project as a foundation, while allowing custom development and experimentation.

The main goals of this fork are:

- To understand the internal structure of the BPMN auto layout algorithm
- To modify and adapt the original code
- To improve the visual organization of BPMN diagrams
- To test new layout strategies for BPMN elements
- To adjust spacing, alignment, and readability
- To explore improvements for lanes, participants, subprocesses, events, gateways, and activities
- To adapt the tool for process documentation and institutional use

## ✨ Features

### 🏢 **Collaboration Layout**

- Visualize all participants in BPMN collaborations
- Hierarchical lane representation as tree structures
- Organize BPMN elements inside participants and lanes

### 🔄 **Smart Sub-Process Handling**

- **Collapsed sub-processes** displayed as nested diagrams
- **Expanded sub-processes** integrated within parent flows
- Context-aware layout based on sub-process type

### 📊 **Process Organization**

- Independent process graphs arranged on separate grid lines
- Logical grouping of related elements
- Optimized spacing for readability
- Better structure for large BPMN diagrams

### 💾 **Data Element Support**

- **DataObjects** and **DataStores** positioned intelligently
- Consistent alignment with flow elements
- Placement within appropriate participant lanes

### 🛠 **Developer Experience**

- **Debug mode** with step-by-step layout visualization
- Browser-based test statistics
- Stable element ordering for predictable results
- Large process graph optimization for human comprehension

## 🧩 Custom Modifications

This fork is being used to make custom modifications to the original source code.

Possible modifications include:

- Adjusting the layout direction from left to right
- Improving the alignment of BPMN activities
- Reducing visual clutter in complex diagrams
- Improving spacing between tasks, events, and gateways
- Adjusting the position of subprocesses
- Improving the organization of participants and lanes
- Testing new automatic layout rules
- Making diagrams easier to read, present, and validate with business teams

The changes made in this fork will be documented progressively as the code evolves.

## 🚀 Quick Start

### Installation

```bash
npm install
```

If using the original package directly:

```bash
npm install yet-another-bpmn-auto-layout
```

### Basic Usage

```javascript
import { layoutProcess } from 'yet-another-bpmn-auto-layout';
import diagramXML from './diagram.bpmn';

// Apply automatic layout to your BPMN diagram
const diagramWithLayoutXML = await layoutProcess(diagramXML);

console.log(diagramWithLayoutXML);
```

## 🖥️ Interactive Demo

### For Business Analysts & Team Members

1. **Clone this fork and run the demo:**

```bash
git clone <YOUR_REPOSITORY_URL>
cd yet-another-bpmn-auto-layout
npm install
npm start
```

2. **Open your browser**

The application usually opens automatically at:

```bash
http://localhost:8080
```

3. **Use the interface:**

- **Upload** your BPMN file using the left panel and the "Open" button
- **View** the automatically laid out diagram
- **Analyze** the organization of the BPMN elements
- **Download** the result using the right panel and the "Download" button

## 🧪 Testing

### Run Test Suite

```bash
# Run tests and view results in terminal
npm run test

# Run tests with browser inspection
npm run test:inspect

# Update snapshots after verification
npm run test:update-snapshots
```

### Test Specific Features

```bash
# Test grid layout functionality
npm run test ./test/GridSpec.js
```

## 📁 Project Structure

Place test BPMN files in:

```bash
/test/fixtures/
```

## ⚠️ Current Limitations

The following BPMN elements are not currently auto-laid:

- Text annotations
- Groups

These limitations come from the current implementation and may be addressed in future modifications of this fork.

## 🔗 Resources & Support

- **[Original Live Demo](https://ivantulaev.github.io/yet-another-bpmn-auto-layout/)** - Try the original demo
- **[Original GitHub Repository](https://github.com/IvanTulaev/yet-another-bpmn-auto-layout)** - Original project by Ivan Tulaev
- **[Original GitHub Issues](https://github.com/IvanTulaev/yet-another-bpmn-auto-layout/issues)** - Report bugs or request features in the original project
- **npm Package** - `yet-another-bpmn-auto-layout`

## 👤 Credits

This project is based on the original repository created by **Ivan Tulaev**.

Original repository:

```bash
https://github.com/IvanTulaev/yet-another-bpmn-auto-layout
```

This fork keeps the appropriate recognition of the original author and uses the original codebase as a foundation for study, customization, and further development.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 📝 Note

This repository is a personalized fork of the original YABAL project. It does not replace the original version. It is being used for experimentation, code modification, and improvement of BPMN automatic layout behavior.

---

**YABAL Custom Fork** - Improving BPMN diagram readability through experimentation and custom layout modifications.

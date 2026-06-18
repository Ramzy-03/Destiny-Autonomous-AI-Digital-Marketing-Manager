# 🎯 Destiny: Autonomous AI Digital Marketing Manager

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.31.0-red.svg)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

**Destiny** is a next-generation autonomous AI agent designed to revolutionize digital marketing. It doesn't just automate tasks; it reasons, plans, executes, and learns from results to continuously optimize marketing performance across multiple platforms.

---

## 🚀 Overview

Destiny operates as an intelligent "Marketing Manager in a Box." Built for the modern digital landscape, it integrates advanced Large Language Models (LLMs), Machine Learning, and a persistent memory system to handle the entire marketing lifecycle autonomously.

### Core Capabilities:
*   **Autonomous Strategy:** Understands business goals and creates multi-step execution plans.
*   **Content Creation:** Generates high-converting copy for blogs, social media, and ads via Claude API.
*   **Multi-Platform Execution:** Directly integrates with Facebook, Instagram, LinkedIn, and Twitter/X.
*   **Predictive Analytics:** Uses a Hybrid Learning System to forecast engagement, conversions, and ROI.
*   **Self-Improving Memory:** Learns from every campaign to improve future decision-making.

---

## 🏗️ Architecture

Destiny follows a modular, agentic architecture:

```text
destiny-agent/
├── destiny/                # Core Package
│   ├── agent.py            # Main Autonomous Agent Logic
│   ├── hybrid_learning.py  # ML-Real-time Adaptation System
│   ├── tools.py            # 17+ Modular Marketing Tools
│   ├── memory.py           # Persistent Experience Store
│   ├── config.py           # Configuration Management
│   └── ...                 # Integrations & Utilities
├── data/                   # Marketing Datasets (CSV)
├── models/                 # Pre-trained ML Models
├── memory_store/           # Agent's Long-term Memory
├── tests/                  # System & Unit Tests
├── app.py                  # Streamlit Dashboard (Entry Point)
├── fixer.py                # Dependency & Environment Doctor
└── requirements.txt        # Project Dependencies
```

---

## 🛠️ Quick Start

### Prerequisites
*   Python 3.8 - 3.11
*   An [Anthropic Claude API Key](https://console.anthropic.com/) (Optional for Demo Mode)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/yourusername/destiny-marketing-agent.git
    cd destiny-marketing-agent
    ```

2.  **Setup Environment:**
    ```bash
    # Create a virtual environment
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Dependencies & Verify:**
    ```bash
    python fixer.py
    ```

4.  **Launch the Dashboard:**
    ```bash
    streamlit run app.py
    ```

---

## 🧠 Hybrid Learning System

Destiny features a unique dual-layer intelligence:
1.  **Offline Learning:** Models trained on 70,000+ real marketing campaigns from Kaggle.
2.  **Real-time Adaptation:** Adjusts strategies on-the-fly based on live performance data from social APIs.

---

## 📱 Platform Integration

Configure your social media credentials in the `.env` file to enable production mode:
*   **Facebook & Instagram:** via Meta Graph API
*   **LinkedIn:** via LinkedIn Marketing Developer Platform
*   **Twitter/X:** via Twitter API v2
*   **Claude AI:** For high-quality content generation

*Don't have keys yet? Destiny runs in **Demo Mode** out of the box to showcase its reasoning capabilities without incurring costs.*

---

## 🎓 Graduation Project

Destiny was developed as a graduation project for **AI Systems Engineering**. It demonstrates:
*   **Agentic Workflows:** Autonomous goal decomposition and tool selection.
*   **Hybrid AI:** Integration of LLM reasoning with classic ML predictive modeling.
*   **Full-Stack Implementation:** From low-level API integrations to a professional UI dashboard.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines before submitting a Pull Request.

---
*Developed with 🎯 for the future of Autonomous Marketing.*
"# Destiny-Autonomous-AI-Digital-Marketing-Manager" 

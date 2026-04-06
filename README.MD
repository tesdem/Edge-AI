# Edge AI in Action: A Practical Guide to On-Device Intelligence

[![Python 3.9+](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-5-red.svg)](https://www.raspberrypi.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## 📌 Overview

This comprehensive Jupyter notebook provides a complete, hands-on journey through **Edge AI** — running machine learning models directly on edge devices without cloud dependency. You'll learn to build, optimize, deploy, and monitor real-time computer vision applications on devices like Raspberry Pi.

### 🎯 What You'll Learn

- **Why Edge AI matters** — Latency, privacy, cost, and offline capabilities
- **Framework comparison** — TensorFlow Lite vs ONNX Runtime vs MediaPipe
- **Model optimization** — Quantization (4x smaller, 3.2x faster) and pruning
- **Algorithm selection** — YOLOv4-Tiny, MobileNetV2, EfficientDet benchmarks
- **Real-time deployment** — Face detection at 45+ FPS on Raspberry Pi 5
- **Performance monitoring** — Interactive dashboards with inference metrics
- **System resource tracking** — CPU, memory, temperature monitoring

### ✨ Features

- ✅ **Complete end-to-end pipeline** from training to deployment
- ✅ **Live camera inference** with MediaPipe and TensorFlow Lite
- ✅ **Interactive dashboards** using Plotly for performance monitoring
- ✅ **Model optimization** with INT8 quantization (3.2x speedup)
- ✅ **Framework benchmarks** comparing TFLite, ONNX, and MediaPipe
- ✅ **System resource monitoring** for CPU, memory, and temperature
- ✅ **Production-ready code** with error handling and documentation

---

## 🚀 Quick Start

### Prerequisites

- **Hardware** (recommended): Raspberry Pi 5 (4GB+ RAM) with camera module or USB webcam
- **Hardware** (minimum): Any system with Python 3.9+ for development
- **Software**: Raspberry Pi OS Bookworm (or any Linux/macOS/Windows with Python)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/edge-ai-comprehensive.git
cd edge-ai-comprehensive

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Jupyter
pip install jupyter

# Launch the notebook
jupyter notebook edge_ai_comprehensive.ipynb
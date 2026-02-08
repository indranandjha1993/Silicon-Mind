# 🏛️ Silicon-Mind: Build Your Own LLM

> **From Black Box to Glass Box**: A beginner-friendly journey to understanding Large Language Models by building one from scratch on Apple Silicon.

## 🎯 Mission

Transform from Python beginner to AI Architect by building a Small Language Model (SLM) that runs locally on your M-Series Mac. No cloud APIs, no mystery—just pure, observable logic.

## 🚀 What You'll Learn

- **Zero Prerequisites**: Start with basic Python, end with deep AI understanding
- **Absolute Observability**: Every mathematical operation visualized
- **Hardware Mastery**: Exploit Apple's Unified Memory Architecture
- **Analogy-Driven**: Complex concepts explained through real-world stories

## 📚 The 8-Chapter Journey

| Chapter | Title | Analogy | Goal |
|---------|-------|---------|------|
| 00 | The Forge | The Carpenter's Workshop | Master Python Tensors & M5 GPU Setup |
| 01 | The Digital Alphabet | The GPS Dictionary | Convert words into geometric coordinates |
| 02 | The Art of Attention | The Cocktail Party | Learn how words "focus" on neighbors |
| 03 | The Info Factory | The Assembly Line | Build the Transformer Block |
| 04 | The Crystal Ball | The Game of Hangman | Master predictive logic & Causal Masking |
| 05 | The Training Gym | The "Hot or Cold" Game | Teach the model through mistakes |
| 06 | The Friendly Assistant | Teaching Manners | Fine-tune for instruction following |
| 07 | The Private Brain | The Locked Library | Deploy offline AI on your Mac |

## 🛠️ Technical Stack

- **Engine**: PyTorch with MPS (Metal Performance Shaders)
- **Visualization**: Matplotlib & Seaborn
- **Model**: Silicon-GPT (~15M parameters)
- **Hardware**: Apple Silicon (M1/M2/M3/M4/M5)

## 📦 Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Verify Apple Silicon acceleration
python -c "import torch; print(f'MPS Available: {torch.backends.mps.is_available()}')"
```

## 🎓 How to Use

1. Start with `00_The_Forge.ipynb` to set up your environment
2. Progress sequentially through each chapter
3. Run every code cell and observe the visualizations
4. Complete the "Live Probe" exercises at the end of each chapter

## 🎨 Design Philosophy

Each notebook follows the "Eye-Catcher" layout:
- **Vibe Header**: Custom styled chapter introduction
- **Why Section**: Intent explanation before each code block
- **Analogy Box**: Math translated into stories (💡)
- **Live Probe**: Visualizations of the model's internal state

## 🏆 Final Goal

By the end, you'll have:
- A working LLM running entirely on your Mac
- Deep understanding of every component
- The ability to modify and experiment with your own architecture
- A private, offline AI assistant

---

**Let's demystify AI, one tensor at a time.** 🚀

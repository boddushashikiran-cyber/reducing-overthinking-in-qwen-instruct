# Reducing Overthinking in LLMs using GRPO 🧠

An experimental reinforcement learning project focused on improving the reasoning efficiency of Large Language Models (LLMs) by reducing unnecessary reasoning while preserving answer accuracy.

## 📌 Overview

Large Language Models often generate lengthy reasoning traces, even for relatively simple questions. While detailed reasoning can be useful for complex problems, excessive reasoning on simpler tasks increases token usage, inference cost, and response time.

This project explores a difficulty-aware reward optimization approach using **Group Relative Policy Optimization (GRPO)** to encourage more efficient reasoning without compromising correctness.

## 🎯 Objectives

- Reduce unnecessary reasoning in LLM-generated responses.
- Preserve answer accuracy across different question difficulties.
- Develop a difficulty-aware reasoning length penalty.
- Explore reinforcement learning for optimizing LLM response behaviour.
- Improve token efficiency without discouraging necessary reasoning.

## 🧠 Model & Dataset

- **Base Model:** Qwen2.5-1.5B-Instruct
- **Dataset:** GSM8K (Grade School Math 8K)
- **Experimental Subset:** 500 questions
- **Optimization Method:** Group Relative Policy Optimization (GRPO)
- **Task:** Mathematical reasoning and answer generation

## ⚙️ Methodology

The project uses GRPO to optimize the model's response behaviour through a reward-based training approach.

A difficulty-aware penalty is introduced to discourage unnecessarily long reasoning traces.

### Difficulty-Aware Penalty

Different penalty coefficients are assigned based on question difficulty:

| Difficulty | Penalty Coefficient |
|---|---:|
| Easy | 0.5 |
| Medium | 0.02 |
| Hard | 0 |

The length penalty is calculated as:

`Length Penalty = 0.1 × Penalty Coefficient × Generated Tokens`

The penalty is incorporated into the reward function to encourage concise responses while allowing more detailed reasoning for difficult problems.

### Optimization Strategy

1. Load the pretrained Qwen2.5-1.5B-Instruct model.
2. Prepare a subset of 500 GSM8K questions.
3. Categorize questions based on difficulty.
4. Generate multiple responses for each question.
5. Evaluate answer correctness.
6. Apply difficulty-aware length penalties.
7. Optimize model responses using GRPO.
8. Compare response length and accuracy before and after optimization.

## 📊 Results

<badge color="success">Experimental Result</badge>

- **7.8% reduction** in generated response length.
- Maintained answer accuracy in the evaluated experiments.
- Encouraged shorter reasoning for easier questions while retaining flexibility for harder questions.

The results indicate that difficulty-aware reward design can help improve reasoning efficiency without unnecessarily restricting complex reasoning.

## 🛠️ Technologies & Concepts

- Python
- PyTorch
- Transformers
- Qwen2.5
- GSM8K
- Reinforcement Learning
- Group Relative Policy Optimization (GRPO)
- Reward Engineering
- LLM Fine-Tuning

## 🔬 Key Learnings

- Understanding reinforcement learning-based LLM optimization.
- Designing reward functions for desired model behaviour.
- Balancing response efficiency and answer correctness.
- Evaluating model performance beyond a single metric.
- Understanding the importance of difficulty-aware optimization.

## 🚀 Future Improvements

- Experiment with larger language models.
- Evaluate on additional mathematical reasoning benchmarks.
- Explore adaptive reward coefficients.
- Compare GRPO with other preference and reinforcement learning approaches.
- Investigate reasoning efficiency across different domains.

## 👨‍💻 Author

**Kiran**  
B.Tech – Mathematics & Computing  
National Institute of Technology, Warangal

---

*Exploring more efficient reasoning through reinforcement learning.*

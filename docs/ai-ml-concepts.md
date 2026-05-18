# Task 2 – AI & ML Concepts

This document contains my notes for **Task 2** of the AI & Machine Learning internship: an introduction to the core concepts of Artificial Intelligence (AI) and Machine Learning (ML).

---

## What is Artificial Intelligence (AI)?

**Artificial Intelligence (AI)** is the field of computer science focused on creating systems that can perform tasks that usually require human intelligence. Examples include:

- Understanding and generating human language  
- Recognizing images and objects  
- Making decisions or recommendations  
- Playing games and solving problems

AI systems can be rule‑based (hard‑coded logic) or data‑driven (learning from examples).

---

## What is Machine Learning (ML)?

**Machine Learning (ML)** is a subfield of AI where systems **learn patterns from data** instead of being explicitly programmed with fixed rules.

Key idea:
- Give ML model **data + correct answers** (or just data),  
- It discovers patterns,  
- Then it can **make predictions** on new, unseen data.

ML is one of the main ways to build intelligent AI systems today.

---

## Difference Between AI and ML

| Concept | Description |
|--------|-------------|
| **AI** | Broad idea of machines behaving in an “intelligent” way. Any system that mimics human‑like reasoning, language, or vision is AI. |
| **ML** | One technique to achieve AI. ML algorithms **learn from data** to make predictions or decisions. |

- **All ML is AI**, but **not all AI is ML**.  
  - Example: A simple rule‑based chatbot is AI but not ML.  
  - Example: A spam detector trained on emails is both AI and ML.

---

## Types of Artificial Intelligence

### 1. Narrow AI (Weak AI)

- Designed for a **specific task or domain**.  
- Cannot generalize to tasks outside its design.  

**Examples**:
- Virtual assistants (Siri, Alexa, Google Assistant)  
- Recommendation systems (Netflix, YouTube, Amazon)  
- Spam filters, face recognition, language translators, chatbots

### 2. General AI (Strong AI)

- Hypothetical AI that can **understand, learn, and reason** across many domains, like a human.  
- Can transfer knowledge from one task to another flexibly.

This level of AI **does not yet exist**; current systems are all Narrow AI.

---

## Types of Machine Learning

### 1. Supervised Learning

- Model learns from **labeled data**: each input has a known output (label).  
- Goal: predict the correct label for new inputs.

**Types**:
- **Classification**  
  - Predict a category (class).  
  - Example: Is an email **spam or not spam?**  
- **Regression**  
  - Predict a continuous number.  
  - Example: Predict house **price** from size, location, etc.

### 2. Unsupervised Learning

- No labels are given.  
- Model finds **patterns or structure** in the data on its own.

**Common tasks**:
- **Clustering**  
  - Group similar data points.  
  - Example: Group customers into segments for marketing.  
- **Dimensionality reduction**  
  - Reduce number of features while keeping important information.  
  - Example: PCA for data compression.

### 3. Reinforcement Learning

- Model (called an **agent**) learns by interacting with an environment.  
- It gets **rewards or penalties** based on its actions.

**Core idea**:
- Learn a **policy** that maximizes total reward over time.

**Examples**:
- Game‑playing agents (e.g., chess, Go)  
- Robotics control  
- Some self‑driving‑like training simulations

---

## Real‑World Applications of AI/ML

### 1. Healthcare

- Disease prediction and diagnosis from medical images or patient records.  
- Drug discovery and personalized treatment plans.  
- Appointment scheduling and chatbots for patient support.

### 2. Finance

- Fraud detection in credit card / banking transactions.  
- Credit scoring and loan approval systems.  
- Algorithmic trading and stock price prediction (with caution!).

### 3. E‑commerce & Web

- Product recommendations (Amazon, Flipkart).  
- Search ranking and personalized feeds (YouTube, social media).  
- Chatbots and virtual customer support agents.

### 4. Manufacturing & Industry

- Predictive maintenance (detect machine failure before it happens).  
- Quality control using image‑based inspection.  
- Optimizing supply chain and logistics.

### 5. Autonomous Systems

- Self‑driving cars and advanced driver‑assistance systems.  
- Drones for delivery, surveillance, or inspection.  
- Warehouse robots and sorting systems.

---

## Why This Matters for My Internship

Understanding these concepts helps me:
- Choose the right **type of ML** for a problem (supervised vs unsupervised vs reinforcement).  
- Select appropriate **datasets** and define correct **target variables**.  
- Design better **features** and models when I move to hands‑on tasks (Task 1: preprocessing, Task 3+: model training and evaluation).

This Task 2 builds the **conceptual foundation** needed before deep hands‑on coding and model building.

---

These notes are based on the Udemy courses:  
- [Introduction To Artificial Intelligence](https://www.udemy.com/course/introduction-to-artificial-intelligence-c/)  
- [AI Literacy Essentials: Working Responsibly with AI](https://www.udemy.com/course/ai-literacy-essentials-working-responsibly-with-ai/)
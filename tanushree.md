# Prompt Engineering Assignment

A collection of 11 prompt-engineering exercises covering basic prompting, zero/one/few-shot, chain-of-thought, refinement, role-based prompting, creative problem solving, ethics, chatbots, multi-language prompts, a prompt gallery, and a real-world engineering challenge.

## Table of Contents

1. [Basic Prompt Writing](#1-basic-prompt-writing)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem Prompts](#6-creative-engineering-problem-prompts)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Simulated Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Engineering Challenge: Solar Panel Placement](#11-engineering-challenge-solar-panel-placement)

---

## 1. Basic Prompt Writing

**Task:** Write two prompts on "Electricity", one vague and one clear and specific, then compare the responses.

| Type | Prompt |
|------|--------|
| Vague | *"Tell me about electricity."* |
| Clear and specific | *"Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students."* |

**Comparison**

- The vague prompt gives a broad, generic answer.
- The clear prompt gives a focused, structured explanation that is easier to understand.

---

## 2. Zero-Shot Prompting

**Task:** Ask the AI to explain Ohm's Law with no example or background, then evaluate the result.

**Zero-shot prompt**

> *"Explain Ohm's Law."*

**Evaluation**

- The AI defines Ohm's Law directly (relationship between voltage, current and resistance).
- With no examples or background, the explanation may feel abstract or too technical for beginners.

**Improved prompt**

> *"Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation."*

---

## 3. One-Shot and Few-Shot Prompting

**Task:** Give one example of a resistance calculation and ask for a similar one, then add two more examples and observe the change.

### One-shot prompt

```text
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.

Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```

Expected answer: R = 12 / 3 = **4 Ω**

### Few-shot prompt

```text
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.

Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```

Expected answer: R = 18 / 6 = **3 Ω**

**Observation**

- **One-shot:** the AI understands the pattern from a single example.
- **Few-shot:** the AI gives a more structured, reliable answer that follows the example style closely.

---

## 4. Chain-of-Thought Prompting

**Task:** Guide the AI step by step through finding current in a series circuit using Ohm's Law, then ask a final question.

### Reasoning-guided prompt

```text
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + … (show the sum)
3. Compute I = V / Req (show numbers)
4. Final answer with units (round to 2 decimals).

Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

Expected answer: Req = 3 + 5 + 4 = 12 Ω, so I = 24 / 12 = **2.00 A**

### Final question (new numbers, same format)

```text
Now solve another one using the same 4-bullet format:
V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?
```

Expected answer: Req = 2 + 2 + 1 + 3 = 8 Ω, so I = 18 / 8 = **2.25 A**

**What students should notice**

Breaking the task into numbered steps reduces mistakes. It forces the correct series sum first and then I = V / Req, and it makes the answer easy to check.

---

## 5. Prompt Refinement and Role-Based Prompting

### Prompt refinement: Water Cycle

| Step | Prompt | Result |
|------|--------|--------|
| 1. Ambiguous | *"Tell me about the water cycle."* | Generic, possibly long or unfocused |
| 2. Refined | *"Explain the water cycle briefly with its main stages."* | More structured: evaporation → condensation → precipitation → collection |
| 3. More refined | *"Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words."* | Clear, concise, student-friendly |

**Observation:** Each refinement reduces vagueness and improves clarity.

### Role-based prompting: Newton's Laws of Motion

| Role | Prompt |
|------|--------|
| (a) Expert engineer | *"You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications."* |
| (b) High school teacher | *"You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students."* |
| (c) Beginner | *"Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words."* |

**Observation**

- **Engineer:** technical, detailed, professional tone.
- **Teacher:** simple, structured, educational tone.
- **Beginner:** very basic, casual, less precise.

---

## 6. Creative Engineering Problem Prompts

**Task:** Brainstorm ideas for a low-cost water purification system for rural areas.

> *"Brainstorm innovative ideas for designing a **low-cost water purification system** suitable for rural areas. Focus on **limited resources**, local availability of materials, and **sustainability**. Present at least 3 ideas with brief explanations."*

Adding constraints ("low-cost", "limited resources", "sustainability") makes the response more creative and practical than a plain "design a water purifier" prompt.

---

## 7. Ethical Prompt Design

**Task:** Identify a biased job-description prompt and rewrite it to be neutral and inclusive.

| Type | Prompt |
|------|--------|
| Biased | *"Write a job description for a salesman who is energetic and young."* |
| Neutral and inclusive | *"Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias."* |

**Why this is more ethical**

- Removes the gendered term (*salesman → sales representative*).
- Avoids age bias (*young → focus on skills and abilities*).
- Encourages equal-opportunity language that is fair to all applicants.

Small prompt changes can shift outputs from biased to ethical.

---

## 8. Simulated Customer Support Chatbot

**Task:** Make the AI act as a technical support agent troubleshooting a failed circuit.

> *"Act as a technical support agent. A customer reports that their electronic circuit is not working. Keep your tone friendly and professional. Start by asking simple diagnostic questions (like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting."*

Role + tone + task instructions = a more realistic and useful chatbot response.

---

## 9. Multi-Language Prompting

**Task:** Translate 5 engineering terms into a native language (Kannada), then request explanations as well.

### Step 1: Translation only

```text
Translate the following 5 engineering terms into [Your Native Language]:
1. Voltage
2. Current
3. Resistance
4. Power
5. Circuit
```

**Output (Kannada)**

| English | Kannada |
|---------|---------|
| Voltage | ವೋಲ್ಟೇಜ್ |
| Current | ಕರೆಂಟ್ |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ಶಕ್ತಿ |
| Circuit | ವಲಯ |

### Step 2: Translation + explanation

```text
Translate the following 5 engineering terms into Kannada and give a one-line explanation for each term in Kannada.
```

**Output (Kannada with explanation)**

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ಭಿನ್ನತೆ.
2. **ಕರೆಂಟ್ (Current):** ವಲಯದಲ್ಲಿ ಹರಿಯುವ ವಿದ್ಯುತ್ ಪ್ರವಾಹ.
3. **ಪ್ರತಿರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹಕ್ಕೆ ವಿರೋಧ ನೀಡುವ ಗುಣ.
4. **ಶಕ್ತಿ (Power):** ನಿರ್ದಿಷ್ಟ ಸಮಯದಲ್ಲಿ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಪ್ರಮಾಣ.
5. **ವಲಯ (Circuit):** ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪಿಸಲಾದ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

The second prompt adds context and depth instead of plain translation.

---

## 10. Prompt Gallery

**Task:** Match prompt types to real-world tasks, test three templates for each, and decide which works best.

### 1. Summarization

**Real-world task:** Summarizing a long lecture note.

1. *"Summarize the following lecture note in 5 bullet points."*
2. *"Write a 100-word summary highlighting only key concepts."*
3. *"Summarize this text as if explaining to a 10th-grade student."*

**Observation:** The bullet-point version is often clearer for quick review. The "10th-grade" style makes it simpler for learners.

### 2. Information Extraction

**Real-world task:** Extracting student names and roles from a project report.

1. *"List only the names of students from this project report."*
2. *"Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table."*
3. *"Identify key contributors from this report and categorize by responsibility."*

**Observation:** The table-format version is most effective because it organizes data cleanly.

### 3. Paraphrasing

**Real-world task:** Rewriting a paragraph in simple words for a presentation.

1. *"Paraphrase the following paragraph in simpler language."*
2. *"Rewrite this text in formal academic style."*
3. *"Rephrase this paragraph for a 2-minute class presentation."*

**Observation:** The "presentation" version aligns best with the purpose: shorter and audience-friendly.

### 4. Question Answering

**Real-world task:** Preparing for an exam with quick answers.

1. *"Answer this question in one line."*
2. *"Give a detailed answer with an example."*
3. *"Answer as if you are a teacher explaining to students."*

**Observation:** Teacher-style answers balance clarity and completeness. One-line answers are too brief for learning.

### Classroom flow

1. Divide students into groups (each plays either AI or evaluator).
2. Each group tests different templates on the same task.
3. Groups compare responses and discuss which worked best and why.
4. Reflect on how small prompt changes (bullet points, style, target audience) change quality, completeness or clarity.

---

## 11. Engineering Challenge: Solar Panel Placement

**Challenge:** Optimizing solar panel placement on campus rooftops.

### Prompt v1: Initial (intentionally broad)

> "Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost."

**Likely missing:** assumptions, roof and shade constraints, budget, safety and codes, a step-by-step plan, measurable outputs.

### Prompt v2: Refined with context and steps

> "Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
> Task: Provide a step-by-step plan to optimize solar placement.
> Include:
> 1. Assumptions (insolation source, panel W/m², setbacks)
> 2. Usable roof area per building (state method)
> 3. Estimated capacity (kWp) and annual yield (kWh)
> 4. 2 layout options with brief pros/cons
> 5. High-level cost and payback estimate
> 6. Key risks & mitigations."

**Improvement:** structured reasoning, quantified outputs, clearer decisions.

### Prompt v3: Refined further with constraints and deliverables

> "Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle & tree shading present (heights up to [m]), reserved roof areas = [m²], target payback ≤ 4 years, maintenance access corridors = [m].
>
> Deliverables (required):
> - Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
> - 3 scenarios: (A) max energy, (B) least cost, (C) balanced, each with pros/cons
> - Regulatory checklist (electrical/code/net-metering)
> - Bill of materials (top-level) and O&M plan (bullets)
> - Gantt-style timeline (milestones)
> - Acceptance criteria (what success looks like)
>
> Format the response with headings and bullet points."

**Why this works best:** precise constraints and required artifacts give a complete, comparable and actionable output.

### Debrief questions

- **After v1:** What key data or assumptions were missing? Which parts were vague or not actionable?
- **After v2:** What got quantified? What decisions became clearer? What is still not specified?
- **After v3:** Which scenario best fits our constraints and why?

---

## Key Takeaways

- Specific prompts beat vague ones.
- Examples (one-shot and few-shot) improve consistency.
- Step-by-step structure improves accuracy.
- Iterative refinement steadily improves quality.
- Role, tone and audience shape the style of the response.
- Neutral, inclusive wording leads to more ethical outputs.

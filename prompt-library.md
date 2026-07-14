# Prompt Library

This repository contains a collection of 10 optimized AI prompts developed during Day 2 of my internship. Each prompt follows engineering best practices—such as Role Prompting, Chain-of-Thought, Negative Prompting, and the 5-Part Formula—to achieve clear, accurate, and context-specific results.

---

### 1. Writing Python Code
* **Prompt v1 (First Try):** "Write code for a to-do list."
* **What was wrong with it:** It is too broad and returns a generic, potentially overly complicated or unstructured script without explanations.
* **Prompt v2 (Better Version):** > **Role:** Act as a Python teacher.  
    > **Context:** I am building a to-do app for students and I am a beginner.  
    > **Task:** Write a function to add a task to a list.  
    > **Format:** Just code, with a clear comment above every single line.  
    > **Constraints:** Keep it under 15 lines and use no extra libraries.
* **What changed and why it's better:** Used the 5-Part Prompt Formula (Role, Context, Task, Format, Constraints). This ensures the output matches my skill level and strictly fits the application constraints.

---

### 2. Fixing an Error
* **Prompt v1 (First Try):** "Fix this python error: IndexError: list index out of range."
* **What was wrong with it:** The AI doesn't see the context of the code causing the bug, so it can only guess blindly.
* **Prompt v2 (Better Version):** > **Role:** Act as a senior developer.  
    > **Task:** Analyze and fix this Python bug.  
    > **Context:** My app crashes with `IndexError: list index out of range` when the form is submitted empty.  
    > **Chain-of-Thought:** Think step-by-step: 1. What could cause this? 2. What is the most likely reason in an empty form? 3. What is the precise code fix?  
    > **Constraints:** Do not rewrite the entire script; just provide and fix the problem area.
* **What changed and why it's better:** Added Chain-of-Thought prompting and Negative Prompting ("Do not rewrite everything"). This forces the AI to debug systematically and keeps the response concise.

---

### 3. Explaining Something
* **Prompt v1 (First Try):** "What is an API?"
* **What was wrong with it:** It yields a dense, jargon-heavy technical description that is difficult for a beginner to grasp.
* **Prompt v2 (Better Version):** > **Task:** Explain what an API is.  
    > **Format:** Use Zero-Shot style, but explain it like it's a restaurant waiter serving a customer. Do not use code snippets or highly technical jargon. Keep it under 3 sentences.
* **What changed and why it's better:** Implemented Negative Prompting and established a relatable real-world analogy, translating complex architecture into digestible logic.

---

### 4. Summarizing Text
* **Prompt v1 (First Try):** "Summarize this article."
* **What was wrong with it:** The length, tone, and focal points of the summary are entirely unpredictable.
* **Prompt v2 (Better Version):** > **Role:** Act as a research assistant.  
    > **Task:** Summarize the text below.  
    > **Format:** Provide exactly 3 bullet points. The first bullet must outline the problem, the second the solution, and the third the business impact.  
    > **Constraints:** Keep the total output under 100 words. Do not use complex vocabulary.
* **What changed and why it's better:** Explicit structural constraints ensure the summary highlights target metrics immediately without fluff.

---

### 5. Writing User Stories
* **Prompt v1 (First Try):** "Write a user story for saving recipes."
* **What was wrong with it:** It lacks a standardized Agile structure, making it less useful for planning development cycles.
* **Prompt v2 (Better Version):** > **Role:** Act as an Agile Product Owner.  
    > **Context:** We are building a culinary application.  
    > **Task:** Write a user story based on this example style:  
    > *Example:* "Idea: save favourite recipes -> Story: As a cook, I want to save recipes so I can find them later."  
    > *Now generate a story for this idea:* "Idea: get a reminder before food expires."
* **What changed and why it's better:** Utilized Few-Shot prompting by showcasing a structural example. The AI can now replicate the exact framework seamlessly.

---

### 6. Writing a README File
* **Prompt v1 (First Try):** "Write a readme for my project."
* **What was wrong with it:** Too vague; the AI doesn't know the tech stack, purpose, or intended audience of the project.
* **Prompt v2 (Better Version):** > **Role:** Act as a technical writer.  
    > **Context:** This README is for a student-centric Python To-Do List CLI application.  
    > **Task:** Write a clean `README.md`.  
    > **Format:** Include sections for Features, Installation, and Quick Usage. Use simple Markdown formatting.  
    > **Constraints:** Do not include a license or contribution section. Keep instructions minimal.
* **What changed and why it's better:** Explicitly called out sections to include and used negative constraints to cut unnecessary documentation.

---

### 7. Refactoring Code for Cleanliness
* **Prompt v1 (First Try):** "Make this code look better."
* **What was wrong with it:** "Better" is subjective; the AI might change functionality or introduce breaking syntax.
* **Prompt v2 (Better Version):** > **Role:** Act as a meticulous code reviewer.  
    > **Task:** Refactor the provided Python function to improve readability.  
    > **Constraints:** Do not alter the functional logic or change variable names. Apply PEP 8 naming styles where broken, and ensure it remains under 20 lines.
* **What changed and why it's better:** Setting boundaries prevents scope creep and guards against functional bugs during optimization.

---

### 8. Preparing a Business/Investor Pitch
* **Prompt v1 (First Try):** "Tell me how to pitch my app idea."
* **What was wrong with it:** Generates generic marketing tips rather than an economically targeted business perspective.
* **Prompt v2 (Better Version):** > **Role:** Act as an angel investor looking for high-growth tech opportunities.  
    > **Context:** My app is a localized student food-delivery tracking system.  
    > **Task:** Evaluate my concept and provide 3 key metrics I need to address regarding monetization and business scalability. Do not use code or technical programming jargon.
* **What changed and why it's better:** Role Prompting shifted the persona from a coder to a financier, completely changing the vocabulary and focus of the advice.

---

### 9. Generating Edge-Case Test Scenarios
* **Prompt v1 (First Try):** "How should I test my login form?"
* **What was wrong with it:** Returns basic happy-path validations (e.g., checking correct password), missing tricky security vulnerabilities.
* **Prompt v2 (Better Version):** > **Role:** Act as a QA Tester intentionally trying to break an application.  
    > **Task:** Generate a list of 5 edge-case scenarios to test on a basic user authentication input form.  
    > **Constraints:** Focus heavily on negative inputs (e.g., script injection, empty fields, extreme character lengths).
* **What changed and why it's better:** Adversarial role assignment forces the model to look past basic functionality to find critical vulnerabilities.

---

### 10. Converting Technical Jargon for Non-Tech Stakeholders
* **Prompt v1 (First Try):** "Explain relational databases."
* **What was wrong with it:** The default response centers on SQL queries, primary keys, and indexing—concepts an external stakeholder won't understand.
* **Prompt v2 (Better Version):** > **Role:** Act as a product marketing manager.  
    > **Task:** Explain relational databases to a non-technical client.  
    > **Format:** Do not use code. Just use simple, everyday analogies (like a highly organized digital filing cabinet system). Keep it to 4 sentences maximum.
* **What changed and why it's better:** Imposed formatting and negative constraints to strip out language barriers, keeping the narrative focused purely on business utility.
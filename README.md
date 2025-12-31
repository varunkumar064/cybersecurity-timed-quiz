# Cybersecurity Timed Quiz Platform

A web-based cybersecurity quiz and assessment platform designed to simulate real-world security exams and SOC-style evaluations under strict time and attempt constraints.

---

## 🚀 Key Features

- *150+ Cybersecurity Questions*
  - Covers cybersecurity fundamentals, ethical hacking, SOC operations, and defensive security concepts.

- *Randomized Question Selection*
  - Each session presents *15 random questions* from the full question bank.
  - Prevents memorization and repeated guessing.

- *Strict Time Enforcement*
  - Each question has *15 seconds* to answer.
  - Timer continues even if the user does not respond.
  - Unanswered questions are automatically marked incorrect.

- *Read-Lock Anti-Cheat Mechanism*
  - A *3-second mandatory reading lock* is applied before answer options become clickable.
  - Prevents rapid guessing and enforces thoughtful analysis.

- *Pass / Fail Logic*
  - Users must answer *at least 11 out of 15 questions correctly* to pass.
  - If the pass mark is not met, the user must restart the quiz from the beginning.
  - No unlimited retries per question.

- *Controlled Retry Mechanism*
  - Restart is available *only after completing all 15 questions*.
  - Prevents skipping or restarting mid-quiz to brute-force answers.

- *Secure UI Feedback*
  - Correct and incorrect answers are visually highlighted using controlled darkened colors.
  - Results summary is displayed only after quiz completion.
  - Correct answers can be reviewed *only on the result screen*.

- *Security-Themed UI*
  - Dark, cyber-themed interface optimized for readability.
  - Designed to minimize distraction and improve focus during timed assessments.

---

## 🛠️ Technologies Used

- HTML5  
- CSS3  
- JavaScript (Vanilla)

---

## 🎯 Purpose of the Project

This project was built to demonstrate:
- Secure assessment design
- Time-based control logic
- Anti-cheat mechanisms
- Cybersecurity domain knowledge
- Front-end state management without frameworks

It mirrors real cybersecurity certification exams and SOC screening tests where time pressure and consistency matter.

---

## ▶️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/varunkumar064/cybersecurity-timed-quiz.git

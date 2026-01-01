# Genie The Knowledge Machine

**Author:** Gkaragkani Alexandra (AM: 2019030020)  
**Course:** Autonomous Agents (2023-2024)  
**Institution:** Technical University of Crete (TUC)

> **Genie** is an interactive learning companion robot designed to help users explore various topics such as History, Health, Math, and Languages. Built using the **NAO robot** platform in the **Webots** simulator, Genie engages users through voice interaction, offering lessons, revisions, and quizzes in an educational loop.

---

## 📂 Project Download

Since the project files are large, they are hosted on Google Drive. You can download the full project folder here:

[**Download Project Files (Google Drive)**](https://drive.google.com/drive/folders/19VLPexTwY_PFzBGy9JpkxUOTK0LeTYnt?usp=drive_link)

---

## 📚 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites & Installation](#-prerequisites--installation)
- [How to Run](#-how-to-run)
- [Usage & Voice Commands](#-usage--voice-commands)
- [Known Issues](#-known-issues)

---

## 🚀 Features

Genie offers a structured main menu with several educational sub-categories. Users can listen to information, revise topics, and take quizzes.

* **📜 History:**
    * Topics: World War 1, World War 2.
    * Activities: Learn facts, revise, or take a True/False or 5-question test.
* **❤️ Health:**
    * Topics: Covid-19, Global Warming.
    * Activities: Information presentation followed by revision or testing.
* **➗ Math:**
    * Topics: Algebra, Geometry.
    * Activities: Learn a methodology for beginner problems and test understanding.
* **🗣️ Language:**
    * Topics: French, Italian.
    * Activities: Learn basic vocabulary and take an interactive quiz.
* **🧠 General Quiz:**
    * A comprehensive 5-question quiz covering all learned categories to test general knowledge level.

---

## 💻 Tech Stack

* **Simulation Environment:** [Webots](https://cyberbotics.com/) (Simulates the NAO Robot)
* **Programming Language:** Python 3
* **Libraries:**
    * `pyttsx3` (Text-to-Speech)
    * `SpeechRecognition` (Voice Interaction)

---

## 🛠️ Prerequisites & Installation

Follow these steps to set up the environment on your machine:

1.  **Install Webots:**
    Download and install the official Webots simulator for your operating system from the [Webots Website](https://cyberbotics.com/).

2.  **Download Project:**
    Download the project ZIP file from the [Google Drive link](#-project-download) above and extract it.

3.  **Install Python:**
    Ensure Python 3 is installed. You can check by running:
    ```bash
    python3 --version
    ```

4.  **Install Required Libraries:**
    Open your command prompt/terminal and run:
    ```bash
    pip install pyttsx3
    pip install SpeechRecognition
    ```

5.  **Install Language Packages:**
    * Ensure your operating system has the necessary language packages installed (specifically for **Italian** and **French**) so the robot can pronounce foreign words correctly.

---

## 🏃‍♂️ How to Run

1.  Launch **Webots**.
2.  Select **File > Open World**.
3.  Navigate to the extracted project directory and open the world file.
4.  The simulation should load with the NAO robot ready.

---

## 🗣️ Usage & Voice Commands

Once the simulation starts, Genie will greet you and present the main menu options. You can navigate the menus using your voice.

### **Important Voice Command Notes**
Due to speech recognition sensitivities with certain accents or words, alternative commands have been programmed to ensure smooth interaction:

| Intended Command | Alternative Command | Action |
| :--- | :--- | :--- |
| **"Health"** | **"Hello"** | Enters the Health menu. |
| **"Math"** | **"Next"** | Enters the Math menu. |
| **"French"** | **"Hello"** | Selects French in the Language menu. |

*Speak clearly and wait for the robot to finish speaking before responding.*

---

## ⚠️ Known Issues

* **Speech Recognition:** Accuracy may vary depending on background noise and accent. Use the alternative commands listed above if the robot struggles to understand specific words.
* **Movement:** Currently, the robot focuses on voice interactivity. Simultaneous movement and speech are planned for future expansions.

---

_This project was created for the Autonomous Agents course, Academic Year 2023-2024._
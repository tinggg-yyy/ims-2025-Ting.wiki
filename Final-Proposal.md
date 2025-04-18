# **Project Proposal: Real-Life Jump Jump**

**🕹 Overview**

This project is an interactive full-body game inspired by *WeChat Jump Jump*. Players stand in front of a large screen and control a character’s jumping actions using real body movements. The jumping mechanism is detected via a top camera and analyzed through **ml5.js PoseNet**, while a **mobile phone** acts as a second screen for UI input (e.g. selecting characters, entering names, viewing scores).

The jumping action is triggered by **analyzing the ratio between head-to-ankle and hip-to-ankle distance**. When the ratio becomes smaller (i.e. the user squats), and a fast upward motion is detected, the character jumps.

---

**📌 Progress**

•	✅ Week 1: Learned PoseNet, tested basic body detection in p5.js

•	✅ Week 2: Set up fullscreen display, tested ML-based jumping detection

•	✅ Week 3: Designed squatting detection using body ratios

•	✅ UI on phone allows character selection and name input

---

**🗓 Plans**

•	Week 1: Finalize jump detection logic & jump strength mapping

•	Week 2: Build full game loop with platforms and scores

•	Week 3: Connect phone UI via mosalon, finish ranking system and polish visuals

---

**⚠️ Problems**

•	Pose detection can be shaky with fast motion or poor lighting

•	Squat depth detection needs fine-tuning for players with different body types

•	Limited to only one large screen and one phone – interaction design must be minimal but effective
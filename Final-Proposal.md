# **Project Proposal: Real-Life Jump Jump**

**🕹 Overview**

This project is an interactive full-body game inspired by *WeChat Jump Jump*. Players stand in front of a large screen and control a character’s jumping actions using real body movements. The jumping mechanism is detected via a top camera and analyzed through **ml5.js PoseNet**, while a **mobile phone** acts as a second screen for UI input (e.g. selecting characters, entering names, viewing scores).

The jumping action is triggered by **analyzing the ratio between head-to-ankle and hip-to-ankle distance**. When the ratio becomes smaller (i.e. the user squats), and a fast upward motion is detected, the character jumps.

![Jump Jump Game in Wechat](https://www.google.com/url?sa=i&url=http%3A%2F%2Fwww.nadianshi.com%2F2018%2F01%2F196385&psig=AOvVaw3-WAwlaYXa_kYFEQKsNtRl&ust=1745069325842000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCNCZy4bY4YwDFQAAAAAdAAAAABAE)

---


**🗓 Plans**

•	Week 1: Finalize jump detection logic & jump strength mapping

•	Week 2: Build full game loop with platforms and scores

•	Week 3: Connect phone UI via mosalon, finish ranking system and polish visuals

---

**⚠️ Problems**

•	Pose detection can be shaky with fast motion or poor lighting

•	Squat depth detection needs fine-tuning for players with different body types
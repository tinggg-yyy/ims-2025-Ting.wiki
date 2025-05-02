# Jump and Jump
### **🎮 Interactive Full-Body Jump Game**

**Overview**

This project is an interactive full-body game inspired by *WeChat Jump and Jump*. Players stand in front of a large screen and control a character’s jumping actions using body movements.

**How It Works**

- 📷 A top-down camera captures the player’s full-body pose in real time.
- 🧠 The system uses **ml5.js PoseNet** to detect body positions.
- 🦵 The game monitors the **hip-to-ankle distance**:
    - When this distance **shortens** (the player squats), the system prepares a jump.
    - When a **quick upward motion** follows, the character jumps.
    - The **longer the squat**, the **further** the jump — creating a “charge and release” mechanic.

**Experience**

Players use their whole body to interact, making the game physically engaging and fun to watch.


**Link to the Sketch:** https://editor.p5js.org/Tinggg/sketches/qqxXdnCim
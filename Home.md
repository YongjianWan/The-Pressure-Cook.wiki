# The Pressure Cook Wiki
> **DECO3500 - Social & Mobile Computing**  
> **Semester 2, 2024**  
> **Team**: Spice Girls (Frame 2)

---

Our project explores the domain of **social cooking**.

Through interviews and initial research, we identified that one of the biggest issues people face while cooking together is **conflict caused by different cleaning and cooking habits**. Some participants preferred to clean as they cooked and felt uncomfortable working with others who left messes behind. Others mentioned that differences in cooking styles often came from cultural and personal backgrounds, leading to misunderstandings and tension in shared kitchens.

Despite these struggles, one participant said,  
> “A large part of how I make friends and form bonds with other people is through cooking.”

This insight highlighted that, even though cooking together can be challenging, it remains an important way for people to form connections and express care for one another.

---

### Concept Development

During this phase, our studio discussions focused on speculative and tangible technology. This inspired us to think about how we could create a speculative system that makes people reflect on *what it means to be a good social cook*. We aimed to design something tangible that could communicate this reflection through interaction.

This led to the creation of **The Pressure Cook**, a speculative interactive system designed to comment on how technology often attempts to “solve” social problems. Our concept questioned whether something as human as cooking together could truly be fixed through technology.

---

### System Overview

**The Pressure Cook** included several interactive components:

- **Task Switching:** Automatically rotates cooking tasks to ensure fair participation.
- **Camera Tracking:** Uses ArUco markers to monitor counter cleanliness. If the counter becomes too messy
- **Audio Detection:** Monitors noise levels to encourage balanced social interaction. When the room becomes too quiet or too loud, the system prompts users accordingly.

The system was designed to act like an **authoritative instructor**, enforcing social harmony and teamwork through automated prompts. Since the project is reflective rather than purely functional, we envisioned it as an **interactive art installation** where strangers or friends could test their teamwork, communication, and patience under the system’s “pressure.”

---

### User Testing and Iteration

Our first round of **user testing** used paper prototypes and simulated voice prompts. Participants described feeling pressured and unsure about what was happening, comparing it to a game where they were competing *against* the system.  

This feedback led to several insights:
- Task rotation was too frequent, leaving users unable to keep up.
- Recipe cards and station numbers went unnoticed, so we redesigned them to appear directly in front of users.
- Prompts needed to be clearer and more context-aware.

---

### System Development

In the next phase, we began building the system using **Arduino** and **LEDs**.  
Key implementations included:
- Task switching every **40 seconds**, with a countdown warning before each switch.
- Working **camera tracking** using ArUco markers.
- Real-time **audio detection** for managing conversation tone and volume.

During the second round of testing, we discovered that some system feedback, such as *“Marker out of tray”*, was confusing for users. This insight helped us refine the wording and improve overall clarity.

---

### Final Iteration

By the time of the **Tradeshow presentation**, the system provided clear, readable commands that users could easily understand:
- “Switch stations soon”  
- “Counter is too messy, please clean up”  
- “Too quiet, not enough socialising”  
- “Too loud, please calm down”

These improvements allowed users to engage smoothly with the installation, understanding its prompts and reflecting on their own cooking dynamics.  

The final version of The Pressure Cook effectively conveyed its intended message, exploring how technology attempts to mediate human collaboration and the tension that arises when digital systems try to control social behavior.

---

### Ethical Considerations



---
## Team Contributions

## Team Contributions

| Member | Role | Key Contributions |
|---------|------|-------------------|
| **Ann Chang** | UX Researcher <br> (ann.cc.chang@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted four user interviews and derived key insights <br> - Developed the code linking the laptop to the phone camera <br> - Conducted Week 9 and Week 11 usability testing sessions |
| **Anya Goel** | UX Designer, Software and Hardware Developer <br> (anya.goel@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led UX design and wireframe iterations <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Hezekiah Owuor** | Software Developer <br> (h.owuor@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted three user interviews <br> - Developed the sound detection component to monitor and respond to high noise levels |
| **Sammy Bugata** | UX Designer, Software and Hardware Developer <br> (s.bugata@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led UX design and wireframe iterations <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Yongjian Wan (Aiden)** | GitHub Manager <br> (yongjian.wan@student.uq.edu.au) | - Conducted three user interviews <br> - Managed GitHub repository and resolved merge conflicts <br> - Ensured file and version consistency <br> - Conducted Week 9 and Week 11 usability testing sessions |


---

## Repository Structure
```
The-Pressure-Cook/
|
├── README.md                    # Quick start guide
|
├── Design/                      # Research and design files
│   ├── interview/               # Initial user interviews + transcripts
│   └── UserTesting Insights/    # Week 11 testing analysis
│   └── Figma/                   # Figma file with all progress and ideas
|
├── Development/                 # Code and prototypes
│   ├── final-with-timer/        # Current working version
│   └── code-archive/            # Previous development iterations
|
└── config/                      # Camera tracking configuration files
```
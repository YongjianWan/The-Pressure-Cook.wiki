# The Pressure Cook Wiki
> **DECO3500 - Social & Mobile Computing**  
> **Semester 2, 2024**  
> **Team**: Spice Girls (Frame 2)

---

Our project explores the domain of **social cooking**.

Interviews revealed **conflict caused by different cleaning and cooking habits**. Some preferred cleaning as they cooked and felt uncomfortable around messy cooks. Differences in cooking styles was said to often come from cultural and personal backgrounds, which caused misunderstandings and tension.

Despite these struggles, one participant said,  
> “A large part of how I make friends and form bonds with other people is through cooking.”

A review also found that people "established a healthy social environment not only for themselves but also for their families [1]" when socially cooking. Another study found that "people desire connection technology to be seamlessly integrated into their existing environments, around spaces in their homes in which they regularly frequent while following their normal routines [2]".

This insight highlighted that, despite its challenges, cooking together remains an important way to form connections and express care for one another.

---

### Concept Development

Studio discussions led us to focus on speculative, tangible technology. We explored creating a speculative system that prompts reflections on *what it means to be a good social cook*. We aimed to design something tangible that could communicate this reflection through interaction.

This led to the creation of **The Pressure Cook**, a speculative interactive system designed to comment on how technology often attempts to “solve” social problems. It questioned whether human experiences like cooking together could truly be fixed using technology through a playful experience.

---

### System Overview

**The Pressure Cook** included several interactive components:

- **Task Switching:** Automatically rotates cooking tasks to ensure fair participation.
- **Camera Tracking:** Uses ArUco markers to monitor counter cleanliness. If the counter becomes too messy
- **Audio Detection:** Monitors noise levels to encourage balanced social interaction. When the room becomes too quiet or too loud, the system prompts users accordingly.

The system was designed to act like an **authoritative instructor**, enforcing social harmony and teamwork through automated prompts. Since the project is reflective, we envisioned it as an **interactive art installation** where strangers or friends could test their teamwork and communication under “pressure.”

---

### User Testing and Iteration

Our first round of **user testing** used paper prototypes and simulated voice prompts. Participants felt pressured and unsure, comparing it to competing *against* the system.  

Feedback highlighted:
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

During the second round of testing, system feedback like *“Marker out of tray”*, was confusing. This insight helped us refine the wording and improve overall clarity.

---

### Final Iteration

By the **Tradeshow presentation**, the system provided clear, readable commands that users could easily understand:
- “Switch stations soon”  
- “Counter is too messy, please clean up”  
- “Too quiet, not enough socialising”  
- “Too loud, please calm down”

With these changes, users could engage smoothly, understanding prompts and reflecting on their own cooking dynamics.

The final version of The Pressure Cook effectively conveyed its intended message, exploring how technology attempts to mediate human collaboration and the tension that arises when digital systems try to **control social behaviour**. 

*Posters and promotional material** framed the installation as a speculative commentary, outlining the problem space, key questions, and ethical considerations, and guiding participants to interpret the pressure as deliberate. We also **collected participant feedback** through post-it notes, allowing users to share their thoughts and emotional responses after engaging with the installation.


---

### Ethical Considerations
The system exaggerated “rules” to highlight technological control, raising questions about **consent**, **autonomy** and whether human experiences can be **quantified**. 

We considered ethical implications of the prototype which intentionally created a sense of pressure and urgency. **Flashing LEDs, sound cues, and constant prompts could cause stress**, while **knives and peelers posed physical risks**. To address these concerns, participants were briefed and given the option to stop at any time. The environment was also closely monitored to ensure safety. Thus, we aimed to balance the speculative and provocative nature of the installation with ethical responsibility toward participant wellbeing.

---

## Team Contributions

| Member | Role | Key Contributions |
|---------|------|-------------------|
| **Ann Chang** | UX Researcher <br> (ann.cc.chang@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted four user interviews and derived key insights <br> - Developed the code linking Macbook to an iPhone camera <br> - Recorded Week 9 and Week 11 usability testing sessions |
| **Anya Goel** | UX Designer, Software and Hardware Developer <br> (anya.goel@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led UX design and wireframe iterations <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Hezekiah Owuor** | Software Developer <br> (h.owuor@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted three user interviews <br> - Developed the sound detection component to monitor and respond to high noise levels |
| **Sammy Bugata** | UX Designer, Software and Hardware Developer <br> (s.bugata@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led UX design and wireframe iterations <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Yongjian Wan (Aiden)** | GitHub Manager <br> (yongjian.wan@student.uq.edu.au) | - Conducted three user interviews <br> - Managed GitHub repository and resolved merge conflicts <br>|

---

## License
This project is released for academic use.  
If reused or modified, please credit the original authors.


## References
[1] 	M. Lacovou, D. C. Pattieson, H. Truby and C. Palermo, “Social health and nutrition impacts of community kitchens: a systematic review,” Public health nutrition., vol. 16, no. 3, pp. 535-43, Jun. 2012, doi: 10.1017/S1368980012002753 
[2] 	 J. Leong et al., “Social Wormholes: Exploring Preferences and Opportunities for Distributed and Physically-Grounded Social Connections,” Proc. ACM Hum.-Comput. Interact., vol. 7, no. CSCW2, pp. 1 – 29, Oct. 2023, doi: 10.1145/3610208
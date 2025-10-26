# The Pressure Cook Wiki
> **DECO3500 - Social & Mobile Computing**  
> **Semester 2, 2024**  
> **Team**: Spice Girls (Frame 2)

---

Our project explores the domain of **social cooking**.

Interviews revealed that **conflict was caused by different cleaning and cooking habits**. Some preferred cleaning as they cooked and felt uncomfortable around messy cooks. These differences stemmed from cultural and personal backgrounds, causing misunderstandings and tension.

Despite these struggles, one participant said,  
> “A large part of how I make friends and form bonds with other people is through cooking.”

A review found that people **"established a healthy social environment not only for themselves but also for their families [1]"** when socially cooking. Another study found that people want technology to be **“around spaces in their homes in which they regularly frequent [2]"**.

This highlighted that, despite its challenges, cooking together helps people connect and care for one another.

---

### Concept Development

Studio discussions led us to design a speculative system that prompts reflections on *what it means to be a good social cook* through tangible interactions.

This led to the creation of **The Pressure Cook**, a speculative interactive system designed to comment on how technology often attempts to “solve” social problems. It playfully questioned whether technology can truly “fix” social experiences.

---

### System Overview

**The Pressure Cook** featured several interactive components:

- **Task Switching:** Rotates cooking tasks for fair participation.
- **Camera Tracking:** Uses ArUco markers to monitor cleanliness.
- **Audio Detection:** Monitors noise levels to encourage balanced social interaction. (Too quiet or too loud -> the system prompts users accordingly).

Acting like an **authoritative instructor**, it enforces social harmony and teamwork through prompts. We envisioned it as an **interactive art installation** where strangers or friends test their teamwork under “pressure.”

<img width="797" height="422" alt="table overview" src="https://github.com/user-attachments/assets/2b2d83ab-73a5-4224-8d32-4203f1ae5abb" />

_An overhead sketch of potential table layout_

---

### Stand Up

During our **stand up**, we recieved concerns about the success criteria and the aims of the project being more than simply annoying people.
Key actions:
- Verified concept direction
- Make problem statement clearer so its obvious
- Explore and specify context further

---

### User Testing & Iterations

Initial **user testing** with paper prototypes and simulated voice prompts left participants feeling pressured, as if competing *against* the system.

Feedback highlighted:
- Task rotation was too frequent, leaving users unable to keep up.
- Recipe cards and station numbers went unnoticed, so we repositioned them.
- Prompts needed to be clearer.

---

### System Development

In the next phase, we began building the system using **Arduino** and **LEDs**.  
Key implementations included:
- Task switching every **40 seconds**, with a countdown warning before each switch.
- Working **camera tracking** using ArUco markers.
- Real-time **audio detection** for managing conversation tone and volume.

<img width="450" alt="LED prototpying" src="https://github.com/user-attachments/assets/add2551f-7a33-442a-bc2a-fb2b941f3805" >

_Getting the LED's to work in sync with different prompts_

<img width="450" alt="Aruco Marker and camera prototpying" src="https://github.com/user-attachments/assets/b905e23b-27d2-4f55-8664-589709cc4bf9" >

_Getting camera to detect Aruco markers_


During the second round of testing, confusions surrounding system feedback like *“Marker out of tray”* led us to refine wording for clarity.

Code testing:

<img width="500" alt="codetesting" src="https://github.com/user-attachments/assets/722bddef-8aa7-4dee-b491-41add8d25a72" />

<img width="500" alt="codetesting" src="https://github.com/user-attachments/assets/de26a37a-9ac0-4d0d-93e8-2733ad2d949d" />

_Code Tests before tradeshow and refining for better user experience and clarity (ensuring required lighting levels and colour of table cloth)_

---

### Final Iteration
![Tradeshow Set Up (Fullshot)](https://github.com/user-attachments/assets/517cf888-41f9-4951-8ae9-65ef7859a98d)
![Tradeshow Setup Close Up](https://github.com/user-attachments/assets/5cf98d38-3624-4d36-bfca-1070ee10c4b3)
_Tradeshow Setup_

By the **Tradeshow presentation**, the system provided clear, readable commands that users could easily understand:
- “Switch stations soon”  
- “Counter is too messy, please clean up”  
- “Too quiet, not enough socialising”  
- “Too loud, please calm down”

These changes helped users engage smoothly and reflect on their own cooking dynamics.

The final system conveyed its message, exploring how technology mediates collaboration and tries to **control social behaviour**. 

**Posters and promotional material** framed the installation as a speculative commentary, guiding participants to interpret the pressure as deliberate. We also **collected participant feedback** through post-it notes, allowing users to share their thoughts and emotional responses after engaging with the installation.

<img width="797" alt="posters" src="https://github.com/user-attachments/assets/f219a091-0ae4-4cfa-8263-6a9a1e1ef070" />

_Conference Poster, Supporting poster (more information) & Brand Poster_

<img width="500" alt="posters" src="https://github.com/user-attachments/assets/747cd7d2-95fb-4ce6-8576-0a63ff9d2acf" />

_Area with the Post-it notes_


Refer to our [trade show posters](https://github.com/YongjianWan/The-Pressure-Cook/tree/main/Tradeshow%20Posters) for more information about the project.

---

### Ethical Considerations
The exaggerated “rules” to highlight technological control, raising questions about **consent**, **autonomy** and the **quantification** of human experiences.

We considered ethical implications of the prototype which intentionally created a sense of pressure and urgency. **Flashing LEDs, sound cues, constant prompts and sharp tools posed risks**. To address these concerns, participants were briefed and given the option to stop at any time. The environment was closely monitored to ensure safety. We aimed to balance the speculative and provocative nature of the installation with ethical responsibility toward participant wellbeing.

---

## Team Contributions

| Member | Role | Key Contributions |
|---------|------|-------------------|
| **Ann Chang** | UX Researcher <br> (ann.cc.chang@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted four user interviews and derived key insights <br> - Developed the code linking Macbook to an iPhone camera|
| **Anya Goel** | UX Designer, Software and Hardware Developer <br> (anya.goel@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led user experience iterations and flow design <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Hezekiah Owuor** | Software Developer <br> (h.owuor@student.uq.edu.au) | - Researched the initial problem domain <br> - Conducted three user interviews <br> - Developed the sound detection component to monitor and respond to high noise levels |
| **Sammy Bugata** | UX Designer, Software and Hardware Developer <br> (s.bugata@student.uq.edu.au) | - Researched the initial problem domain <br> - Co-led user experience iterations and flow design <br> - Conducted Week 9 and Week 11 usability testing sessions <br> - Synthesized user feedback into actionable design improvements <br> - Developed Arduino LED system for task rotation and camera tracking for counter mess detection <br> - Built four fallback simulations in Python to handle system failures, covering scenarios such as excessive counter mess, high or low sound levels, and reminders to follow the recipe carefully <br> - Edited and finalized all promotional materials for the tradeshow <br> - Finalized GitHub documentation |
| **Yongjian Wan (Aiden)** | GitHub Manager <br> (yongjian.wan@student.uq.edu.au) | - Conducted three user interviews <br> - Organized GitHub repository and resolved merge conflicts |

---

## License
This project is released for academic use.  
If reused or modified, please credit the original authors.


## References
[1] 	M. Lacovou, D. C. Pattieson, H. Truby and C. Palermo, “Social health and nutrition impacts of community kitchens: a systematic review,” Public health nutrition., vol. 16, no. 3, pp. 535-43, Jun. 2012, doi: 10.1017/S1368980012002753 

[2] 	 J. Leong et al., “Social Wormholes: Exploring Preferences and Opportunities for Distributed and Physically-Grounded Social Connections,” Proc. ACM Hum.-Comput. Interact., vol. 7, no. CSCW2, pp. 1 – 29, Oct. 2023, doi: 10.1145/3610208

---

## AI Acknowledgement

| Tool | Use/Purpose | Prompt/Action | Outcome | Stage | Section Affected | Approved/Rejected | Date of Use |
|------|--------------|----------------|------------------|--------------|
| ChatGPT | Grammar checking | Check gramar in [snippet] | Helped identify grammar and spelling errors | Refinement and Analysis | Code instructions, tradeshow analysis and user testing analysis | Partially approved - reverified if it made sense | Oct 12th - Oct 25th |
| AnyTranscribe | Transcription of audio and video files | N/A – Directly uploaded audio and video files to the website | Helped transcribe the audio and videos for analysis | Analysis | All transcripts of video and audio files, and sections of Wiki documentation, posters, and promotional materials where quotes were used | Partially approved - reverified for accuracy | October 7th - Oct 25th |
| ChatGPT | To generate code for working prototype | We provided all the information we needed so that chat made it to the correct syntax (for python and arduino) | Helped us create a working prototype for tradeshow using Arduino's and code | Iterations and final (tradeshow) version of prototype | All code files | September - Oct 21st |


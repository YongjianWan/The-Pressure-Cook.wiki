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

<img width="500" alt="Tradeshow group 1" src="https://github.com/user-attachments/assets/4901b6e7-a33d-47c5-af26-ff44b3433e18" />
<img width="500" alt="Tradeshow group 2" src="https://github.com/user-attachments/assets/ba61bcb6-b964-4bed-b034-fc54e8953735" />
<img width="500" alt="Tradeshow group 3" src="https://github.com/user-attachments/assets/b95f19e3-93eb-4309-90c1-15cff36da656" />
<img width="500" alt="Tradeshow group 4" src="https://github.com/user-attachments/assets/10f1b1a4-5c8b-4a93-b5a3-784b7cb623b6" />
<img width="500" alt="Tradeshow group 5" src="https://github.com/user-attachments/assets/6a555168-f3eb-4e66-900e-267739b0437f" />
<img width="500" alt="Tradeshow group 6" src="https://github.com/user-attachments/assets/de7af737-65ea-4eff-9fc5-ca686602a742" />

_Visitors at our tradeshow exhibit_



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

Reflective Summary on AI Usage

Throughout this project, our group engaged with generative AI tools (ChatGPT) in a considered and purposeful way. We used AI to support specific stages of the development and analysis process, while ensuring that the final outcomes reflected our own ideas, critical thinking, and creativity.
We also used AnyTranscribe AI to transcribe all our recordings from the usability tests and the tradeshow videos for analysis. This allowed us to focus more on analysis rather than manually writing out the recordings. However, as the transcripts were generated by AI, some sections may not be entirely accurate. We apologize for any discrepancies between the recordings and the transcripts, as our priority was to dedicate time to understanding the data rather than correcting the transcript. (All transcripts can be found in the Github).

Transparency of Use

We made use of generative AI (ChatGPT) primarily for drafting and refining code and refining written text specifically, the grammar. These tools were never used to replace our own work, but rather to complement and accelerate tasks where efficiency was beneficial.

Purposeful Application

AI tools were applied deliberately at the points where it aligned with our project goals, for example making code work with an Arduino using AI prompts and refining and organising it so that everything worked to meet our expectations and needs. Suggestions or outputs that did not align with our work were discarded.

Critical Engagement

We critically evaluated AI-generated content, especially when finalizing the tradeshow prototype code and user testing analysis. The aim was to design a prototype that was usable for our participants while providing relevant feedback for our understanding and analysis. We rejected AI suggestions that did not fit our objectives and ensured that the AI suggestions we took, avoided bias toward any particular stakeholders, keeping the work open and inclusive.

Group Voice and Ownership

The final content in all of our deliverables for this submission is a product of team effort, collaboration and creativity. Together, we reviewed and decided on AI-generated suggestions, particularly when shaping the prototype code, to ensure the outcome aligned with our original goal. Staying aligned as a team allowed us to use GenAI more effectively, which in turn helped us progress much faster.

Reflection on Learning

Through this process, we learned that AI can be a useful support for productivity and communication, but that it must be approached with caution and critical reflection. We also gained insights into ethical challenges by ensuring the authenticity of the content, considering the risks of over reliance and potential bias in the content.


| Tool | Use/Purpose | Prompt/Action | Outcome | Stage | Section Affected | Approved/Rejected | Date of Use |
|------|--------------|---------------|----------|--------|------------------|-------------------|--------------|
| ChatGPT | Grammar checking | Check grammar in [snippet] | Helped identify grammar and spelling errors | Refinement and Analysis | Code instructions, tradeshow analysis, and user testing analysis | Approved | Oct 12th – Oct 25th |
| AnyTranscribe | Transcription of audio and video files | N/A – Directly uploaded audio and video files to the website | Helped transcribe the audio and videos for analysis | Analysis | All transcripts of audio and video files, and sections of Wiki documentation, posters, and promotional materials where quotes were used | Partially approved – reverified for accuracy | Oct 7th – Oct 25th |
| ChatGPT | Code generation for working prototype | Provided code snippets for Python and Arduino files for prototype | Helped create a working prototype for the tradeshow using Arduino and code | Iteration and Final (Tradeshow) Stage | All code files | Partially approved – reverified through testing | September – Oct 21st |


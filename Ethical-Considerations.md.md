# Ethical Considerations

**Project**: Stir-Wars - Gamified Social Cooking Platform  
**Framework**: [Ethicsfordesigners.com](https://www.ethicsfordesigners.com/) Design Ethics Canvas

---
> **Navigation**: [Home](Home) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

## Overview

Stir-Wars monitors user behavior through **camera tracking** (tool positions) and **audio detection** (noise levels) in shared kitchen spaces. While designed to promote fairness and collaboration, these technologies raise significant privacy and social concerns that must be addressed before wider deployment.

---

## 1. Privacy Risks

### Data Collection

**What We Collect**:
- **Video**: Real-time camera feed processing (ArUco marker positions)
- **Audio**: Amplitude levels (RMS in dBFS, no speech recording)
- **Timing**: Task completion durations, rotation timestamps

**Potential Risks**:

1. **Surveillance Concerns**  
   - Camera positioned over kitchen workspace could capture faces, food preferences, eating habits
   - Audio monitoring may record private conversations (despite amplitude-only design)
   - Risk: Users feel constantly watched, leading to behavior modification or system rejection

2. **Data Misuse**  
   - Although current system processes locally without storage, future versions may log data for "progress tracking"
   - Risk: Cooking performance data used punitively (e.g., landlords monitoring tenant behavior)
   - Risk: Data sold to advertisers (dietary preferences, grocery recommendations)

3. **Cohabitation Power Dynamics**  
   - Dominant housemates might use system to enforce unfair rules
   - Risk: System legitimizes controlling behavior ("the computer says you're too loud")

### Mitigation Strategies

**Current Implementation**:
-  No video recording (frame-by-frame processing only)
-  No audio recording (amplitude threshold detection only)
-  No cloud storage (all processing local)
-  No user identification (system doesn't track individuals)

**Recommended for Production**:
-  **Transparent data flow**: Visual indicator (LED) when camera/mic active
-  **User consent**: Require all housemates to opt-in before system activation
-  **Data minimization**: Delete processed frames immediately after marker detection
-  **Right to disable**: Physical kill switch for camera/microphone
-  **Privacy impact assessment**: Formal evaluation before deployment in multiple households

---

## 2. Accessibility & Exclusion

### Who Might Be Excluded?

1. **Visual Impairments**  
   - LED feedback relies on color distinction (green/blue/red/yellow)
   - Issue: Users with color blindness may miss critical state changes
   - **Mitigation**: Add blink pattern differentiation (e.g., red=fast blink, yellow=slow blink) + audio cues for all states

2. **Hearing Impairments**  
   - Voice prompts ("Switching tasks soon") not accessible
   - **Mitigation**: Add haptic feedback (vibration wristbands) or visual text display

3. **Motor Disabilities**  
   - Fast 60-70 second task rotations may not accommodate slower movements
   - Tool manipulation (knife/cutting board) requires fine motor control
   - **Mitigation**: Adjustable timer durations, voice commands for timer pause/resume

4. **Language Barriers**  
   - Voice prompts in English only (participants may not be native speakers)
   - **Mitigation**: Multi-language support, icon-based visual prompts

5. **Cultural Cooking Practices**  
   - System assumes knife-and-board food prep; some cuisines use different tools/methods
   - **Mitigation**: Customizable marker assignments, flexible zone definitions

### Design Exclusion Risks

**Current Design Assumption**: Users have:
- Functional color vision
- Ability to stand for 10+ minutes
- Fine motor control for tool handling
- English comprehension
- Familiarity with Western food prep methods

**Impact**: System may unintentionally exclude international students from non-Western backgrounds or users with disabilities, contradicting its goal of promoting inclusion.

---

## 3. Social Impact

### Positive Impacts (If Successful)

- **Reduced social isolation** for international students in shared housing
- **Skill development** through structured learning opportunities
- **Cultural exchange** via food-sharing prompts
- **Fairer workload distribution** reduces household conflicts

### Negative Impacts (Potential)

1. **Over-Reliance on Technology**  
   - Risk: Users lose ability to negotiate tasks organically without system mediation
   - Scenario: Housemates refuse to cook together unless system is active
   - Long-term: Erosion of natural social skills in collaborative contexts

2. **Gamification Backfire**  
   - Risk: Competitive dynamics replace collaborative spirit
   - Scenario: Users rush tasks to "beat the timer" rather than focusing on quality
   - Result: Increased kitchen accidents (knife injuries from rushing)

3. **Social Pressure & Anxiety**  
   - Risk: Performance anxiety from constant monitoring
   - Scenario: Users feel judged by housemates if they trigger noise/mess alerts frequently
   - Result: Avoidance of shared cooking, defeating system's purpose

4. **Normalization of Surveillance**  
   - Risk: Users become desensitized to being monitored in domestic spaces
   - Long-term: Erosion of privacy expectations, acceptance of intrusive technologies

### Broader Societal Concerns

**If Widely Adopted**:
- Could establish precedent for landlord-mandated monitoring in rental properties
- May contribute to "quantified self" culture where all activities must be tracked/optimized
- Risk of creating two-tier housing: "smart collaborative spaces" vs. traditional rentals

---

## 4. Misuse Potential

### How System Could Be Weaponized

1. **Controlling Behavior in Relationships**  
   - Abusive partners could use system to monitor when/how long victims cook
   - Data on meal patterns could reveal victim's daily routines

2. **Discriminatory Enforcement**  
   - Landlords could use data to selectively evict tenants (e.g., "too noisy" claims)
   - Could disproportionately impact international students unfamiliar with local norms

3. **Coerced Participation**  
   - Dominant housemates enforce system use despite others' discomfort
   - Refusing to participate marked as "uncooperative" behavior

4. **Expanded Surveillance Scope**  
   - Future feature creep: "Let's add face recognition to assign tasks automatically!"
   - Kitchen monitoring normalizes bedroom/bathroom surveillance

### Prevention Measures

**Design-Level Safeguards**:
-  **No individual tracking**: System recognizes markers, not people
-  **No historical data storage**: Sessions independent, no cross-session analysis
-  **Group consent required**: System won't activate unless all housemates agree
-  **Transparent algorithms**: No black-box AI decision-making

**Policy-Level Safeguards** (If Commercialized):
-  Terms of Service prohibit use in coercive contexts
-  Data access logs reviewable by all household members
-  Third-party audits of data handling practices
-  Right to opt-out without penalty

---

## 5. Vulnerable Populations

### International Students (Target Users)

**Specific Vulnerabilities**:
- May fear reporting privacy concerns due to visa/housing insecurity
- Language barriers may prevent understanding of privacy settings
- Cultural differences in privacy norms (collectivist vs. individualist societies)

**Protective Measures**:
- Multi-language consent forms with plain-language explanations
- Anonymous feedback channels for reporting misuse
- Partnership with international student support services for oversight

---

## Conclusion

### Primary Ethical Risks

The **most significant risk** is the normalization of domestic surveillance under the guise of "fairness." While our system processes data locally without recording, the precedent of monitoring shared living spaces could enable future systems with fewer protections.

The **second major concern** is exclusion: our design assumes physical and cultural norms that may exclude the very international students we aim to support.

### Recommendations for Production

**If this concept were to be developed into a commercial product, we recommend**:

1. **Mandatory Privacy Impact Assessment** involving target users and privacy advocates
2. **Accessibility audit** with disability rights organizations
3. **Transparent governance**: Open-source code, third-party security audits
4. **Strict data minimization**: No feature creep toward individual tracking
5. **User education**: Clear explanation of what system can/cannot detect
6. **Ongoing evaluation**: Annual reassessment of social impact in deployed households

### Our Position

As designers, we recognize that **technology is not neutral**. While Stir-Wars aims to promote collaboration, it inherently involves trade-offs between coordination benefits and privacy risks. 

We believe the current prototype, with its local processing and no-recording design, represents an **acceptable balance for research purposes**. However, **deployment beyond academic settings would require significant additional safeguards** including legal review, ethics board approval, and participatory design with diverse user groups.

The question is not whether to monitor shared spaces, but **who controls the monitoring** and **what protections exist against misuse**. Any production version must prioritize user agency, transparency, and the right to disconnect.

---

## References

[1] Friedman, B., & Hendry, D. G. (2019). *Value Sensitive Design: Shaping Technology with Moral Imagination*. MIT Press.

[2] Zuboff, S. (2019). *The Age of Surveillance Capitalism*. PublicAffairs.

[3] GDPR (2018). General Data Protection Regulation. https://gdpr.eu/

[4] W3C. (2024). Ethical Web Principles. https://www.w3.org/2001/tag/doc/ethical-web-principles/

[5] ACM Code of Ethics. (2018). https://www.acm.org/code-of-ethics

---

*This ethical analysis is based on the [Ethicsfordesigners.com](https://www.ethicsfordesigners.com/) framework and represents our team's assessment as of October 2024. Actual deployment would require formal ethical review.*
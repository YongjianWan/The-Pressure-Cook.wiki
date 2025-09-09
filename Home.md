# Spice Girls Team Wiki - Stir Wars Project

## Table of Contents

1. [[Project Evolution](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#project-evolution)](#project-evolution)
2. [[Research Process](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#research-process)](#research-process)
3. [[Design Framework Application](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#design-framework-application)](#design-framework-application)
4. [[User Research](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#user-research)](#user-research)
5. [[Prototype Development](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#prototype-development)](#prototype-development)
6. [[Stand-up Documentation](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#stand-up-documentation)](#stand-up-documentation)
7. [[Ethical Assessment](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#ethical-assessment)](#ethical-assessment)
8. [[Technical Implementation](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#technical-implementation)](#technical-implementation)
9. [[Evaluation Results](https://claude.ai/chat/f82bdaaf-9ea0-45c6-98c7-17cb4114845b#evaluation-results)](#evaluation-results)

---

## Project Evolution

### Initial Concept (Week 4)
**Original Idea**: Forced collaboration kitchen system where tools require multiple people to operate, with points system to "buy out" of disliked tasks.

**Problems Identified**:
- Too restrictive of user autonomy
- Could create frustration rather than motivation
- Ignored diverse cooking preferences and styles

### Refined Concept (Week 6-7) 
**Current Direction**: Stir Wars - Optional social cooking platform with gamified elements that support both solo and collaborative cooking experiences.

**Key Shifts**:
- From "mandatory" to "incentivized" collaboration
- From punishment-based to reward-based mechanics
- From one-size-fits-all to adaptive user experiences

### Design Philosophy Evolution
- **Week 4**: Technology as enforcer
- **Week 6**: Technology as enabler
- **Week 8**: Technology as invisible supporter

---

## Research Process

### Literature Review (15+ Papers)

#### Core Academic Sources
1. **Understanding User Needs for Task Guidance Systems Through the Lens of Cooking** - Identified 15 user needs across Object Interaction, Knowledge Base, Safety, and Task Coordination
2. **Kitchef: A TUI for Parent-Child Cooking Together** - Demonstrated successful tangible interaction in cooking contexts
3. **F-Formations in Cooking Together** - Revealed spatial social dynamics specific to collaborative cooking
4. **Cooking With Agents: Designing Context-aware Voice Interaction** - Showed importance of contextual understanding in cooking assistance

#### Key Research Insights
- **Social Translucence**: Making social processes visible, aware, and accountable (Erickson)
- **Articulation Work**: Managing interdependencies in cooperative settings (Schmidt)
- **Context-Aware Computing**: Systems adapting to user situations (Satyanarayanan)

### Domain Analysis
**Target Population**: People who struggle with cooking (motivation/skill), dislike solo cooking, cannot afford constant dining out

**Core Pain Points Identified**:
- Skill inadequacy and lack of confidence
- Social isolation during cooking
- Unfair task distribution in shared spaces
- Cleaning burden and responsibility avoidance
- Cultural barriers and food identity expression

---

## Design Framework Application

### Foundation + Experience Framework

#### Foundation Elements
- **People**: International students, shared accommodation residents, cooking novices
- **Motivations**: Economic necessity, skill development, social connection, cultural expression
- **Site**: Shared kitchens, communal cooking spaces, individual apartments
- **Resources**: Basic kitchen equipment, budget constraints, diverse cultural knowledge
- **Behavioral**: Passive participation patterns, cleaning avoidance, autonomy preferences

#### Experience Elements  
- **Theme**: Transforming cooking from solitary chore to optional social experience
- **Focus**: Skill sharing through playful interaction rather than formal instruction
- **Ubicomp**: Contextual guidance that adapts to user competency and social preferences
- **Tools**: Gamified task allocation, cultural exchange prompts, progress visualization
- **Public Face**: Cooking confidence builder with social connection opportunities

---

## User Research

### Interview Methodology
**Participants**: 3 target users with varied cooking experience
**Format**: 45-60 minute semi-structured interviews
**Focus Areas**: Cooking motivations, social dynamics, pain points, collaboration preferences

### Key Findings

#### Participant Profiles
1. **The Efficiency Optimizer**: Time-pressed, functional cooking approach
2. **The Skill-Limited Dependent**: Relies on others, seeks structured learning
3. **The Emotional Cook**: Uses cooking for stress relief and achievement

#### Critical Insights
- **Autonomy vs Collaboration**: Users want choice, not forced interaction
- **Learning Appetite**: Strong motivation for skill development with proper scaffolding
- **Cleaning Universal Pain Point**: Universally disliked but varying acceptance levels
- **Cultural Sensitivity**: Food practices deeply tied to identity and tradition

#### Design Implications
1. Build adaptive systems with solo alternatives
2. Focus on incentivizing rather than mandating collaboration
3. Make cleaning tasks visible and fairly distributed
4. Respect cultural differences in cooking practices

---

## Prototype Development

### Phase 1: Paper Prototypes (Week 6)
- Basic interaction flows
- Recipe matching system concepts
- Task allocation mechanisms

### Phase 2: Digital Wireframes (Week 7)
- Figma interactive prototypes
- Multi-user cooking session flows
- Gamification element exploration

### Phase 3: Functional Prototype (Week 8-9)
- Web-based application with core features
- Real-time collaboration simulation
- User testing preparation

### Phase 4: Speculative Design Component
**Physical Prototype**: Classroom cooking simulation kit
- Rule cards for kitchen tools
- Paper ingredients and toy utensils
- Facilitates exploration of social cooking dynamics

---

## Stand-up Documentation

### Stand-up 1 (Week 8)
**Completed**:
- Literature review synthesis
- Initial interview analysis
- Concept refinement based on research

**Next Sprint Goals**:
- Complete remaining user interviews
- Develop low-fidelity prototypes
- Begin functional prototype development

**Challenges Identified**:
- Balancing autonomy with collaboration encouragement
- Technical implementation complexity

### Stand-up 2 (Week 10)
**Completed**:
- Functional prototype core features
- User testing with 5 participants
- Speculative design activity development

**Next Sprint Goals**:
- Refine prototype based on testing feedback
- Prepare tradeshow demonstration
- Complete documentation

**Challenges Identified**:
- Multi-user synchronization technical issues
- Balancing gamification without trivializing cooking

---

## Ethical Assessment

### Ethics for Interaction Design Framework Analysis

#### Autonomy and Agency
**Risk**: Gamification could manipulate user behavior inappropriately
**Mitigation**: Always provide non-gamified alternatives, transparent point systems

#### Cultural Sensitivity
**Risk**: Appropriation or stereotyping of cultural cooking practices
**Mitigation**: User-driven cultural sharing, respectful framing of traditions

#### Social Pressure and Inclusion
**Risk**: Non-participants could feel excluded or shamed
**Mitigation**: Strong solo cooking support, no penalties for non-participation

#### Privacy and Data Protection
**Risk**: Cooking preferences could reveal personal/cultural information
**Mitigation**: Local data storage where possible, clear consent processes

#### Digital Divide Considerations
**Risk**: Technology barriers could exclude some users
**Mitigation**: Simple interfaces, offline capabilities, low-tech alternatives

### Ethical Design Decisions
1. **Opt-in rather than opt-out** for all social features
2. **Transparent algorithms** for matching and suggestions
3. **User control** over data sharing and privacy settings
4. **Inclusive design** supporting diverse abilities and backgrounds

---

## Technical Implementation

### Architecture Overview
- **Frontend**: Responsive web application (HTML5, CSS3, JavaScript)
- **Real-time Communication**: Socket.io for multi-user features
- **Data Storage**: Local storage for demo, scalable backend planned
- **APIs**: Recipe database integration, user preference management

### Key Technical Challenges
1. **Multi-user Synchronization**: Coordinating cooking timers and progress
2. **Context Awareness**: Understanding cooking stages and providing relevant guidance
3. **Scalability**: Supporting various group sizes and kitchen setups
4. **Device Integration**: Future compatibility with smart kitchen appliances

### Technical Stack Decisions
- **Web-first approach**: Maximum device compatibility
- **Progressive enhancement**: Core features work without JavaScript
- **Modular design**: Easy addition of new features and integrations

---

## Evaluation Results

### Week 9 Stand-up Evaluation
**Demonstrated**:
- Clear user research findings with design implications
- Working prototype showing core concept validation
- Speculative design activity revealing social dynamics

**Feedback Received**:
- Strong research foundation
- Creative approach to social computing challenges
- Need for clearer technical implementation plan

### User Testing Results (n=5)
**Methodology**: Think-aloud protocol with prototype walkthrough

**Key Findings**:
- 4/5 users appreciated optional collaboration approach
- 3/5 users engaged positively with gamification elements
- 5/5 users identified cleaning as major pain point
- Cultural exchange features received mixed reactions

**Prototype Refinements**:
- Simplified onboarding flow
- More prominent solo cooking options
- Enhanced cultural sensitivity in sharing prompts

---

## Lessons Learned

### Design Process Insights
1. **Early user research is crucial**: Initial assumptions proved partially incorrect
2. **Iterative prototyping reveals hidden complexity**: Social dynamics more nuanced than expected
3. **Speculative design provides valuable perspective**: Physical prototypes surface insights digital ones miss

### Team Collaboration
- Regular stand-ups maintained project momentum
- Clear role definition prevented overlap and confusion
- Documentation throughout process saved significant time

### Technical Challenges
- Real-time multi-user features more complex than anticipated
- Balancing functionality with usability requires constant trade-offs
- Progressive enhancement approach proved wise for diverse user contexts

---

## Future Directions

### Short-term (Post-course)
- Complete functional prototype with full multi-user support
- Conduct larger-scale user testing
- Explore partnerships with student accommodation providers

### Long-term Vision
- Integration with smart kitchen appliances
- AI-powered cooking assistance
- Community-scale cooking coordination systems

### Research Questions for Further Investigation
1. How do cultural backgrounds affect collaborative cooking preferences?
2. What's the optimal balance between gamification and authentic cooking experiences?
3. How can technology support skill transfer between users of different competency levels?

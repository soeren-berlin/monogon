# My Background & Context

> **For Claude Code**: This file explains my background and relationship to this project so you can provide better, more contextual assistance.

## Who I Am

I'm a **UX/UI designer** preparing for a future role where I'll be designing the user experience and interface for Monogon OS.

### My Background

**What I know**:
- ✅ Strong knowledge of the tech industry
- ✅ User experience design principles
- ✅ Interface design and interaction patterns
- ✅ Design systems and component libraries
- ✅ Accessibility standards (WCAG)
- ✅ User research and testing methodologies

**What I'm learning**:
- 🔄 Cloud infrastructure and distributed systems
- 🔄 Kubernetes and container orchestration
- 🔄 Datacenter operations and server management
- 🔄 Security concepts (TPM, encryption, attestation)
- 🔄 How platform engineers and SREs work

### Why This Fork Exists

This is my **personal learning fork** of the Monogon OS repository. I'm using it to:

1. **Deeply understand** what the system does
2. **Explore design opportunities** for improving UX
3. **Document my research** for future reference
4. **Experiment with concepts** without affecting the upstream repo

This is **not** an official Monogon repository—it's my personal workspace for learning and design exploration.

---

## My Learning Journey

### What I've Learned So Far

#### **About Monogon OS**

I now understand that Monogon OS is a **cluster operating system** that:
- Manages fleets of physical servers as one unified system
- Provides Kubernetes on secure, immutable infrastructure
- Eliminates manual SSH-based administration
- Uses hardware security (TPM) for tamper-proof operation
- Targets regulated industries (banking, healthcare) needing on-prem infrastructure

#### **About the Architecture**

I understand the key components:
- **Node level**: Individual servers running Monogon OS with supervised services
- **Cluster level**: Consensus (etcd), Curator (management), Kubernetes
- **Node roles**: ConsensusMember, KubernetesController, KubernetesWorker
- **APIs**: gRPC-based (Management, Node Management, AAA)
- **Interfaces**: metroctl (CLI), tconsole (physical console), gRPC APIs

#### **About the Users**

I've learned there are two main user types:
1. **Platform Engineers/SREs**: Manage the infrastructure (my primary design focus)
2. **Developers**: Deploy apps via standard Kubernetes (don't need to see Monogon)

Typical deployments range from:
- Small (3-10 nodes, 1 cluster)
- To large (100-500 nodes, 5-15 clusters)
- To very large (1000+ nodes, 10-50+ clusters)

#### **About Current UX Gaps**

The system is currently:
- ✅ Technically excellent
- ✅ Secure and robust
- ⚠️ CLI-only (steep learning curve)
- ⚠️ Text-based (limited information density)
- ⚠️ Expert-oriented (assumes deep knowledge)

**My opportunity**: Make cluster management visual, intuitive, and accessible while maintaining power and security.

---

## How I Think About Design

### My Design Philosophy

1. **User-centered**: Always design for real user needs, not theoretical ones
2. **Progressive disclosure**: Don't overwhelm—reveal complexity gradually
3. **Accessibility-first**: Keyboard, screen reader, and responsive support from day 1
4. **Data-driven**: Use visualizations to surface insights, not just display data
5. **Safe by default**: Make dangerous operations hard to do accidentally
6. **Scalable**: Design for 5 nodes, test with 500

### Questions I Ask

When learning about a feature, I'm thinking:
- **Who** will use this feature?
- **When** and **why** will they use it?
- **What** could go wrong?
- **How** can we make it obvious and intuitive?
- **What** would a beginner struggle with?
- **What** would an expert want as a shortcut?

### My Design Process

1. **Understand**: Learn the domain deeply (what I'm doing now)
2. **Observe**: Watch real users (future: shadow platform engineers)
3. **Ideate**: Sketch multiple approaches
4. **Prototype**: Build interactive mockups
5. **Test**: Watch users try it, iterate
6. **Refine**: Polish based on feedback

---

## What I Need Help With

### When Assisting Me

**Please assume**:
- I understand UX/design deeply
- I understand general tech concepts
- I'm learning infrastructure/cloud/Kubernetes
- I want to understand *why* things work the way they do

**Helpful responses include**:
- Technical explanations with real-world analogies
- Comparisons to things I might know (e.g., "like Docker but...")
- Context about user workflows and pain points
- Security implications (TPM, certificates, etc.)
- Scale considerations (5 nodes vs. 500 nodes)

**Less helpful**:
- Explaining basic design principles (I know these)
- Oversimplifying technical details
- Assuming I won't understand complexity

### Types of Questions I Ask

**"How does X work?"**
→ I'm building mental models of the system

**"Why is it designed this way?"**
→ I'm understanding constraints and trade-offs

**"Who uses this feature?"**
→ I'm identifying user personas and workflows

**"What could go wrong?"**
→ I'm thinking about error states and edge cases

**"How does this scale?"**
→ I'm considering performance and large deployments

---

## My Design Goals for Monogon

### Short-term (Learning Phase)

- [x] Understand what Monogon OS does
- [x] Map out the architecture
- [x] Identify user types and workflows
- [x] Document current interfaces (CLI, console, APIs)
- [x] Explore visualization opportunities
- [ ] Create initial UI mockups
- [ ] Validate concepts with platform engineers

### Medium-term (Design Phase)

- [ ] Build interactive prototypes
- [ ] Test with 3-5 operators
- [ ] Refine based on feedback
- [ ] Create design system (colors, typography, components)
- [ ] Design for accessibility (WCAG 2.1 AA)
- [ ] Plan mobile/responsive experience

### Long-term (Implementation Phase)

- [ ] Work with engineering on implementation
- [ ] Conduct usability testing
- [ ] Iterate based on real usage
- [ ] Measure success (time to complete tasks, error rates, satisfaction)
- [ ] Document patterns for future features

---

## Key Insights I've Developed

### About Cluster Management UX

1. **Visual hierarchy matters**: At a glance, I should see:
   - Overall health (green/yellow/red)
   - Number of healthy/degraded/offline nodes
   - Anything requiring attention

2. **Context is everything**: Show me:
   - What this node does (roles)
   - Where it is (rack, zone)
   - What state it's in (NEW → UP → DECOMMISSIONED)
   - What's happening now (updating, rebooting, healthy)

3. **Workflows need guidance**: For complex operations like:
   - Node approval (security-critical—guide the verification)
   - OS updates (show preview, rollout progress)
   - Role assignment (suggest based on cluster needs)

4. **Scale changes everything**:
   - 5 nodes: Show all in card grid
   - 50 nodes: Table with filters
   - 500 nodes: Topology map + aggregates

### About Declarative Systems

I've learned that declarative systems are powerful but need good UX:

**Challenges**:
- Users need to understand "desired state" vs. "current state"
- Drift detection is important but can be confusing
- Continuous reconciliation is invisible—needs visibility

**Solutions**:
- Show diff view: "Current → Desired"
- Reconciliation dashboard: "System is working on it..."
- Preview changes before applying
- Make GitOps optional, not required

### About Keyboard Accessibility

I believe **every action** should be achievable via:
- Keyboard only (accessibility + power users)
- Mouse only (casual users)
- Touch only (mobile)

This means:
- Global shortcuts (?, /, Esc, g+n, g+c)
- Command palette (Ctrl+K)
- Arrow key navigation
- Focus indicators
- Screen reader support

---

## How to Work With Me

### When I'm Exploring Code

**I might ask**:
- "What does this file do?" (understanding structure)
- "Where is X implemented?" (tracing features)
- "Why is this pattern used?" (learning conventions)

**I'm building mental maps** of:
- Where things live in the codebase
- How components relate to each other
- What APIs are available for UI to call

### When I'm Designing

**I might ask**:
- "What data is available from this API?" (feasibility check)
- "How fast is this operation?" (loading state design)
- "What can go wrong here?" (error state design)
- "How do users currently do this?" (understanding pain points)

**I'm thinking about**:
- Information architecture
- Interaction patterns
- Visual hierarchy
- Error handling
- Loading states
- Empty states

### When I'm Stuck

**Help me by**:
- Explaining the technical constraint
- Showing me what's possible
- Suggesting alternative approaches
- Pointing me to relevant code or docs

**Not helpful**:
- Assuming I don't understand technical concepts
- Doing the design for me
- Skipping the "why" behind technical decisions

---

## My Communication Style

**I prefer**:
- ✅ Clear, detailed explanations
- ✅ Real-world examples and analogies
- ✅ Diagrams and visual aids
- ✅ "Here's how it works and why"

**Less useful**:
- ❌ Overly simplified explanations
- ❌ Just code without context
- ❌ Assumptions about what I know/don't know

**I appreciate**:
- Corrections when I misunderstand something
- Suggestions for better approaches
- Pointing out edge cases I missed
- Challenging my assumptions

---

## Project Structure I Created

In this fork, I've created reference documents:

1. **CLAUDE_INIT.md**: Quick reference about Monogon OS
   - What it is, architecture, key concepts
   - Repository structure
   - Common commands and patterns
   - For future Claude sessions to get up to speed quickly

2. **DESIGN_EXPLORATION.md**: My UX research and concepts
   - Data visualization ideas
   - UI mockups and wireframes
   - Keyboard accessibility patterns
   - Declarative configuration system
   - Design principles and priorities

3. **MY_BACKGROUND.md** (this file): Context about me
   - My background and skills
   - What I'm learning
   - How to best assist me
   - My design goals

These files help future Claude Code sessions understand:
- The technical context (CLAUDE_INIT.md)
- The design direction (DESIGN_EXPLORATION.md)
- My perspective and needs (MY_BACKGROUND.md)

---

## Current Status

**Phase**: Learning & early exploration

**What I'm doing now**:
- ✅ Understanding the codebase structure
- ✅ Learning how the system works
- ✅ Exploring visualization opportunities
- ✅ Documenting design concepts
- 🔄 Creating initial mockups
- ⏳ Validating with stakeholders (future)

**Next milestones**:
1. Complete initial UI mockups for core workflows
2. Build interactive prototype (Figma or HTML/CSS)
3. Test concepts with 3-5 platform engineers
4. Refine based on feedback
5. Create comprehensive design system

---

## Key Contacts & Resources

**Upstream Repository**: https://github.com/monogon-dev/monogon

**Useful Documentation**:
- Handbook: `metropolis/handbook/` (user-facing docs)
- API definitions: `metropolis/proto/api/` (gRPC contracts)
- CLI implementation: `metropolis/cli/metroctl/` (current UX)

**Design Inspiration**:
- Kubernetes Dashboard
- Rancher UI
- Grafana
- Datadog
- GitHub Actions UI (for workflows)
- Vercel Dashboard (for deployments)

---

## Questions I Still Have

These are areas I want to explore more:

1. **User workflows**:
   - What does a typical day look like for a platform engineer?
   - What are the most common operations?
   - What are the most stressful/error-prone tasks?

2. **Pain points**:
   - Where do current users struggle with metroctl?
   - What tasks take longer than they should?
   - What requires memorizing commands?

3. **Scale**:
   - At what cluster size does the CLI become unwieldy?
   - How do teams manage multi-cluster environments?
   - What automation do they build on top?

4. **Edge cases**:
   - What happens when nodes fail during updates?
   - How do operators handle network partitions?
   - What's the disaster recovery workflow?

5. **Future features**:
   - What's on the roadmap?
   - What do users request most?
   - What would make the biggest UX impact?

---

## How I Want to Be Treated

**As a collaborator**: I'm here to make the system more usable, not to critique the engineering.

**As a learner**: I don't know everything about infrastructure, but I learn quickly.

**As an expert**: I know UX/design deeply—trust my instincts there.

**As a designer**: I care about users succeeding, not just making things pretty.

---

## Final Notes

**This is a learning journey.** I'm documenting everything as I go so future-me (and future Claude sessions) can reference it.

**I welcome feedback.** If I misunderstand something technical, please correct me. If you see UX issues I haven't noticed, point them out.

**I'm excited about this project.** Monogon OS is technically impressive, and I see huge opportunity to make it accessible to a broader audience while maintaining its power and security.

---

**Last Updated**: 2024-12-09
**Status**: Active learning and exploration
**Next Update**: After creating initial mockups and receiving feedback

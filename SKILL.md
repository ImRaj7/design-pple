---
name: dihzayn
description: >-
  Guide app UI/UX design, prototyping, and design reviews using five premium
  app design genres (Quiet, Character, Atmosphere, Data, Loud) and five
  neuroscience-based experience principles (cross-modal perception, habituation,
  predictive processing, occupied vs. unoccupied time, and Hick's Law). Use when
  the user asks to design an app interface, pick a visual direction, craft
  micro-interactions and loading states, simplify crowded screens, or audit an
  existing UI for polish and usability.
---

# Design Principles & Premium App Genres (`dihzayn`)

Use this skill to choose an intentional visual direction for an app and apply neuroscience-backed UX principles so the product feels cohesive, intuitive, and premium.

## Step 1: Choose a Primary Design Genre

Pick the genre that best matches the app's core job and emotional goal. Avoid mixing conflicting genre traits on the same screen.

| Genre | Best For | Visual & Interaction Language | Core Goal |
| :--- | :--- | :--- | :--- |
| **Quiet** | Productivity, planners, finance, utilities | Neutral background, single accent color, minimal decoration, clear typography | Help users get tasks done without visual noise |
| **Character** | Wellness, habit-tracking, learning | Mascot with personality that evolves with user actions, rounded shapes, bold colors | Build an emotional, daily connection |
| **Atmosphere** | Sleep, meditation, focus | Full-screen imagery, 3D graphics, slow-motion movement | Help users "step into" a calming mood or space |
| **Data** | Fitness, personal finance, tracking | Rings, gauges, and rolling numbers instead of spreadsheets; clear status colors (e.g., green = good, red = warning) | Turn life events into scannable, meaningful metrics |
| **Loud** | Social, creative, expressive tools | Expressive, oversized typography and customizable themes | Let user taste and self-expression take center stage |

### Genre Execution Rules

- **Quiet**: Strip decorative borders, gradients, and cards that do not aid scanning. Let spacing, hierarchy, and one deliberate accent color carry primary actions.
- **Character**: Tie mascot state changes directly to meaningful user actions (streaks, completions, milestones) rather than random decoration.
- **Atmosphere**: Keep chrome translucent or minimal so full-bleed visuals and slow transitions remain uninterrupted.
- **Data**: Prioritize glanceability over raw density. Replace dense tables with visual progress indicators and unambiguous semantic color coding.
- **Loud**: Give users safe creative control (themes, fonts, layouts) while keeping core navigation legible.

---

## Step 2: Apply the Five Neuroscience-Based Principles

Apply all five principles across flows, components, and states:

### 1. Cross-Modal Perception
Our brains judge overall product quality through coordinated sensory details (like the heavy "thunk" of a car door or crisp keyboard haptics).
- **Do**: Pair key interactions (toggles, completions, pull-to-refresh, errors) with subtle, cohesive motion, tactile haptics (on supported devices), and optional crisp audio cues.
- **Avoid**: Dead, abrupt state jumps or mismatched feedback (e.g., heavy celebration animations for minor toggles).

### 2. Habituation (Sensory Processing)
The brain tunes out repetitive stimuli, making static apps feel stale and boring over time.
- **Do**: Design for controlled freshness—evolving character states, rotating prompts or lessons, timely insights, and thoughtful feature iterations.
- **Avoid**: Freezing the experience into an unchanging loop with zero new feedback or discovery.

### 3. Predictive Processing
The brain constantly predicts what happens next. Matching expectations feels effortless and calming; subverting them causes stress and friction.
- **Do**: Respect platform conventions and spatial mental models (e.g., swipe-to-go-back, expected icon meanings, consistent placement of primary actions, clear affordances before tapping).
- **Avoid**: Novel-for-novel's-sake navigation, hidden gestures with no visual cue, or buttons that behave inconsistently across screens.

### 4. Occupied vs. Unoccupied Time
Perceived wait time matters more than actual duration. Idle waiting feels longer and more stressful than active, informed waiting.
- **Do**: Fill latency with skeleton screens, meaningful progress feedback, smooth transitions, or helpful/reassuring micro-copy.
- **Avoid**: Blank screens, frozen UI, or generic infinite spinners without context.

### 5. Hick's Law
Too many simultaneous options overwhelm working memory and slow decision-making.
- **Do**: Limit choices per view, group secondary actions into progressive disclosure (menus, drawers, secondary steps), and display only the most relevant information for the current moment.
- **Avoid**: Crowded toolbars, competing CTAs on the same screen, or surfacing every configuration option upfront.

---

## Step 3: Verify the Design (Pre-Ship Audit)

Before finalizing a UI design, prototype, or implementation, verify each item:

1. **Genre Clarity**: Can you name the primary genre (`Quiet`, `Character`, `Atmosphere`, `Data`, or `Loud`), and do colors, typography, and motion match it?
2. **Sensory Polish**: Do primary interactions have deliberate visual/tactile feedback (`Cross-modal perception`)?
3. **Anti-Staleness**: Does the experience evolve or surface fresh value over repeated sessions (`Habituation`)?
4. **Zero-Surprise Navigation**: Are gestures, navigation patterns, and labels immediately predictable (`Predictive processing`)?
5. **Active Wait States**: Are all loading, saving, and async states occupied with clear feedback (`Occupied vs. unoccupied time`)?
6. **Focused Choices**: Does each screen present one clear primary focus without redundant options (`Hick's Law`)?

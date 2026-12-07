# Wondercraft — The Art of Curiosity

**AI tutor agent skill: learn anything in 3-minute micro-lessons.**
Wondercraft is an open-source `SKILL.md` agent skill (Claude Code, Codex and
compatible agents) that turns any topic, link or notes into a personalized
microlearning course with a Socratic AI tutor, XP, daily streaks, ranks and
FSRS-style spaced repetition review.

A Brazilian Portuguese skill that turns any topic, link or notes into a
personal course of micro-lessons of about 3 minutes: a "Duolingo for learning
anything" inside your AI agent.

`agent-skill` · `ai-tutor` · `microlearning` · `spaced-repetition` · `fsrs` ·
`learn-anything` · `education` · `claude-code` · `codex` · `skill-md`

## Experience

- Course personalized by the student's goal, background and way of learning
- Micro-lessons with a hook, core idea, visual aid and interactive exercise
- **Read**, **listen** (podcast/audio script when a tool is available), **watch** (storyboard/video when a tool is available) and **practice** modes
- Socratic tutor for questions at any moment
- XP, levels, daily streak and streak freeze
- Global spaced review, mixing all courses
- Practice mode with transfer problems: a new problem with the same core idea as a past lesson, feeding the review schedule (see `examples/transfer-practice-demo.md`)
- Canvas to explore ideas in parallel
- Course packaged for sharing, with exercises, answer key and review cards

## Examples

Real excerpts from [`examples/celula-demo.md`](examples/celula-demo.md), a full session on the topic "cell" (dialogue translated from Brazilian Portuguese).

### 1. Diagnosis, one question at a time

> **Student:** `/aprender cell`
> **Tutor:** Why do you want to learn this?
> **Student:** To understand the basics, without memorizing.
> **Tutor:** What do you already know about cells?
> **Student:** That the body is made of cells. That's all.

### 2. Course card

> **Cell — the basics without memorizing**
> Promise: by the end, you can explain what a cell is, its essential parts, how it produces energy and how it reproduces, in your own words.
> Map: 1. What is a cell · 2. The three essential parts · 3. Energy: the cell's power plant · 4. DNA and proteins · 5. How the cell reproduces · 6. Animal, plant and bacterial cells

### 3. Lesson 1: problem first, then the concept

> **Tutor:** A rock is made of atoms. So are you. Why is the rock not alive and you are?
> Your atoms are grouped into cells: closed units, each with its own boundary, that take energy from the environment, build their own parts and reproduce. The rock just exists.
> Sentence to keep: **life starts at the cell.**
> **Tutor:** Right. **+10 XP** · Streak: 1 day · Review scheduled for tomorrow.

### 4. Lesson 2: minimum survival kit

> 1. **Membrane**: the boundary that controls what goes in and out.
> 2. **Cytoplasm**: the inside where the chemical reactions happen.
> 3. **Genetic material (DNA)**: the instructions to build everything and to reproduce.
> **Tutor:** Straight to the point. **+15 XP** (lesson + first-try answer) · Total: 25 XP.

### 5. Spaced review the next day

> **Tutor:** Before the new lesson, a quick review mixing what you have already seen. What marks a living being?
> **Student:** Using energy and reproducing, organized in a cell.
> **Tutor:** Perfect. **+5 XP** · Total: 30 XP · Streak: 2 days. This review comes back in 4 days.

### 6. Listen mode (podcast script)

> "Imagine that each of your cells is a city that never sleeps. To keep the lights on, it has its own power plants: the mitochondria. They take the sugar that comes from food and the oxygen that comes from breathing, and turn both into usable energy, called ATP."

### 7. Watch mode (storyboard)

> - Scene 1: a cell grows and copies all of its DNA.
> - Scene 2: the chromosomes line up in the center and are pulled to opposite sides.
> - Scene 3: the cell pinches in the middle and becomes two, each with a complete copy of the instructions.

### 8. Practice mode

> | Feature | Animal | Plant | Bacterium |
> |---|---|---|---|
> | Nucleus | Yes | Yes | No |
> | Cell wall | No | Yes | Yes |
> | Chloroplast (photosynthesis) | No | Yes | No |

### 9. Canvas and final progress

> Center: cell. Open branches: viruses (alive or not?) · cancer (when division loses control) · stem cells · origin of life.
> Course completed (6 of 6 lessons) · Total XP: 90 · Streak: 3 days · Scheduled reviews: 4 cards, next one tomorrow.

More: [`examples/celula.md`](examples/celula.md) is a summary of a real test session.

## How to use

**In an agent with skills support** (`SKILL.md` format): copy the `wondercraft` folder into the agent's skills folder and ask "teach me X" or use `/aprender X`.

**In a regular chatbot**: paste the contents of `SKILL.md` at the start of the conversation, then ask for the topic.

## Commands

- `/aprender <topic>` (learn): creates a new course and starts
- `/licao` (lesson): next lesson
- `/revisar` (review): due reviews
- `/ler`, `/ouvir`, `/assistir`, `/praticar` (read, listen, watch, practice): switches mode
- `/canvas <topic>`: parallel ideas
- `/progresso` (progress): XP, streak, courses and reviews
- `/compartilhar` (share): organizes the course for sharing

Areas of strength: AI agents, digital health, programming and open source.

Part of [**CraftLab AI**](https://github.com/craftlab-ai) · Created for the Asclépio ecosystem, by Marlon Ferreira (`marlon-agents`). Live page: https://craftlab-ai.github.io/wondercraft/

## Structure

```
wondercraft/
├── SKILL.md              # the skill: complete learning system
├── references/
│   └── modelos.md        # templates for course card, lesson, review and progress
├── examples/
│   ├── celula.md         # real test session
│   └── celula-demo.md    # full demo: diagnosis, lessons, XP and review
├── README.md
└── LICENSE               # MIT
```

## Ranking

XP becomes level (100 XP per level) and level becomes a curiosity rank:
Aprendiz (Apprentice) → Explorador (Explorer) → Investigador (Investigator) → Mestre de Perguntas (Master of Questions) → Sábio Curioso (Curious Sage). Daily streak, freezes and global spaced review keep the habit
going without guilt and without competition.

## Keywords

AI tutor, agent skill, SKILL.md, microlearning, micro-lessons, spaced
repetition, FSRS, flashcards, gamified learning, daily streak, XP, Socratic
tutor, personalized course generator, learn anything, education, active
learning, spaced review, micro-lessons, AI tutor.

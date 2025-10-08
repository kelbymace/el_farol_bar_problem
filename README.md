## __EL Farol Bar Problem__

### CSS 610 Agent-Based Modeling

#### _Kelby Mace 3/1/2025_

Hardware Platform: Lenovo ThinkPad with AMD Ryzen 7 4700U processor, Radeon Graphics, and 16GB RAM (x64-based architecture).

Operating System: 64-bit Windows OS

Software Development Environment: VS Code Jupyter Notebook extension, Python version 3.10.6

### __Introduction__

__The El Farol Bar Problem__ was introduced in 1994 by __Brian Arthur__ at the Santa Fe Institute (SFI) in his classic paper, “Inductive Reasoning and Bounded Rationality.”

#### __Problem Setup__
- Every week, 100 people decide whether to attend the popular El Farol bar in Santa Fe, New Mexico.
- Space is limited, so everyone enjoys their night so long as fewer than 60 people attend the bar.
    - Otherwise, it gets too crowded.
- There is no sure way to know how many people will go in advance:
    - There is assumed to be no communication between agents about what they plan to do.
    - All agents know exactly how many agents attended the bar in previous weeks.
    - Each agent has a set of k heuristics (or strategies) to decide to go based on what they think other agents will do.
    - Agents select the heuristic that has performed the best out of their set, changing as necessary.

#### __Key Insights__
- Attendance changes each week, but mean attendance hovers around the threshold value.

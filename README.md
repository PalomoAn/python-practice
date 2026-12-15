# python-practice

Where I sharpen my Python: Advent of Code puzzles, then refining my own solutions, plus small real-world drills (APIs, JSON, tests, CLIs) that prep me for real projects.

Rule: I write all the code. AI tutors give problems, hints and reviews, not solutions.

## Tracks

| Track | Folder | What it is |
|---|---|---|
| Advent of Code | [`aoc/`](aoc/) | Daily puzzles, one folder per day. Algorithms and problem solving. |
| AoC+ | inside each day's folder | After solving a day, one ~20 min refinement on my own code: tests, type hints, refactor, speed. |
| Drills | [`drills/`](drills/) | Small real-world exercises: HTTP APIs, messy JSON, errors, pytest, CLIs. |
| Reviews | [`reviews/`](reviews/) | Code reviews of my solutions, written like a senior dev's PR comments, and what I changed. |

## Advent of Code 2026

**Stars: 4 / 24**

| Day | Puzzle | Part 1 | Part 2 | Key concepts | AoC+ |
|-----|--------|:------:|:------:|--------------|------|
| 1 | Most and least common IDs | ⭐ | ⭐ | `Counter`, `most_common()`, list slicing | |
| 2 | Robot waypoints | ⭐ | ⭐ | modulo `%`, functions, `Counter`, greedy "best so far" loop | |

## Running

```powershell
cd aoc\2026\day02
python solution.py            # uses input.txt (not committed, per AoC rules)
python solution.py example.txt
```

Puzzle inputs (`input.txt`) are git-ignored: Advent of Code asks people not to publish them.

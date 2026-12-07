# Eastlake High School — Wolves Data Structures Practice Studios (Units 1, 2 & 3)

Interactive, self-contained, GitHub Pages-ready Python 3 practice and exam simulation web applications designed for Eastlake High School's **Data Structures** course. All applications run 100% in the browser using **Pyodide (`v0.25.0`)** with zero backend dependencies, obfuscated student authentication (`auth-gate.js`), and `localStorage` progress persistence.

---

## Live Studios & Links

1. **🎯 Unit 3 Retake Exam Simulator & Error Bank (`index.html` / `ehs_unit3_retake_exam.html`) — Strict 1-Shot Exam Prep**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ (or https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit3_retake_exam.html)
   - **45 Exam-Realistic Problems across 3 Full Mock Retake Exams** (15 problems each) + **Filter by Type**:
     - **26 Fill-in-the-Blank Code Tracing & Big-O Analysis Questions**: Bidirectional call-stack unwinding, multi-branch tree traces, recursive return values, missing-Unchoose bug traces, hidden loops (`list.insert(0, x)`, `in list` vs `in set`), multi-variable complexity (`O(a*b)`, `O(m log n)`), `faster_power` call counts, `fibonacci` (`O(2^n)`) vs `additive_sequence` (`O(n)`), and `get_permutations1` (`O(n*n!)`) vs `get_permutations2` (`O(n!)`).
     - **15 Coding FRQs Graded by Python 3.11 + Mrs. Klaka's AST Style Linter**: Pure recursion (zero loops), divide-and-conquer binary search & signed `faster_power`, `Towers of Hanoi`, in-place `Subset Sums`, `Rat Maze`, `Dominos`, strict Slide 25 `0/1 Knapsack` (no arm's-length recursion), `N-Queens`, and `Generic N×N Character Sudoku` (no `deepcopy`).
     - **4 High-Yield Concept MCQs**.
   - **Strict Exam Rules**: Zero hints, zero pre-submit test runs, **1-shot final submission** per problem, **Post-Submit Step-by-Step Guide**, and an automatic **📕 Error Bank** with **Blind Retry From Scratch** mastery tracking.

2. **Unit 1 Studio (`ehs_unit1_celebration_studio.html`) — Celebration of Skills Prep**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit1_celebration_studio.html
   - **16 Coding Problems across 4 Categories** (Java-to-Python Syntax, Lists & Comprehensions, OOP/Inheritance, Debugging, `unittest`, and Wordle ANSI formatter), Live Java-ism Linter, Cheat Sheet, and 12-Question Concept Quiz.

3. **Unit 2 Studio (`ehs_unit2_data_structures_studio.html`) — ADTs, Stacks, Queues, Maps, Sets & Maze BFS**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit2_data_structures_studio.html
   - **12 Coding Problems & 48 Automated `_RR` Tests**, 8 Warm-Up Code Tracing Questions, and Unit 2 Cheat Sheet.

4. **Unit 3 Reference & Guided FRQ Studio (`ehs_unit3_frq_studio.html`) — Guided Practice & Knowledge Base**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit3_frq_studio.html
   - **17 Guided FRQ Problems**, Big-O Verifier, Mini-Celebration Quiz, and Complete Decks 1–5 Knowledge Base.

---

## Deploying to GitHub Pages

1. Commit and push all static files (`index.html`, `auth-gate.js`, `ehs_unit3_retake_exam.html`, `ehs_unit1_celebration_studio.html`, `ehs_unit2_data_structures_studio.html`, `ehs_unit3_frq_studio.html`, `README.md`) to `main`.
2. In GitHub **Settings → Pages**, deploy from branch **`main`** (`/` root).
3. Access the live portal at `https://coastwalker.github.io/EHS-Data-Structure-Practice/`.

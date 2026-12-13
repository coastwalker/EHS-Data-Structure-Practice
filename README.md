# Eastlake High School — Wolves Data Structures Practice Studios (Units 1, 2, 3 & 4)

Interactive, self-contained, GitHub Pages-ready Python 3 practice and exam simulation web applications designed for Eastlake High School's **Data Structures** course. All applications run 100% in the browser using **Pyodide (`v0.25.0`)** with zero backend dependencies, obfuscated student authentication (`auth-gate.js`), and `localStorage` progress persistence.

---

## Live Studios & Links

1. **🐺 Unit 4 Sorting Algorithms Studio (`index.html` / `ehs_unit4_sorting_studio.html`) — MCQs, Sorting Traces, FRQs & Master Cheat Sheet**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ (or https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit4_sorting_studio.html)
   - **34 Exam-Targeted Problems Covering Mrs. Klaka's Unit 4 Curriculum**:
     - **16 Multiple-Choice Questions**: Stable vs. Unstable sorts, In-Place vs. Out-of-Place memory, Best & Worst Time/Space Complexity across all 5 sorts (Insertion, Selection, Bubble, Merge, Quick), "Sort Detective" intermediate pass identification, Quick Sort worst-case pivot traps, and Clash Royale Card Sorter multi-key stability questions.
     - **8 Fill-in-the-Blank Pass-by-Pass & Big-O Traces**: Exact array states after Selection, Insertion, and Bubble Sort passes, Insertion shift count, recursive Merge step trace, Lomuto Quick Sort partition trace, and Quick Sort call-stack space complexity.
     - **10 Canonical Python 3 Sorting FRQs (AST Anti-Library-Sort Grader)**: `insertion_sort`, `selection_sort_swaps`, `bubble_sort_passes` (early-exit `swapped` flag), `merge_two_sorted`, `merge_sort`, `lomuto_partition`, `quick_sort_inplace`, `merge_sort_clash_cards` (stable multi-pass Clash Royale dictionary sort), `quick_sort_clash_cards` (composite tuple key in-place Quick Sort), and `insertion_sort_k_passes` — strictly forbidding `sorted()`, `.sort()`, `heapq`, and `bisect`.
   - Includes a searchable **📚 Unit 4 Master Cheat Sheet**, strict **1-Shot Grading**, post-submit **Step-by-Step Guides**, and a persistent **📕 Error Bank** with **🎯 Blind Retry From Scratch**.

2. **🎯 Unit 3 Retake Exam Simulator & Error Bank (`ehs_unit3_retake_exam.html`) — Strict 1-Shot Exam Prep**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit3_retake_exam.html
   - **45 Exam-Realistic Problems across 3 Full Mock Retake Exams** (15 problems each: 26 Code Tracing & Big-O Blanks, 15 Pure Recursive & Backtracking FRQs, 4 MCQs), searchable Unit 2–3 Master Cheat Sheet, and Error Bank with Blind Retry.

3. **Unit 1 Studio (`ehs_unit1_celebration_studio.html`) — Celebration of Skills Prep**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit1_celebration_studio.html
   - **16 Coding Problems across 4 Categories** (Java-to-Python Syntax, Lists & Comprehensions, OOP/Inheritance, Debugging, `unittest`, and Wordle ANSI formatter), Live Java-ism Linter, Cheat Sheet, and 12-Question Concept Quiz.

4. **Unit 2 Studio (`ehs_unit2_data_structures_studio.html`) — ADTs, Stacks, Queues, Maps, Sets & Maze BFS**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit2_data_structures_studio.html
   - **12 Coding Problems & 48 Automated `_RR` Tests**, 8 Warm-Up Code Tracing Questions, and Unit 2 Cheat Sheet.

5. **Unit 3 Reference & Guided FRQ Studio (`ehs_unit3_frq_studio.html`) — Guided Practice & Knowledge Base**
   - **Live URL**: https://coastwalker.github.io/EHS-Data-Structure-Practice/ehs_unit3_frq_studio.html
   - **17 Guided FRQ Problems**, Big-O Verifier, Mini-Celebration Quiz, and Complete Decks 1–5 Knowledge Base.

---

## Deploying to GitHub Pages

1. Commit and push all static files (`index.html`, `auth-gate.js`, `ehs_unit4_sorting_studio.html`, `ehs_unit3_retake_exam.html`, `ehs_unit1_celebration_studio.html`, `ehs_unit2_data_structures_studio.html`, `ehs_unit3_frq_studio.html`, `README.md`) to `main`.
2. In GitHub **Settings → Pages**, deploy from branch **`main`** (`/` root).
3. Access the live portal at `https://coastwalker.github.io/EHS-Data-Structure-Practice/`.

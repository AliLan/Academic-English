# Academic English Shadowing

An open, source-linked workspace for practicing spoken academic English with computer science lectures. Each lesson keeps the original video, transcript or captions, and your own practice notes together.

学术英语跟读练习项目：用计算机课程和学术演讲训练听力、发音与专业表达。每课记录原视频、字幕或逐字稿来源，以及个人练习笔记。

## Start here

1. Choose a short section from one of the linked official course pages below.
2. Save a lesson note from [`templates/lesson-template.md`](templates/lesson-template.md) under `lessons/`.
3. Listen once, then shadow the section in short phrases. Record yourself locally if useful.
4. Log the date and a small observation in [`practice-log.md`](practice-log.md).

This repository links to source material; it does not redistribute course video, audio, or transcripts. Follow each source's terms. Keep personal recordings out of Git (the `.gitignore` excludes common audio and video formats).

## First course: Harvard CS50

David J. Malan's CS50 lectures are a good starting point for clear, expressive explanations of computing. The course site provides lecture materials and transcripts on its week pages. Start with [CS50x 2025, Week 0](https://cs50.harvard.edu/x/2025/weeks/0/).

| Resource | Use |
| --- | --- |
| [CS50x Week 0](https://cs50.harvard.edu/x/2025/weeks/0/) | Video and transcript for the first lesson |
| [CS50x course](https://cs50.harvard.edu/x/2025/) | Other weeks and course materials |
| [Andrej Karpathy's YouTube channel](https://www.youtube.com/@AndrejKarpathy) | Natural explanations of neural networks and AI |

Course pages and availability can change. Check the source page for the current transcript and caption options.

## Lesson library

Lessons are organized by speaking purpose so the practice transfers to research presentations:

- `01-introduction/` — opening, motivation, and roadmap
- `02-background/` — concepts and related work
- `03-methodology/` — explaining a method or system
- `04-results/` — describing findings and comparisons
- `05-discussion/` — limitations, implications, and future work
- `06-qa/` — answering questions and clarifying a point

Each directory has a README with source suggestions. Add lesson notes as Markdown using the template. Do not commit copyrighted transcript text; keep a source URL and timestamps, and use material only as permitted by its publisher.

## Suggested 15-minute routine

1. **Listen (2 min):** understand the idea without pausing.
2. **Notice (3 min):** mark pauses, stressed words, linking, and unfamiliar terms.
3. **Shadow (7 min):** repeat a 20–60 second segment, first slowly and then at the speaker's pace.
4. **Review (3 min):** record one pronunciation point and one useful phrase in your lesson note.

## Repository map

```text
Academic-English-Shadowing/
├── index.html                 # GitHub Pages landing page
├── assets/style.css           # Responsive styles
├── 01-introduction/           # Lesson category guides
├── 02-background/
├── 03-methodology/
├── 04-results/
├── 05-discussion/
├── 06-qa/
├── lessons/                   # Your source-linked lesson notes
├── templates/lesson-template.md
└── practice-log.md
```

## License and attribution

The original lecture content remains the property of its creators and institutions. This repository's original notes and site scaffolding are available under the MIT License; third-party materials are linked, not included. See [`LICENSE`](LICENSE).

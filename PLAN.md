# ARABIC SCHOOL — АНАС: Plan

1. [done] Green and white theme, fonts (Amiri/Lora/Nunito), mobile shell (header, phone tab bar, safe areas, web-app manifest), RU/TJ language switch.
2. [done] Content data: 28-letter alphabet with forms and harakat, 80+ word dictionary, 5 animated dialogues, A1–B1 course units with grammar and tests, kids picture words and quiz.
3. [done] Shared components: listen button (browser speech), animated dialogue player with SVG characters, quiz, memory game, letter hunt, local progress store.
4. [done] Pages: home (`/`), alphabet (`/alphabet`), dictionary (`/dictionary`).
5. [todo] Kids page `/kids`: cartoon/dialogue list using `DialoguePlayer`, `MemoryGame`, `LetterHunt`, `Quiz` with `kidsQuiz`.
6. [todo] Course pages `/course` (level map from `units`) and `/course/$lessonId` (words, grammar table, dialogue, test → `completeLesson`).
7. [todo] Progress page `/progress` (XP, streak, letters/words/lessons, reset).
8. [todo] Author remaining "soon" lessons in `src/data/course.ts`.
9. [todo] Recorded native-speaker audio; optional learner accounts to sync progress.

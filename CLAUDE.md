# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Study material written in Markdown. It contains no application code.

- `ROADMAP.md`: a .NET backend learning roadmap (Junior → Mid → Senior, plus an interview track). It links to `01-junior/`, `02-mid/` and `03-senior/`, but those folders were deleted in commit `4e62930`, so the links are dangling. Per the roadmap, a topic's code is a single-file app (`dotnet run demo.cs`), and a full project is used only when one file isn't enough. The "Shop" project it mentions lives in a separate repo.
- `certifications/`: the only content that exists today. It covers the AZ-900 and AI-200 exams.
- `DotnetInterview.slnx` references `ConsoleApp/ConsoleApp.csproj`, which does not exist. There is nothing to build or test.

## Checks (in place of build/test)

Run from the repo root in Git Bash.

```bash
# Every relative .md link resolves (currently fails only on the 3 dangling ROADMAP links)
grep -oE '\]\([^)#: ]+\.md(#[^)]*)?\)' -r --include='*.md' . | while IFS= read -r m; do f=${m%%:*}; l=${m#*](}; l=${l%)}; l=${l%%#*}; [ -e "$(dirname "$f")/$l" ] || echo "BROKEN $f -> $l"; done

# The question count declared in each quiz header ("· N soru") matches the number of "#### Soru N" headings
for f in certifications/*/*/quiz.md; do d=$(grep -oE '· [0-9]+ soru' "$f" | head -1 | grep -oE '[0-9]+'); a=$(grep -cE '^#### Soru [0-9]+' "$f"); [ -n "$d" ] && [ "$d" != "$a" ] && echo "$f declared=$d actual=$a"; done
```

## Certification layout

`certifications/<NN-exam>/<D.T-slug>/` holds `README.md` (theory) and `quiz.md`. `D.T` is the exam domain number and the topic number within it.

- The exam-level `README.md` holds the exam format, the domain weights and the full table of contents. For AZ-900 it also maps each official syllabus heading to a topic.
- `5-practice-exam/` contains a strategy `README.md` and a 50-question `quiz.md`. AZ-900 also has a single exam-wide `cheat-sheet.md` at the exam root, with one section per topic code. Keep it in sync when topic content changes. Quirk: the AZ-900 table of contents calls this folder "Bölüm 4", while the headings inside it are numbered 5.x.
- **Topic codes** cross-reference topics across the whole tree. C1.1–C1.14 are the AZ-900 topics in folder order, and C2.1–C2.13 are the AI-200 topics. Each topic README declares its code as `**Konu Kodu:** C1.7`. Prose links to other topics with `(→ C1.10)`. Practice-exam questions are tagged `` `[<domain letter> · C1.x]` ``, and that file's score table maps wrong answers back to these codes.
- Pages are linked as a chain. Every README and quiz starts with a nav line (← table of contents · Quiz · ← previous topic) and ends with a `➡️` link to the next page. If you add, rename or reorder a topic, update the exam README's table of contents (and the AZ-900 syllabus map), the prev/next links on neighbouring pages, and any topic-code references.

## Writing conventions

- **Language:** prose is Turkish. Azure and .NET terms stay in English and take Turkish suffixes after an apostrophe (`VNet'in`, `endpoint'ler`, `Container'lar`). Comments inside code and CLI blocks are in English.
- **Topic README template:** `## D.T Title`, then a blockquote with the exam domain and its weight, the topic code, and the official objective linked to the "skills measured as of <date>" study guide. The sections that follow are `### 1. Ne?`, `2. Neden?`, `3. Nasıl?` (numbered subsections ending in a hands-on lab using `az` CLI, C# or Python), `4. Gerçek dünya senaryosu`, `5. Sınav perspektifi`, `6. Yaygın hatalar`, `7. Performans & trade-off` and `8. Kaynaklar` (Microsoft Learn links). ⭐ marks frequently tested items.
- **Quiz template:** `### 📝 Bölüm D.T Quiz Soruları`, then a blockquote stating `· N soru` and a target of about 80% (e.g. `≥ 17/21`). Each question is a `#### Soru N: <type>` heading. Types are Tek seçim, Çoklu seçim (iki/üç doğru cevap), Evet / Hayır, Eşleştirme, Cümle tamamlama, and Senaryo serisi. Options are written as `- A)`.
- **AZ-900 quiz language:** question stems, options and statements are in **English**, worded like the real exam and the official Practice Assessment ("Which two…? Each correct answer presents a complete solution.", "For each of the following statements, select Yes…", "Select the answer that correctly completes the sentence.", "To answer, drag the appropriate…", "Solution: … Does this meet the goal?"), each followed by its `NOTE:` line. Yes/No answers are written `**a) Yes · b) No**`. The heading labels, the `<details>` rationale and the scoring line stay Turkish. Do not use ordering or code-completion questions, because AZ-900 does not have them. The answer sits in `<details><summary>Cevap</summary>`: the bold answer, then a rationale that usually also says why the distractors are wrong. The quiz ends with a `**Puanlama:**` line of score bands that point back to specific README sections. Keep the declared `N soru` in sync with the actual count.
- **Original questions only:** write them in exam format, never as real exam questions (those are under NDA).
- **Readable on a phone:** avoid wide tables. Use nested bullets instead (`- **Item**` / `  - Açıklama: …` / `  - Örnek: …`). Two-column tables are fine.
- **AZ-900 stays strictly within the official syllabus.** Out-of-syllabus topics (load balancing, AI/ML, DevOps, support plans and SLA math) were removed on purpose in `e067c52`; do not add them back. When the objectives change, update the "Son Güncelleme" and "skills measured" dates in the exam README.

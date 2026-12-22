# e-manual-goldstein.github.io

Public page. Quiz slideshow lives at `/quiz/`.

## Bundled quizzes

Commit a folder at the repo root named `answers-xyz`. The app uses `xyz` as the quiz label.

Each folder needs:

- `answers.csv`
- `answer-key.csv`

Optional winning-answer images:

- `answer-image-01.png` or `answer-image-01.gif`
- through `answer-image-30.png` / `.gif`

Add the folder to `datasets.json` so GitHub Pages can list it:

```json
[
  { "folder": "answers-xyz", "label": "xyz" }
]
```

# TodoFlow

A single-file, drag-and-drop todo board — no build step, no dependencies.

## Features

- Three columns: **할 일** (To Do) / **진행 중** (Doing) / **완료** (Done)
- Drag and drop cards between columns to update status
- Priority tags: 낮음 (Low) / 보통 (Medium) / 높음 (High)
- Live counts per column and overall total/completed stats
- Tasks persist in the browser via `localStorage`

## Usage

Open [`index.html`](index.html) directly in a browser — that's it.

```bash
# or serve it locally
npx serve .
```

## Tech

Plain HTML, CSS, and vanilla JavaScript (HTML5 Drag and Drop API). All state
lives in `localStorage` under the `todoflow.tasks.v1` key.

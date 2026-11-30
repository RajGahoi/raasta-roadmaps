# Raasta Roadmaps — Career Roadmaps After Class 10 (Open Data)

Most students study from Class 1 to 12 and then have no clear idea what to do after Class 10. **Raasta** fixes that: step-by-step roadmaps for every major career field — what to study, which exams, how long each step takes, and what comes next.

This repository publishes the roadmap data behind the Raasta app as open data, so any student, teacher or developer can use it.

## What's inside

- `roadmaps-index.json` — the full roadmap graph index: every node (field, course, exam, milestone) with its English and Hindi names. 1,600+ nodes covering 250+ career roadmaps across Medical, Engineering, ITI, Law, Design, Media, Defence, Government, Commerce, Science, Arts, Agriculture, Education, Sports and more.
- Full step-by-step detail (durations, eligibility, exams) lives in the Raasta app and is being added here in parts.

## How to use

Open `roadmaps-index.json` in any JSON viewer, or load it in your own project:

```python
import json
data = json.load(open("roadmaps-index.json"))
print(data["node_count"], "nodes")
```

## About

Built by **Shivaluck** — Video Creator · Web Developer · App Developer.
The Raasta app code lives at [Hgfgh](https://github.com/suraj2kumar22020-png/Hgfgh).

## License

Data is shared for education. Please credit Raasta when you reuse it.

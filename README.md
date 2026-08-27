# ccarf-claude-cert

Notes, lessons, and scripts from Anthropic courses, kept while preparing for the CCARF certification.

## Structure

```
courses/
└── <course-slug>/
    ├── README.md
    ├── pyproject.toml   # course-specific Poetry environment
    ├── shared/          # helpers reused across this course's lessons
    └── 01-lesson-slug/
        ├── README.md
        └── notebook.ipynb
```

Each course has its own isolated Poetry environment, so dependencies don't leak between courses. To work on a course:

```bash
cd courses/<course-slug>
poetry install
```

## Setup

Copy `.env.example` to `.env` at the repo root and set `ANTHROPIC_API_KEY`. This key is shared across all courses.

## Courses

- [Building with the Claude API](courses/building-with-claude-api/)

## Adding a new course

Create `courses/<course-slug>/` with its own `README.md`, `poetry init`-generated `pyproject.toml`, and numbered lesson folders, following the pattern above.

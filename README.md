<div align="center">

# LaTeX → Beamer Presentation Agent

**A multi-agent system that reads a LaTeX research paper and produces a compiled Beamer presentation — with tool calling, shared memory across agents, LaTeX→PDF compilation, and an interactive editing loop.**

`Python` `Multi-Agent Systems` `Tool Calling` `LLM` `LaTeX` `Beamer` `NVIDIA NIM`

</div>

---

## Why this project

Researchers don't want to *format* slides — they want to *communicate* their paper. This agent turns the full pipeline (read the paper → understand structure → design slides → write Beamer code → compile to PDF → iterate) into a conversational workflow. It's a compact but complete demonstration of the core agent patterns that scale to bigger systems:

- **Specialized agents with distinct responsibilities** (coordinator, search, design, generation, compilation, editing)
- **Tool calling** — agents don't just talk, they `list_files`, `read_file`, `save_beamer_file`, and `compile_to_pdf`
- **Shared memory** — every agent sees the full conversation history, so the designer builds on the searcher's findings and the editor builds on the compiler's output
- **Prompt chaining + stateful iteration** — a presentation is produced through sequential stages, not one giant prompt

## Architecture

Six agents collaborate in a pipeline. Each agent is a separate LLM call with a specialized system prompt; all share one conversation context:

```
                   ┌──────────────┐
   user request ──▶│  coordinator │── routes to the right agent
                   └──────────────┘
                          │
                          ▼
                  ┌──────────────┐   list_files / read_file
                  │ search_agent │──▶ scans .tex, .png, .jpg, .pdf
                  └──────────────┘
                          │
                          ▼
                  ┌──────────────┐
                  │slide_designer│── plans structure + slide count
                  └──────────────┘
                          │
                          ▼
                  ┌──────────────┐   save_beamer_file
                  │ beamer_agent │──▶ generates Beamer LaTeX
                  └──────────────┘
                          │
                          ▼
                  ┌──────────────────┐   compile_to_pdf
                  │compilation_agent │──▶ pdflatex → PDF (+ images)
                  └──────────────────┘
                          │
                          ▼
                  ┌──────────────┐
                  │ editor_agent │──▶ "add detail to slide 5",
                  └──────────────┘     "change theme to Berlin"
```

All agents share a **common memory** (conversation history) — each sees what the previous agents did, enabling them to build on each other's work in a sequential chain.

## Tools

| Tool | What it does |
|------|--------------|
| `list_files` | Recursively scans directories for `.tex`, `.png`, `.jpg`, `.pdf` files |
| `read_file` | Reads file content from `input/` or `output/` directories |
| `save_beamer_file` | Saves Beamer LaTeX code to `output/` |
| `compile_to_pdf` | Compiles LaTeX to PDF via `pdflatex`, automatically copies images |

## Design Decisions

- **Separate search from generation.** Reading a multi-file paper and writing slides are different workloads. Isolating them keeps system prompts short, focused, and testable.
- **Shared memory, not a message bus.** With 4 tools and a linear pipeline, a shared context is simpler and more robust than async messaging — every agent inherits full state with zero orchestration code. This is the right tradeoff at this scale; a message-passing design would add failure modes without adding capability.
- **Tool-scoped file access.** Agents only read from `input/` and write to `output/` — a minimal sandbox that prevents the model from touching anything outside the project.
- **Images as first-class citizens.** Beamer presentations without figures aren't presentations. The tool layer discovers images and copies them into the output tree with preserved structure.
- **Interactive editing as a second pass.** Rather than re-running the whole pipeline for each tweak, the editor agent mutates the existing `.tex` in place — cheaper and more faithful to how people actually iterate on slides.

## Getting Started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure

Open `agent_v2.ipynb` and set:

```python
client = OpenAI(
    base_url="https://integrate.api.nvidia.com/v1",
    api_key="nvapi-YOUR_NVIDIA_API_KEY_HERE"   # from https://build.nvidia.com
)
```

Set the `pdflatex` path in `compile_to_pdf` (find yours with `which pdflatex`):

```python
pdflatex = '/usr/local/texlive/2025basic/bin/universal-darwin/pdflatex'
```

### 3. Convert a paper

Place the LaTeX project in `input/`:

```
input/
  your_project/
    main.tex
    chapters/
      intro.tex
      methods.tex
    figs/
      image1.png
      image2.jpg
```

Then in Jupyter:

```python
user_notes = "Create a presentation with focus on methodology"
agent_system = AgentSystem(client)
result = agent_system.convert("your_project", user_notes=user_notes)

# Customize:
user_notes = "Create a 20-slide presentation"
user_notes = "Create a 15-slide presentation focusing on results and methodology"
```

### 4. Interactive editing

```python
agent_system.chat()
```

Example commands:
- "Add more details to slide 5"
- "Include the Master_Plan.jpg image on slide 3"
- "Change the theme to Berlin"

## Output

Generated files are saved in `output/`:
- `presentation.tex` — Beamer LaTeX source
- `presentation.pdf` — compiled PDF
- Images copied with preserved directory structure

## Project Structure

```
latex-to-beamer-agent/
├── agent_v2.ipynb       # Main notebook (agents, tools, pipeline)
├── requirements.txt     # Python dependencies
├── input/               # LaTeX papers (git-ignored)
├── output/              # Generated presentations (git-ignored)
└── README.md
```

## Requirements

- Python 3.7+
- NVIDIA API key (OpenAI-compatible endpoint)
- LaTeX distribution (TeX Live, MiKTeX, or BasicTeX) with `beamer`
- Jupyter Notebook

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| API Key Error | Verify your NVIDIA API key in the notebook |
| `pdflatex` not found | Check the path in `compile_to_pdf` matches `which pdflatex` |
| Compilation fails | Install missing packages: `tlmgr install beamer` |
| Images not appearing | Verify image paths are relative to project root and files exist in `input/` |

## License

MIT — see [LICENSE](LICENSE).
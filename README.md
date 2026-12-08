# ai-ml-journey

A public log of my 36-week AI/ML study plan on DeepLearning.AI. Each course gets one project that I rebuild from a blank file, plus a cheat sheet and a written exit check, so the repo shows what I understood and not just what I watched.

> All code in this repo uses public datasets or synthetic scenarios. It never uses internal or customer data.

## Progress

| Phase | Weeks | Folder | Status |
|-------|-------|--------|--------|
| Prereqs: Python and NumPy | 1 | [00-prereqs](00-prereqs) | Not started |
| ML Specialization C1: Supervised Learning | 2-4 | [01-ml-spec/c1-supervised](01-ml-spec/c1-supervised) | Not started |
| ML Specialization C2: Neural Networks | 5-8 | [01-ml-spec/c2-neural-nets](01-ml-spec/c2-neural-nets) | Not started |
| ML Specialization C3: Recommenders | 9-11 | [01-ml-spec/c3-recommenders](01-ml-spec/c3-recommenders) | Not started |
| Agents: Agentic AI, RAG, tool use | 12-16 | [02-agents](02-agents) | Not started |
| Generative AI with LLMs | 17-20 | [03-llms](03-llms) | Not started |
| Deep Learning C1: From Scratch | 21-23 | [04-deep-learning/c1-from-scratch](04-deep-learning/c1-from-scratch) | Not started |
| Deep Learning C2: Experiments | 24-26 | [04-deep-learning/c2-experiments](04-deep-learning/c2-experiments) | Not started |
| Deep Learning C4: CNNs | 28-30 | [04-deep-learning/c4-cnn](04-deep-learning/c4-cnn) | Not started |
| Deep Learning C5: Sequence Models | 31-33 | [04-deep-learning/c5-sequence](04-deep-learning/c5-sequence) | Not started |
| Flagship project | 34-36 | [05-flagship](05-flagship) | Not started |

## Weekly rhythm

| Hours | Activity |
|-------|----------|
| 6 | Course work (lectures, quizzes, graded labs) |
| 3 | Rebuilding in this repo |
| 1 | Review |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Folder layout

```
ai-ml-journey/
  README.md
  .gitignore
  requirements.txt
  00-prereqs/                 Week 1: Python and NumPy prep
  01-ml-spec/
    c1-supervised/            Weeks 2-4
    c2-neural-nets/           Weeks 5-8
    c3-recommenders/          Weeks 9-11
  02-agents/                  Weeks 12-16: Agentic AI, RAG, tool use
  03-llms/                    Weeks 17-20: Generative AI with LLMs
  04-deep-learning/
    c1-from-scratch/          Weeks 21-23
    c2-experiments/           Weeks 24-26
    c4-cnn/                   Weeks 28-30
    c5-sequence/              Weeks 31-33
  05-flagship/                Weeks 34-36
  notes/
    README.md
    _cheatsheet-template.md
```

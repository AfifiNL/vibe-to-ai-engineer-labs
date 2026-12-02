# Labs for "From Vibe Coder to AI Engineer"

Larkfield Lamps is an invented online shop. Its support assistant is built in six labs, one per module of the course.
Every lab replays recorded answers: no key, no bill, and the same output as in the videos.

**You need:** Python 3 and git, and the Code tab of the Claude desktop app if you follow the videos.

**Get a lab with its saved steps: clone it, do not download a ZIP.** A ZIP has no saved steps (git tags), and the
lessons use them. In the Code tab, ask Claude: "Clone https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m01 into my Documents folder, then
open it." Or in a terminal: `git clone https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m01`. Not sure you have git? Ask Claude: "Are
Python 3 and git installed here? If not, tell me how to install them."

**New to code?** Watch lesson zero, then read [START-HERE.md](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m01/blob/main/START-HERE.md)
in the module 1 lab.

| Module | Lab | Branch | Side videos on this lab |
|---|---|---|---|
| 1 The gap | [vibe-to-ai-engineer-lab-m01](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m01) | `main` | lesson zero; deep track D1 (one request, opened up) |
| 2 Context engineering | [vibe-to-ai-engineer-lab-m02](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m02) | `main` | |
| 3 RAG | [vibe-to-ai-engineer-lab-m03](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m03) | `main` | deep track D3 (search by meaning, for real; watch it after module 5) |
| 4 Tools and agents | [vibe-to-ai-engineer-lab-m04](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m04) | `main` | deep track D2 (the real ticket) |
| 5 Evals | [vibe-to-ai-engineer-lab-m05](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m05) | `master` | |
| 6 Ship it | [vibe-to-ai-engineer-lab-m06](https://github.com/AfifiNL/vibe-to-ai-engineer-lab-m06) | `master` | deep track D4 (a real address) |

Each lab opens on its newest version. Its saved steps are listed in its README; ask Claude "Go to the saved step
called …" to see the project as it was at that point, and "Go back to main" (or master) to return.

Deep tracks D1, D2 and D4 show one recorded exchange with a real model. To repeat it live you need your own API key,
in the environment, never in a file in the lab. D3 replays recorded numbers; to embed new text you need Ollama and
`ollama pull nomic-embed-text`.

**Without GitHub's clone links:** the [latest release](https://github.com/AfifiNL/vibe-to-ai-engineer-labs/releases/latest) has each lab as
one file that keeps its saved steps (`vibe-to-ai-engineer-lab-m01.bundle` …). Download it, then
`git clone vibe-to-ai-engineer-lab-m01.bundle vibe-to-ai-engineer-lab-m01`.

Licence: MIT (`LICENSE`). Larkfield Lamps, its staff, customers and orders are invented.

# CHANGELOG
### 24/11/2026
* Unicorn Bench created: a static catalog that compares unicorn web pages built by different AI models, with conditions, metrics, prompts and notes for each entry.
* First two entries: Inkling 2 Mini Q4_K_M running locally on an RTX 5070 (6 milestones, ~69 min of generation, reasoning effort "none") and Claude Opus 5.5 in Claude Code (one shot, 66 s, effort "medium").
* Published on Cloudflare Pages (project `unicorn-bench`): https://unicorn-bench.pages.dev
* **New rule: one open prompt for everyone** — “Make a website dedicated to unicorns.”, no system prompt, one request. Both entries redone with it: Claude Opus 5.5 (effort medium, 70 s, 337-line “field guide” with a unicorn sketch builder) and Inkling 2 Mini Q4_K_M on LM Studio's runtime 2.82.0 (effort medium, 133 s, 1,614 tokens at 12.2 tok/s, a calm 51-line page). The old milestone-based entries were removed; the entry page now also shows the model's reasoning.
* Public GitHub repository: https://github.com/jmtdev0/unicorn-bench
* **New entry: Astra 6.2 (gpt-6.2-astra, effort max) via Codex CLI** — a full agent run of 20 min 53 s and 45,994 output tokens that built “Unicorn Atlas”: a multi-file site with seven ImageGen illustrations, self-hosted fonts, species filters, folklore and a saved journal, tested on desktop, tablet and mobile before finishing.
* **New entry: Claude Opus 5.5 at effort max** (Claude Code subagent) — 68 min, 163 tool calls, 563K tokens processed: “Unicornis”, a five-page site (6,609 lines) with a constellation unicorn, legends timeline, filterable bestiary and quiz, a unicorn atelier and a Monoceros sky map, all drawn in SVG by code.
* Inkling 2 Mini at max effort was attempted but postponed: another CPU-heavy job on the machine cut its speed from ~12 to ~3–4 tok/s.

### 08/12/2026
* **New entry: Qwen4-35B-A3B at effort xhigh** (UD-Q4_K_XL), running locally on the RTX 5070 with llama.cpp b13077 (experts in RAM with a 5 GB GPU cache, Engram read from SSD, MTP speculative decoding). One shot of 19 min 8 s and 8,481 tokens at 7.4 tok/s (another agent shared the CPU): “Unicornia”, a 336-line night-sky page with a legend, fun facts, four kinds of unicorn and a Magic Oracle. A first run at effort high (115 s, almost no reasoning, a pastel page that gave Scotland the Albanian flag) was left out.
* Favicon by Astra 6.2 (effort max, Codex CLI, 15 min 44 s): a sticker-style unicorn head with rosy cheeks, a golden horn and a violet mane streaked with the header's pastel rainbow, outlined in plum so it reads at 16 px on light and dark tab bars. `favicon.svg` plus a 180 px `apple-touch-icon.png` for iOS home screens. It was chosen over one drawn by Claude (a white unicorn on a purple tile).

### 09/12/2026
* **Qwen4-35B-A3B (xhigh) entry redone with the CPU to itself**, so its speed is a fair one: 80 s, 5,364 tokens at **68.7 tok/s** (against 7.4 tok/s in the run of 8 December, which shared the CPU with another agent), with 80.5% of the MTP drafts accepted. A CPU log taken every 5 s during the run (`cpu.csv`, next to the page) shows llama-server at about 47% and everything else at 2.2%. The page, the metrics and the notes now all come from this run: a pastel “Unicornia — All Things Unicorns” of 436 lines.

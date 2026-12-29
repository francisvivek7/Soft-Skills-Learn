# Soft Skills Games Hub

A GitHub Pages-ready portal for interactive soft skills classroom games and printable speaking kits.

## Folder Structure

```text
├── index.html                           # Main hub landing page
├── games-data.js                        # Easy-to-edit catalog of all games & kits
├── .nojekyll                            # Ensures GitHub Pages serves all files as-is
├── games/
│   ├── grammar-error-detective.html     # Renamed from grammar.html
│   ├── parajumble-arena.html            # Renamed from para_jumbled_classroom_game.html
│   ├── tensecraft-studio.html           # Renamed from tensecraft_interactive_english_tenses_studio_2_000_question_game.html
│   └── mystery-case-study-deck.html     # Renamed from case study.html
└── kits/
    ├── college-jeopardy-taboo-kit.pdf   # Renamed from Classroom Jeopardy & Taboo Game Kit.pdf
    └── debate-jeopardy-game.pdf         # Renamed from Debate Jeopardy Game.pdf
```

Each HTML game also includes a subtle floating **← All Games** button in the bottom-left corner so you can jump straight back to `index.html` during class.

## How to Host on GitHub Pages

1. Unzip this package on your computer.
2. Create a new public repository on GitHub (for example, `soft-skills-games`).
3. Upload all extracted files and folders (`index.html`, `games-data.js`, `.nojekyll`, `README.md`, `games/`, and `kits/`) to the root of the repository and commit.
4. Go to **Settings → Pages** in your GitHub repository.
5. Under **Build and deployment → Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
6. Wait ~1 minute, then open your live URL: `https://<your-username>.github.io/<repo-name>/`.

## How to Add More Games Later

1. Place your new HTML game inside `games/` using a lowercase, hyphenated filename (e.g., `games/interview-simulator.html`), or a PDF inside `kits/`.
2. Open `games-data.js` and append a new entry to `window.SOFT_SKILLS_GAMES`:

```js
{
  id: "interview-simulator",
  title: "Interview Simulator",
  subtitle: "Mock HR & Behavioral Q&A",
  description: "Practice answering common placement interview questions.",
  category: "Interview Prep",
  format: "html",
  path: "./games/interview-simulator.html",
  icon: "fa-user-tie",
  accent: "from-indigo-500 to-cyan-400",
  tags: ["HR Questions", "STAR Method"],
  players: "Solo / Classroom"
}
```

3. Commit and push — your new card and category filter appear on `index.html` automatically.

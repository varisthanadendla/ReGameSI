# ReGame SI

ReGame SI is a browser-based prototype that helps students, educators, and game designers examine whether game mechanics encourage healthy or excessive play.

The prototype is organized into three modules:

1. **SI Game-Mechanic Analyzer** - reviews a game's built-in design patterns and provides a Healthy Design Score.
2. **Redesign Engine** - suggests healthier alternatives to identified mechanics.
3. **Learning Engine** - offers a short, adaptable learning game focused on science, budgeting, and teamwork.

The tool is designed around clear stopping points, skill-based progress, and responsible AI principles. It does not diagnose players or make claims that a game is addictive.

## Run locally

ReGame SI is a static web application with no build step or server dependencies.

Open `index.html` directly in a browser, or serve the repository locally:

```sh
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deployment

The repository includes a GitHub Actions workflow for GitHub Pages at `.github/workflows/pages.yml`.

Every push to `main` builds and publishes the repository root. GitHub Pages must be enabled in **Repository Settings > Pages** with **GitHub Actions** selected as the source.

## Privacy and safety

- No sign-in or personal information is required.
- Gameplay progress is kept only in the current browser page.
- No player data is sent or stored.
- Built-in game information is provided locally; the Analyzer does not perform live web searches.
- Results should be reviewed by a human and are not medical or diagnostic conclusions.

## Disclaimer

ReGame SI is a student prototype. Game classifications and redesign suggestions should be checked by designers, educators, and young testers before use in a real product.
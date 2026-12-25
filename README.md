<p align="center"><img src="site/favicon.svg" width="96" height="96" alt="slopout-evals icon"></p>

# slopout-evals

Results of the slopout coding-agent benchmark. Each model builds the same small racing game from one brief.
This repo holds every build with its scores and judge ratings, and a static site where you can play each game.

Live: [slopout-evals.vercel.app](https://slopout-evals.vercel.app)

## Build the site

```sh
node build.mjs                      # no dependencies, writes the site to public/
python3 -m http.server -d public    # then open http://localhost:8000
```

- `runs/<task>/<run>/`: one build per model and task.
- `tasks/`: the briefs.
- `contestants.json`, `ratings.json`, `harness-failures.json`: model names, scores, and runs that failed because of the harness.

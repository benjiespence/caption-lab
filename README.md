# Caption Lab

A prompt-engineering workbench with a built-in **evaluation suite** for AI-written Instagram captions.

I built Caption Lab to learn how to test AI output the way you'd test any other software. The goal was to measure, not guess, whether a prompt change actually made the results better. It writes captions for my small-batch cocktail bitters business, *virginiana* Bitters, and scores every caption automatically.

## What it does

1. **System prompt editor.** Edit the standing instructions Claude follows: brand voice, naming rules, and formatting.
2. **Try it.** Pick a product and an occasion, and Claude writes three captions with hashtags, returned as structured JSON.
3. **Test suite (evals).** Runs the prompt against a set of test cases and scores every caption with seven checks:
   - **Five deterministic code checks:** brand-name style, product named, length, hashtag count, and no health claims
   - **Two LLM-as-judge checks:** a second model call grades brand voice (1–5) and flags invented facts
4. **Run history.** Each run saves its score and the exact prompt it used, so you can compare versions and roll back.

## What it demonstrates

- Prompt engineering with a system prompt kept separate from fixed format instructions
- Structured output: asking for JSON and validating it before use
- Evaluation design: mixing cheap, reliable code checks with an AI judge for things code can't measure, like tone
- Iterating against a baseline instead of judging one good-looking result

## How it runs

Caption Lab is a single HTML file with no build step. It calls Claude through the claude.ai artifact runtime (`claude.use("sample")`), so it runs as a Claude artifact. Opened directly in a browser, it shows a notice that Claude isn't available. The page also shows what the same request would look like as a Claude API call.

## Built with

- HTML, CSS, and JavaScript (no frameworks)
- Claude, via the claude.ai artifact runtime
- Built with [Claude Code](https://claude.com/claude-code) as part of my hands-on AI development learning

## What I learned

- How to create more robust prompts to get AI to deliver results that fit my real-world needs.
- How to tweak prompts to move closer to my expectations.
- A high score can mean the test is too easy.  I ran multiple tests, including making the testing more robust (the first test finished at 98% because the test wasn't robust enough).  Subsequent tests saw scores go down as the testing got more robust, but not the test data (down to 79%).  The final test with more robust testing and test data saw a score of 97%.

<!-- Write this part yourself, in your own words, after you've run the exercises.
     For example: your baseline score, what you changed in the prompt, how the
     score moved, and anything surprising about the AI judge. -->

## License

MIT

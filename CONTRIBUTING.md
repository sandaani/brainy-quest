# Contributing to Brainy Quest

Thank you for helping kids learn. Fixes, lessons, ideas and bug reports are all welcome.

## Pick something

1. Look at the [open issues](https://github.com/sharatthk/brainy-quest/issues). Ones labelled `good first issue` are small.
2. Skip issues that are assigned or already have a pull request.
3. Comment on the issue to say you are taking it. For a big change, describe your plan there first.

Found something new? Open an issue before you write a large change.

## Set up

There is nothing to install or build for the app.

```sh
python3 -m http.server 8777
# open http://localhost:8777
```

The [README](README.md) has the code map, and [CLAUDE.md](CLAUDE.md) lists the project's conventions.

## Before you open a pull request

- `node --test tests/*.test.mjs` passes.
- `node tools/content-review.mjs --fail-on-warn` passes, if you changed lessons, questions or word lists.
- The browser tests for what you changed pass: see [tests/e2e/README.md](tests/e2e/README.md).
- Visual changes look right at phone width (390px) and on desktop, in the light and Space themes. Add screenshots.
- One pull request fixes one issue. Write `Fixes #12` in the description.

## Content rules

- Write lessons and questions yourself. Never copy from books, websites or tests.
- Text for kids is short, kind and encouraging. Wrong answers explain and wait for a button.
- Do not edit `js/spelling/woc2024.js` by hand. A tool generates it.

## AI tools

You may use them. Say so in the pull request, understand every line you send, and test it yourself.

## License and agreement

The project is licensed under [AGPL-3.0](LICENSE). Before your first contribution is merged, you agree to the [Contributor License Agreement](CLA.md) by ticking its box in the pull request. You keep your copyright. The agreement also lets the owner offer the project under other terms, including paid ones.

## Privacy

Kids use this app. Never put real names, photos, school names or a player's backup file in an issue or pull request.

## Be kind

Be patient and respectful, especially with beginners. Comments that insult or harass people are removed, and repeated cases are blocked.

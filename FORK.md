# Syncing this fork

This repo forks [`backnotprop/pstack`](https://github.com/backnotprop/pstack) and adds Dozin support: `docs/harness/dozin.md`, plus Dozin lines in `poteto-mode`, `recall`, `automate-me`, `setup-pstack` and `README.md`.

`main` is `backnotprop/pstack` `main` plus these edits. Merge upstream into it; never copy upstream files over `main`, which erases the edits.

```bash
git clone git@github.com:FlashHand/pstack.git && cd pstack
git remote add upstream https://github.com/backnotprop/pstack
git fetch upstream
git merge upstream/main
git push origin main
```

A conflict means upstream changed a line this fork also changed. Keep upstream's new meaning and reapply the Dozin line.

Then update the Dozin installation with `skill_install` `update`.

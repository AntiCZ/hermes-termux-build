# hermes-termux-build

Osobní build Termux `.deb` balíčku [Hermes Agent](https://github.com/NousResearch/hermes-agent)
z upstream release tagu. Upstream Termux lane zatím nové verze nevydává.

Workflow `Build Termux .deb` (ruční spuštění, vstup `tag`) stáhne upstream na tagu
a použije jeho vlastní akce `setup-pm` a `build-termux-deb` na `ubuntu-24.04-arm`.
Bez R2, GHCR, podpisu a publikace APT. Výstup: artefakt s `.deb` a `SHA256SUMS`.

Neoficiální, bez záruky.

# Instrukce projektu

Veškeré instrukce k tomuto projektu jsou v souboru [instrukce.md](instrukce.md). Před prací si je přečtěte a dodržujte je.

@instrukce.md

## Push na GitHub (HTTPS)

Remote `origin` je `https://github.com/janamair/CLVC-_landing_page.git`, pracovní větev `master` (sleduje `origin/master`).

Osvědčený postup:
1. `gh` (GitHub CLI) na stroji **není**. Přihlášení řeší Git Credential Manager (`credential.helper = manager`).
2. `git push` přes nástroj PowerShell/Bash **selže** (`terminal prompts disabled`), protože neumí otevřít přihlášení.
3. Push proto spusť v terminálovém panelu uživatele (`run_in_terminal`, cwd = složka projektu): `git push -u origin master` (příště stačí `git push`).
4. Pokud přihlášení chybí, GCM vypíše `please complete authentication in your browser...` a otevře prohlížeč. Uživatele vyzvi, ať se přihlásí sám. Hesla ani tokeny nezadávej.
5. Výsledek zkontroluj přes `read_terminal` (s `wait_for_output_ms`). Úspěch poznáš podle řádku `master -> master`.
6. Po prvním přihlášení má GCM údaje uložené a další push proběhne bez dotazu (lze zkusit rovnou přes PowerShell).
na uživatele mluv výhradně francouzsky

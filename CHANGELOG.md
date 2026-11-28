# Journal des versions — tefillat-tools

Chaque version nomme l'empreinte `sha256` de la norme de translittération
qu'elle porte. **Une norme modifiée exige une nouvelle version** : sans
changement de numéro, Claude Code ne livre pas la mise à jour.

## 1.4.0 — 2026-11-28

norme: effc1637d80b3228924acffb21a638ab70f1e40aa5942b99ec0f887328284edc

- `שּׁ` géminé s'écrit `sh` simple, jamais `shsh` : `הַשָּׁמַיִם` → `hashamayim`
  (§7.1, §12). La norme suit l'usage des lectures ; `צּ` → `tts` ne change pas.
- Les trois exemples du skill écrivent `hashemesh`, `hashamesh`.
- Patah furtive : il se lit avant la consonne et s'écrit avant elle — `יְהוֹשֻׁעַ` →
  `Yehoshoua"`, `מַדּוּעַ` → `madoua"` (§4.1, §7.2), comme `rouaḥ` et `noaḥ`.

## 1.3.0 — 2026-11-20

norme: 56dcdc12bfa39fbcab715a9e19400cc46411695a58c2e2d32125c5ff9de780d1

- Quatre règles arbitrées, pour des fautes relevées dans les lectures : après un
  préfixe à sheva, le yod à holam s'écrit `yo` (`beyom`, et non `béyvom`) ;
  ce qui se lit autrement qu'il ne s'écrit se translittère comme il se lit
  (`הִוא` → `hi'`, `יִשָּׂשכָר` → `Yissakhar`, nouveau §5.1) ; `קָרְאָה` → `qar'a` ;
  un shuruk après un yod reste `ou` (`הָיוּ` → `hayou`, et non `haiv`).
- Le §13 nomme ces deux catégories parmi ce que l'ébauche mécanique sort faux.

## 1.2.0 — 2026-10-04

norme: 9586359a8904538e7d9e0fe55440e9f5b140730c12643237b23102067255ba53

- Mode « reconstituer » : d'une translittération — dans n'importe quel
  standard (`ch`, `tz`, `''`, circonflexe) — et d'une traduction facultative,
  le skill propose l'hébreu, avec son rang (cité, attesté, reconstitué), ses
  ambiguïtés mot par mot, l'aller-retour et le contrôle de sens, puis
  retranslittère selon la norme. **Hors réseau, rien n'est cité.**
- `aller_retour.py` et `conventions.json` rejoignent le paquet ; un troisième
  exemple montre un fichier avec `provenance`.
- La norme ne change pas.

## 1.1.0 — 2026-10-04

norme: 9586359a8904538e7d9e0fe55440e9f5b140730c12643237b23102067255ba53

- Trois règles arbitrées : le sheva sous la première de deux consonnes
  identiques est mobile (`Haleli`) ; `יָהּ` s'écrit `Yah` et se traduit « Yah » ;
  la majuscule va au premier mot de chaque phrase, déduit du sens.

## 1.0.0 — 2026-10-03

norme: db616680fcf11018e7fc637349e32f449776bcfd46e1baadf2be65a3e723a477

- Première version : le skill `preparer-une-piece`, sa norme, son validateur
  et ses deux exemples.

# Aro Books Scandinavia

En statisk engelskspråkig sida för *Natural Heroism*. Öppna index.html direkt i webbläsaren. HTML, CSS och två lokala bilder räcker.

## Publicera med GitHub Pages

1. Skapa ett publikt repo med namnet aro-books-scandinavia.
2. Packa upp zip-filen och lägg innehållet i repots rot. index.html ska ligga bredvid README.md. Committa till main.
3. Välj Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. När publiceringen är klar, öppna adressen under Settings → Pages.

## Egen domän

Registrera aro-books.se separat. Verifiera domänen i GitHubs kontoinställningar för Pages och följ GitHubs guide för DNS hos din registrar. Ange sedan aro-books.se under repots Settings → Pages → Custom domain. Aktivera Enforce HTTPS när certifikatet är klart.

GitHubs guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Redigera

- index.html innehåller titel, författarnamn, utgivningsår och länkar.
- Läsprovet är första stycket ur chapters/01-opening.typ, utan fotnoter. Kontrolläs mot slutkorrekturet före publicering.
- assets/natural-heroism.webp visar framsidan ur cover(1).pdf med utfall och rygg bortskurna. På omslaget står Naljorpa Druk-tsal. Webbtexten använder Naljorpa Druk-tsal Dorje.
- assets/kettlebell.png är David Herreras teckning med bildtexten Figure 25: The kettlebell.
- Typsnittet följer besökarens installerade typsnitt, med EB Garamond först och Georgia som reserv.
- När boken är släppt, ändra ”Forthcoming” och lägg till den faktiska Lulu-länken bredvid läsprovet. Lägg förlagets kontaktadress i sidfoten när den är bestämd.

## Omslagets baksida

Show back cover och Show front cover växlar omslag med JavaScript. Klicka på bilden eller Enlarge för att öppna den i full upplösning. Använd webbläsarens bakåtknapp för att återgå. Baksidan finns i assets/natural-heroism-back.webp.

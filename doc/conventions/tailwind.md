# Conventions Tailwind v4

## Thème

- Garde un seul point d'entrée CSS, `app.css`. Importe chaque autre fichier CSS depuis celui-ci.
- Définis les valeurs de design partagées dans `@theme`, sous forme de jetons sémantiques.
- Utilise les échelles natives de Tailwind avant d'étendre `@theme`.
- N'écris jamais de couleur littérale dans le balisage : ni hexadécimal, ni `rgb()`.
- Évite les valeurs arbitraires. Une valeur technique précise reste dans le CSS du composant.
- N'écris du CSS natif que pour ce que Tailwind n'exprime pas : masques, `clip-path`, pseudo-éléments.

## Maquettes

- Lis une maquette comme une intention : hiérarchie, proportions et rythme. Ne la reproduis pas au pixel près.
- Traduis ses mesures vers la valeur Tailwind la plus proche, quitte à accepter un léger écart.

## Responsive

- Utilise des container queries pour un composant dont la largeur dépend de son contexte, pas des breakpoints viewport.

## Qualité

- Formate le CSS et ordonne les classes avec `<à compléter>` : `<à compléter>`.

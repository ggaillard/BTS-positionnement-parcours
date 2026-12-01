# Mon parcours · positionnement BTS SIO

Outil de positionnement par compétences et de parcours adaptatif au rythme de chaque étudiant, pour le BTS1 et le BTS2, semestre 1 ou semestre 2.

**Lancer l'outil : https://ggaillard.github.io/BTS-positionnement-parcours/**

## Liens directs par classe

La classe et le semestre sont déjà choisis à l'ouverture (l'étudiant peut encore les changer).

| Classe | Lien |
|---|---|
| BTS1 · Semestre 1 | https://ggaillard.github.io/BTS-positionnement-parcours/#bts1-s1 |
| BTS1 · Semestre 2 | https://ggaillard.github.io/BTS-positionnement-parcours/#bts1-s2 |
| BTS2 · Semestre 1 | https://ggaillard.github.io/BTS-positionnement-parcours/#bts2-s1 |
| BTS2 · Semestre 2 | https://ggaillard.github.io/BTS-positionnement-parcours/#bts2-s2 |

## Orientation SISR / SLAM (BTS1)

**https://ggaillard.github.io/BTS-positionnement-parcours/orientation.html**

La page commence par le **positionnement du BTS1, semestre 1** (profil `bts1-s1` de `profils.js`, même règle adaptative que l'outil : 4 à 16 questions), puis seize questions : dix sur les appétences (une réponse « SISR », une réponse « SLAM », ordre mélangé), six sur le projet (après le BTS, stage, métier visé, ordinateur à la maison, choix provisoire, certitude). L'outil calcule un profil sur cinq niveaux (SISR marqué → SLAM marqué) et la part SLAM, puis montre les niveaux, des métiers et leur évolution. Les niveaux sont aussi reportés dans « Mon parcours » (même navigateur).

À la différence du positionnement, l'étudiant peut **envoyer** ses réponses à l'enseignant : la page reprend la session du portail (même origine `ggaillard.github.io`), montre exactement ce qui part, et appelle `deposer_orientation()`. Sans session, elle renvoie vers le portail ; aucune saisie de numéro ici. Les réponses se lisent dans le portail, Bilan › « Orientation SISR / SLAM ».

Les textes et l'ordre des options doivent rester identiques à ceux de la migration `portail-bts/supabase/migrations/20261201170000_bts1_orientation.sql`.

## Les compétences de chaque profil

| Profil | Compétences (4 niveaux chacune) |
|---|---|
| BTS1 · S1 | Web et applications · Données · DevOps (Git, CI/CD, conteneurs) · Sécurité et conformité |
| BTS1 · S2 | Algorithmique · HTML/CSS · SQL · Git · POO |
| BTS2 · S1 | POO et C# / .NET · Modélisation (Merise, UML) · Framework MVC (Laravel) · Sécurité applicative |
| BTS2 · S2 | API REST · Tests et qualité · Mise en production · IA en entreprise |

## Ce que fait l'outil
- Positionnement adaptatif : la difficulté monte tant que l'étudiant réussit et s'arrête au premier « je ne sais pas ».
- Parcours et planning calés sur le nombre d'heures par semaine que l'étudiant indique ; « Faire le point » repose la question avec une autre variante.
- Chaque semestre garde son propre positionnement : passer du S1 au S2 n'efface rien.
- Page « Comment je travaille » : réflexion personnelle, jamais notée ni partagée.
- Partage volontaire : l'étudiant voit exactement ce qu'il transmet (nom, classe et semestre, niveaux, date) sous forme de code `PARC2:…`.
- Vue enseignant : les codes de toutes les classes se collent ensemble ; répartition par compétence et groupes de besoin par classe, sans score global ni classement.

## Ce qu'il ne fait pas
- Il ne classe pas, ne décide d'aucune admission, note ou affectation.
- Il ne mesure ni personnalité, ni émotions, ni « potentiel ».
- Positionnement : aucune donnée n'est envoyée, tout reste dans le navigateur de l'étudiant (localStorage). Seul le questionnaire d'orientation peut envoyer ses réponses, sur un clic de l'étudiant.

## Adapter les questions
Tout est dans `profils.js` : un bloc par profil (classe + semestre), avec ses compétences, ses questions (variante `a` pour le positionnement, `b` pour le point d'étape ; la bonne réponse est toujours la première option, l'ordre est mélangé à l'affichage) et les activités proposées par niveau.

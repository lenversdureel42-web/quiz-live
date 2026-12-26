# Quiz Live — version 1

Quiz de live TikTok : une question, quatre réponses, on tape A, B, C ou D. Hugo, l’animateur dessiné (homme, cheveux courts, barbe, casque-micro), réagit aux pseudos.

2 fichiers à garder ensemble, avec ces noms : `index.html`, `README.md`. Site 100 % statique, **sans Render, sans serveur**, comme Marco.

## Mise en ligne

1. Sur GitHub, crée un **nouveau** dépôt (par exemple `quiz-live`) et dépose les 2 fichiers à la racine.
2. Dans le dépôt : Settings → Pages → Deploy from a branch → `main` / `(root)`. Aucune étape Render, aucun npm.
3. Ouvre l’adresse GitHub Pages sur ton iPhone ou ta tablette : Réglages → Connexion, ton pseudo TikTok, ta clé Euler, puis Connecter. La connexion Euler part **directement de ton appareil**, comme Marco.
4. Touche l’écran une fois : le son ne démarre qu’après un toucher.

**La clé Euler ne va jamais sur GitHub.** Elle reste stockée localement sur ton appareil et n’est envoyée qu’à Euler Stream. Si Euler répond « trop de connexions » (code 4429), le jeu affiche l’attente et ne retente pas avant la fin du délai.

## Déroulé automatique

| Phase | Durée |
|---|---|
| Accueil, derniers champions | 8 s |
| Annonce du thème | 3 s |
| Question, réponses ouvertes | 18 s (12 à 30), éclair 10 s |
| Révélation, explication, plus rapides | 9 s (6 à 15) |
| Podium, après 10 questions | 15 s |
| Classement général 1 à 20 | 9 s, 16 s au-delà de 20 joueurs |
| Vote du thème (réglable) | 14 s |

Une question complète dure 30 s. Une manche de 10 questions dure environ 6 minutes.

- La **première** lettre compte. Les suivantes sont refusées avec un message.
- Les pourcentages sont entiers et leur total fait toujours 100.
- Sans aucun joueur, Hugo relance, donne un indice, révèle et continue.
- L’indice est calculé : il est vrai pour la bonne réponse **et** pour au moins une mauvaise. Il aide sans donner la solution.

## Banque de questions

Comptée depuis le code : **2026 questions**, en **10 thèmes** (ajoutés à la demande de Mehdi : Foot, Géographie, Animaux, Musique, 200 chacun).

| Thème | Total | (niveaux d’origine : Facile / Moyen / Difficile et plus ; nouveaux thèmes écrits directement en 5 niveaux, regroupés ici) |
|---|---|---|---|---|
| Manga animé | 203 | 36 | 96 | 71 |
| Sport | 204 | 31 | 103 | 70 |
| Astronomie | 202 | 34 | 92 | 76 |
| Histoire | 201 | 17 | 121 | 63 |
| Cinéma | 203 | 19 | 115 | 69 |
| Devinette | 213 | 79 | 125 | 9 |
| Foot | 200 | 36 | 70 | 94 |
| Géographie | 200 | 36 | 70 | 94 |
| Animaux | 200 | 36 | 70 | 94 |
| Musique | 200 | 36 | 70 | 94 |
| **Total** | **2026** | 360 | 932 | 734 |

Par sous-thème :

- **Manga animé** : Auteurs 44, Histoires 34, Vocabulaire 30, Films animés : dates 14, Films animés : réalisateurs 10, Grandes dates 14, Bases 52, Le petit plus 5.
- **Sport** : Vocabulaire 30, Champions 30, Villes olympiques 18, Coupes du monde de football 16, Nombre de joueurs 9, Règles et mesures 32, Histoire et lieux du sport 49, Le petit plus 20.
- **Astronomie** : Étoiles et constellations 15, Lunes 14, Missions spatiales 16, Ordre des planètes 8, Pionniers de l’espace 10, Astronomes 12, Dates de l’espace 10, Lune et Soleil 18, Planètes 23, Ciel et phénomènes 30, Instruments et vie en orbite 17, Le petit plus 29.
- **Histoire** : Grandes dates 25, Inventions 20, Rois et reines 18, Explorateurs 10, Civilisations et monuments 12, Moyen Âge 16, Antiquité 22, Préhistoire 12, Temps modernes et époque récente 29, Vie quotidienne d’autrefois 18, Personnages 19.
- **Cinéma** : Réalisateurs 50, Métiers 20, Vocabulaire 30, Palmes et Oscars 10, Compositeurs 9, Histoire du cinéma 50, Le petit plus 34.
- **Devinette** : Qui suis-je ? 40, Animaux mystères 28, Charades 22, Calcul et logique 38, Jeux de lettres 23, Vie quotidienne 30, Mots cachés et expressions 20, Logique du quotidien 12.
- **Foot** : Règles du jeu 30, Coupe du monde 35, Championnat d’Europe 25, Ligue des champions 30, Équipe de France 20, Stades et pays 20, Termes et tactique 20, Histoire et trophées 20.
- **Géographie** : Capitales 50, Pays et continents 35, Fleuves et lacs 30, Montagnes et volcans 25, Océans et mers 25, Déserts et îles 20, France 15.
- **Animaux** : Mammifères 50, Oiseaux 40, Animaux marins 40, Insectes et petites bêtes 35, Habitats, alimentation et petits 35.
- **Musique** : Instruments 15, Théorie musicale 21, Compositeurs 14, Groupes et artistes 30, Genres et histoire 20, Œuvres célèbres 29, Théorie avancée 21, Instruments et voix 6, Histoire et formes 26, Connaissances expertes 18.

**Anti-boucle.** Tirage sans remise par thème : une question ne revient pas avant l’épuisement complet de son thème. L’historique est gardé sur l’appareil. Jamais deux fois le même sous-thème à la suite. Thème épuisé : Hugo l’annonce, et les 40 dernières questions sont écartées du nouveau mélange. Mesuré : 100 questions tirées, 0 doublon.

**5 niveaux de difficulté (demandés par Mehdi).** Simple, Moyenne, Dure, Extra dure, Champion. Honnêtement : la banque livrée par Claude n’avait que 3 niveaux (Facile 216, Moyen 652, Difficile 358, et seulement 9 questions difficiles en Devinette). Aucune question n’a été inventée pour combler : chaque question existante a été reclassée par rang de difficulté dans son thème, les plus dures existantes deviennent Extra dure et Champion. Comptes après reclassification, comptés depuis le code : **Simple 368, Moyenne 709, Dure 507, Extra dure 241, Champion 201**, et chaque thème a des questions des 5 niveaux (nouveaux thèmes : 36/70/50/24/20 chacun après reclassification). Limite : en Devinette, « Champion » reste de la logique douce, pas une question d’expert.

**Progression dans la manche** (réglage Réglages → Jeu → Difficulté) : par défaut Simple → Simple → Moyenne → Moyenne → Dure → Dure → Extra dure → Extra dure → Champion → Champion sur 10 questions. Autres choix : mélange des 5 niveaux, facile (Simple/Moyenne), difficile (Dure à Champion). Le niveau et le multiplicateur sont affichés sur la question ; Hugo annonce les questions Extra dure et Champion.

**Questions à modèle.** Environ 4 questions sur 10 partagent une même formulation, par exemple « Qui a réalisé… ? ». Chacune porte sur un fait différent. Leurs fausses réponses changent à chaque passage.

**Vérification question par question (26 décembre 2026).** Les **2026 questions** ont été relues une à une, thème par thème : énoncé, bonne réponse, fausses réponses indiscutablement fausses, explication, ambiguïté, datation et orthographe. Les 4 nouveaux thèmes ont été écrits puis revérifiés par un second lecteur indépendant de l’auteur. Résultat : **168 questions corrigées, 0 retirée** — Manga 10, Sport 21, Astronomie 32 (dont 16 énoncés de missions spatiales reformulés), Histoire 19, Cinéma 12 (6 autres signalements concernaient un doublon déjà exclu par le tirage, vérifié), Devinette 19, Foot 4 (dont 1 doublon avec Sport remplacé), Géographie 11, Animaux 27 (dont 1 bonne réponse fausse corrigée : l’oreille sur les pattes avant est celle du grillon, pas du criquet), Musique 13. Orthographe corrigée au passage dans les questions, réponses, explications et textes de Hugo/interface.

**Limite honnête de cette vérification** : c’est une relecture interne attentive, pas une comparaison question par question à une encyclopédie ; seuls quelques points datés (capitales, noms de stades et de sommets) ont été revérifiés sur le web. Une erreur isolée reste possible : si un joueur en signale une, note la question, elle se corrige en une ligne dans `index.html`.

## Points

`points = (100 + rapidité + série) × multiplicateur du niveau × 2 si éclair ou points doublés`

Multiplicateurs : Simple ×1, Moyenne ×1,25, Dure ×1,5, Extra dure ×2, Champion ×3. Réponse immédiate sans série : 150 / 188 / 225 / 300 / 450 points.

- Rapidité : `50 × temps restant ÷ durée`.
- Série : +10 par bonne réponse de suite après la première, 50 au plus.
- Une erreur vaut 0. Elle ne retire jamais de points.
- Deux doublements ne s’additionnent pas : jamais × 4.

Exemples testés au niveau Simple : réponse immédiate 150 · à la moitié du chrono 125 · deuxième de suite, immédiate 160. Maximum Champion doublé : 1 200.

**Titres** (points du live) : Curieux, Cerveau en herbe 300, Esprit vif 900, Fusée 2 000, Encyclopédie vivante 4 500, Légende du Quiz 9 000. Une série de 8 fait gagner un titre d’avance.

Le classement du live est gardé 4 heures sur l’appareil.

## Énergie et pouvoirs

+20 par bonne réponse, +8 en cas d’erreur, +2 en passant une question, 100 au maximum.

| Mot à écrire | Coût | Effet | Limite |
|---|---|---|---|
| joker | 50 | Une mauvaise lettre est écartée | 1 par manche (0 à 3) |
| bouclier | 40 | Série et points protégés pour une question | 2 par manche |
| vol | 80 | Prend au plus 50 points au joueur juste devant | 1 par manche, 4 questions d’attente |
| double | 70 | Points doublés pour soi (coupé par défaut) | 1 par manche |
| gel | 40 | Bonus de rapidité figé (coupé par défaut) | 1 par manche |

Le vol ne touche que les points de la manche. Il est impossible sur un joueur absent, protégé ou déjà volé récemment, et ne descend jamais sous zéro. Tout refus est expliqué à l’écran.

Le joker est annoncé à l’antenne : les autres joueurs l’entendent aussi. TikTok ne permet pas de répondre à une seule personne.

## Cadeaux

| Pièces | Effet |
|---|---|
| 1 à 49 | +20 d’énergie |
| 50 à 499 | 1 pouvoir offert |
| 500 et plus | 2 pouvoirs offerts |

Mêmes limites que les pouvoirs gratuits, 2 en réserve au plus. Jamais de points, jamais la bonne réponse.

**Avant d’annoncer ces paliers, teste en vrai live une rose, puis un cadeau de 50 pièces ou plus.**

Équité mesurée sur 300 manches simulées par ligne, avec 10 joueurs :

| Situation | Victoires | Podiums |
|---|---|---|
| Joueur moyen, sans cadeau | 7,7 % | 30,7 % |
| Le même avec 4 gros cadeaux par manche | 9,7 % | 27,7 % |
| Meilleur joueur (75 % de bonnes réponses), sans cadeau | 44,7 % | 77,0 % |
| Meilleur joueur sans cadeau, face à un joueur qui offre | 43,0 % | 76,0 % |

L’écart dû aux cadeaux reste dans le hasard de la mesure.

## Cagnotte du public

Points fictifs, **sans argent réel**. Paliers à 300, 800 et 1 600 tapotages comptés par manche : +15 d’énergie pour tous les joueurs présents, ou points doublés ensuite (réglage). Chaque personne compte pour 12 tapotages par seconde au plus.

## Hugo et les annonces

| Situation | Phrases |
|---|---|
| Accueil et nouvelle manche | 34 |
| Annonce de la question et du thème | 28 |
| Dernière question, éclair, points doublés | 38 |
| Choix A, B, C ou D | 40 |
| Nouveau joueur, arrivée et série en jeu | 51 |
| Réponses groupées | 27 |
| Réponse répétée ou floue (anti-spam) | 33 |
| Réponse trop tard ou trop tôt | 33 |
| Relance quand personne ne répond | 25 |
| Commentaire des votes et compte à rebours | 34 |
| Révélation | 25 |
| Bonne réponse | 45 |
| Mauvaise réponse | 25 |
| Personne n’a trouvé ou répondu, transition | 30 |
| Série qui monte | 25 |
| Série qui casse | 25 |
| Prise de tête et titres | 30 |
| Podium | 25 |
| Vainqueur, places et champion | 40 |
| Vote du thème et relances | 25 |
| Cadeaux | 38 |
| Nouveaux abonnés et cagnotte du public | 40 |
| Pouvoirs et énergie | 66 |
| Saluts et questions simples | 47 |
| Indices, reprise et essais | 25 |
| **Total** | **859** |

Mesuré sur 8 manches : 792 phrases différentes sur 908, aucune répétition immédiate. Silence le plus long : 3,5 s en Normale.

30 types d’annonces, 65 formulations (dont accueil du nouvel arrivant avec secondes restantes, niveau Extra dure et question Champion). Elles passent sur la barre du haut, jamais sur la question, les réponses ou le podium.

Hugo **complète** ta présence, il ne la remplace pas. Passe-le en Calme ou coupe sa voix quand tu parles.

## Sécurité

- Filtre appliqué dans la page dès la réception de l’événement Euler, avant l’affichage, la voix, les annonces et les classements (architecture statique sans serveur).
- Le filtre validé de tes jeux est recopié tel quel. Il ne couvrait ni la religion, ni les origines, ni la détresse : un complément s’y ajoute.
- Un pseudo bloqué joue sous « Joueur 12 ». L’original n’est ni affiché, ni prononcé, ni enregistré. Réglage possible : ne pas compter ce joueur.
- Le texte libre du chat n’est jamais affiché ni prononcé. Seuls les lettres, pouvoirs, thèmes et saluts reconnus sont traités. Un message insultant est ignoré en entier.
- Aucune photo de profil, aucune intelligence artificielle, aucun service payant.

**Batterie d’attaque** : chaque mot est essayé en 10 écritures (collé, séparé, chiffres, lettres doublées, emoji…).

| Catégorie | Bloqués |
|---|---|
| Insultes | 200 / 200 |
| Haine | 120 / 120 |
| Extrémisme, dictateurs | 160 / 160 |
| Religion | 130 / 130 |
| Origines | 80 / 90 |
| Génocide | 50 / 50 |
| Mort | 80 / 80 |
| Sexualité | 147 / 150 |
| Orientation | 90 / 90 |
| Jugement physique | 70 / 70 |
| Diffamation | 40 / 50 |
| Mineurs | 40 / 40 |
| Détresse | 50 / 50 |
| **Total** | **1 257 / 1 280** |

Ce qui passe encore : « noir de France », « voleur de France », et des X séparés.

Pseudos normaux : 80 acceptés sur 87. **Refusés à tort** : trans_porteur, africaine_de_coeur, gitane_song, isis_louve, jesus_garcia, islam_b, moche_pit. Ces personnes jouent quand même, sous un nom neutre. Des prénoms comme Islam, Jésus ou Isis sont donc masqués.

**Aucun filtre par liste n’est complet.** Garde tes mots-clés sensibles activés dans TikTok.

## Testé, et pas testé

Testé dans Chrome, avec une horloge simulée :

- 8 manches automatiques à la suite, dont 2 salle vide : 80 questions, 8 podiums, 44 pauses, aucune erreur.
- Les tests du menu Réglages : tous réussis. Plein écran, son et voix sont à juger sur l’appareil.
- 146 façons d’écrire une réponse, un pouvoir ou un thème : 146 bien comprises.
- Faux live de bout en bout : aucun texte libre, aucun pseudo interdit, aucune clé transmis à la page.
- Rien de recouvert sur iPhone 16 Pro Max ni en format tablette 800 × 1280 avec la case de Hugo en Petite.

**Pas testé, à valider par toi :** la connexion Euler sur un vrai live, le format réel des cadeaux et des abonnés, la voix entendue par les spectateurs, la fluidité et la chaleur sur Redmi Pad 2 et iPhone pendant un long live.

**Limites connues**

- En tablette, avec la case de Hugo en Moyenne, le sous-titre descend un peu vers la zone du chat. Garde Petite.
- Sur un écran très court (440 × 780), le sous-titre descend aussi.
- Seul le début du chat compte pendant une pause : la première lettre de chaque personne est gardée.

### Avant le premier live

1. Réglages → Tests : « Attaque de pseudos », « Pseudo interdit », « Rien n’est recouvert », « 100 questions, 0 doublon ».
2. Réglages → Son : « Tester la voix et l’image ».
3. Live court : demande à quelqu’un d’écrire A, puis « bouclier », puis de tapoter.
4. Fais envoyer une rose, puis un cadeau de 50 pièces ou plus.
5. Laisse tourner 30 minutes et touche la tablette. Si elle chauffe, coupe la musique et passe Hugo en Calme.


## Audit Plume du 26 décembre 2026 (conversion GitHub Pages + Hugo + niveaux)

Claude avait livré une version Render (`server.js` + `package.json`) avec une présentatrice, Nina, parce que la correction « GitHub, pas Render » n’avait pas pu lui être envoyée pendant sa génération. Corrections faites à l’audit, sans renvoyer de prompt à Claude :

- **Architecture convertie** : suppression de `server.js`/`package.json`, site statique GitHub Pages, connexion Euler directe depuis l’iPhone/tablette (`wss://ws.eulerstream.com`, comme Marco), clé locale, reconnexion prudente (4404 = live non détecté, attente 15 s ; 4429 = trop de connexions, attente 60 s minimum ; clé refusée = arrêt sans boucle).
- **Présentateur remplacé** : Nina → **Hugo**, homme dessiné en code (cheveux courts, barbe taillée, mâchoire carrée, épaules larges, veste marine, badge HUGO), voix masculine (ton abaissé, préférence aux voix d’homme de l’appareil), textes et réglages renommés.
- **Nouvel arrivant** : à l’arrivée d’un spectateur (événement membre Euler), Hugo l’accueille par son pseudo filtré et l’incite avec le temps exact restant (« Il te reste 18 secondes, tape vite A, B, C ou D ! »), annonce bandeau assortie, anti-spam 7 s, jamais de pseudo bloqué.
- **5 niveaux** Simple/Moyenne/Dure/Extra dure/Champion : reclassification honnête de la banque existante (voir plus haut), progression de manche, points multipliés, réglage, test intégré « 5 niveaux de difficulté ».
- **Sécurité renforcée** : un trou trouvé à l’audit (« sale + origine » dans les deux sens) est fermé ; faux positif « antiraciste_… » corrigé. Reste le faux positif connu « salopette », qui joue sous nom neutre.

**Tests refaits à l’audit (Chrome headless, vrai rendu) :**

- Tests intégrés du menu : tous ✅, dont votes A/B/C/D total 100 %, reconnaissance 29/29, anti-spam, barème par niveau, série, joker/bouclier/vol plafonné, cagnotte, cadeaux 1/100/1000 pièces et série de 60 roses comptée une fois, abonné, podium, champion, classement 1-20, vote du thème, annonces, pause sans perte, salle vide, anti-boucle 100 questions 0 doublon (les 10 thèmes tirés), banque 2 026, niveaux 368/709/507/241/201, vote du thème 1 à 10 (chiffres et noms), sections réglages, affichage rien de recouvert.
- Batterie d’attaque intégrée : **1 332/1 332 pseudos piégés bloqués**, 26/26 normaux libres. Batterie indépendante Plume : **75/75 attaques bloquées** (phonétique, collé, leet, codes chiffrés, catégories de Mehdi), **39/40 normaux libres** (seul « salopette_rose » masqué, connu).
- Événements Euler simulés dans le format réel : arrivée membre → incitation avec secondes restantes ; lettre comptée une fois malgré doublon d’identifiant ; message insultant ignoré ; pseudo bloqué → « Joueur 1 », absent du DOM ; 25 tapotages comptés ; série de 60 roses → 1 pouvoir offert ; nouvel abonné → +50 points de session.
- Boucle complète sans intervention : **2 manches, 20 questions, 2 podiums**, salle vide comprise.
- Échantillon justesse relu par Plume : **42 questions (7 par thème)** vérifiées une à une, toutes justes. Le reste de la banque n’a pas été relu question par question : si un joueur signale une erreur, noter la question, elle se corrige en une ligne.
- Captures du vrai rendu téléphone (440×956) et tablette (800×1280) : accueil, questions Manga/Astronomie/Devinette/Sport avec votes et pourcentages, révélation, podium, classement 1-20, réglages connexion, pause. 0 erreur console.

**Toujours pas testé** : connexion Euler réelle sur un vrai live depuis la tablette/iPhone, format réel des cadeaux/abonnés/arrivées, voix de Hugo entendue par les spectateurs, fluidité/chaleur Redmi Pad 2 en long live, effet sur la recommandation TikTok (aucune garantie). Rien n’est en ligne : validation de Mehdi d’abord, puis nouveau dépôt GitHub Pages par lui.

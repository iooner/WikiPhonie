# Wikiphonie

**Écoutez Wikipédia en direct.** Chaque modification d'un wiki devient une note de musique, en temps réel : sa hauteur et son timbre dépendent de la taille et du type de l'édition.

👉 **[wikiphonie.iooner.io](https://wikiphonie.iooner.io/)**

![Wikiphonie](og-image.png)

## Fonctionnalités

- **Flux en direct** des modifications via [EventStreams](https://stream.wikimedia.org/v2/stream/recentchange) de Wikimedia.
- **Choix du wiki** : Wikipédia (FR, EN, DE, ES, IT, NL, PT, RU, JA, ZH), Wiktionnaire, Wikisource, Wikidata, Commons, ou tous à la fois.
- **Gammes** : pentatoniques, modes (ionien, dorien, phrygien, lydien), blues, hirajoshi, par tons…
- **Instruments** : synthé doux, marimba, cloches, 8-bit, ambient.
- **Table de mixage** par type d'édition (ajout, suppression, mineure, bot, nouvelle page, page utilisateur, discussion…).
- **Partition visuelle** colorée, avec un mode plein écran « partition seule ».
- **Repérage du vandalisme possible** (Wikipédia FR uniquement).
- **Bilingue anglais / français** : la langue suit celle du navigateur (français si le navigateur est en français, anglais sinon), avec un bouton FR/EN à côté du thème. Le wiki par défaut suit la même règle (Wikipédia FR ou EN).
- Thème clair / sombre.

## Utilisation

Aucune installation, aucune dépendance : tout tient dans `index.html`.

```bash
git clone https://github.com/iooner/WikiPhonie.git
cd WikiPhonie
open index.html   # ou servez le dossier : python3 -m http.server
```

Le flux démarre seul ; si le son ne joue pas, cliquez une fois dans la page (les navigateurs exigent une interaction avant de jouer de l'audio).

## Pistes pour la suite

- Plusieurs wikis à la fois, un instrument par langue
- Export audio (WAV) ou image de la partition
- Pilotage DMX et son multicanal pour une installation

## Crédits

Inspiré librement de [Listen to Wikipedia](https://listen.hatnote.com/) et de [BitListen](https://www.bitlisten.com/).

Crafted with ❤ in 🇧🇪 by [iooner](https://iooner.io).

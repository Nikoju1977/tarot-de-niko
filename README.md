# L’Oracle — Tarot de Niko 2.0 · Studio Niko Design

**Symbolic reflection · Cryptographic shuffle · Optional AI and encrypted journal**

[English overview](#english-overview) · [MIT](LICENSE) · [Documentation](DOCUMENTATION.md)

## Architecture technique

```mermaid
flowchart TD
 Deck[78-card local deck] --> Shuffle[Fisher-Yates and Web Crypto]
 Shuffle --> Spread[Draw without replacement]
 Spread --> Rules[Local symbolic interpretation]
 Spread --> AI[Optional remote Mistral interpretation]
 Rules --> Journal[Optional encrypted journal]
 AI --> Journal
```

| Source | Fonction constatée |
| --- | --- |
| [js/tarot-engine.js](js/tarot-engine.js) | Fisher–Yates avec tirage entier par rejet pour éviter le biais modulo ; sélection sans remise |
| [js/tarot-engine.js](js/tarot-engine.js) | Comptage des familles, répétitions, relations entre arcanes ; interprétation déterministe |
| [js/card-art.js](js/card-art.js) | Illustrations SVG locales |
| [js/vault.js](js/vault.js) | AES-256-GCM, PBKDF2-SHA256 à 250 000 itérations, phrase secrète |
| [js/mistral-key.js](js/mistral-key.js) | Chiffrement facultatif de clé API avec CryptoKey non exportable |

L'aléa du tirage ne donne aucun pouvoir de prédiction. Les lectures sont des propositions symboliques et créatives, non des faits sur une personne ou son avenir. Ne pas les utiliser pour des décisions médicales, financières ou juridiques.

![Bannière historique](banner.svg)

**Un espace de réflexion symbolique.** Application française mobile-first avec 78 arcanes, tirages contemplatifs, lecture locale sans connexion IA, analyse facultative par Mistral et grimoire chiffré sur l'appareil.

## Fonctionnalités

- 78 cartes générées en illustrations vectorielles locales. Elles constituent une **interprétation graphique originale** ; il ne s'agit pas d'une reproduction fidèle du Tarot de Marseille historique.
- Tirages à 3, 4, 5 et 6 positions, sans cartes répétées, mélange Fisher–Yates avec aléa Web Crypto.
- Relations entre arcanes majeurs, direction des regards, répétitions numériques, thématiques dominantes.
- Lecture symbolique locale, disponible sans clé, compte, backend ou accès à Mistral.
- Analyse IA par streaming SSE et questions de suivi ; clé personnelle réutilisable entre les tirages, avec mémorisation chiffrée **sur demande**, ou backend Vercel configuré.
- Journal facultatif chiffré AES-GCM et PBKDF2, notes et sauvegarde/restauration chiffrées.
- Voix française (synthèse), dictée si le navigateur la prend en charge, ambiance sonore désactivée par défaut.
- PWA installable, navigation clavier, mise en page mobile, animations réduites si configurées.

## Démo et développement

L'adresse de démonstration annoncée (non recontrôlée ici) se trouve sur [GitHub Pages](https://nikoju1977.github.io/tarot-de-niko/).

Lancer un serveur statique local :

`python3 -m http.server 8000`

Puis ouvrir http://localhost:8000/ (ouvrir directement `file://` est déconseillé : modules ES et service worker exigent un serveur HTTP/HTTPS).

Tests : Node.js 22+ puis `npm test` (aucune dépendance npm requise). Vérification syntaxique : `npm run check`.

## Dossiers

- `index.html` — structure accessible.
- `styles.css` — identité visuelle responsive.
- `js/tarot-data.js` — jeu complet, jeux de tirages.
- `js/tarot-engine.js` — mélange, tirage, lecture symbolique.
- `js/card-art.js` — illustrations SVG générées localement.
- `js/oracle.js` — client de streaming Mistral.
- `js/mistral-key.js` — mémorisation chiffrée facultative de la clé personnelle dans IndexedDB.
- `js/vault.js` — chiffrement local opt-in du grimoire.
- `js/app.js` — contrôleur d'interface et interactions.
- `api/oracle.js` — fonction Node/Vercel sécurisée, inactive sans configuration.
- `sw.js` — cache PWA limité aux ressources publiques.
- `tests.js` — tests unitaires et garde-fous.

## IA et confidentialité

**GitHub Pages ne peut pas exécuter le backend `api/oracle.js`.** La lecture locale fonctionne sur GitHub Pages. Pour l'IA, un utilisateur peut fournir sa clé Mistral personnelle dans **Ma clé Mistral · configuration**. Elle est réutilisée pendant tous les tirages de la visite. Le bouton **Mémoriser sur cet appareil** conserve facultativement la clé chiffrée (AES-GCM) dans IndexedDB avec une clé de chiffrement non exportable ; elle sera ensuite chargée automatiquement lors des prochaines visites. Le bouton **Effacer ma clé** la supprime. Si la mémorisation n'est pas demandée, la clé reste uniquement en mémoire pendant la visite. Les appels sont envoyés directement à Mistral depuis le navigateur. En présence d'un backend Vercel configuré, le site peut utiliser la clé serveur sans demander la clé au visiteur.

Pour un déploiement Vercel avec IA serveur, configurer en environnement **privé** les trois variables :
- `MISTRAL_API_KEY`
- `UPSTASH_REDIS_REST_URL`
- `UPSTASH_REDIS_REST_TOKEN`

Sans les trois valeurs, l'endpoint retourne 503. La clé n'est jamais ajoutée au dépôt. Le limiter Redis impose au plus 12 demandes par heure et par adresse IP hachée ; prévoir des restrictions budgétaires et des protections complémentaires avant commercialisation. Une valeur facultative `RATE_LIMIT_SECRET` permet de décorréler le hachage du secret Mistral.

Le chiffrement local de la clé Mistral empêche son stockage en clair, mais **n'empêche pas un script exécuté sur le même site, une extension ou une personne ayant accès au navigateur de la déchiffrer**. Évite cette option sur un appareil partagé. Pour fournir une IA à tous les visiteurs sans demander leur propre clé, il faut déployer l'API serveur avec un secret d'environnement sur Vercel. Les tirages et notes ne sont conservés que lorsque le grimoire est déverrouillé et qu'un enregistrement est demandé. **Perdre la phrase secrète signifie perdre l'accès aux archives chiffrées.** Les requêtes vers Mistral transmettent l'intention, les cartes et les questions de suivi ; ne saisis pas de données sensibles dans la conversation.

## Limites

La qualité de la dictée dépend du navigateur. Les appels IA nécessitent réseau et crédits Mistral. Les animations et illustrations sont des créations stylisées, pas des fac-similés. Aucun test d'accessibilité manuel ou test complet sur appareils réels n'est revendiqué à ce stade.

## Licence

[MIT](LICENSE) © 2026 Nicolas Julienne — Studio Niko Design.


## Qualification proposée

Vérifier sur tirages fictifs l'absence de doublons, les tailles de tirage, les limites de l'aléa, les relations locales, les erreurs de streaming, le verrouillage et la restauration chiffrée. Le chiffrement ne protège pas d'un script malveillant dans une session active. Aucun test, appel Mistral, audit cryptographique ou déploiement exécuté pour cette révision.

## English overview

A symbolic tarot reflection app with a 78-card local deck, unbiased bounded random integers for Fisher–Yates shuffling, rule-based readings, optional Mistral streaming and an encrypted opt-in journal. These features are not evidence of divination or prediction. Browser and server configurations require separate qualification. No new runtime or security tests were performed.

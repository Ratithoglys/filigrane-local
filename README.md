# 🪪 Filigrane local

Ajoute un filigrane à une pièce d'identité ou à tout document sensible avant de l'envoyer — **entièrement en local, dans ton navigateur, sans aucun envoi de données**.

👉 **Utiliser en ligne : https://fil.xnkp.eu**

Ou télécharge simplement [`index.html`](index.html) et ouvre-le : c'est un fichier autonome, utilisable hors ligne (coupe le Wi-Fi pour vérifier).

## Pourquoi

Quand une agence, un bailleur ou une administration demande une copie de pièce d'identité, rien ne garantit qu'elle ne sera pas réutilisée ailleurs. Un filigrane répété indiquant le destinataire et la date rend la copie inutilisable pour un autre usage. Les services en ligne qui proposent ça obligent à leur transmettre le document — précisément ce qu'on veut éviter. Ici, tout se passe sur ta machine.

## Fonctionnalités

- **Import** PDF, JPEG ou PNG (glisser-déposer ou sélecteur de fichier), PDF multi-pages géré page par page.
- **Filigrane répété** en diagonale : texte généré automatiquement (« Copie destinée à … — le JJ/MM/AAAA — usage unique, ne pas réutiliser »), modifiable librement ; réglages de taille, inclinaison, opacité, espacement et couleur, aperçu en direct.
- **Zones sensibles** à tracer sur l'aperçu : masque noir ou pixelisation (taille de bloc adaptée à la zone, blocs rectangulaires), sélection et suppression zone par zone en cas d'erreur.
- **Export** de la copie : PDF toutes pages, PNG/JPEG de la page affichée, ou une image par page livrée en ZIP.
- **Copie « aplatie »** : métadonnées (EXIF, infos PDF) supprimées, masque et pixelisation irréversibles, texte du PDF non sélectionnable.
- **Original jamais modifié**, aucun compte, aucun traçage, aucune requête réseau (une politique de sécurité intégrée à la page bloque toute connexion sortante).

## Limites

- Les PDF protégés par mot de passe ne sont pas pris en charge.
- Le filigrane dissuade la réutilisation, il ne la rend pas techniquement impossible : n'envoie un document sensible qu'à un destinataire de confiance.
- Vérifie chaque page de la copie avant de l'envoyer.

## Technique

Un seul fichier HTML sans dépendance externe. Le moteur de rendu PDF [PDF.js](https://mozilla.github.io/pdf.js/) de Mozilla est embarqué dans la page (d'où sa taille, ~1,8 Mo) ; l'export PDF et l'archive ZIP sont générés par du code maison, sans bibliothèque.

## Licence

[MIT](LICENSE) pour le code de ce projet. PDF.js, embarqué dans `index.html`, reste sous licence Apache 2.0 — voir [NOTICE.md](NOTICE.md).

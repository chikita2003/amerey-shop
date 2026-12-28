# CLAUDE.md : Hylarion Center

Boutique en ligne de **téléphones et accessoires multimarques** à Cotonou (Bénin). Le client cherche, filtre, ouvre une fiche et commande sur **WhatsApp**. Le gérant met à jour le catalogue depuis une **page admin**, sans toucher au code.

Langue du site, des commentaires et des commits : **français**. Public visé : surtout sur **téléphone**, avec une connexion parfois lente.

## Comment travailler sur ce projet

1. Lis ce fichier, puis la section « Avancement ». Travaille sur **une seule phase à la fois**.
2. Avant une phase, présente un plan court. Après, vérifie ses critères de fin, coche-la ici, puis **arrête-toi** et attends la validation.
3. N'invente **jamais** une information commerciale : prix, stock, garantie, délai, adresse, avis client, marque vendue. Si elle manque, demande-la ou laisse un `À COMPLÉTER` visible dans le code.
4. Ne fais un commit ou un push que si on te le demande.
5. Reste simple : pas de framework, de build, de dépendance npm ni de base de données.

## Informations de l'entreprise

| Information | Valeur |
|---|---|
| Nom | Hylarion Center |
| Activité | Téléphones et accessoires de plusieurs marques |
| Ville | Cotonou, Bénin |
| Téléphone affiché | +229 01 67 02 83 99 |
| Lien WhatsApp | `https://wa.me/2290167028399` (à tester avant la mise en ligne) |
| Réseaux sociaux | `Hylarion_center` (réseau et lien exacts : À COMPLÉTER) |
| Logo | À placer dans `assets/images/site/` |
| Adresse et lien Google Maps | À COMPLÉTER |
| Horaires | À COMPLÉTER |
| E-mail | À COMPLÉTER |
| Marques vendues | À COMPLÉTER |
| État des téléphones (neuf, reconditionné, occasion) | À COMPLÉTER |
| Garantie (durée et conditions) | À COMPLÉTER |
| Livraison (zones, tarifs, délais) | À COMPLÉTER |
| Moyens de paiement | À COMPLÉTER |
| Reprise d'anciens téléphones | À COMPLÉTER (oui ou non) |
| Domaine | À COMPLÉTER |

Le numéro, l'adresse, les horaires et les réseaux sont définis **une seule fois**, dans `assets/js/config.js`.

## Projets de référence

### AMEREY SHOP : base technique
Chemin local : `/Users/DeSanta/Desktop/amerey-shop`. **Lecture seule : ne jamais y modifier un fichier.**

À reprendre et adapter :
- `admin.html` : connexion par token, publication en un seul commit via l'API Git de GitHub (`ghApi`, `ghReadFile`, `ghWriteFiles`), compression des photos, suppression des photos orphelines, messages d'erreur en français.
- `assets/js/app.js` : chargement du catalogue par `fetch`, filtres, zoom photo, `waLink()`, `escapeHtml()`.

Ne pas reprendre : l'identité visuelle, les textes, les photos, le questionnaire sur-mesure et le PDF.

Défauts d'AMEREY à **ne pas reproduire** :
- L'admin permet de saisir une description que la boutique n'affiche jamais. Ici, tout champ de l'admin doit apparaître sur le site.
- Le lien « Contacter » est traité comme un onglet de catégorie et casse les filtres. Un lien d'ancre n'est pas un filtre.
- Des données saisies par le client manquent dans le message envoyé. Le message WhatsApp doit contenir tous les choix du client.
- Le numéro WhatsApp est répété dans plusieurs fichiers.

### Revvo.africa : inspiration fonctionnelle
<https://revvo.africa/catalogue> (téléphones reconditionnés, Côte d'Ivoire). S'inspirer de l'organisation : barre de recherche au-dessus de la grille, filtres à gauche, cartes claires avec « À partir de », ancien prix barré, choix des variantes sur la fiche.

Ne **pas** copier son logo, ses textes, ses photos, son code ni ses couleurs. Ne pas reprendre ses promesses (« Certifié », « garanti 6 mois », « 50 points de contrôle ») : elles n'engagent que Revvo.

## Périmètre

**Version 1**
- Accueil : bannière, recherche, catégories, marques, produits vedettes, étapes de commande, FAQ, localisation, contact
- Catalogue : recherche, filtres, tri
- Fiche produit avec variantes (stockage, couleur, état)
- Commande d'un produit par WhatsApp
- Page admin

**Version 2, seulement sur demande**
- Panier de plusieurs articles envoyé en un message WhatsApp
- Demande de reprise d'un ancien téléphone par WhatsApp
- Comparateur, blog

**Exclu** : paiement en ligne, comptes clients, paiement échelonné, avis clients inventés.

## Architecture

HTML, CSS et JavaScript simples, servis tels quels.

```
index.html              Accueil
catalogue.html          Recherche, filtres, tri, grille
produit.html            Fiche produit : produit.html?id=<id>
admin.html              Gestion du catalogue (noindex)
404.html
data/catalogue.json     Source de vérité du catalogue
assets/css/style.css
assets/js/config.js     Coordonnées, réseaux, libellés
assets/js/commun.js     escapeHtml, formatPrix, waLink, chargement du catalogue, en-tête, pied de page
assets/js/accueil.js
assets/js/catalogue.js
assets/js/produit.js
assets/images/products/ Photos produits
assets/images/site/     Logo, bannière, image de partage
README.md               Guide du gérant, sans jargon
```

- Chemins **relatifs** partout, pour pouvoir changer d'hébergeur ou de domaine.
- Aucune image en base64 dans le HTML, le CSS ou le JSON.

### Hébergement
Code sur **GitHub**, site publié par **Cloudflare Pages** relié au dépôt : chaque commit sur `main` déclenche la mise en ligne, sans commande de build.

GitHub Pages n'est pas retenu, car ses conditions excluent l'hébergement d'un site e-commerce : <https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits>.

## Format du catalogue

Exemple de structure. **Les valeurs sont fictives et ne doivent pas être publiées.**

```json
{
  "produits": [
    {
      "id": "marque-modele-exemple",
      "nom": "Modèle Exemple",
      "marque": "Marque",
      "categorie": "smartphone",
      "photos": ["assets/images/products/marque-modele-exemple_1.jpg"],
      "description": "Texte court.",
      "badge": "Nouveau",
      "vedette": true,
      "dateAjout": "2026-12-22",
      "caracteristiques": { "Écran": "6,5 pouces", "Batterie": "5000 mAh" },
      "variantes": [
        {
          "stockage": "128 Go",
          "couleur": "Noir",
          "etat": "neuf",
          "prix": 100000,
          "ancienPrix": 110000,
          "disponible": true
        }
      ]
    }
  ]
}
```

- Obligatoires : `id`, `nom`, `marque`, `categorie`, `photos` (au moins une), `dateAjout`, `variantes` (au moins une, avec `prix` et `disponible`).
- Optionnels : tous les autres champs. Un accessoire a souvent une seule variante, sans stockage ni état.
- `id` : unique, minuscules, chiffres et tirets. Il ne change plus après la création, car il sert d'adresse à la fiche.
- `categorie` : `smartphone`, `telephone-simple`, `tablette`, `accessoire`. Libellés dans `config.js`.
- `etat` : `neuf`, `reconditionne`, `occasion`.
- `prix` et `ancienPrix` : **nombres entiers** en FCFA. `formatPrix()` les affiche sous la forme `100 000 FCFA`.
- `ancienPrix` n'est affiché que s'il est supérieur à `prix`, et doit être un prix réellement pratiqué.
- Prix de la carte : le plus bas parmi les variantes disponibles, précédé de « À partir de » si les prix diffèrent.

## Comportement attendu

### Recherche
- Porte sur le nom, la marque, la catégorie, la description, les stockages et les couleurs.
- Ignore les majuscules, les accents et les espaces en trop. Tous les mots saisis doivent être trouvés, dans n'importe quel ordre.
- Résultats mis à jour pendant la frappe. Depuis l'accueil, elle ouvre `catalogue.html?q=...`.

### Filtres et tri
- Filtres : catégorie, marque (plusieurs choix, avec le nombre de produits), prix minimum et maximum, état, disponible uniquement.
- Marques et états proposés d'après le catalogue, jamais écrits en dur.
- Tri : vedettes, prix croissant, prix décroissant, nouveautés.
- Recherche, filtres et tri se combinent et sont conservés dans l'URL (partage et bouton Retour).
- Sur mobile, les filtres s'ouvrent dans un panneau. Afficher le nombre de résultats et un bouton « Réinitialiser ».
- Sans résultat : message clair et lien WhatsApp pour demander le produit.

### Fiche produit
- Galerie, marque, nom, prix, disponibilité, variantes, description, caractéristiques, produits similaires.
- Changer de variante met à jour le prix et la disponibilité. Une combinaison inexistante n'est pas sélectionnable.
- Variante indisponible : le bouton devient « Demander la disponibilité ».
- `id` inconnu : message et lien vers le catalogue.

### Message WhatsApp
```
Bonjour Hylarion Center, je souhaite commander :
[Nom] - [stockage] - [couleur] - [état]
Prix affiché : [prix]
Lien : [adresse de la fiche]
Merci de me confirmer la disponibilité et la livraison.
```
Omettre les champs absents. Encoder le texte avec `encodeURIComponent`.

### Page admin
- Reprendre le fonctionnement d'AMEREY, adapté au nouveau format.
- Ajouter, modifier, **dupliquer**, supprimer un produit. Gérer plusieurs photos et plusieurs variantes. Basculer la disponibilité en un clic depuis la liste.
- Recherche dans la liste, aperçu avant publication, confirmation avant suppression.
- Photos compressées dans le navigateur : JPEG, 1000 px de large maximum.
- Tout publier en **un seul commit**. Si le catalogue a changé sur GitHub depuis son ouverture, bloquer la publication et demander de recharger, pour ne rien écraser.
- Afficher les photos existantes par chemin relatif au site, pas via `raw.githubusercontent.com` (inaccessible si le dépôt est privé).
- Secours : télécharger le `catalogue.json` et les nouvelles photos.

## Design

- Couleurs tirées du **logo**. Avant tout CSS, analyse-le et propose une palette (principale, secondaire, accent, fond, texte) à faire valider. Déclare-la en variables CSS dans `:root`.
- Style : moderne, net, orienté technologie. Fond clair, photos sur fond neutre, prix très lisibles.
- Doit se distinguer d'AMEREY et de Revvo.
- Conçu d'abord pour 360 px de large, puis tablette et ordinateur.
- Boutons d'au moins 44 px, contraste de texte d'au moins 4,5:1, navigation au clavier, `alt` sur les images.
- Bouton WhatsApp flottant qui ne masque aucun contenu.

## Règles de sécurité et de qualité

- Passer toute donnée du catalogue ou de l'URL par `escapeHtml()` avant `innerHTML` ou un attribut. Préférer `textContent` si possible.
- Token GitHub : jamais dans le code, un commit, une URL ou `localStorage`. Il est saisi à chaque session, de type fine-grained, limité à ce dépôt, avec la seule permission **Contents : Read and write**.
- `admin.html` : `<meta name="robots" content="noindex, nofollow">`, aucun script externe. Champs de connexion avec `autocapitalize="none" autocorrect="off" spellcheck="false"`, et espaces retirés du token.
- Images : `loading="lazy"` (sauf la bannière), avec largeur et hauteur définies.
- Chaque page publique a un titre, une description et des balises Open Graph. L'aperçu de partage reste générique pour les fiches, car leur contenu est chargé en JavaScript.
- Pas de bannière cookies tant que le site n'utilise ni cookie ni outil de suivi.

## Tester en local

```bash
python3 -m http.server 8000
```
Puis ouvrir <http://localhost:8000>. L'ouverture par double-clic ne fonctionne pas, car le catalogue est chargé par `fetch`.

À chaque phase : aucune erreur dans la console, affichage correct à 360, 768 et 1280 px.

## Avancement

- [ ] **Phase 0 : Préparation.** Demander les `À COMPLÉTER` nécessaires, analyser le logo, faire valider la palette.
  *Fini quand :* le logo est dans le projet, la palette est validée et les informations connues sont notées ici.
- [ ] **Phase 1 : Fondations.** Arborescence, `config.js`, `commun.js`, styles de base, en-tête, pied de page, 6 à 10 produits de test clairement marqués « TEST ».
  *Fini quand :* les pages s'ouvrent avec la bonne identité et le catalogue se charge.
- [ ] **Phase 2 : Catalogue.** Grille, recherche, filtres, tri, URL partageable.
  *Fini quand :* recherche, filtres et tri fonctionnent ensemble, y compris après un retour en arrière.
- [ ] **Phase 3 : Fiche produit et WhatsApp.** Galerie, variantes, message de commande.
  *Fini quand :* chaque variante donne le bon prix et un message complet.
- [ ] **Phase 4 : Accueil.** Toutes les sections de la version 1.
  *Fini quand :* un client trouve un produit en deux actions depuis l'accueil.
- [ ] **Phase 5 : Admin.** Gestion complète et publication.
  *Fini quand :* ajout, modification, duplication et suppression sont testés sur un **dépôt ou une branche de test**, y compris depuis un téléphone.
- [ ] **Phase 6 : Finitions.** Accessibilité, vitesse, référencement, favicon, image de partage, 404, README du gérant.
  *Fini quand :* Lighthouse mobile donne au moins 90 en performance, accessibilité et SEO.
- [ ] **Phase 7 : Mise en ligne.** Vrais produits, Cloudflare Pages, domaine, HTTPS.
  *Fini quand :* il ne reste aucun produit « TEST » ni `À COMPLÉTER`, et une commande WhatsApp a été testée sur un vrai téléphone.

## Décisions prises

Noter ici chaque choix important, avec la date et la raison.

- 2026-12-22 : site statique sans base de données, avec un admin relié à GitHub, comme AMEREY.
- 2026-12-22 : Cloudflare Pages plutôt que GitHub Pages, à cause des conditions d'utilisation de GitHub Pages.

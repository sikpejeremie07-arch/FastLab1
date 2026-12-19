# Fast Lab — Plan d'implémentation v2 (corrigé)

Base : le plan de Google AI Studio. **Le design (section 2) est repris à l'identique.**
Les corrections portent uniquement sur la technique, la sécurité, le coût et les fonctionnalités manquantes.
Ajout demandé : **notes en étoiles sur chaque article + statistiques pour décider des prochaines commandes.**

Maquettes écran par écran (design Bento Lab clair) : canevas « Fast Lab — 10 directions de design », page « Bento Lab clair (Google Studio) ».

---

## 0. Ce qui change par rapport au plan Google Studio

| # | Sujet | Plan Google Studio | Correction v2 | Pourquoi |
|---|---|---|---|---|
| 1 | Hébergement / base | Cloud SQL + Firebase Auth + serveur Express | **Supabase** (PostgreSQL + Auth Google + Stockage + fonctions), front sur Vercel ou Netlify | Cloud SQL n'a pas d'offre gratuite permanente ; 3 services à gérer seul. Supabase a une offre gratuite et garde PostgreSQL : le modèle de données et Drizzle restent valables. |
| 2 | Liens partagés | `?universe=shop&item=slug` | Adresses propres `/boutique/power-bank-calus-p368`, `/apps/scholagest`, `/pdf/…`, `/videos/…` avec **balises d'aperçu (Open Graph) générées côté serveur** pour chaque fiche. Les anciens liens `?universe=` redirigent. | Sinon WhatsApp, Facebook et TikTok affichent la même image et le même titre pour tous les articles. |
| 3 | Suivi client | Code **ou** téléphone | Code **ET** téléphone obligatoires, numéro masqué à l'affichage | N'importe qui pouvait voir la commande, l'adresse et les PDF d'un autre client. |
| 4 | PDF payants | `external_url` dans la table publique | Fichiers dans un **stockage privé** ; lien temporaire (24 h, 3 téléchargements) créé seulement après validation du paiement | Une erreur dans l'API publique rendait tous les PDF gratuits. |
| 5 | Visuels produits | « Visuels générés en haute fidélité » | **Vraies photos** pour les articles vendus ; images générées seulement pour le décor | Une image IA d'un vrai produit trompe le client et crée des litiges. |
| 6 | Données de démo | Fofil, Nessus, numéros WhatsApp/Mixx/Flooz « réalistes » | Emplacements vides et fiches **non publiées** par défaut. La caisse refuse de s'ouvrir tant que les numéros de paiement ne sont pas remplis. | Éviter un faux numéro de paiement en ligne. |
| 7 | Source des ventes | Lien avec `utm_source`, jamais enregistré | Colonne `source` sur chaque réservation | Savoir si WhatsApp, TikTok ou Facebook vend le plus. |
| 8 | Notes clients | Absentes | **Étoiles 1 à 5 + avis + badge « achat vérifié » + modération + statistiques** (section 5) | Demande de Gérard : savoir ce que les gens aiment pour décider des commandes. |
| 9 | Vote « Je le veux » | Absent | Sondage sur les articles candidats avant de commander sur Alibaba | Mesurer la demande avant d'acheter le stock. |
| 10 | Manques divers | — | Frais et zones de livraison, modèle de prix des logiciels, réservation de stock, alerte admin, pages légales, limites anti-abus, sauvegardes | Détail en section 4. |

---

## 1. Vue d'ensemble

*Inchangée par rapport au plan Google Studio.* Fast Lab réunit une boutique d'importation Chine, une vitrine de logiciels (Scholagest, Caisse Mobile Money, Fofil, Nessus), une librairie PDF et un studio vidéo YouTube, avec réservations suivies, liens partageables et tableau de bord administrateur.

Une précision : la phrase « Chariow à 15 % de commission » n'a pas pu être vérifiée. À confirmer avant de s'en servir comme argument.

---

## 2. Expérience utilisateur & design visuel

**Reprise à l'identique du plan Google Studio** : portail Bento asymétrique, 4 univers, tiroir Panier & Suivi, espace Admin par onglets. Palette 60-30-10 (`#F7F7F5`, `#FFFFFF`, `#E4E4E7`, `#0F172A`, `#52525B`, accent `#1D4ED8` / survol `#1E40AF`). Typographies Bricolage Grotesque, Plus Jakarta Sans et JetBrains Mono (prix en `tabular-nums`). Barre supérieure sur 3 zones, transitions ≤ 200 ms.

Seuls ajouts, dessinés dans le même style :

- **Étoiles** : étoiles pleines en encre `#0F172A`, vides en `#E4E4E7`, note en JetBrains Mono (« 4,7 · 38 avis »). Aucune couleur nouvelle.
- **Onglet Admin « Avis & statistiques »**, entre « Réservations & paiements » et « Paramètres boutique ».
- **Filtre « Note des clients »** dans la boutique, et tri « Mieux notés ».

---

## 3. Architecture technique (corrigée)

```text
Navigateur (React + Vite, design Bento Lab)
   │  pages /boutique/:slug, /apps/:slug, /pdf/:slug, /videos/:slug
   ▼
Rendu des aperçus (fonction serveur Vercel/Netlify)
   │  injecte titre, image, prix dans <meta og:*> pour WhatsApp / Facebook / TikTok
   ▼
Supabase
   ├─ PostgreSQL (tables §3.1, règles d'accès RLS)
   ├─ Auth Google (rôle admin vérifié côté serveur)
   ├─ Stockage : bucket public « images » · bucket privé « pdf »
   └─ Fonctions : créer réservation, suivre, valider paiement, lien PDF signé, noter
```

Si le projet reste sur Google AI Studio, Cloud SQL + Firebase fonctionnent aussi : toutes les corrections ci-dessous s'appliquent de la même façon. Seul le coût mensuel change.

### 3.1 Modèle de données

Tables du plan Google Studio conservées, avec ces changements :

- **`catalog_items`** : retirer `external_url` pour les PDF (le fichier va dans `pdf_files`). Ajouter :
  - `pricing_model` : `one_time` | `monthly` | `yearly` | `quote` | `free_demo` (pour les logiciels) ;
  - `rating_avg`, `rating_count`, `rating_bayes` (mis à jour automatiquement, voir §5) ;
  - `og_image_url` (image d'aperçu pour le partage).
- **`pdf_files`** *(nouvelle)* : `item_id`, `storage_path` (bucket privé), `pages`, `toc` (JSONB, sommaire affiché).
- **`reservations`** : ajouter `source` (whatsapp, tiktok, facebook, direct…), `delivery_zone_id`, `delivery_fee_fcfa`, `hold_expires_at` (stock bloqué 48 h si non payé). Le téléphone est enregistré au format `+228XXXXXXXX` (8 chiffres après l'indicatif).
- **`payment_transactions`** : contrainte d'unicité sur `external_ref`, pour qu'une même référence SMS ne valide jamais deux commandes.
- **`download_grants`** *(nouvelle)* : `reservation_item_id`, `expires_at`, `downloads_left`.
- **`delivery_zones`** *(nouvelle)* : `name` (Lomé, Agoè, Intérieur…), `fee_fcfa`, `delay_label`.
- **`ratings`**, **`sourcing_candidates`**, **`candidate_votes`** : voir §5.

### 3.2 Sécurité

- Règles d'accès (RLS) : lecture publique des seules fiches publiées ; aucune lecture publique des réservations, des paiements ni des PDF.
- Suivi : code FL + téléphone, limité à 10 essais par heure et par adresse IP.
- Création de réservation et de note : limite par IP et par téléphone.
- Admin : connexion Google ; l'email du propriétaire est le seul admin au départ ; toutes les routes admin sont vérifiées côté serveur.
- Sauvegarde quotidienne de la base (export automatique), et sauvegarde des fichiers PDF.

---

## 4. Fonctionnalités ajoutées hors étoiles

1. **Zones et frais de livraison**, éditables dans les Paramètres boutique ; le total du panier les inclut.
2. **Réservation de stock** : une précommande non payée libère le stock après 48 h.
3. **Alerte admin à chaque nouvelle réservation** : email gratuit via Supabase, ou bot Telegram gratuit. Le lien WhatsApp pré-rempli reste pour le client.
4. **Prix des logiciels** selon `pricing_model` : « Sur devis », « 15 000 FCFA / an », « Démo gratuite »…
5. **Pages légales** : CGV, retours et garantie, confidentialité, mentions légales.
6. **Performances mobile** : images WebP redimensionnées, chargement différé, polices limitées aux graisses utilisées.
7. **Garde-fou de lancement** : le site refuse d'accepter des paiements tant que les numéros WhatsApp, Mixx et Flooz ne sont pas renseignés dans l'Admin.

---

## 5. Notes en étoiles & statistiques de commande (nouveau)

### 5.1 Côté visiteur

- Chaque fiche (produit, application, PDF) affiche la **note moyenne**, le **nombre d'avis** et la **répartition 5 → 1**.
- Le visiteur clique de 1 à 5 étoiles ; le commentaire est facultatif.
- **Une note par numéro de téléphone et par article.** Le numéro sert de clé, comme pour les réservations.
- **Badge « Achat vérifié »** si le visiteur donne aussi un code FL dont la commande contient cet article et est payée.
- Après la livraison, un **lien de notation** est proposé dans l'espace de suivi et dans le message WhatsApp de confirmation.
- Pour les articles pas encore en stock : bouton **« Je le veux »** (vote, un par numéro).

### 5.2 Tables

```text
ratings
  id, item_id → catalog_items, stars (1–5), comment, phone_hash,
  reservation_id (nullable → achat vérifié), is_verified,
  status : pending | published | hidden, created_at
  UNIQUE (item_id, phone_hash)

sourcing_candidates
  id, title, image_url, supplier_url (admin seulement), target_price_fcfa,
  status : open | ordered | dropped, created_at

candidate_votes
  id, candidate_id → sourcing_candidates, phone_hash, created_at
  UNIQUE (candidate_id, phone_hash)
```

Le téléphone est stocké **haché** (`phone_hash`), jamais en clair dans ces tables.

### 5.3 Calcul et anti-abus

- **Moyenne bayésienne** pour le classement, afin qu'un article noté 5/5 par une seule personne ne passe pas devant un 4,7 sur 38 avis :
  `note_classement = (C × m + somme_des_étoiles) / (C + nombre_d_avis)`, avec `m` = moyenne de toute la boutique et `C` = 5.
- Une note vérifiée compte pour 1 ; une note non vérifiée compte pour 0,5 et passe par la modération.
- Les notes de 1 ou 2 étoiles avec commentaire sont mises en attente de modération (l'admin publie ou masque).

### 5.4 Côté Admin : onglet « Avis & statistiques »

- Indicateurs : note moyenne, notes reçues, part d'achats vérifiés, nombre d'articles sous 3,5.
- **Tableau « À recommander au prochain lot »** : produit, note, ventes sur 30 jours, stock restant, conseil.
  - *Recommander × 20* : note ≥ 4,5 et stock bas par rapport aux ventes ;
  - *Recommander × 10* : note ≥ 4,3 ;
  - *Surveiller* : note entre 3,5 et 4,3 ;
  - *Ne pas recommander* : note < 3,5.

  Les seuils sont réglables dans les Paramètres.
- **Classement « Je le veux »** sur les articles candidats, pour décider quoi commander sur Alibaba.
- **File de modération** des avis (Publier / Masquer).
- Export CSV des notes et des votes.

---

## 6. Étapes de réalisation

1. **Socle** : projet Supabase, tables, règles d'accès, connexion Google admin, stockage images et PDF.
2. **Catalogue** : 4 univers, fiches, adresses propres avec aperçus de partage.
3. **Panier & réservation** : tiroir, zones de livraison, paiements manuels, code FL, lien WhatsApp, alerte admin.
4. **Suivi & PDF** : suivi code + téléphone, liens de téléchargement temporaires.
5. **Admin** : gestion du catalogue, réservations et paiements, paramètres.
6. **Étoiles & statistiques** : notation, modération, onglet Avis & statistiques, votes « Je le veux ».
7. **Mise en ligne** : pages légales, tests sur téléphone (connexion 3G), contenus réels.
8. **Plus tard** : PayGate Global, FedaPay ou CinetPay, quand le RCCM et le NIF sont disponibles.

---

## 7. Points ouverts

- Rôle et public de **Fofil** et **Nessus**.
- Adresse définitive de Scholagest : `scholagest.togo` ou `scholagest-togo.com`.
- Numéros WhatsApp, Mixx et Flooz à utiliser.
- Zones et frais de livraison réels.
- Lien « Admin » dans la barre du haut : le garder visible pour tous, comme dans le design, ou l'afficher seulement quand l'admin est connecté (même apparence, aucun changement de style).
- Choix final de l'hébergement : Supabase (gratuit au départ), ou rester sur Cloud SQL si l'abonnement Google est payé.

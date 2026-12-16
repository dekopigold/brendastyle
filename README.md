# BrendaSTYLE — Tissus & press-on nails

Site vitrine réalisé pour **BrendaSTYLE**, boutique de tissus wax, satin et press-on nails à Adidogomé (Lomé, Togo). TikTok : [@brendastyle02](https://www.tiktok.com/@brendastyle02).

**En ligne : [dekopigold.github.io/brendastyle](https://dekopigold.github.io/brendastyle/)**

## Ce que fait le site

- Présente la boutique, ses tissus et ses press-on nails
- Sélection de produits filtrable (tissus, press-on nails)
- Commande par WhatsApp : les articles choisis s'ajoutent à « Ma commande », puis un message prérempli part sur WhatsApp. Chaque article a aussi un bouton « Demander le prix »
- Prise de rendez-vous (section « Rendez-vous », juste sous le bandeau et les engagements) : nom, téléphone ou e-mail, service, date, heure et message. Le site n'a pas de serveur, donc la demande part sur WhatsApp, déjà rédigée, comme les commandes. Brenda confirme le créneau en réponse. Les services et les créneaux (9h à 18h, toutes les 30 min) sont à ajuster dans `index.html` selon ses horaires réels

## À compléter avec Brenda

Le catalogue (noms de produits) est un exemple, et les prix ne sont pas affichés. Quand elle les confirme, les ajouter dans les cartes `.prod-card` de `index.html`. Le numéro WhatsApp de Brenda (+228 93 15 03 89) est utilisé partout : un clic dessus, sur « Commander » ou sur « Demander le prix » ouvre WhatsApp.

## Technique

Site statique, un seul `index.html` (CSS et JS en ligne), responsive, hébergé sur GitHub Pages. Les images optimisées sont dans `images/web/` ; les originaux sont dans `images/`.
- Animations : `css/animations-pme.css` et `js/animations-pme.js` (sans bibliothèque, environ 4 Ko compressés), réglés sur la balise `<script>` en bas de `index.html`. Ajoutés : bouton magnétique, halo doré et carte inclinée (produits et univers), menu déroulant « Collection » (Tissus, Press-on nails ; sur téléphone les liens restent dans la barre), boutons qui s'enfoncent à l'appui, bouton retour en haut. Les effets liés à la souris ne tournent que sur ordinateur ; rien ne bouge si le téléphone demande moins d'animations. Le reste (curseur, menu collant, apparition, défilement doux, survol) existait déjà.

## Crédits photo

Portraits de Brenda (accueil et « Notre histoire ») : photos fournies par Brenda. Photos de press-on nails et de tissus rayés : fournies pour le site.

Autres photos [Unsplash](https://unsplash.com/) (licence Unsplash, usage commercial permis) :

- Tissus wax : [Albert Luphahla](https://unsplash.com/photos/93wNLY3fjFA)
- Press-on nails : [Reece van der Merwe](https://unsplash.com/photos/F_JclIZa4D8)
- Wax bleu : [Barney Goodman](https://unsplash.com/photos/jjWXuu3Ewhg)
- Wax rouge : [WyteShot](https://unsplash.com/photos/Q43GOm-D06k)
- Nail art : Kingsley Hemans ; vernis : Pure Julia

Photos du catalogue (« Sélection »), Unsplash également :

- Batik Traditionnel : [Europeana](https://unsplash.com/photos/8Fqam2cow5M) ; Coton Uni Couleurs : [Moonstarious Project](https://unsplash.com/photos/H7I8mOX3K8s)
- Satin Champagne : [Susan Wilkinson](https://unsplash.com/photos/xfvK_J3u3M4) ; Lin Naturel : [Maite Oñate](https://unsplash.com/photos/AXWyDjC_Y3U)
- Press-on Amande Nude : [Caroline Badran](https://unsplash.com/photos/OIEU0eopPT4) ; Rouge Glossy : [photo koala](https://unsplash.com/photos/EXVM7w4b_lo)
- Stiletto Noir : [de Aura](https://unsplash.com/photos/Y5P9SyEEQWM) ; Nail Art : [Ari Kurniawan](https://unsplash.com/photos/v9agFscJCIE) ; Set de Vernis : [Maria Lupan](https://unsplash.com/photos/sp6wzdYJ7QQ)
- Section « Pose d’ongles » : [Giorgio Trovato](https://unsplash.com/photos/gb6gtiTZKB8) et [Anna Keibalo](https://unsplash.com/photos/T52vfZzQZ6E)
- Fond du haut de l’accueil : [Kris Atomic](https://unsplash.com/photos/Xa8fX8bQCgs)
- « Nos univers » : tissus [Bernd Dittrich](https://unsplash.com/photos/mAktH366U_k), press-on [Jenn Causing](https://unsplash.com/photos/i_HQ8CFcyfE), vernis [H&CO](https://unsplash.com/photos/OpjlRo-31SI), satin [Nataliya Melnychuk](https://unsplash.com/photos/KnjhQGer2_Y)

## Réalisation

[Pierre Kossi DEGBOEVI](https://pierredegboevi.com/)

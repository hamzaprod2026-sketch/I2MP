# I2MP — Site vitrine bilingue

Site multipage responsive réalisé en HTML5, CSS3 et JavaScript Vanilla.

## Lancer le projet

Aucune installation ni compilation n'est nécessaire. Ouvrez `index.html` dans un navigateur, ou démarrez un serveur statique local depuis ce dossier :

```bash
python -m http.server 8000
```

Puis visitez http://localhost:8000.

## Structure

- `index.html` : accueil
- `about.html` : présentation de l'entreprise
- `services.html` : domaines d'intervention
- `projects.html` : galerie illustrative
- `contact.html` : coordonnées et formulaire
- `css/style.css` : styles, responsive et animations CSS
- `js/translations.js` : dictionnaire central FR / EN
- `js/main.js` : navigation, langue et formulaire
- `js/animations.js` : transitions, apparition au scroll et effets de profondeur
- `assets/icons/` : illustrations SVG techniques originales

## Langues

Le français est la langue par défaut. Le sélecteur FR / EN mémorise le choix dans `localStorage` et le conserve entre les pages.

## Formulaire

Le formulaire valide les champs dans le navigateur puis prépare un e-mail via le logiciel de messagerie de l'utilisateur. Il ne transmet pas les données à un serveur. L'adresse `h.alaoui@i2mp.ma` apparaît dans des annuaires professionnels publics ; vérifiez-la auprès de l'entreprise avant mise en production.

## Contenu et exactitude

Les activités sont rédigées à partir d'informations publiques d'annuaires professionnels. Les capacités précises, tolérances, certifications, clients, machines et délais ne sont pas revendiqués sans confirmation de l'entreprise. La galerie « Réalisations » est explicitement illustrative et ne présente pas les images comme des projets I2MP.

## Visuels

Les illustrations SVG du dossier `assets/icons/` sont incluses localement. Les photos d'ambiance des sections éditoriales utilisent des images Unsplash distantes ; une connexion Internet est nécessaire pour les charger. La typographie Google Fonts est également chargée en ligne.

## Références consultées

- Kerix — fiche I2MP : https://www.kerix.net/fr/annuaire-entreprise/i2mp
- Charika — fiche société : https://www.charika.ma/societe-industrie-des-moules-et-mecanique-de-precision-158956
- Uniform Srl — Mold Making : https://www.uniformsrl.it/en/services/mold-making/
- SAMMOLDS : https://sammolds.com/en

Avant publication, faire valider par I2MP les coordonnées, les descriptions de prestations et l'adresse e-mail.

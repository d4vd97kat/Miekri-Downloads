# Miekri

**Miekri corrige le français pendant que tu écris sur Windows. Eira affine la relecture directement sur ton PC.**

**[Installer la version stable 2.1 avec Eira](https://github.com/d4vd97kat/Miekri-Downloads/releases/latest/download/Installer-Miekri.exe)** ·
**[Découvrir la préversion 2.2](https://github.com/d4vd97kat/Miekri-Downloads/releases/tag/v2.2.0)** ·
[Nouveautés de la 2.1](https://github.com/d4vd97kat/Miekri-Downloads/releases/tag/v2.1.0) ·
[Une seule installation](#bien-démarrer)

## Miekri 2.2 : une nouvelle génération du correcteur

**La préversion 2.2 est disponible !** La migration depuis la 2.1, le retour arrière et le mécanisme d’installation propre ont été validés. Elle est réservée aux essais volontaires, sans mise à jour automatique des utilisateurs de la 2.1.

[ Télécharger l’installateur 2.2 en préversion](https://github.com/d4vd97kat/Miekri-Downloads/releases/download/v2.2.0/Installer-Miekri.exe) · [Notes de version et limites connues](https://github.com/d4vd97kat/Miekri-Downloads/releases/tag/v2.2.0)

### Plus fluide, plus réactif

- **Interface Rust + Slint** : fenêtre redimensionnable aux angles arrondis, accueil animé avec Éclipse et étoiles, boutons sans contours, navigation Protection / Réglages / Plus.
- **Réglages ergonomiques** : interrupteurs, lancement avec Windows et options de démarrage. Certaines options avancées, dont les raccourcis et la protection par application, restent accessibles via l’interface de secours.
- **Coordinateur natif Rust** : synchronisation de Miekri et Eira, annulation des corrections devenues obsolètes, gestion des conflits, priorités et mise en veille.
- **Moteur hybride Rust + Python** : recherche lexicale plus rapide, classement des suggestions, gestion de la saisie et communication locale entre composants. Eira conserve Python pour l’analyse linguistique.

### Une correction française plus attentive au sens

- Accords de genre et de nombre, accords en chaîne, accords sujet-verbe et participes passés.
- Conjugaison, infinitifs, accents, apostrophes, ponctuation, majuscules et homophones en contexte.
- Meilleure prise en compte des phrases contenant plusieurs fautes et des ambiguïtés : une phrase déjà correcte ne doit pas être altérée.
- Dictionnaire des noms propres recentré sur les noms courants ; tu peux ajouter tes propres noms et expressions.
- Préférences personnelles, abréviations, corrections refusées et arbitrage entre les propositions de Miekri et Eira.
- Atelier d’écriture : suggestions, relecture locale et reformulation plus claire, plus courte ou plus professionnelle, à valider avant remplacement.

### Confidentialité et intégration Windows

- Le traitement des textes reste local, sans compte ni service de correction distant.
- Eira peut rester en veille pour limiter la mémoire utilisée et être réveillée à la demande.
- Une intégration Brave expérimentale vise à préserver le texte lorsque la vitesse de frappe change. L’extension locale, non incluse dans cette préversion, est limitée au champ de rédaction de ChatGPT. La correction automatique par simulation de frappe dans Brave est désactivée pour éviter de perturber la saisie.

**Disponibilité :** la version stable reste Miekri 2.1 ; la 2.2 est une préversion publique. Les captures ci-dessous représentent la 2.1. La mise à jour directe depuis Slint et l’intégration Brave restent à finaliser. Une correction parfaite de toutes les phrases n’est pas garantie.

## L’interface de Miekri 2.1

![Accueil de Miekri 2.1 : l’Éclipse, l’état de la correction et les icônes de navigation en couleur](assets/2.1/accueil.png)

Clique sur l’Éclipse pour mettre la correction en pause ou la reprendre. Le mode léger laisse Eira en veille jusqu’à ce que tu en aies besoin.

<details>
<summary>Voir Protection, Réglages et Plus</summary>

### Protection

Active ou suspends la correction et choisis les applications dans lesquelles Miekri ne doit pas intervenir.

![Onglet Protection de Miekri 2.1 : état global et choix des applications](assets/2.1/protection.png)

### Réglages

Retrouve les options de correction, le dictionnaire et les raccourcis dans les rubriques à gauche.

![Onglet Réglages de Miekri 2.1 : rubriques à gauche et options de correction](assets/2.1/reglages.png)

### Plus

Ouvre l’Atelier d’écriture pour corriger, reformuler ou ajuster le style de ton texte. Tu y retrouves aussi les statistiques et la présentation d’Eira.

![Onglet Plus de Miekri 2.1 : Atelier d’écriture, Statistiques et À propos d’Eira](assets/2.1/plus.png)

</details>

*Captures de l’application Windows sur un profil de démonstration.*

## Ce que Miekri fait pour toi

### Écris sans te couper dans ton élan

- **Corrige pendant la frappe** dans les applications compatibles : coquilles, accents, apostrophes, ponctuation et majuscules.
- **Tient compte de la phrase** pour choisir certains homophones, conjuguer les verbes et vérifier les accords. Eira peut relire le contexte quand une correction demande plus qu’un mot.
- **Adapte la correction à ta façon d’écrire** : protège tes noms et expressions dans le dictionnaire, crée tes abréviations et annule une correction au clavier.

| Tu écris… | Miekri peut corriger… |
| --- | --- |
| `Je fais plein de faute d'orthographe` | `Je fais plein de fautes d'orthographe` |
| `dvenir` | `devenir` |
| `Les enfants ramasse les feuille que j’ai jeté` | `Les enfants ramassent les feuilles que j’ai jetées` |

### Relis un texte avant de l’envoyer

- **Dans l’Atelier d’écriture**, colle ou écris ton texte, examine les suggestions et choisis celles que tu veux appliquer.
- **Reformule une sélection** pour la rendre plus claire, plus courte ou plus professionnelle. Miekri te montre la proposition avant de remplacer ton texte.

### Garde la main

- **Pause en un clic** depuis l’Éclipse et choix des applications dans **Protection**.
- **Mode léger** : Miekri continue de corriger pendant qu’Eira reste disponible à la demande.
- **Statistiques de session** : vois les corrections appliquées et les mots protégés.

Les exemples illustrent ce que Miekri sait faire ; un cas ambigu ou une phrase qui cumule plusieurs fautes peut rester partiellement corrigé.

## Bien démarrer

1. Télécharge **[Installer-Miekri.exe](https://github.com/d4vd97kat/Miekri-Downloads/releases/latest/download/Installer-Miekri.exe)**.
2. Ouvre ce fichier, puis clique sur **Installer Miekri et Eira**.
3. Une fois terminé, clique sur **Ouvrir Miekri**.

L’installateur récupère Miekri et le modèle Eira au même endroit. Tu n’as plus
à télécharger ni à extraire deux archives. Un raccourci peut être ajouté au
Bureau et au menu Démarrer. Aucun compte ni Python à installer.

Le premier téléchargement représente environ **5 Go** : prévois **6 Go libres**
et une connexion Internet. Tu peux arrêter puis relancer l’installateur pour
reprendre. Si Eira est déjà présente et conforme, son modèle est conservé.
Les fichiers sont vérifiés avant installation ; une ancienne version remplacée
est sauvegardée. Si Miekri fonctionne déjà, quitte-le depuis son icône près de
l’horloge avant de remplacer ses fichiers.

Miekri est prévu pour **Windows 64 bits**. Les règles de correction fonctionnent
sans le grand modèle ; l’installation recommandée prépare aussi Eira pour la
relecture. Ses besoins en mémoire et ses performances dépendent du PC.
Le modèle est Qwen3-8B, préentraîné ; son chargement peut prendre un moment.
L’accueil distingue la disponibilité d’Eira de celle du correcteur local.

Tes mots protégés, abréviations et réglages restent personnels. Fermer la fenêtre
peut laisser le correcteur actif près de l’horloge ; son menu permet de le quitter.

### Installation manuelle

Les [archives de la release](https://github.com/d4vd97kat/Miekri-Downloads/releases/tag/v2.1.0)
restent disponibles : [Miekri-windows-x64.zip](https://github.com/d4vd97kat/Miekri-Downloads/releases/download/v2.1.0/Miekri-windows-x64.zip) pour l’application et
Miekri-Eira-Installer-windows-x64.zip pour préparer le modèle séparément.
Un fichier de compatibilité reste disponible pour les anciennes mises à jour.
L’installateur unique ci-dessus est le parcours recommandé.

## Tes textes restent sur ton PC

Les corrections et la relecture s’effectuent localement. Tes messages ne sont
pas envoyés à un service de correction distant. Internet sert au téléchargement
du logiciel, du modèle et des mises à jour. Aucun de tes messages ne sert à
l’entraînement des modèles fournis.

## Mettre à jour une ancienne version

La recherche de mises à jour du logiciel utilise ce dépôt de téléchargements.
Ouvre **Réglages → Général → Mises à jour** pour rechercher une version plus récente.
L’installation demande ta confirmation. Les préférences restent dans un dossier séparé.

Si une très ancienne version ne peut pas se mettre à jour automatiquement :
quitte-la depuis son icône, extrais le nouveau ZIP, puis remplace seulement
**Plume.exe** et **_internal** dans ton installation. Conserve **models** si tu
possèdes déjà le pack Eira. Pour Eira, utilise ensuite l’installateur ci-dessus.

## Un souci ou une idée ?

[Signaler un problème](https://github.com/d4vd97kat/Miekri-Downloads/issues/new) :
indique la version, l’application et un exemple inventé avec le résultat attendu.
Aucun message personnel n’est nécessaire.

Pour soutenir le projet : [PayPal](https://paypal.me/davidbavol).

Ce dépôt public contient les téléchargements, les notes et les captures.
Le code de développement est conservé dans un dépôt privé.

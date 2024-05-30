# Bienvenue sur le wiki de comax-finder-web

## Objectif et fonctionnalités

comax-finder-web est une application web qui simplifie le processus de sélection de la boîte d'armature COMAX la plus adaptée à votre cas d'utilisation spécifique. En prenant en compte cinq paramètres, l'application filtre et sélectionne la boîte COMAX la plus appropriée à votre situation. Elle vous fournit également un fichier .dwg téléchargeable contenant la boîte COMAX choisie avec les dimensions correctes.

## Installation et configuration

L'application est conçue pour fonctionner telle quelle et ne nécessite pas de processus d'installation complexe. Pour la configurer, vous avez simplement besoin d'un endroit pour héberger les fichiers. Vous pouvez utiliser des plateformes comme Cloudflare Pages ou GitHub Pages pour l'hébergement.

Les détails des boîtes COMAX sont stockés dans un fichier JSON disponible dans le code source ou vous pouvez y accéder en utilisant l'URL CDN suivante : `https://cdn.rllnd.com/comax_data.json` si vous le souhaitez. Il est hébergé sur un stockage Cloudflare R2, donc ne vous inquiétez pas, je ne le fermerai pas.

## Utilisation

Pour utiliser comax-finder-web, suivez ces étapes :

1. Saisissez les paramètres requis dans le formulaire :
   - Hauteur du mur [cm]
   - Diamètre global de l'armature [mm]
   - Espacement global de l'armature [mm]
   - Épaisseur du premier mur à couler [mm]
   - Épaisseur du second mur à couler [mm]

2. L'application choisira alors la boîte COMAX la plus adaptée en fonction de vos entrées.

3. Une fenêtre contextuelle s'affichera, indiquant la boîte COMAX choisie par l'application.

4. Vous pouvez télécharger le fichier .dwg correspondant à la boîte COMAX sélectionnée et/ou voir pourquoi l'application a choisi cette boîte.

## Boîtes d'armature COMAX

Pour une documentation détaillée sur les boîtes d'armature COMAX, veuillez vous référer à la documentation Ancotech.

## Algorithme et logique de choix

L'application utilise une série de filtres pour déterminer la boîte COMAX la plus appropriée à votre cas d'utilisation :

1. **Filtre de diamètre d'armature** : Si vous saisissez un diamètre d'armature spécifique (par exemple, Ø12mm), l'application élimine automatiquement toutes les boîtes dont le diamètre est inférieur à la valeur spécifiée.

2. **Filtre d'espacement d'armature** : Si vous saisissez un espacement d'armature spécifique (par exemple, 150mm), l'application filtre les boîtes qui ne correspondent pas à l'espacement spécifié. Ceci est important pour une répartition correcte des forces.

3. **Filtres d'épaisseur de mur** : L'application prend en compte l'épaisseur des premier et second murs à couler. Elle trouve des boîtes dont la plage s'adapte à l'épaisseur saisie.

4. **Filtre de largeur de COMAX (p)** : Ce filtre garantit que la boîte COMAX sélectionnée s'adapte à l'épaisseur du premier mur, en évitant qu'elle ne dépasse du mur.

5. **Filtre de longueur de retour d'armature (b)** : Ce filtre garantit que la boucle d'armature dans le premier mur ne dépasse pas du mur et respecte l'espacement minimal d'armature entre le panneau coulé et l'armature.

## Documentation du code

_À ajouter_

## Exemples

_À ajouter_

## FAQ

### Comment puis-je être sûr qu'il a choisi la bonne boîte ?

Il suffit de cliquer sur le bouton à droite du bouton de téléchargement qui indique "Pourquoi ce choix ?" et vous recevrez une explication sur la sélection de l'application.

### Enregistrez-vous des données ?

Non, l'application n'enregistre aucune donnée utilisateur.

## Dépannage

_À ajouter_

## Licence

comax-finder-web est gratuit pour une utilisation personnelle et professionnelle. Cependant, il n'est pas autorisé d'utiliser l'application de manière commerciale.

## Contact

Si vous rencontrez des problèmes ou avez des questions, vous pouvez contacter le responsable du projet :

- Email : guillaume@rllnd.com
- Site web : contact.rllnd.com
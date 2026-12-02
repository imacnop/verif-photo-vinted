# Vérif Photo Vinted

Page web qui aide à vérifier, en cas de litige sur Vinted, si une photo vient d'un vrai appareil, a été retouchée ou a été générée par une IA.

👉 **Utiliser la page :** https://imacnop.github.io/verif-photo-vinted/

- Analyse les métadonnées (appareil, date, GPS, logiciel), les marquages IA officiels (IPTC, C2PA), les noms de générateurs et les paramètres Stable Diffusion / ComfyUI.
- Repère les captures d'écran et donne des conseils quand le fichier ne suffit pas.
- Rapport imprimable en PDF avec l'empreinte SHA-256 du fichier.
- **Tout se passe dans le navigateur : aucune photo n'est envoyée sur Internet.**

Limite : une absence de métadonnées ne prouve rien, et les métadonnées peuvent être falsifiées. Un marquage IA trouvé est en revanche une preuve solide.

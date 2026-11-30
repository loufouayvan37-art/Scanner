QR Code Reader — version simple

CONTENU
- index.html : application complète (interface, lecture QR, historique et export CSV).

UTILISATION
1. Décompressez le dossier.
2. Ouvrez index.html dans un navigateur récent pour tester l'interface.
3. Pour utiliser la caméra, servez le dossier depuis localhost ou un hébergement HTTPS.
   Exemple avec PHP installé, depuis le dossier du projet :
       php -S localhost:8000
   Puis ouvrez :
       http://localhost:8000
4. Autorisez l'accès à la caméra.
5. Scannez les QR codes. Les lectures sont enregistrées dans le stockage local du navigateur.
6. Cliquez sur « Exporter CSV » pour télécharger l'historique et l'ouvrir dans Excel.

À SAVOIR
- La bibliothèque de lecture QR est chargée depuis un CDN : une connexion Internet est nécessaire.
- L'historique est conservé dans le navigateur utilisé, pas sur un serveur. Il ne se synchronise pas entre appareils.
- Effacer les données du site dans le navigateur peut supprimer l'historique. Exportez-le régulièrement.
- Les lectures identiques ne sont ignorées que lorsqu'elles se répètent dans un intervalle de 2 secondes.

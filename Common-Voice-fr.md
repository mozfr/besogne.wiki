# Groupe de travail pour Common Voice en français

## Outils
* « Common Voice fr » sur Telegram pour la discussion/coordination : [s'inscrire au groupe](https://t.me/joinchat/A7h94Qxd82_oSJHABMnXRQ)
* Ce wiki pour les instructions, documentations…

## Processus pour Common Voice FR -- DeepSpeech FR

C'est un processus en deux grosses étapes

1. Construction d'un corpus de texte à faire lire, cf les contraintes ci-dessous
     * Identification des corpus
     * Construction d'un importer
     * Envoi à Common Voice (lien vers un pastebin) (pour le moment sur https://voice-sprint.mozilla.community/upload/)
     * Intégration, revue et validation des chaînes sur Crowdin
     * Import depuis Crowdin vers Github (automatisé).
2. Contribution vocale:
     * Différents genres,
     * Différents âges,
     * Différentes accents
3. Une fois collecté suffisamment de variété **et** de quantité (centaines d'heures d'audio), construction des ensembles pour l'apprentissage du modèle français.

**Étape en cours : 1**

On essaie de construire un premier ensemble de départ, ~10k phrases de sources variées, pour lancer une langue.
Soumission des textes via https://voice-sprint.mozilla.community/upload/, soit directement pour des petits volumes, soit indirectement (pastebin etc, dépôts git, ...) pour les grosses quantité. Ensuite, processus **manuel** de validation des envois pour vérifier un minimum de qualité.
Pour faire partie de cette équipe de validateurs, prenez langue sur https://discourse.mozilla.org/c/voice

## Construction du corpus de texte

### Contraintes
* Common Voice redistribue en [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr "Creative Commons — CC0 1.0 universel"), il faut des corpus de texte « compatibles »
* Texte représentatif (dialogues de film, débats, théâtre)
* Différents registres de langue nécessaires
* Normalisation des nombres (chiffres romains aussi) 
* **Voir `commonvoice-syceron` pour du code qui normalise proprement le texte**

### Sources de données en CC 0
* http://data.assemblee-nationale.fr/
    * Licence ≃ CC 0, avec attribution
    * Débats en XML
    * Parser qui commence à fonctionner : https://github.com/lissyx/commonvoice-syceron
    * ~1.4M phrases, 35M mots, 110k mots uniques
    * ~40k mots importés sur Crowdin (20180511)
* https://www.gutenberg.org/
    * Licence domaine public
    * HTML, ePUB, Kindle et texte brut (UTF-8)
    * Parser qui commence à fonctionner : https://github.com/lissyx/commonvoice-syceron
    * Premiers essais, 1000 livres extraits au hasard sur la langue française
    * ~2.2M phrases, 42M mot, 430k mots uniques
    * **BESOIN DE MODIFIER LE MODULE GUTENBERG PYTHON: https://github.com/c-w/gutenberg/issues/102**
* http://www.cuisine-libre.fr/
    * Licence domaine public
    * HTML, texte brut (UTF-8)
    * **A PARSER**
* http://libretheatre.fr/ 
    * Licence domaine public
    * HTML, texte brut (UTF-8)
    * **A PARSER**
* http://www.inlibroveritas.net/
    * [Licence Art Libre - LAL 1.3](http://artlibre.org/licence/lal)
    * PDF
    * **A PARSER**

### Liens à garder pour plus tard
* http://golem13.fr/5000-films-tombes-dans-le-domaine-public-a-telecharger-gratuitement/
* https://www.istockphoto.com/fr
* 3www.apar.tv/cinema/700-films-rares-et-gratuits-disponibles-ici-et-maintenant/

### Corpus sur Crowdin
* https://crowdin.com/project/common-voice-corpus/fr
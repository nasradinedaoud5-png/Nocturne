<img src="logo.png" alt="" width="96">

# Sonarel

*Sonarel s’appelait Nocturne. Si tu l’as déjà installée, la mise à jour garde ta bibliothèque, tes playlists et tes réglages.*

Un lecteur de musique pour Windows et Android qui lit les fichiers de ton appareil, pensé pour écouter le soir et rester concentré.

## Télécharger

### Windows

Sur la page [**dernière version**](https://github.com/nasradinedaoud5-png/Nocturne/releases/latest), prends l'un des deux fichiers :

- `Sonarel-Setup-<version>.exe` : installateur (raccourcis sur le bureau et dans le menu Démarrer)
- `Sonarel-<version>-portable.exe` : un seul fichier, sans installation

L'application n'est pas signée. Windows peut afficher « Windows a protégé votre ordinateur » : clique sur **Informations complémentaires**, puis **Exécuter quand même**.

### Android

Android 8 ou plus récent. Sur la page des [**versions Android**](https://github.com/nasradinedaoud5-png/Nocturne/releases?q=Android), prends le fichier `Sonarel-<version>.apk` de la plus récente, puis ouvre-le sur le téléphone.

L'application n'est pas sur le Play Store. Android peut afficher ces messages :

- « Installer des applications inconnues » : à autoriser une fois pour le navigateur ou le gestionnaire de fichiers utilisé.
- « Application non vérifiée » (Play Protect) : Google ne connaît pas encore ce développeur. Appuie sur **Installer quand même**.

Pour vérifier qu'un fichier vient bien de nous, l'empreinte SHA-256 du certificat de signature est `12557890e20ea59469f60cb2a85eaab915657502680623d4da3202f5ae0dba72`.

À partir de la 1.9.0, une mise à jour s'installe par-dessus l'ancienne version, sans rien perdre. Depuis une version plus ancienne, fais d'abord une sauvegarde dans les paramètres, puis désinstalle et réinstalle.

## Ce qu'elle fait

- Bibliothèque : titres, albums, artistes, playlists, favoris, historique, recherche
- File d'attente, lecture aléatoire et répétition
- Mini-lecteur toujours visible au-dessus des autres fenêtres (Windows)
- Sélection de plusieurs titres à la fois, et « Ajouter des morceaux » depuis une playlist
- Informations d'un titre (artiste, album, pochette…) modifiables, aussi dans le fichier d'origine
- Paroles synchronisées (fichiers .lrc, paroles du fichier audio, saisie, ou recherche en ligne au choix)
- Aura : des points, des rangs et des badges en écoutant, avec tes statistiques, le tout sur ton appareil
- Mise à jour en un clic (Windows, version installée)
- Égaliseur 5 bandes, élargisseur stéréo, ambiances sonores, minuteur de sommeil
- Vue Immersion en plein écran
- Sauvegarde et restauration de la bibliothèque
- Repérage des doublons et des fichiers manquants
- Six thèmes, fonds personnalisables et tri par popularité
- Interface en français ou en anglais

## Vie privée

Ta musique et ta bibliothèque restent sur ton appareil. Aucun compte à créer, aucune publicité.

**Sur Windows et Android**, ces recherches sont désactivées tant que tu ne les actives pas dans les paramètres :

- informations et pochettes : le titre et l'artiste sont envoyés à iTunes et MusicBrainz ; les pochettes viennent aussi de Cover Art Archive ;
- paroles : le titre et l'artiste sont envoyés à lrclib.net.

**L'annonce des nouvelles versions** interroge GitHub. Elle est activée au départ, et tu peux la couper dans les paramètres. Rien ne se télécharge sans ton accord.

### Le compteur anonyme

Pour savoir combien de personnes utilisent l'application, Sonarel appelle une adresse du service [GoatCounter](https://www.goatcounter.com) (`sonarel.goatcounter.com`), au plus une fois par jour.

- **Ce qui est envoyé** : le nom de l'application et son numéro de version, par exemple `/android/1.13.2` ou `/pc/1.10.0`.
- **Ce que le compteur n'envoie jamais** : tes titres, tes fichiers, tes playlists, ton prénom, ni aucun identifiant de ton appareil.
- Comme pour toute requête Internet, GoatCounter voit l'adresse IP de la connexion.
- Ce compteur ne peut pas être désactivé. Sur Windows, il existe depuis la version 1.10.0.

### Tes fichiers de musique (Windows)

Quand tu modifies les informations d'un titre, Sonarel peut aussi les écrire dans le fichier d'origine. C'est activé au départ et se coupe dans la fenêtre du titre. Une copie de sécurité est gardée avant la première modification, avec un bouton pour remettre le fichier comme avant. Tout se passe sur ton ordinateur.

## Licence

Tous droits réservés : voir [LICENSE](LICENSE). Composants tiers de la version Windows : [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Composants tiers de la version Android : Jetpack Compose et Media3 (Apache 2.0), Haze (Apache 2.0), [TagLib](https://taglib.org) (LGPL 2.1 / MPL 1.1) par la bibliothèque [taglib de Kyant0](https://github.com/Kyant0/taglib) (Apache 2.0), police Outfit (SIL OFL 1.1), icônes Lucide (ISC).

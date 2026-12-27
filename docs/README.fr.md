# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Suréchantillonnage HIFI, lissage 4× et 28 modèles d’amplis à lampes. Passez de A à B pendant la lecture.**

Windows 10 / 11 x64 · [Installation Windows](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [ZIP portable](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Versions](https://github.com/20xin/20xin/releases/latest) · [Site officiel](https://www.20xin.com/fr/)

[Intel macOS 13.4+ · Version d’essai Mac sans notarisation Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/fr/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

L’app porte une signature ad hoc et n’a pas été notariée par Apple. macOS peut bloquer la première ouverture. Comparez le SHA-256 à celui de notre site. En cas de blocage, conservez le message et arrêtez-vous. Gardez les protections du système activées.

## 1.2.3 · Un même passage, deux écoutes

### Suréchantillonnage HIFI · SoXR

Dans le routage, choisissez HIFI et lisez un morceau local à 1,0×. Désactivez filtres, harmoniques et compensation de gain pour commencer. Comparez à volume égal. Si les fréquences d’origine et de sortie coïncident, le lecteur évite le rééchantillonnage. Windows propose une sortie partagée ou exclusive. Le Mac utilise Core Audio en mode partagé. Le suréchantillonnage va jusqu’à 384 kHz sur les appareils compatibles. Il ne recrée pas les détails absents de l’enregistrement.

Choix automatique du couple fréquence et résolution jusqu’à 384 kHz. À vitesse normale et fréquences égales, la conversion est évitée. Suréchantillonnage précis par SoXR. Choisit une fréquence élevée en privilégiant 24 bits ou plus et active le lissage. Le volume, la sourdine et l’appareil par défaut sont préservés.

![Suréchantillonnage HIFI](images/hifi-fr.webp)

### Échantillonnage lissé   4×

Trois points sont calculés entre les échantillons. Le signal est reconstruit à densité quadruple, puis filtré et envoyé à la fréquence choisie.

![Échantillonnage lissé](images/interpolate-fr.webp)

### Simulation de lampes · Amplis classiques

79 références de lampes pour le préampli, le pilote, la puissance et le redresseur. Désactivez chaque étage ou coupez les lampes pour retrouver le son d’origine.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

28 amplis avec leur propre réponse. Le relief sonore est actif par défaut, réglable en lecture et mémorisé par sortie. Niveau à 100 % et protection des crêtes réelles conservés. Le relief sonore accentue les différences de timbre. Les modèles approchent les appareils à partir de mesures, de spécifications et d’estimations.

![Amplis classiques](images/ampmodels-fr.webp)

[Simulation de lampes](images/tube-fr.webp) · [Réglez votre couleur sonore](images/hifi-fr.webp)

### Comparaison A/B

En HIFI aussi, A et B mémorisent entrées, sorties, micros, volume et qualité. Copier duplique le groupe actif. Après un changement de format ou d’appareil, la lecture reprend au même point. La sourdine reste globale.

Réglez A et copiez vers B. À volume égal, changez seulement le filtre ou l’ampli. Un changement de format ou d’appareil marque une brève pause avant de reprendre au même endroit.

![A/B](images/ab123-fr.webp)

### macOS · Intel · Version d’essai Mac sans notarisation Apple

[Intel macOS 13.4+ · Version d’essai Mac sans notarisation Apple](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

L’app porte une signature ad hoc et n’a pas été notariée par Apple. macOS peut bloquer la première ouverture. Comparez le SHA-256 à celui de notre site. En cas de blocage, conservez le message et arrêtez-vous. Gardez les protections du système activées.

Décompressez le ZIP et faites glisser 20xinaudio.app en entier dans Applications. Baissez le volume, ajoutez un morceau local, choisissez la sortie et les canaux gauche et droit dans le routage, puis lancez la lecture.

Le chant et les commandes vocales nécessitent l’accès au micro. La sortie Core Audio est partagée. Pour diffuser, captez le son de l’app ou utilisez un périphérique de bouclage existant. Le pilote de câble virtuel Windows ne s’installe pas sur Mac. Les réglages restent sur ce Mac. Téléchargez les mises à jour adaptées à votre puce sur notre site.

![macOS · Core Audio](images/mac123-fr.webp)

### Voix · Suivre le chant

Chaque micro suit la voix originale ou se corrige selon la gamme. Timbre et effets séparés pour les deux micros. Le suivi verrouille la correction et rend la valeur manuelle à l’arrêt. Glissement naturel ou effet rapide. « Plus » ouvre la tranche du micro choisi. Suivez le chant ou coupez les effets par micro. Accès direct au retrait de la voix, à la réverbération et à l’écho.

### Windows · Diffusez avec le câble 20xin

L’installation et les mises à jour Windows comprennent un pilote audio signé par Microsoft. Connectez 20xin output dans l’envoi audio et choisissez 20xin input comme micro de diffusion. Gardez la sortie par défaut et ne renvoyez pas ce retour dans l’entrée musique. Arrêtez la lecture avant de changer d’appareil. Mettez un casque, coupez le double retour et lancez le contrôle du larsen.

Si Windows demande une autorisation, consultez le message du pilote. Une version portable est aussi proposée.

<details>
<summary><strong>1.2.3 · HIFI / Correctifs / Lecture et routage</strong></summary>

### HIFI

- **Comparaison A/B**　En HIFI aussi, A et B mémorisent entrées, sorties, micros, volume et qualité. Copier duplique le groupe actif. Après un changement de format ou d’appareil, la lecture reprend au même point. La sourdine reste globale.
- **Mode HIFI**　HIFI contourne mixage, séparation et micros. Baissez l’ampli avant de comparer à 1,0× à volume égal.
- **HIFI · Taux et résolution**　Choix automatique du couple fréquence et résolution jusqu’à 384 kHz. À vitesse normale et fréquences égales, la conversion est évitée. Suréchantillonnage précis par SoXR.
- **Optimiser**　Choisit une fréquence élevée en privilégiant 24 bits ou plus et active le lissage. Le volume, la sourdine et l’appareil par défaut sont préservés.
- **HIFI · Lissage 4×**　Trois points intermédiaires par intervalle reconstituent l’onde à densité quadruple. Après filtrage, la sortie reprend la fréquence choisie.
- **Format de sortie**　4× est la densité interne. Pour une sortie à 48 kHz, le calcul se fait à 192 kHz. La résolution détermine la quantification sans recréer les détails perdus.
- **Appareil et format**　La sortie partagée suit le mixeur système. Le mode exclusif automatique privilégie la source. En manuel, choisissez une fréquence et une résolution prises en charge.

### Filtres et harmoniques

- **HIFI · Écoute en direct**　Modifiez les filtres, H2 et H3 pendant la lecture. En HIFI locale à source unique, le décodeur effectue les calculs et lisse les changements sans rouvrir l’appareil.
- **Filtre numérique**　Huit filtres dont phase linéaire, phase minimale et passe-haut à 18 Hz. L’aide compare les courbes et affiche la coupure.
- **Référence du filtre**　Source conserve la coupure après suréchantillonnage. Sortie suit la fréquence de l’appareil. Le passe-haut à 18 Hz reste fixe. Sans filtre, les deux sont sans effet.
- **H2 / H3**　H2 et H3 gagnent −35, −30 et −25 dBc. Plus près de 0, l’effet augmente. Référence sur un son pur pleine échelle. Les harmoniques dépendent du niveau.
- **Harmoniques**　28 amplis avec leur propre réponse. Le relief sonore est actif par défaut, réglable en lecture et mémorisé par sortie. Niveau à 100 % et protection des crêtes réelles conservés.
- **Dithering auto**　Pour réduire à 16 ou 24 bits entiers, un léger bruit triangulaire disperse la distorsion de quantification. Les valeurs exactes, le silence et la résolution accrue restent sans bruit ajouté.
- **Réserve de niveau**　Réduisez les deux canaux pour laisser de la marge aux crêtes des filtres et des harmoniques. Essayez −1 dB.

### Correctifs

- **Muet**　Correction de la sourdine persistante après une déconnexion. Seul un clic active la sourdine générale. F12 et la protection contre le larsen arrêtent la lecture sans la modifier.
- **Sortie d’écoute**　En lecture locale à sortie unique, une seule tentative reprend au même endroit sur le même appareil. En cas d’échec ou de changement d’appareil, la lecture s’arrête.
- **Répéter le titre**　La répétition continue avec le panneau qualité ouvert. En HIFI à vitesse normale sur une seule sortie, le flux est conservé. L’arrêt actualise aussitôt l’état.
- **Tampon de lecture**　Correction d’attentes à 384 kHz avec de grands tampons. Retour au partage sans format forcé incompatible. En cas de refus, essai du format précédent.
- **Filtres et harmoniques**　Marge de crête adaptée aux harmoniques. Appliquez fréquence et résolution ensemble pour éviter les arrêts répétés.
- **Préréglages**　Les anciens formats ne sont plus lus comme des entiers. A/B et réglages sont conservés. La commande vocale distingue mieux mix global et piste.
- **Avis**　En cas d’échec, l’étape et le code sont affichés. Le brouillon reste local. Un nouvel envoi sans modification conserve le même identifiant pour éviter les doublons.

### Stéréo et pistes IA

- **Stéréo**　Profils par appareil, sélection exclusive, protection des crêtes et harmoniques en option. Dynamique améliorée en stéréo, en séparation IA et à vitesse normale.
- **Séparation IA**　Mixage flottant à 48 kHz, protection des crêtes et ordre fixe. La transcription distingue voix et instruments, regroupe le vibrato et préserve les silences.
- **Mixeur**　Analyse séparée de la voix principale, des harmonies et des instruments. Silences des solos conservés, portée simple pour la guitare, double possible au clavier et durées indépendantes dans les accords.
- **Instrument principal**　Les fragments de vibrato sont regroupés. La partition complète est ensuite affinée par partie. Moins de fausses notes rapides, silences conservés en automatique et pour l’instrument soliste.
- **Anti-écrêtage**　La protection des crêtes vraies estime les pics entre échantillons et réduit les deux canaux avant saturation. Elle concerne aussi l’export.

### Voix

- **Justesse**　Chaque micro suit la voix originale ou se corrige selon la gamme. Timbre et effets séparés pour les deux micros.
- **Suivre le chant**　Le suivi verrouille la correction et rend la valeur manuelle à l’arrêt. Glissement naturel ou effet rapide. « Plus » ouvre la tranche du micro choisi.
- **Sans effets**　Suivez le chant ou coupez les effets par micro. Accès direct au retrait de la voix, à la réverbération et à l’écho.
- **Envoi direct**　Installation et mises à jour incluent un pilote signé par Microsoft. 20xin output et 20xin input apparaissent à l’activation du câble.
- **20xin input**　Appliquez et lancez la lecture. Sélectionnez 20xin input comme micro de diffusion et désactivez la double écoute.
- **Test anti-larsen**　L’envoi direct associe les retours et bloque les erreurs de connexion. Contrôle du larsen, routage et thèmes simplifiés.

### Lecture et routage

- **Ajouter un dossier**　Ajouter ou déposer un dossier inclut tous les sous-dossiers. Les chemins distinguent les titres identiques. F5 complète la liste sans changer son ordre.
- **Routage**　Entrée musique et sortie d’écoute par défaut du système. Routes multiples, détection des doublons et boucles et guide de branchement au premier lancement.
- **Qualité audio**　Le dither automatique est désactivé par défaut. Appliquez fréquence et résolution ensemble pour reprendre après une brève pause. Les graphiques sont accessibles depuis le moniteur et sa sortie.
- **Liste des chansons**　Recherche, saut par initiale, forme d’onde, menu de vitesse et thème du Nouvel An lunaire. L’outil de mise à jour reprend et vérifie les gros fichiers par blocs.
- **Réglage vocal**　Modèle vocal intégré, solos améliorés et ordre des pistes stabilisé. Courbe de hauteur en direct. Chargement des anciens préréglages et choix des canaux par la voix corrigés.
- **UI**　Sombre classique · Encre de lune · Nouvel An lunaire · Abricot · Lueur polaire · Obsidienne et or
- **www.20xin.com**　Options de diagnostic et de statistiques revues. Seuls les termes que vous choisissez de partager sont transmis. Site officiel www.20xin.com.

</details>

## Transcription par partie

Le chant principal, les harmonies et les instruments sont analysés séparément. Les fragments du vibrato sont regroupés, les silences des solos préservés et les portées adaptées à l’instrument. Vérifiez les passages rapides ou superposés à l’oreille.

**EQ dynamique à 24 bandes · 5 retards indépendants · 29 voies de mixage · 80 préréglages d’effets**

### Répétez les mesures à travailler

Appuyez sur A au début du passage et sur B à la fin. Le lecteur répète aussitôt la sélection, visible sur la forme d’onde et la partition.

Sur la partition, faites glisser la souris ou choisissez « Définir la boucle » et cliquez sur le premier et le dernier temps. Les deux sont inclus.

Le lecteur et la partition partagent A et B. La boucle est conservée si vous changez la notation, la vitesse ou le sens. L’arrêt de la boucle conserve les points. Choisissez « Effacer » ou changez de morceau pour les supprimer.

La musique démarre en premier. L’ordinateur analyse le rythme, les accords et la mélodie en arrière-plan. À gauche, choisissez la notation chiffrée ou la portée. À droite, parcourez les morceaux.

**60%–200%** · Cliquez sur la partition pour l’agrandir. Zoomez avec la molette ou +/−. Cliquez sur un temps pour y aller et appuyez sur Échap pour revenir.

Ctrl+F recherche un titre, fichier ou des initiales pinyin. Faites défiler la liste. En bas, choisissez de 0,3× à 3,0× et naviguez sur la forme d’onde.

- Modèle vocal facultatif en pleine page. Hauteur et correction visibles pendant le chant. Ordre fixe des pistes, recherche et déplacement sur la forme d’onde.
- Chaque temps a sa case. Un accord tenu quatre temps apparaît quatre fois. Le rouge marque le temps en cours et le trait suit sa progression. Le vert indique le prochain changement. Le décompte en secondes suit la vitesse et le sens de lecture.
- Le lecteur estime localement le tempo (BPM), la mesure, la tonalité et les accords. Cliquez sur la mesure avant la tonalité pour regrouper les temps ou définir le début de la mesure. La correction vaut pour ce morceau pendant la session. Un tempo libre ou un arrangement complexe peut affecter la précision. Les silences et les temps incertains restent vides.
- **Mises à jour.** À chaque démarrage, l’application recherche les mises à jour et signale toute nouvelle version. Vous choisissez quand l’installer. Au premier lancement après la mise à jour, les nouveautés s’affichent dans la langue choisie parmi les 11 proposées. Retrouvez-les sous **Mise à jour → Nouveautés**. Les notes de version s’adaptent au texte avec moins d’espace entre les paragraphes.

![Mélodie en notation chiffrée, accords et forme d’onde dans le lecteur](images/player-fr.png)

![Pleine page](images/score-fr.png)

En pleine page, choisissez Prise solo pour un instrument ou une ligne mélodique et des parties pour les ensembles. Le modèle vocal avancé est inclus. Les morceaux restent sur votre ordinateur. La mélodie dans les ensembles denses, les silences et les glissés rapides peuvent être erronés. Comparez la partition à l’enregistrement pendant vos exercices.

## Réglage du casque et des enceintes

| À l’écoute | Réglages disponibles |
| --- | --- |
| **Grave trop léger** | Renforcez le bas du spectre avec un filtre en plateau. Utilisez l’EQ paramétrique pour équilibrer la grosse caisse et la basse. |
| **Basses qui traînent** | Atténuez la fréquence de résonance. L’EQ dynamique ou la compression des graves limite les crêtes les plus fortes. |
| **Voix voilée** | Dégagez les bas médiums et réglez la présence. Après séparation, vous pouvez traiter le chant principal seul. |
| **Sifflantes ou cymbales agressives** | Utilisez un dé-esseur sur la voix et un EQ dynamique sur les aigus. Réglez le seuil et l’atté&shy;nuation maximale pour préserver les détails à faible niveau. |
| **Centre creux au casque** | Ajustez le mélange croisé des canaux, la largeur stéréo et la taille de l’image sonore. |
| **Image décalée sur enceintes** | Réglez le retard gauche et droit au point d’écoute. Alignez séparément les graves, médiums et aigus, puis recentrez les basses. |

Enregistrez une scène par équipement. Copiez A vers B et comparez le même passage à volume perçu similaire. Le traitement agit sur le signal lu. Le résultat dépend des transducteurs, du port du casque, du placement des enceintes et de l’acoustique.

## Mixage professionnel et mastering

**29 chaînes de traitement indépendantes** pour 24 voies musicales, 2 micros, le bus d’accompagnement, le bus voix et le master. La séparation estime jusqu’à 24 pistes à partir d’un fichier stéréo. Écoutez chaque piste en solo pour repérer la repisse, attribuez son rôle et verrouillez les voies à exclure du mixage automatique.

Suivez la hauteur, l’écart et la correction en chantant. Les pistes gardent leur ordre. Réglez un instrument, un canal ou l’image globale. Le fichier de révision restaure les réglages appliqués.

HTDemucs sépare voix, batterie, basse, guitare, piano et autres sons. YAMNet et les propriétés du signal affinent la séparation. Le mixeur offre 24 pistes au maximum. Les sons incertains restent dans Autres.

![Console](images/mixer-fr.png) · [Séparation IA](images/route-fr.png)

| Module | Fonctions et plages |
| --- | --- |
| **Console** | 321 réglages × 29 chaînes + 16 commandes globales = **9 325 valeurs par scène**. Fader de −48 à +12 dB, gain d’entrée ±18 dB. |
| **EQ dynamique** | **24 bandes par chaîne**. 24 Hz–20 kHz, Q 0,2–14, gain ±15 dB par pas de 0,1 dB, plage dynamique ±12 dB. |
| **Routage EQ** | Stéréo, centre, côtés, gauche ou droite. 8 sources de détection. Attaque 0,2–160 ms, relâchement 10–1 800 ms. |
| **Compression** | Ratio 1:1–20:1, attaque 0,1–250 ms, relâchement 8–2 400 ms. Sidechain, compression parallèle, porte de bruit et traitement des transi&shy;toires. |
| **Multibande** | 3 compres&shy;seurs indé&shy;pendants. Coupures 45–650 Hz et 900 Hz–14,5 kHz. Jusqu’à 12:1 par bande. |
| **Dé-esseur** | 2,5–14 kHz, atté&shy;nuation maximale de 18 dB. Écoute isolée de la bande de détection. |
| **Image stéréo** | Largeur 0–200 %, crossfeed 0–80 %, grave mono 0–450 Hz, rotation ±45°. |
| **Retards** | 5 retards pour graves, médiums, aigus, gauche et droite. **0–40 ms par pas de 0,05 ms** chacun. |
| **Réverb et écho** | Pré-délai 0–160 ms, réglage RT60 0,15–9 s, écho 10–1 500 ms. |
| **Deux micros** | 16 timbres vocaux. Correction indé&shy;pendante 0–100 %, trans&shy;position ±5 demi-tons, accord fin ±50 cents. La voix atténue une bande de fré&shy;quences de l’accompa&shy;gnement. |
| **Limiteur** | Plafond de −18 à 0 dB, relâchement 10–1 000 ms. |
| **Mix auto** | 26 styles et 80 préréglages d’effets. Le nouveau style remplace le mixage automatique précédent et conserve les réglages manuels. |
| **Entrées et sorties** | Choisissez les appareils par défaut ou jusqu’à quatre paires en entrée et quatre en sortie. Pour diffuser, ajoutez la sortie du câble virtuel et sélectionnez son entrée comme micro. Les doublons et boucles sont contrôlés. WASAPI · 32–384 kHz |
| **Export** | WAV PCM 24 bits, WAV flottant 32 bits, FLAC 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps ou Opus 192 kbps. Le fichier original est conservé. |

[Console](images/mixer-fr.png) · [EQ dynamique](images/dynamic-eq.png) · [Plan de réglage](images/plan.png) · [Micros](images/vocals-fr.png)

## Commandes vocales et texte hors ligne

Choisissez le micro de commande ou saisissez votre demande. Le plan indique la cible, les valeurs avant et après ainsi que le motif de chaque réglage. Annulation et comparaison A/B disponibles.

`plus de basses` · `élargis la scène sonore` · `rapproche la voix`

11 langues d’interface et 10 langues de reconnaissance vocale. Les deux écritures chinoises utilisent le mandarin. Les modèles fournis fonctionnent sur votre PC. [Exemples de commandes](VOICE.md)

<details>
<summary><strong>Installation et confidentialité</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 et Microsoft Visual C++ x64. L’installation reprend la langue de Windows ou utilise l’anglais si elle est indisponible.

Sous Windows 1.1.18, mettez à jour depuis l’app ou décompressez le ZIP hors du dossier d’installation. Quittez l’app, lancez updata/update.exe et sélectionnez le fichier 20xinaudio.exe installé. Pour les versions antérieures, utilisez le programme d’installation complet.

20xinaudio_setup_Windows_1.2.3.exe · [ZIP de mise à jour · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Sources et compilation](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

Le programme d’installation ne porte pas de signature Windows Authenticode. Vérifiez le SHA-256 dans [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). La vérification des mises à jour et le chargement des bandeaux utilisent Internet. Les statistiques et rapports d’erreurs sont facultatifs.

Partage des usages et incidents facultatif. Comptage des annonces désactivable dans Diagnostic. Accord séparé pour les IP. Chaque expression confirmée est conservée 90 jours sans son.

</details>

[Composants requis](https://learn.microsoft.com/fr-fr/cpp/windows/latest-supported-vc-redist) · [Confidentialité](PRIVACY.md) · [Licences](LICENSES.md) · [Signaler un problème](https://github.com/20xin/20xin/issues) · [Soutenir](https://www.20xin.com/fr/support/)

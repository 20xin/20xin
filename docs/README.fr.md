# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**Un meilleur son sur des casques et des enceintes abordables**

20xinaudio est un lecteur de musique gratuit pour Windows avec une console de mixage en temps réel. Il permet de maîtriser les basses qui résonnent, de clarifier les voix, d’adoucir les aigus et de recentrer l’image stéréo sur casque, enceintes de bureau ou chaîne hi-fi. Les ingénieurs du son peuvent aussi isoler et traiter les parties d’un mixage stéréo.

**EQ dynamique à 24 bandes · 5 retards indépendants · 29 voies de mixage · 80 préréglages d’effets**

Windows 10 / 11 x64 · [Installation Windows](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_setup_Windows_1.1.17.exe) · [ZIP portable](https://github.com/20xin/20xin/releases/download/v1.1.17/20xinaudio_1.1.17_Windows_x64.zip) · [Versions](https://github.com/20xin/20xin/releases/latest) · [Site officiel](https://www.2j8.com/fr/)

## 1.1.17 · Piano sur deux registres et lecture accélérée au démarrage

En plein écran, sélectionnez Piano à gauche de la notation chiffrée. Les deux lignes partagent la pulsation et les notes simultanées se superposent. La partition se complète après le démarrage à partir des parties séparées. La hauteur détermine le registre, sans identifier la main qui joue. Les arpèges rapides et les mixages denses peuvent entraîner des omissions.

La musique et les effets de bus démarrent en priorité. Séparation et transcription suivent en arrière-plan. En solo ou avec une piste coupée, le lecteur attend la séparation. Réglez un instrument ou un groupe par son nom, par exemple « Baisse toutes les cordes ». L’amplitude verticale est renforcée.

### Répétez les mesures à travailler

Appuyez sur A au début du passage et sur B à la fin. Le lecteur répète aussitôt la sélection, visible sur la forme d’onde et la partition.

Sur la partition, faites glisser la souris ou choisissez « Définir la boucle » et cliquez sur le premier et le dernier temps. Les deux sont inclus.

Le lecteur et la partition partagent A et B. La boucle est conservée si vous changez la notation, la vitesse ou le sens. L’arrêt de la boucle conserve les points. Choisissez « Effacer » ou changez de morceau pour les supprimer.

La musique démarre en premier. L’ordinateur analyse le rythme, les accords et la mélodie en arrière-plan. À gauche, choisissez la notation chiffrée ou la portée. À droite, parcourez les morceaux.

**60%–200%** · Cliquez sur la partition pour l’agrandir. Zoomez avec la molette ou +/−. Cliquez sur un temps pour y aller et appuyez sur Échap pour revenir.

Ralentissez un solo de guitare à 0,7× pour distinguer les notes, puis revenez progressivement à la vitesse d’origine. Le curseur va de **0,3× à 3,0×** par pas de **0,1×**, sans changer la hauteur des notes.

- **Lecture inversée et fondu d’entrée.** Passez de la lecture normale à la lecture inversée. Chaque fois que vous lancez ou reprenez la lecture, le volume monte progressivement jusqu’au niveau choisi en une seconde.
- Chaque temps a sa case. Un accord tenu quatre temps apparaît quatre fois. Le rouge marque le temps en cours et le trait suit sa progression. Le vert indique le prochain changement. Le décompte en secondes suit la vitesse et le sens de lecture.
- Le lecteur estime localement le tempo (BPM), la mesure, la tonalité et les accords. Cliquez sur la mesure avant la tonalité pour regrouper les temps ou définir le début de la mesure. La correction vaut pour ce morceau pendant la session. Un tempo libre ou un arrangement complexe peut affecter la précision. Les silences et les temps incertains restent vides.
- **Mises à jour.** À chaque démarrage, l’application recherche les mises à jour et signale toute nouvelle version. Vous choisissez quand l’installer. Au premier lancement après la mise à jour, les nouveautés s’affichent dans la langue choisie parmi les 11 proposées. Retrouvez-les sous **Mise à jour → Nouveautés**. Les notes de version s’adaptent au texte avec moins d’espace entre les paragraphes.

![Mélodie en notation chiffrée, accords et forme d’onde dans le lecteur](images/player-fr.png)

![Lisez les deux registres ensemble](images/score-fr.png)

Le modèle utilise les parties isolées et les attaques. Le chant est analysé sur huit positions par temps. Des erreurs restent possibles dans les mixages denses.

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

Essayez « Monte un peu les guitares », « Avance le violon » ou « Baisse toutes les cordes ». Les pistes verrouillées restent inchangées. Des filtres d’élévation distincts préservent les graves. La perception dépend du casque et de l’auditeur.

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
| **Entrées et sorties** | Lecteur, interface audio ou boucle de retour système. WASAPI partagé ou exclusif. Traitement en virgule flottante à 48 kHz, suréchan&shy;tillonnage jusqu’à 384 kHz / 32 bits sur matériel compatible. |
| **Export** | WAV PCM 24 bits, WAV flottant 32 bits, FLAC 24 bits, ALAC, MP3 320 kbps, AAC 256 kbps ou Opus 192 kbps. Le fichier original est conservé. |

[Console](images/mixer-fr.png) · [EQ dynamique](images/dynamic-eq.png) · [Plan de réglage](images/plan.png) · [Micros](images/vocals-fr.png)

## Commandes vocales et texte hors ligne

Choisissez le micro de commande ou saisissez votre demande. Le plan indique la cible, les valeurs avant et après ainsi que le motif de chaque réglage. Annulation et comparaison A/B disponibles.

`plus de basses` · `élargis la scène sonore` · `rapproche la voix`

11 langues d’interface et 10 langues de reconnaissance vocale. Les deux écritures chinoises utilisent le mandarin. Les modèles fournis fonctionnent sur votre PC. [Exemples de commandes](VOICE.md)

<details>
<summary><strong>Installation et confidentialité</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 et Microsoft Visual C++ x64. L’installation reprend la langue de Windows ou utilise l’anglais si elle est indisponible.

Depuis la version 1.1.10, 1.1.11, 1.1.12, 1.1.13, 1.1.14, 1.1.15 ou 1.1.16, choisissez **Mise à jour → Télécharger** et décidez quand installer la mise à jour une fois la vérification terminée. Avec la version 1.1.9 ou une version antérieure, fermez l’application et lancez le programme d’installation complet `20xinaudio_setup_Windows_1.1.17.exe`. Le fichier installé garde le nom `20xinaudio.exe`. Pour la version portable, décompressez le ZIP en entier.

Le programme d’installation ne porte pas de signature Windows Authenticode. Vérifiez le SHA-256 dans [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.1.17/SHA256SUMS.txt). La vérification des mises à jour et le chargement des bandeaux utilisent Internet. Les statistiques et rapports d’erreurs sont facultatifs.

</details>

[Composants requis](https://learn.microsoft.com/fr-fr/cpp/windows/latest-supported-vc-redist) · [Confidentialité](PRIVACY.md) · [Licences](LICENSES.md) · [Signaler un problème](https://github.com/20xin/20xin/issues) · [Soutenir](https://www.2j8.com/fr/support/)

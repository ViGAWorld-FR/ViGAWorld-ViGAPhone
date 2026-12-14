<h1 align="center">ViGAPhone Synth Lab: New Living Physical-Modeling Synthesizer, Instrument Piano Tuner, MIDI-MPE application and VST3 plugin, Sound and Timbre Spectral Analyzer and more...</h1>
<p align="center">
Built to Last. 100% Human-Engineered, Zero AI.
</p>

<p align="center">
  App for Android<img src="https://cdn.simpleicons.org/android/3DDC84" width="20" height="20" /> / Windows🪟 / Linux🐧
</p>

<table align="center">
  <tr>
    <td rowspan="2" align="center" valign="middle">
      <img src="images/ViGAPhone-logo_128.png" width="128" />
    </td>
    <th align="left">English TOC</th>
    <th align="left">Français TDM</th>
    <td rowspan="2" align="center" valign="middle">
      <img src="images/ViGAPhone-logo_128.png" width="128" />
    </td>
  </tr>
  <tr>
    <td align="left">
      • <a href="#short-presentation">Short presentation</a><br>
      • <a href="#user-manual">User manual</a><br>
      • <a href="#Licen-en">Licensing</a><br>
      • <a href="#Installation-en">App installation</a><br>
      • <a href="#UserRegist-en">User registration</a>
    </td>
    <td align="left">
      • <a href="#courte-présentation">Courte présentation</a><br>
      • <a href="#manuel-utilisateur">Manuel utilisateur</a><br>
      • <a href="#Licen-fr">Licence d'utilisation</a><br>
      • <a href="#Installation-fr">Installation de l'App</a><br>
      • <a href="#UserRegist-fr">Enregistrement de l'utilisateur</a>
    </td>
  </tr>
</table>

<p align="center">
  🎧 <b>Audio demonstration of PM synthesizer</b>, click to listen:<br>
  <a href="https://vigaworld-fr.github.io/ViGAWorld-ViGAPhone/main/audio/MichelPolnareff_LoveMe.mp3">9 instruments played by Rosegarden on a Bosendorfer Imperial, no samples!</a>
</p>

<p align="center">
  🎬 <b>Video demonstration of tuner tools on a  S10 phone</b>, click to view:<br>
  Activate sub-titles on the video to follow the detailed walkthrough.<br>
  <a href="https://www.youtube.com/watch?v=5hrEWaiWzu8" target="_blank">
    <img src="https://img.youtube.com/vi/5hrEWaiWzu8/maxresdefault.jpg" alt="Piano Tuner" width="600">
  </a>
</p>

<br clear="all" />

---



<p id="short-presentation"></p>

# EN ViGAWorld - ViGAPhone Synth Lab: because music is a world of sharing!
![ViGAPhone](images/ViGAPhone-logo_128.png)

**ViGAPhone Synth Lab** is an all-in-one acoustic workbench that brings together **two perspectives on one acoustic world centered around the musical instrument**.

### One Acoustic World, Two Perspectives

- **For Piano Technicians & Tuners:** A complete suite of professional diagnostic, spectrum analysis, and real-time inharmonicity measurement tools. Design custom temperaments, analyze voicing, and tune any piano hands-free with automatic note recognition and real-time target curve adaptation.
- **For Performing & Creative Musicians:** An expressive, living physical-modeling synthesizer (MIDI/MPE compatible) capable of emulating strings, percussion, and wind instruments—or letting you sculpt entirely new acoustic instruments from scratch.

---

## 🎹 Overview

If you are familiar with Pianoteq (Modartt), Ivory (Synthogy), or Kontakt (Native Instruments), you already have some insight into physical modeling or sampling-based synthesis.

ViGAPhone relies on **pure physical modeling** rather than static audio samples: sound is generated in real time by simulating the actual physics of strings, the soundboard, and resonators. However, ViGAPhone goes much further by opening the entire engine to the user—while initially built around the acoustic piano, it already includes everything needed to recreate other instrument families or invent entirely new ones.

By uniting spectral analysis, precision electronic tuning, timbre reproduction, and real-time physical-modeling synthesis in a single application, ViGAPhone naturally extends the technician's craft into the musician's expression—because every piano tuner loves to play the result of their work, and every musician gains from exploring the living physics of their instrument.

**Developed by a former software engineer and piano technician**, the entire architecture, acoustic engine, and UI design are 100% human-engineered (Zero AI design), crafted in pure C++ with no external libraries—ensuring complete mastery of the codebase, rock-solid stability, ultra-low latency, minimal power consumption, and long-term maintainability.

- ViGAPhone high precision any instrument and piano Electronic Tuning Device / accordeur électronique haute précision de piano et tout instrument

<a href="images/accorder-EN.png">
  <img src="images/accorder-EN.png" alt="ViGAPhone tuner">
</a>

- ViGAPhone piano's inharmonicity acquisition

<a href="images/inharmonicite.png">
  <img src="images/inharmonicite.png" alt="ViGAPhone inharmonicity acquisition" >
</a>

- ViGAPhone piano's temperament and octave-stretch editor / Création du tempérament et de l'étirement  des octaves

<a href="images/temperament.png">
  <img src="images/temperament.png" alt="ViGAPhone temperament" >
</a>

- ViGAPhone piano's beat progression / Progressions des accords

<a href="images/beat-progression.png">
  <img src="images/beat-progression.png" alt="ViGAPhone beat-progression" >
</a>

- ViGAPhone piano's timbre acquisition and modeling / Acquisition et modélisation du timbre du piano

<a href="images/captureTimbreAnalyse.png">
  <img src="images/captureTimbreAnalyse.png" alt="ViGAPhone timbre modeling" >
</a>


---

## 🎵 Features for Musicians

- Realistic, living, rich, deep, and expressive sound with touch-sensitive timbre, offering everything needed to enjoy performing or composing, whether in "standalone" mode via a MIDI keyboard or as a VST3 "plugin" within your music production workflow
- Emulate any existing instrument,  such as replicating a specific acoustic piano
- Create entirely new instruments with original sounds
- Fully customizable instrument and synthesis engine
- Share compact configuration files (just a few kilobytes) that encode the "DNA" of a concert piano
- Discover and preserve the best tuning methods for your real instrument, tailored to the style of music being played
- Request a professional tuner to apply a specific tuning with consistent results regardless of the tuner, ideal for concert halls or touring musicians

---

## 🛠️ Features for Piano Tuners, for pianos and instruments rebuilder

- Pedagogical tool for learning and validating piano tuning skills
- Train your ear to recognize harmonic partials and their ranks
- Practice tuning safely without risk to real instruments
- Analyze and replicate the characteristics of an acoustic piano, including inharmonicity
- Define the tuning method in a few lines using a simple grammar that establishes relationships between notes that is the temperament
- Tune the piano and any musical instrument either visually or by ear
- Propose and test multiple tunings in real-time before applying them to the actual instrument
- Use perfect unison with ViGAPhone’s output to tune real instruments quickly and precisely
- Perform spectral analysis to detect unwanted resonances or harmonization issues

---

## ⚙️ How It Works
ViGAPhone features a powerful spectral and temporal analysis engine that captures the unique timbre and envelope of an instrument. These characteristics are used to define the parameters of a physical modeling engine, which recreates the instrument’s sound using wave generators and real-time synthesis.

Because the physical behavior of entire instrument families is already modeled, ViGAPhone can analyze the individual sonic fingerprint of any real instrument. Musicians can then tweak or transform these parameters freely — to faithfully reproduce an existing instrument or craft entirely new ones with unmatched sonic depth.

The envelope control is based on the classic ADSR model (Attack, Decay, Sustain, Release), enhanced by a physical model that naturally shapes the sound curve according to each phase of the note’s life.

Even complex instruments like the piano are broken down into simple, intuitive parameters per note. Musicians can explore and adjust these settings with ease, thanks to a clear graphical interface and instant audio feedback — making sound design feel natural and effortless.

But sound alone isn’t enough. To fully integrate an instrument into a solo or orchestral context, its intonation and temperament must also be precisely controlled. ViGAPhone introduces a simple musical grammar that lets you define even the most complex temperaments in just a few words — giving you full control over how your instrument is tuned and how it blends with others.

ViGAPhone also features a tuning assistant module for real acoustic instruments. It accounts for each instrument’s inharmonicity, delivering high-precision tuning that achieves a perfect result faster than traditional ear-based tuning — especially in the extreme registers, where pitch perception is more challenging.

Creations made with ViGAPhone can be saved, archived, and shared, ensuring the preservation of real or imagined instruments and the musical works they inspire.

### Some key features:
- MIDI plug n play
- VST3 plugin
- High-resolution MIDI velocity is fully supported, offering greater precision and nuance in the musician’s performance. Note-off velocity is also handled, allowing for expressive control over associated sound effects and release dynamics
- A graphical interface for real-time sound analysis, timbre reproduction, and ultra-precise piano or any instrument tuning
- A keyboard-driven text interface: streamlined and highly efficient, ideal for professionals
- An extremely compact executable size—where design quality and code efficiency truly matter
- Runing on: Android10+, Windows10+, Linux Jack/ALSA.
- The audio engine is exceptionally powerful—arguably the most efficient in the world. It can run on computers that are 15 years old and handle tens of thousands of waves in real time without overloading the system. It performs pure additive synthesis using sine waves, or blends them with complex computed or sampled waveforms, offering infinite creative possibilities and an extreme sonic richness.

---
<p id="Licen-en"></p>

## 🔐 Licensing

ViGAPhone is distributed as a binary-only application. No source code is provided.

Use of the ViGAPhone software in a professional context requires obtaining an individual license from [https://vigaphone.vigaworld.com/userregist](https://vigaphone.vigaworld.com/userregist). Each license is linked to a registered user and his operating system. Redistribution, reverse engineering, or modification is strictly prohibited.

Read the full text of the license in the user manual; using the application constitutes full and complete acceptance of the terms of use.

---

## 📫 Contact

For licensing or support inquiries:

- Website: [https://vigaphone.vigaworld.com](https://vigaphone.vigaworld.com)
- Email: [contact notcopythis@vigaworld.com]


<p id="user-manual"></p>

## User manual

[read the user manual in English or other language via Google Translate](https://translate.google.com/translate?hl=en&sl=fr&tl=en&u=https://vigaworld-fr.github.io/ViGAWorld-ViGAPhone/main/MANUEL-UTILISATEUR-V2.html)

<p id="Installation-en"></p>

## 🛠️ App installation

### <img src="https://cdn.simpleicons.org/android/3DDC84" width="20" height="20" /> Android / ChromeOS

● **OS Requirements:** Any Android OS since version 10.  

From the Google Play Store install the App [**Piano Tuner ETD: ViGAPhone S L**](https://play.google.com/store/apps/details?id=com.vigaphone.app)

---

### 🪟 Windows

● **Hardware Requirements:** x64 platform, **AVX** support.  
● **OS Requirements:** Windows 10 or higher with a basic graphics card supporting **OpenGL**.  

● **Download and Installation:** Download the installer for the latest version and run it without administrator rights  [ViGAPhone-setup_amd64.exe](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/ViGAPhone-setup_amd64.exe).  
	For a previous version, go to the [GitHub Releases](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases) page.  

Upon launching, Windows may display a security warning indicating that the source is unknown. This message typically appears because the installer is not digitally signed, even though it was created using a standard and secure tool (Inno Setup).  

In case of installation failure:  
Check: " Windows Security > Virus & threat protection > Protection history " , for any blocked entry related to the installation file, select: " Allow on device " .  

---

### 🐧 Linux (Ubuntu Debian / ArchLinux / ChromeOS / etc.)

● **Hardware Requirements:** x64 platform amd/intel PCs, Chromebooks etc, **AVX** support.  
● **OS Requirements:** Any distribution compatible with **libc6 >= 2.36** (Debian12 minimum) **X11**, **OpenGL**, using **GNOME** or equivalent.  

● **Installation on Arch Linux and derivatives:**  
	● Install the package: `AUR/vigaphone-piano-tuner-midi-synth-bin` from your AUR packages manager.  

● **Installation on Ubuntu/DEBIAN/ChromeOS and derivatives:**  
	● Download the file package for the latest version [vigaphone-bin_amd64.deb](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/vigaphone-piano-tuner-midi-synth-bin_amd64.deb).  
	For a previous version, go to the [GitHub Releases](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases) page.  
	● Install it with your packages manager or with the apt command : ```sudo apt install ./vigaphone-piano-tuner-midi-synth-bin_amd64.deb```  

● **Installation on other distributions, without admin/root rights:**  
	● Download the file archive for the latest version [ViGAPhoneR_linux_amd64.tar.gz](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/ViGAPhoneR_linux_amd64.tar.gz).  
	For a previous version, go to the [GitHub Releases](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases) page.  
	● Extract the archive.  
	● Navigate to the `installOnLinuxUser` directory.  
	● Run the shell script: ```bash ./install.sh```  

---

<p id="UserRegist-en"></p>

## 🔐 User registration

User registration takes place on the application's website: https://vigaphone.vigaworld.com/userregist  
(The service is free to use while the registration procedure is being implemented.)

---

### 🌐 Language Selection

The application supports at least **English** and **French**, and can be translated into any language using the standard tool [Poedit](https://poedit.net/).  

● **Default Behavior:** The application uses the OS language. If the language is not supported, it defaults to English.  
● **Manual Configuration:** Users can change the language at any time while the application is running.

---

### For piano technicians:
## 🚀 Discover Piano Rebuilding Tool: Piano Scaling & Bass String Design Calculator
If you are interested in piano rebuilding, check out my other project:  
**[Piano-Scale-Design](https://github.com/ViGAWorld-FR/Piano-Scale-Design/blob/main/README.md)**


----------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------

<p id="vigaphone-fr"></p>
<p id="courte-présentation"></p>

# FR ViGAWorld - ViGAPhone Synth Lab : parce que la musique est un monde de partage !
![ViGAPhone](images/ViGAPhone-logo_128.png)

**ViGAPhone Synth Lab** est un atelier acoustique tout-en-un qui réunit **deux points de vue sur un même monde acoustique autour de l'instrument de musique**.

### Un seul monde acoustique, deux points de vue

- **Pour les techniciens et accordeurs de piano :** Une suite complète d'outils professionnels de diagnostic, d'analyse spectrale et de mesure d'inharmonicité en temps réel. Créez des tempéraments sur mesure, analysez l'harmonisation et accordez n'importe quel piano les mains libres grâce à la reconnaissance automatique des notes et à l'adaptation en temps réel de la courbe cible.
- **Pour les musiciens interprètes et créatifs :** Un synthétiseur par modélisation physique vivant et expressif (compatible MIDI/MPE), capable d'émuler des instruments à cordes, à percussion et à vent — ou de vous laisser sculpter de tout nouveaux instruments acoustiques de A à Z.

---

## 🎹 Présentation générale

Si vous connaissez Pianoteq (Modartt), Ivory (Synthogy) ou Kontakt (Native Instruments), vous avez déjà un aperçu de la modélisation physique ou de la synthèse par échantillonnage.

ViGAPhone repose sur la **modélisation physique pure** plutôt que sur des échantillons audio statiques : le son est calculé en temps réel en simulant la physique réelle des cordes, de la table d'harmonie et des résonateurs. Mais ViGAPhone va beaucoup plus loin en ouvrant l'intégralité du moteur à l'utilisateur : bien que né autour du piano acoustique, il intègre déjà tout le nécessaire pour recréer d'autres familles d'instruments ou en inventer de totalement inédits.

En réunissant dans une même application l'analyse spectrale, l'accordage électronique de précision, la reproduction de timbre et la synthèse par modélisation physique, ViGAPhone prolonge naturellement le geste du technicien vers celui du musicien — parce que chaque accordeur aime faire sonner et jouer le résultat de son travail, et que chaque musicien gagne à explorer la physique vivante de son instrument.

**Développé par un ancien ingénieur logiciel et technicien de piano**, l’ensemble de l’architecture, du moteur acoustique et de l’interface utilisateur est le fruit d’une conception 100% humaine (sans aucune intervention de l’IA). Le logiciel a été élaboré en pur C++, sans recours à des bibliothèques externes, garantissant ainsi une maîtrise totale du code source, une stabilité à toute épreuve, une latence extrêmement faible, une consommation d’énergie minimale et une maintenabilité à long terme.

- ViGAPhone : accordeur électronique haute précision de piano et tout instrument

<a href="images/accorder-EN.png">
  <img src="images/accorder-EN.png" alt="ViGAPhone tuner" >
</a>

- ViGAPhone : capture et analyse de l'inharmonicité d'un piano

<a href="images/inharmonicite.png">
  <img src="images/inharmonicite.png" alt="ViGAPhone inharmonicity acquisition" >
</a>

- Création du tempérament et de l'étirement  des octaves

<a href="images/temperament.png">
  <img src="images/temperament.png" alt="ViGAPhone temperament" >
</a>

- Progressions des accords

<a href="images/beat-progression.png">
  <img src="images/beat-progression.png" alt="ViGAPhone beat-progression" >
</a>

- ViGAPhone : acquisition et modélisation du timbre du piano

<a href="images/captureTimbreAnalyse.png">
  <img src="images/captureTimbreAnalyse.png" alt="ViGAPhone timbre modeling" >
</a>


- Voici les services qu'offre le ViGAPhone Synth Lab :
## 🎵 Pour les musiciens
- jouer avec un son réaliste, riche, profond, unique, un timbre sensible au toucher, tout ce qu'il faut pour prendre plaisir à jouer ou à composer en "standalone" à partir d'un clavier MIDI ou en "plugin" VST3 dans une chaîne de production musicale
- imiter n'importe quel instrument existant, comme de copier un piano acoustique particulier
- créer de nouveaux instruments avec des nouveaux sons
- avoir un instrument entièrement paramétrable
- échanger et partager les fichiers de paramétrages dont la taille fait quelques kilo-octets pour contenir l'équivalent de l'ADN d'un piano de concert par exemple
- trouver et conserver les meilleures façons d'accorder son instrument réel en fonction du style de musique jouée,
- demander à un accordeur professionnel de réaliser un accord particulier avec un résultat constant quel que soit l'accordeur, idéal pour les salles de concert ou les musiciens itinérants

## 🛠️ Pour les accordeurs professionnels ou occasionnels, pour les facteurs d'instruments musicaux
- un outil pédagogique pour apprendre à accorder un piano, contrôler le résultat, valider les capacités d'un apprenti
- former l'oreille à différencier les partiels et leurs rangs
- s'entraîner à l'accordage sans risque pour l'instrument réel
- définir la méthode d'accordage en quelques lignes grâce à une grammaire simple établissant les relations entre les notes, aussi appelée tempérament
- accorder le piano et tout instrument de musique visuellement ou à l'oreille
- reprendre les caractéristiques d'un piano acoustique, étudier ou chercher la meilleure façon d'accorder ce piano particulier avec son inharmonicité spécifique, proposer différents accordages instantanément et les tester en réel avec d'autres instruments avant de réaliser celui retenu par le musicien ; utiliser le résultat pour accorder rapidement et facilement l'instrument, simplement grâce à l'unisson parfait avec le son produit par le ViGAPhone
- étudier l'analyse spectrale et la répartition des partiels pour trouver les vibrations parasites ou les défauts d'harmonisation

## ⚙️ Principe de fonctionnement
L’application ViGAPhone intègre un module d’analyse spectrale du timbre et une analyse temporelle de l’enveloppe sonore, permettant de définir les paramètres du modèle physique qui reproduit le son de l’instrument via son moteur audio et ses générateurs d’ondes.

Grâce à une modélisation précise du fonctionnement acoustique d’un groupe d’instruments, ViGAPhone analyse les caractéristiques sonores de chaque instrument réel — timbre, dynamique, évolution — et les rend accessibles et modifiables par le musicien. On peut ainsi reproduire fidèlement un instrument existant ou en imaginer de nouveaux, avec une richesse sonore inédite.

Le contrôle de l’enveloppe sonore repose sur le modèle ADSR, qui décrit les quatre phases de vie d’une note (Attack, Decay, Sustain, Release), couplé à une modélisation physique qui calcule la courbe naturelle du son selon ces états.

Même les instruments complexes comme le piano sont décomposés en paramètres simples et intuitifs, note par note. Le musicien peut les explorer, les ajuster et les écouter en temps réel, grâce à une interface graphique claire et une réponse sonore immédiate, pour une approche naturelle et sans effort.

L'imitation sonore d'un instrument de musique n'est pas suffisante, il faut aussi contrôler son tempérament afin de l'inscrire pleinement dans la production musicale en soliste ou en orchestre. L’application ViGAPhone propose une grammaire simple pour définir en quelques mots un tempérament complexe permettant d'accorder un instrument selon le contexte musical.

L’application ViGAPhone intègre un module d’assistance à l’accordage d’instruments acoustiques, prenant en compte leur inharmonicité naturelle. Grâce à une précision élevée, elle permet d’obtenir un accord parfait plus rapidement qu’un accordage entièrement réalisé à l’oreille — en particulier dans les notes extrêmes, souvent difficiles à percevoir avec fiabilité.

Les instruments créés avec ViGAPhone peuvent être enregistrés, archivés et partagés, assurant la pérennité des sonorités réelles ou synthétiques, et des œuvres musicales qui les utilisent.

### Quelques points clés:
- MIDI plug n play.
- plugin VST3.
- la vélocité MIDI haute résolution est prise en charge, offrant une précision accrue dans le jeu et une meilleure restitution des nuances d’interprétation. La vélocité du note-off est également gérée, permettant de contrôler finement les effets sonores liés à la fin de note, comme les résonances, les relâchements ou les transitions expressives.
- Une interface graphique pour l'analyse sonore en temps réel, la reproduction du timbre d'un instrument ou l'accordage d'un piano avec une précision inégalée. A vos claviers!
- Une interface texte entièrement commandée au clavier, sans fioritures et parfaitement efficace, idéale pour les professionnels.
- Une taille de fichier exécutable du programme extrêmement réduite, ici c'est la qualité de la conception et du code qui pèse lourd.
- fonctionne sur: Android10+, Windows10+, Linux Jack/ALSA.
- Le moteur audio est extrêmement performant, sans doute le plus performant au monde. Il peut fonctionner sur des ordinateurs de 15 ans d'âge et gérer plusieurs dizaines de milliers d'ondes en temps réel sans saturer le système. Il fait de la synthèse additive pure avec des ondes sinusoïdales, ou mixer avec des ondes complexes calculées ou échantillonnées offrant une infinité de possibilités et une richesse sonore extrême.

<p id="Licen-fr"></p>

## 🔐 Licence d'utilisation

ViGAPhone est distribué uniquement sous forme binaire. Aucun accès au code source n’est fourni.

L’utilisation du logiciel ViGAPhone dans un cadre professionnel nécessite l’obtention d’une licence individuelle via [https://vigaphone.vigaworld.com/userregist](https://vigaphone.vigaworld.com/userregist). Chaque licence est liée à un utilisateur enregistré et à son système d'exploitation.

Toute redistribution, ingénierie inverse ou modification est strictement interdite.

Lire le texte complet de la licence dans le manuel utilisateur, utiliser l'application vaut acceptation pleine et entière des conditions d'utilisation.

## 📫 Contact

For licensing or support inquiries:

- Website: [https://vigaphone.vigaworld.com](https://vigaphone.vigaworld.com)
- Email: [contact notcopythis@vigaworld.com]

<p id="manuel-utilisateur"></p>

## Manuel utilisateur

[Lire le manuel utilisateur](https://vigaworld-fr.github.io/ViGAWorld-ViGAPhone/main/MANUEL-UTILISATEUR-V2.html)

<p id="Installation-fr"></p>

## 🛠️ Installation de l'app

### <img src="https://cdn.simpleicons.org/android/3DDC84" width="20" height="20" /> Android / ChromeOS

● **Prérequis OS :** Toute distribution Android OS depuis la version 10.  

Depuis le Google Play Store installez l'App [**Piano Tuner ETD: ViGAPhone S L**](https://play.google.com/store/apps/details?id=com.vigaphone.app).

---

### 🪟 Windows

● **Prérequis matériel :** Plateforme x64, support **AVX**.  
● **Prérequis OS :** Windows 10 ou supérieur avec une carte graphique supportant **OpenGL**.  

● **Téléchargement et installation :**   Téléchargez le programme d'installation de la dernière version et exécutez-le sans droits d'administrateur [ViGAPhone-setup_amd64.exe](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/ViGAPhone-setup_amd64.exe).  
	Pour une version précédente, rendez-vous sur la page des [Releases GitHub](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases).  

Lors du lancement, Windows peut afficher un avertissement de sécurité indiquant que la source est inconnue. Ce message apparaît généralement parce que l'installateur n'est pas signé numériquement, bien qu'il ait été créé avec un outil standard et sécurisé (Inno Setup).  

En cas d'échec de l'installation :  
Vérifier: "Sécurité Windows > Protection contre les virus et menaces > Historique de protection", pour toute entrée bloquée liée au fichier d'installation, sélectionner: "Autoriser sur l'appareil".  

---

### 🐧 Linux (Ubuntu Debian / ArchLinux / ChromeOS / etc.)

● **Prérequis matériel :** Plateforme x64 amd/intel PCs, Chromebooks etc, support **AVX**.  
● **Prérequis OS :** Toute distribution compatible avec **libc6 >= 2.36** (Debian12 minimum) **X11**, **OpenGL**, avec **GNOME** ou équivalent.  

● **Installation sur Arch Linux et dérivés :**  
	● Installez le paquet : `AUR/vigaphone-piano-tuner-midi-synth-bin` depuis votre gestionnaire de paquets AUR.  

● **Installation sur Ubuntu/DEBIAN/ChromeOS et dérivés:**  
	● Téléchargez l'archive de la dernière version [vigaphone-bin_amd64.deb](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/vigaphone-piano-tuner-midi-synth-bin_amd64.deb).  
	Pour une version précédente allez sur la page des [Releases GitHub](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases)  
	● Installez avec votre gestionnaire de paquets ou la commande apt : ```sudo apt install ./vigaphone-piano-tuner-midi-synth-bin_amd64.deb```  

● **Installation sur une autre distribution Linux, sans droits admin/root :**  
	● Téléchargez l'archive de la dernière version [ViGAPhoneR_linux_amd64.tar.gz](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases/latest/download/ViGAPhoneR_linux_amd64.tar.gz).  
	Pour une version précédente allez sur la page des [Releases GitHub](https://github.com/ViGAWorld-FR/ViGAWorld-ViGAPhone/releases)  
	● Dézippez l'archive.  
	● Allez dans le répertoire `installOnLinuxUser`  
	● Lancez le script d'installation : ```bash ./install.sh```

---
<p id="UserRegist-fr"></p>

## 🔐 Enregistrement de l'utilisateur

L'enregistrement de l'utilisateur se fait sur le site web de l'application : https://vigaphone.vigaworld.com/userregist  
(l'usage est libre tant que la procédure d'enregistrement n'est pas implémentée)

---

### 🌐 Choix de la langue d'affichage

L'application supporte au minimum l'**anglais** et le **français**, et peut être traduite dans toutes les langues avec l'outil standard [Poedit](https://poedit.net/).  

● **Comportement par défaut :** L'application utilise la langue du système d'exploitation. Si celle-ci n'est pas supportée, elle bascule automatiquement en anglais.  
● **Configuration manuelle :** L'utilisateur peut changer la langue à tout moment dans l'application en cours d'exécution.

---

### Pour les techniciens piano :
## 🚀 Découvrez mon outil de restauration de pianos : calculateur de plan de cordes et de conception des cordes de basse
Si la restauration de pianos vous intéresse, découvrez mon autre projet :
**[Piano-Scale-Design](https://github.com/ViGAWorld-FR/Piano-Scale-Design/blob/main/README.md)**

---


<a href="http://www.mon-compteur.fr"><img src="http://www.mon-compteur.fr/html_c01genv2-245884-4" border="0" /></a>


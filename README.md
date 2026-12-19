<div align="center">

<img src="https://corp.akra13.fr/Softwares%20Images/SShell.png" width="120" alt="AKR SecureShell" />

# AKR SecureShell

**Tous vos serveurs dans une seule fenêtre : état en direct, vrai terminal et fichiers SFTP.**

![Version](https://img.shields.io/github/v/release/AKR-Corp/AKR-SecureShell?label=version&include_prereleases&color=orange)
![Plateformes](https://img.shields.io/badge/plateformes-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20iOS%20%7C%20iPadOS-blue)
![Gratuit](https://img.shields.io/badge/prix-Gratuit-brightgreen)
[![Site officiel](https://img.shields.io/badge/site-corp.akra13.fr-6e40c9)](https://corp.akra13.fr/produits/secureshell/)
[![App Store](https://img.shields.io/badge/App%20Store-disponible-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/akr-secureshell/id6823324000)

[**Télécharger**](#-téléchargement) · [Fonctionnalités](#-fonctionnalités) · [Installer sous Linux](#-installer-sous-linux)

</div>

---

## 📸 Aperçu

<div align="center">
<img src="https://corp.akra13.fr/Softwares%20Images/SShellScreen.png" width="700" alt="Aperçu AKR SecureShell" />
</div>

## ✨ À propos

**AKR SecureShell** réunit tous vos serveurs dans une seule fenêtre : vous voyez **en direct** lesquels répondent, vous ouvrez un **vrai terminal** en un clic et vous gérez leurs **fichiers par SFTP** sans changer d'outil.

Connexion par mot de passe ou **clé SSH**, vérification de l'**empreinte** de chaque serveur, mots de passe chiffrés sur votre appareil, aucun compte et aucune publicité. Disponible sur Windows, Linux, Mac, iPhone et iPad, en 14 langues.

## 🚀 Fonctionnalités

- **Serveurs en direct :** état et temps de réponse de chaque machine, favoris et groupes ; connexion rapide en tapant `utilisateur@serveur:port`.
- **Recherche sur le réseau :** les machines SSH de votre réseau local et de vos VPN (NetBird, Tailscale, WireGuard, ZeroTier) trouvées pour vous, à ajouter en un clic.
- **Terminal complet :** onglets, recherche dans la sortie, applications plein écran (htop, vim, tmux…).
- **Fichiers SFTP :** envoi, téléchargement, renommage, droits et modification de fichiers texte, à côté du terminal.
- **Commandes enregistrées :** vos commandes habituelles lancées en un clic.
- **Connexions sécurisées :** clé SSH, vérification de l'empreinte et mots de passe chiffrés avec une clé gardée par le système.
- **Export chiffré :** vos connexions passent d'un appareil à l'autre dans un fichier protégé par phrase secrète.
- **14 langues :** interface dans votre langue, thème clair ou sombre.
- **Reprise de la version 1 :** les connexions enregistrées avec la 1.x sont reprises telles quelles.

## 📥 Téléchargement

AKR SecureShell est disponible sur **Windows, Linux et l'App Store**, 100 % gratuit :

<div align="center">

<table align="center">
<tr>
<td width="33%" align="center" valign="top">

### 🖥️ Sur Windows

👉 **[Télécharger AKR SecureShell pour Windows](https://dl.akra13.fr/AKRSecureShell)**

Mises à jour automatiques.

</td>
<td width="33%" align="center" valign="top">

### 💻 Sur Mac, iPhone et iPad

👉 **[Télécharger sur l'App Store](https://apps.apple.com/app/akr-secureshell/id6823324000)**

macOS · iOS · iPadOS

</td>
<td width="33%" align="center" valign="top">

### 🐧 Sur Linux

👉 **[Installer en une commande](#-installer-sous-linux)**

ou paquet [**deb**](https://dl.akra13.fr/SecureShellLinuxDeb) · [**rpm**](https://dl.akra13.fr/SecureShellLinuxRpm) · [**AppImage**](https://dl.akra13.fr/SecureShellLinuxAppImage)

</td>
</tr>
</table>

</div>

Retrouvez toutes les informations et le détail des fonctionnalités sur la page officielle du logiciel :
**[corp.akra13.fr/produits/secureshell](https://corp.akra13.fr/produits/secureshell/)**

## 🐧 Installer sous Linux

Copiez cette commande dans un terminal :

```bash
curl -fsSL https://dl.akra13.fr/SecureShellLinux | sh
```

Elle choisit le paquet adapté à votre distribution, vérifie son empreinte, l'installe et remplace l'ancienne version 1.x
si elle est présente (vos connexions enregistrées sont conservées). Votre mot de passe peut être demandé une fois.

| Distribution | Format installé |
|---|---|
| Ubuntu, Debian, Linux Mint et dérivées | paquet **deb** |
| Fedora, RHEL, AlmaLinux, Rocky, openSUSE | paquet **rpm** |
| Toutes les autres, et les systèmes en lecture seule (SteamOS, Silverblue, Bazzite…) | **AppImage**, dans votre dossier personnel |

Un Linux **x86_64** est nécessaire. Pour imposer un format : `curl -fsSL https://dl.akra13.fr/SecureShellLinux | AKR_FORMAT=appimage sh` (ou `deb`, `rpm`).

<details>
<summary><b>Installation manuelle</b></summary>

Téléchargez le paquet ([deb](https://dl.akra13.fr/SecureShellLinuxDeb), [rpm](https://dl.akra13.fr/SecureShellLinuxRpm) ou [AppImage](https://dl.akra13.fr/SecureShellLinuxAppImage)), puis :

```bash
# Ubuntu, Debian et dérivées
sudo apt install ./<paquet téléchargé>.deb

# Fedora, RHEL
sudo dnf install ./<paquet téléchargé>.rpm

# AppImage (toutes distributions)
chmod +x <fichier téléchargé>.AppImage && ./<fichier téléchargé>.AppImage
```

</details>

<details>
<summary><b>Bon à savoir</b></summary>

- **Mots de passe :** chiffrés, avec la clé rangée dans le trousseau de votre bureau (GNOME, KDE…).
- **Depuis Windows ou macOS :** utilisez **Exporter** puis **Importer** pour retrouver toutes vos connexions.
- **Mises à jour :** l'application vous propose elle-même les nouvelles versions.
- **Un problème ?** [Signalez-le ici](https://github.com/AKR-Corp/AKR-SecureShell/issues) en précisant votre distribution et votre bureau.

</details>

## ℹ️ À propos d'AKR Corp

AKR SecureShell fait partie de la suite de logiciels développés par **[AKR Corp](https://corp.akra13.fr)**.
Retrouvez tous nos outils sur **[corp.akra13.fr](https://corp.akra13.fr)**.

## 📄 Licence

Logiciel propriétaire — © AKR Corp. Ce dépôt sert de vitrine publique ; le code source n'est pas distribué ici. Toute redistribution du logiciel sans autorisation est interdite.

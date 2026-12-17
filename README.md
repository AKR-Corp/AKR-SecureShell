<div align="center">

<img src="https://corp.akra13.fr/Softwares%20Images/SShell.png" width="120" alt="AKR SecureShell" />

# AKR SecureShell

**Centralisez et sécurisez vos connexions SSH depuis une interface simple et rapide.**

![Version](https://img.shields.io/github/v/release/AKR-Corp/AKR-SecureShell?label=version&include_prereleases&color=orange)
![Platform](https://img.shields.io/badge/plateforme-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Linux](https://img.shields.io/badge/Linux-1.0.0-FCC624?logo=linux&logoColor=black)
![Gratuit](https://img.shields.io/badge/prix-Gratuit-brightgreen)
[![Site officiel](https://img.shields.io/badge/site-corp.akra13.fr-6e40c9)](https://corp.akra13.fr/produits/secureshell/)

[**Télécharger**](#-téléchargement) · [Fonctionnalités](#-fonctionnalités) · [Installer sous Linux](#-installer-sous-linux)

</div>

---

## 📸 Aperçu

<div align="center">
<img src="https://corp.akra13.fr/Softwares%20Images/SShellScreen.png" width="700" alt="Aperçu AKR SecureShell" />
</div>

## ✨ À propos

Gérez vos serveurs à distance en toute simplicité avec AKR SecureShell, l'utilitaire performant pour centraliser et sécuriser vos **connexions SSH**, sur **Windows**, **macOS** et **Linux**. Accédez à toutes vos machines d'**un seul clic** grâce à une interface épurée et réactive.

## 🚀 Fonctionnalités

- **Gestionnaire de profils :** enregistrement sécurisé de vos multiples serveurs.
- **Connexion rapide :** ouverture de la console en un seul clic.
- **Support multi-plateforme :** disponible sur Windows, macOS et Linux, pour se connecter à tout serveur SSH.
- **Migration facile :** export et import chiffrés de vos connexions, compatibles entre Windows, macOS et Linux.
- **Raccourcis clavier complets :** intégration des commandes standards des terminaux shell.
- **Console optimisée :** interface fluide pour une saisie de commandes sans latence.

## 📥 Téléchargement

AKR SecureShell est disponible sur **trois plateformes**, 100 % gratuit :

<div align="center">

<table align="center">
<tr>
<td width="33%" align="center" valign="top">

### 🖥️ Sur Windows

👉 **[Télécharger AKR SecureShell pour Windows](https://dl.akra13.fr/AKRSecureShell)**

100 % gratuit.

</td>
<td width="33%" align="center" valign="top">

### 💻 Sur Mac, iPhone et iPad

👉 **[Télécharger sur l'App Store](https://apps.apple.com/app/akr-secureshell/id6823324000)**

100 % gratuit.

</td>
<td width="33%" align="center" valign="top">

### 🐧 Sur Linux

👉 **[Installer en une commande](#-installer-sous-linux)**

ou paquet [**deb**](https://dl.akra13.fr/SecureShellLinuxDeb) · [**rpm**](https://dl.akra13.fr/SecureShellLinuxRpm)

100 % gratuit.

</td>
</tr>
</table>

</div>

Retrouvez toutes les informations et le détail des fonctionnalités sur les pages officielles du logiciel :

- 🖥️ Windows — **[corp.akra13.fr/produits/secureshell/](https://corp.akra13.fr/produits/secureshell/)**
- 💻 macOS — **[corp.akra13.fr/produits/secureshell/](https://corp.akra13.fr/produits/secureshell/)**
- 🐧 Linux — **[corp.akra13.fr/produits/secureshell/](https://corp.akra13.fr/produits/secureshell/)**

## 🐧 Installer sous Linux

Copiez cette commande dans un terminal. Elle télécharge l'installateur, vérifie son empreinte, installe les composants
nécessaires si besoin (votre mot de passe peut être demandé une fois) puis ajoute AKR SecureShell à votre menu d'applications :

```bash
curl -fsSL https://dl.akra13.fr/SecureShellLinux | sh
```

Elle fonctionne sur toutes les distributions, quel que soit le processeur (x86_64, ARM) :

| Distribution | Installation | Testé sur |
|---|---|---|
| Ubuntu, Debian, Linux Mint et dérivées | paquets du système | Ubuntu 20.04, 22.04 et 24.04, Debian 12 et 13 |
| Fedora, RHEL, AlmaLinux, Rocky | paquets du système | Fedora 45, AlmaLinux 9 |
| openSUSE | paquets du système | Leap 16, Tumbleweed |
| Arch, Manjaro, Alpine, Void | paquets du système | Arch, Alpine, Void |
| Fedora Silverblue, Bazzite, SteamOS et autres systèmes immuables | Flatpak, automatiquement | Flatpak (GNOME 50) |
| NixOS | Nix, automatiquement | Nix |

<details>
<summary><b>Installation manuelle</b></summary>

```bash
# Ubuntu, Debian et dérivées
sudo apt install ./AKR-SecureShell-Linux.deb

# Fedora, RHEL
sudo dnf install ./AKR-SecureShell-Linux.rpm

# openSUSE
sudo zypper install ./AKR-SecureShell-Linux.rpm

# Toutes distributions (installateur universel : https://dl.akra13.fr/SecureShellLinuxSetup)
sh AKR-SecureShell-Linux.run
```

</details>

<details>
<summary><b>Désinstallation</b></summary>

```bash
akr-secureshell --uninstall          # installation par la commande ou par le .run
sudo apt remove akr-secureshell      # deb
sudo dnf remove akr-secureshell      # rpm, Fedora
sudo zypper remove akr-secureshell   # rpm, openSUSE
```

Vos connexions enregistrées sont conservées.

</details>

<details>
<summary><b>Bon à savoir</b></summary>

- **Mots de passe :** chiffrés, avec la clé rangée dans le trousseau de votre bureau (GNOME, KDE…).
- **Depuis Windows ou macOS :** utilisez **Exporter** puis **Importer** pour retrouver toutes vos connexions.
- **Raccourcis du terminal :** Ctrl+Maj+C / Ctrl+Maj+V pour copier / coller ; la sélection se colle aussi au clic milieu.
- **Un problème ?** [Signalez-le ici](https://github.com/AKR-Corp/AKR-SecureShell/issues) en précisant votre distribution et votre bureau.

</details>

## ℹ️ À propos d'AKR Corp

AKR SecureShell fait partie de la suite de logiciels développés par **[AKR Corp](https://corp.akra13.fr)**.
Retrouvez tous nos outils sur **[corp.akra13.fr](https://corp.akra13.fr)**.

## 📄 Licence

Logiciel propriétaire — © AKR Corp. Ce dépôt sert de vitrine publique ; le code source n'est pas distribué ici. Toute redistribution du logiciel sans autorisation est interdite.

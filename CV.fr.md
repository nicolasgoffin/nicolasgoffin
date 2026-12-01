# Nicolas Goffin

**Administrateur système & réseau — orienté Cloud**

📍 Liège, Belgique · 🔗 [LinkedIn](https://be.linkedin.com/in/goffinnicolas) | 🇬🇧 [English version](CV.en.md)

---

## `$ whoami`

```text
nicolas — network & system admin — powershell, bash & python coder — devops en devenir
```

_**Je suis administrateur système et réseau, avec une forte orientation Cloud :**_

#### Linux depuis 1999

```text
$ ls -R ./distributions
#debian #ubuntu #kali #kicksecure #fedora
$ ls -R ./compétences
#bash #zsh #vi #nano #neovim #ssh #ext4 #btrfs #nginx #bind #unbound #samba #ufw #firewalld #firehol #netplan #quotas #niri #noctalia #sway
```

### Systèmes

#### Windows

##### Client

```text
$ ls ./versions
#windows-2000 #windows-xp #windows-vista #windows-7 #windows-8 #windows-10
$ ls ./compétences
#miseendomaine #cmd #powershell
```

##### Server

```text
$ ls ./versions
#windows-2008 #windows-2012R2
$ ls -R ./compétences
#ntfs #activedirectory #gpo #dns #fileserver #dfs #wsus
```

### Virtualisation & conteneurs

### Réseau (Appliances)

```text
  $ ls ./ios
  #cisco #netscreen #junos
  ls -R ./compétences
  #switching #routing #firewalling #stp #vpn #ssl
```

## 📦 Virtualisation & conteneurs

#### Hyperviseurs

`#VMware-ESXi` `#vCenter` `#vSphere` `#HA` `#Hyper-V` `#SCVMM`

#### Conteneurs

`#Docker` `#Podman` `#Kubernetes`

### 🪟 Windows & cloud

#### Windows client — depuis 1990

`#MS-DOS` `#Windows-3.11` `#Windows-95` `#Windows-98` `#Windows-ME` `#Windows-NT4` `#Windows-2000` `#Windows-XP` `#Windows-Vista` `#Windows-7` `#Windows-8` `#Windows-10` `#Windows-11`

#### Windows Server

`#Active-Directory` `#DFS` `#WSUS` `#Exchange`

#### Cloud

`#Azure`

### 🍎 macOS — depuis 2005

#### Versions

`#Mac-OS-X` `#macOS`

#### Support utilisateurs

`#dépannage` `#support-utilisateurs`

### ⚙️ Automatisation & développement

#### Scripting

`#Bash` `#Python`

#### En cours d'apprentissage

`#Ansible`

#### Bases de données

`#PostgreSQL` `#MySQL`

#### Web

`#HTML` `#CSS` `#JavaScript` `#PHP`

### 🧰 Outils

#### Au quotidien

`#Git` `#Neovim` `#Obsidian` `#Claude-Code`

---

## `$ git log --carriere`

```text
commit HEAD  (actuel)
Author: Nicolas Goffin
Branch: auto-hebergement / la25mheure.org

    Infrastructure Linux auto-hébergée — projet personnel
```

- J'ai conçu et j'exploite un **serveur Fedora** avec SELinux en mode enforcing. Il héberge un blog IT pour débutants (« Linux pour tous ») et plusieurs projets personnels.
- J'ai mis en place une **chaîne DNS respectueuse de la vie privée** : Unbound en résolveur récursif avec DNSSEC, relayé vers dnscrypt-proxy en DoH. Le filtrage des publicités et des traqueurs utilise les listes HaGeZi.
- J'ai construit un **pare-feu FireHOL** adossé à des ipsets mis à jour automatiquement (FireHOL, DShield).
- J'ai déployé une **pile de supervision** : Prometheus, Grafana et Zabbix sur PostgreSQL.
- J'ai configuré la **messagerie sortante** avec un relais Exim (smarthost) et l'alignement SPF, DKIM et DMARC.
- J'exploite des **services de fichiers** : Samba en SMB3 uniquement, et vsftpd en TLS explicite (FTPES) avec chroot.
- Je **package des logiciels en RPM** (COPR) pour Fedora avec mock et rpmlint.
- Je rédige un **wiki Linux en français** d'environ 180 notes. Chaque commande y est testée dans des conteneurs jetables. Sa publication est prévue prochainement.

```text
commit 2025..aujourd'hui
Branch: apprentissage

    Formation continue en autodidacte
```

- **DevOps** : Docker, Podman, Kubernetes (depuis 2026)
- Programmation **Python** (depuis 2025)
- **Ingénierie assistée par IA** avec Claude Code (depuis 2025)
- Préparation du **CCNA 200-301** avec Cisco NetAcad, Jeremy's IT Lab et des labs CML

```text
commit 2022..aujourd'hui
Branch: communaute

    Bénévole — « Li P'tite Buweye », centre d'accueil de jour pour personnes sans abri (Namur)
```

- Accueil et accompagnement de personnes sans abri.

```text
commit 2014..2015
Branch: inforius

    IT Support Consultant — Bruxelles-Propreté, pour Inforius SPRL (Bruxelles)
```

- Assistance et dépannage des utilisateurs.
- Déploiement de postes de travail.
- Création de groupes de sécurité pour le DFS (Active Directory).
- Installation d'imprimantes réseau.
- Interface entre les utilisateurs et l'équipe de développement.

```text
commit 2014
Branch: stage

    Stage d'insertion — Clinique et Maternité Sainte-Élisabeth (Namur)
```

- Recherche, documentation et mise en place de la mise à jour d'applications tierces (Flash, Java…) via **WSUS** et WSUS Package Publisher.

```text
commit 2008
Branch: helpdesk

    Agent technique en call center — Win S.A. (Namur)
```

- Dépannage à distance sur Cisco CallManager.

```text
commit 2002..2005
Branch: technobel

    Support informatique et formateur TIC — Technobel (Lessive, Ciney)
```

- Gestion du parc informatique et du réseau.
- Création de sites web pour les projets de l'entreprise.
- **Formateur en TIC et en création de sites web.** J'adaptais le contenu au niveau de chaque apprenant, je rédigeais les supports de cours et je concevais les exercices d'évaluation des compétences.

---

## `$ ls ~/certifications`

| Certification                                | Statut                                               |
| -------------------------------------------- | ---------------------------------------------------- |
| MCSA Windows Server 2012 — 70-410, 70-411    | ✅ Obtenue                                           |
| Hyper-V 2012 R2 & System Center VMM — 74-409 | ✅ Obtenue                                           |
| Cisco CCNA Routing & Switching — 200-120     | ⏳ Expirée. Préparation du **CCNA 200-301** en cours |
| Microsoft Azure                              | 🎯 Prochain objectif                                 |

---

## `$ history | grep formation`

| Année     | Formation                                                                                                            |
| --------- | -------------------------------------------------------------------------------------------------------------------- |
| 2013–2014 | **Cloud Specialist** : Technobel, Ciney (200 jours : bases systèmes et réseaux, puis cloud)                          |
| 2010      | Musique assistée par ordinateur (MAO) : Signal Flow, Liège                                                           |
| 2005–2006 | **Cisco CCNA** : Technothèque, Liège                                                                                 |
| 2003–2004 | Formations courtes à Technobel : conception de réseaux Wi-Fi Cisco, serveur de fichiers Samba, création de sites web |
| 2001–2002 | Développeur Internet : STE-Formation                                                                                 |
| 2000–2003 | Graduat en informatique : ECI, Liège (interrompu en 3e année)                                                        |
| 1999      | CESS, section audiovisuel : IATA, Namur                                                                              |

---

## `$ locale -a`

| Langue   | Niveau                                                                            |
| -------- | --------------------------------------------------------------------------------- |
| Français | Langue maternelle                                                                 |
| Anglais  | Lecture et écriture techniques : bon niveau. Oral : limité, en progression active |

---

## `$ cat /etc/motd`

```text
🎵 Musique    🚵 VTT    🏃 Course à pied
🎓 Objectif à long terme : créer un centre de formation pour geeks, l'école tech que j'aurais aimé avoir.
```

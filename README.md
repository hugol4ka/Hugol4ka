# Hello, Je m'appelle Hugo ! 👋

### 🚀 Développeur curieux & passionné !

- 🔭 Je travaille actuellement sur le développement **Agentic AI**
- 🌱 J'apprends et je me perfectionne constamment sur les nouvelles technologies et leurs différents langages.

📫 Pour me joindre :
- **LinkedIn** : https://www.linkedin.com/in/hugo-lacassagne/
- **Mail** : hugolaca12300@gmail.com

---

### 🛠️ Mon Stack Technique

Voici les langages, outils et environnements que j'utilise au quotidien :

#### 💻 Langages & Web
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

#### 🗄️ Base de données & Données
![SQL](https://img.shields.io/badge/sql-%2300758F.svg?style=for-the-badge&logo=sqlite&logoColor=white)

#### 🐧 Infrastructure & Outils
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

---

### 🚧 Projets récents

## **[Mavaya](https://github.com/Hugol4ka/<nom-du-repo>)** *(Projet collaboratif)*
*Projet collaboratif en binôme, pour une association d'intérêt général — en cours*

Plateforme web permettant aux familles monoparentales d'identifier leurs besoins via un
questionnaire validé scientifiquement, de suivre leur évolution dans le temps et d'être
orientées vers les ressources et professionnels adaptés.

**Stack :** Next.js · FastAPI · PostgreSQL 16 (pgvector) · Keycloak (OIDC) · Redis · Docker ·
GitHub Actions · Mistral · Caddy

**Mon rôle — Data & Admin Owner / Frontend & Accessibility Lead :**
- Conception du modèle de données PostgreSQL avec **cloisonnement strict identité / données de
  santé** : aucune donnée de santé n'est rattachée à un identifiant direct, une unique table
  passerelle permet la réidentification
- Conformité RGPD par conception : consentements granulaires (dont un consentement distinct
  pour le traitement IA), journal d'audit append-only, droit à l'effacement réel, minimisation
  des données collectées
- Rôles PostgreSQL au moindre privilège : le worker IA n'a aucun accès au schéma identité,
  les prompts envoyés au LLM sont pseudonymisés
- Développement front Next.js et accessibilité (objectif RGAA / WCAG AA)
- Keycloak et chaîne CI/CD partagés avec mon binôme

Projet mené à deux développeurs, avec répartition des responsabilités par domaine
(questionnaire, scoring, orientation IA côtés binôme et déploiement).

liens : https://hugol4ka.github.io/mavaya-landing/

## **[Onboarding-Agent](https://github.com/Hugol4ka/holberton-onboard-agent)** *(Projet collaboratif)*
Une application web conçu pour un hackathon Holberton de 3 jours, avec un agent IA branché sur des outils à vrais effets de bord— création d'issue Git, envoi de message, écriture en base, génération de document, événement calendrier. L'utilisateur exprime une intention en langage naturel, l'agent construit un plan d'actions, l'affiche, et attend une validation humaine, action par action, avant d'exécuter quoi que ce soit.
Le cœur technique : tool calling avec effets de bord, pattern human-in-the-loop, idempotence, journal d'audit annulable.
`Docker Compose` · `FastAPI` · `Streamlit` · `MCP (FastMCP)` · `LiteLLM` · `Ollama` · `SQLite`

## **[Studio Bougnat](#)** *(Projet collaboratif)*
Création du site et de son back-office : carte interactive des établissements du Massif central installés à Paris, blog, formulaire de contact, zone authentifiée pour que le client gère son contenu. Front en binôme avec un développeur back.
`Next.js 16` · `React 19` · `TypeScript` · `Supabase` · `Leaflet`

---

### 📊 Mes Statistiques GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Hugol4ka&show_icons=true&theme=tokyonight&count_private=true" alt="Mes stats GitHub" height="195" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hugol4ka&layout=compact&theme=tokyonight" alt="Mes langages" height="195" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Hugol4ka&theme=tokyonight" alt="Mon streak de commits" />
</p>

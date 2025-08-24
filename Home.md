# Comment utiliser la vérification Discord par mail ?

Cette documentation explique comment installer et lancer un bot Discord en Node.js avec la bibliothèque **Discord.js**, puis comment y intégrer un système de vérification par mail.

---

## Prérequis
- **Node.js (latest)** installé sur votre machine  
- **Discord.js (latest)**  
- **Un compte Gmail** (ou autre SMTP pour l’envoi d’e-mails)  
- **Un token de bot Discord** (généré sur [Discord Developer Portal](https://discord.com/developers/applications))  

---

## Étape 1 : Installer Node.js
1. Téléchargez Node.js depuis le site officiel : [https://nodejs.org](https://nodejs.org)  
2. Installez la version **LTS**  
3. Vérifiez l’installation :  

<pre><code>
node -v
npm -v
</code></pre>

---

## Étape 2 : Créer un projet et installer Discord.js
1. Créez un dossier pour votre projet :  

<pre><code>
mkdir discord-bot
cd discord-bot
</code></pre>

2. Initialisez le projet :  

<pre><code>
npm init -y
</code></pre>

3. Installez la librairie Discord.js :  

<pre><code>
npm install discord.js
</code></pre>

---

4. Modifiez le fichier **.env** et ajoutez votre token :  

<pre><code>
TOKEN=VOTRE_TOKEN_DISCORD
</code></pre>

---

## Étape 4 : Lancer le bot
Exécutez la commande suivante :  

<pre><code>
node index.js
</code></pre>



# Espace admin du presskit LIL SUN

L'espace admin se trouve à l'adresse `votresite.com/admin`. Il sert à préparer le
**programme des soirées** (date, nom, lieu, horaire, flyer) sans toucher au code.

- Une soirée s'affiche sur le site **du lundi au dimanche de sa semaine**.
- Elle **disparaît automatiquement le lundi suivant à 0 h** (heure de Paris), même sans mise à jour.
- Vous pouvez préparer **plusieurs semaines à l'avance**.
- **Vous seul pouvez vous connecter** : l'accès passe par votre compte GitHub, et seuls les comptes
  qui ont le droit de modifier le dépôt du site peuvent entrer.

---

## Mise en route (une seule fois, environ 20 minutes)

### 1. Mettre le site sur GitHub
1. Créez un compte gratuit sur github.com.
2. Créez un nouveau dépôt (bouton **New**), par exemple `presskit`. Il peut être **privé**.
3. Envoyez-y tout le contenu du dossier `lilsun` (bouton **Add file → Upload files**, glissez les fichiers et dossiers).

### 2. Mettre le site en ligne avec Netlify
1. Créez un compte gratuit sur netlify.com (vous pouvez vous connecter avec GitHub).
2. **Add new site → Import an existing project → GitHub**, puis choisissez votre dépôt.
3. Laissez les réglages de build vides et validez. Le site est en ligne sur une adresse `xxx.netlify.app`.
4. Plus tard, vous pourrez brancher votre nom de domaine (ex. lilsun.com) dans **Domain management**.

### 3. Autoriser la connexion GitHub à l'espace admin
1. Sur GitHub : **Settings → Developer settings → OAuth Apps → New OAuth App**.
   - *Application name* : `Admin LIL SUN`
   - *Homepage URL* : l'adresse de votre site Netlify
   - *Authorization callback URL* : `https://api.netlify.com/auth/done`
2. Notez le **Client ID** et générez un **Client secret**.
3. Sur Netlify, dans les réglages du site : **Access & security → OAuth → Install provider → GitHub**,
   puis collez le Client ID et le Client secret.

### 4. Indiquer votre dépôt à l'espace admin
Dans le fichier `admin/config.yml`, remplacez la ligne :
```
repo: VOTRE-COMPTE-GITHUB/NOM-DU-DEPOT
```
par votre dépôt, par exemple `repo: lilsun/presskit`. Enregistrez (sur GitHub : icône crayon, puis **Commit changes**).

---

## Utilisation au quotidien
1. Allez sur `votresite.com/admin` et cliquez sur **Se connecter avec GitHub**.
2. Ouvrez **Programme des soirées → Mes soirées**.
3. Ajoutez une soirée : date, nom, lieu (La Salamandre par défaut), horaire, flyer (format story conseillé).
4. Cliquez sur **Enregistrer** / **Publier**. Le site se met à jour tout seul en une minute environ.

Les anciennes soirées peuvent rester dans la liste : elles ne s'affichent plus sur le site une fois leur
semaine passée. Faites un peu de ménage de temps en temps.

## Bon à savoir
- Les données du programme sont dans `data/agenda.json`, et les flyers dans `img/flyers/`.
- L'espace admin n'est pas référencé par Google (balise `noindex`).
- Le reste du site (textes, chiffres, photos) se modifie toujours dans `index.html`, bloc `DATA`.

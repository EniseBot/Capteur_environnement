# ENISE Dashboard 🎓

Une application web moderne pour le dashboard étudiant de l'École Nationale d'Ingénieurs de Saint-Étienne, avec surveillance des capteurs environnementaux et système de tutorat intégré.

## 🚀 Fonctionnalités

### 📊 Dashboard Principal
- **Carte interactive** de l'école avec plan SVG
- **Capteurs en temps réel** : température, humidité, CO2, luminosité
- **Effets hover** dynamiques avec animations
- **Modal détaillé** pour chaque salle avec données complètes
- **Mise à jour automatique** des données toutes les 3 secondes

### 👥 Système de Tutorat
- **Recherche de tuteurs** par matière et niveau
- **Inscription facile** aux sessions
- **Interface tuteur** pour proposer des cours
- **Gestion des disponibilités** et nombre d'étudiants

### 🔗 Intégrations
- **ENISE Flash** : lien direct vers le journal de l'école
- **Profil étudiant** personnalisable
- **Préférences de notifications**

### 🎨 Interface Moderne
- **Design épuré** avec Tailwind CSS
- **Animations fluides** avec Framer Motion
- **Responsive design** pour tous les écrans

## 🛠️ Technologies Utilisées

- **Framework**: Next.js 15 + TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Base de données**: Supabase
- **Déploiement**: Vercel

## 📦 Installation

1. **Cloner le projet**
```bash
git clone <your-repo-url>
cd enise-dashboard
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Configurer Supabase**

   Créer un compte sur [Supabase](https://supabase.com) et créer un nouveau projet.

   Modifier `.env.local` avec vos clés Supabase :
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. **Lancer le serveur de développement**
```bash
npm run dev
```

L'application sera disponible sur [http://localhost:3000](http://localhost:3000)

## 🎨 Fonctionnalités de la Carte Interactive

### Effets Visuels
- **Hover dynamique** : surbrillance au survol des salles
- **Indicateurs de statut** : points colorés pour l'état des capteurs
- **Animations fluides** : transitions avec Framer Motion
- **Modal responsive** : affichage détaillé des données

### Données des Capteurs (Factices)
- **Température** : 18-25°C optimal
- **Humidité** : 30-60% optimal
- **CO2** : <1000 ppm optimal
- **Luminosité** : >30% optimal

### États des Capteurs
- 🟢 **Vert** : Toutes les valeurs normales
- 🟡 **Jaune** : Valeurs en attention
- 🔴 **Rouge** : Valeurs critiques

## 🚀 Déploiement sur Vercel

1. **Push sur GitHub**
```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-github-repo>
git push -u origin main
```

2. **Connecter à Vercel**
   - Aller sur [Vercel](https://vercel.com)
   - Importer le projet GitHub
   - Ajouter les variables d'environnement dans les paramètres Vercel
   - Déployer automatiquement

*Développé avec ❤️ pour l'ENISE*

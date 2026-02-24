═══════════════════════════════════════════════════════════════════
        PLAN SÉANCE 1 - INTÉGRATION NOUVELLE ÉQUIPIÈRE
                    DevFlow AI - Team Page
═══════════════════════════════════════════════════════════════════

📅 DURÉE : 3h15
🎯 OBJECTIF : Première page Next.js + premier commit


═══════════════════════════════════════════════════════════════════
🎬 PHASE 1 : ACCUEIL & CADRAGE (20min)
═══════════════════════════════════════════════════════════════════

1. Accueil chaleureux + café/thé
2. Montrer le site : https://devflow-ai-five.vercel.app/
3. Évaluer son niveau (HTML/CSS ? React ? Git ?)
4. Définir les rôles :
   - MOI : Architecture technique, agents IA, logique complexe
   - ELLE : Design pages, contenu, composants simples, tests


═══════════════════════════════════════════════════════════════════
💻 PHASE 2 : SETUP ENVIRONNEMENT (30min)
═══════════════════════════════════════════════════════════════════

Clone le projet :
```bash
cd ~
git clone https://github.com/rtdesign05/devflow-ai.git
cd devflow-ai
```

Installer dépendances :
```bash
pnpm install
```

Lancer le serveur :
```bash
pnpm dev
```

Ouvrir VS Code :
```bash
code .
```


═══════════════════════════════════════════════════════════════════
🎨 PHASE 3 : CRÉATION PAGE TEAM (1h30)
═══════════════════════════════════════════════════════════════════

Créer la structure (ELLE tape, TU guides) :
```bash
mkdir app/team
code app/team/page.tsx
```

────────────────────────────────────────────────────────────────────
CODE À COPIER-COLLER :
────────────────────────────────────────────────────────────────────

export default function Team() {
  return (
    <main className="min-h-screen bg-gradient-to-br from-pink-500 to-orange-600 py-20 px-6">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-5xl font-bold text-white mb-4 text-center">
          Notre Équipe 👥
        </h1>
        <p className="text-xl text-white/80 text-center mb-12">
          Les cerveaux derrière DevFlow AI
        </p>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          
          {/* Carte Raoult */}
          <div className="bg-white rounded-2xl p-8 shadow-xl">
            <div className="text-6xl mb-4 text-center">👨‍💻</div>
            <h2 className="text-2xl font-bold text-gray-900 mb-2 text-center">
              Raoult Tankou
            </h2>
            <p className="text-indigo-600 font-semibold text-center mb-4">
              Lead Developer & Fondateur
            </p>
            <p className="text-gray-600 text-center">
              Expert en architecture logicielle et IA. 
              3 ans d'expérience en design UI/UX.
            </p>
          </div>

          {/* Carte pour elle - À PERSONNALISER */}
          <div className="bg-white rounded-2xl p-8 shadow-xl">
            <div className="text-6xl mb-4 text-center">👩‍💻</div>
            <h2 className="text-2xl font-bold text-gray-900 mb-2 text-center">
              [Son Nom]
            </h2>
            <p className="text-pink-600 font-semibold text-center mb-4">
              [Son Rôle]
            </p>
            <p className="text-gray-600 text-center">
              [Sa Description]
            </p>
          </div>
          
        </div>
      </div>
    </main>
  );
}

────────────────────────────────────────────────────────────────────

ELLE PERSONNALISE :
- [Son Nom] → Son vrai nom
- [Son Rôle] → UX Designer / Product Designer / Creative Designer
- [Sa Description] → Sa bio (2-3 phrases)
- Emoji 👩‍💻 → Choix sur emojipedia.org
- Couleur text-pink-600 → text-purple-600 / text-blue-600 / etc.

TESTER :
http://localhost:3000/team

────────────────────────────────────────────────────────────────────

Ajouter à la navbar (components/Navbar.tsx) :

<Link href="/team" className="text-gray-700 hover:text-blue-600 font-medium transition">
  Équipe
</Link>

────────────────────────────────────────────────────────────────────

Premier commit Git :
```bash
git status
git add .
git commit -m "Ajout page Équipe par [Son Prénom]"
git push
```


═══════════════════════════════════════════════════════════════════
☕ PHASE 4 : PAUSE (15min)
═══════════════════════════════════════════════════════════════════

conversation perso


═══════════════════════════════════════════════════════════════════
📚 PHASE 5 : PLANIFICATION SUITE (30min)
═══════════════════════════════════════════════════════════════════

Proposer 3 options (LA LAISSER CHOISIR) :

OPTION 1 - Pages de contenu :
- Améliorer page About
- Créer page FAQ
- Créer page Blog

OPTION 2 - Design & UX :
- Choisir couleurs définitives
- Design system cohérent
- Tests utilisateurs

OPTION 3 - Features simples :
- Formulaire contact amélioré
- Newsletter signup
- Animations CSS


═══════════════════════════════════════════════════════════════════
🎯 PHASE 6 : CLÔTURE (10min)
═══════════════════════════════════════════════════════════════════

Récap de la session
Planifier prochaine session
Proposer café/autre lieu la prochaine fois


═══════════════════════════════════════════════════════════════════
📖 AIDE-MÉMOIRE CLASSES TAILWIND
═══════════════════════════════════════════════════════════════════

FOND :
min-h-screen → Hauteur 100% écran
bg-gradient-to-br → Dégradé diagonal
from-pink-500 to-orange-600 → Couleurs dégradé

TEXTES :
text-5xl → Très gros (48px)
text-white → Blanc
text-center → Centré
font-bold → Gras

GRILLE :
grid-cols-1 → 1 colonne mobile
md:grid-cols-2 → 2 colonnes PC
gap-8 → Espace entre (32px)

CARTES :
bg-white → Fond blanc
rounded-2xl → Coins arrondis
p-8 → Padding intérieur
shadow-xl → Ombre

COULEURS :
text-pink-600
text-purple-600
text-blue-600
text-indigo-600
text-green-600


═══════════════════════════════════════════════════════════════════
💡 EXEMPLES RÔLES & DESCRIPTIONS
═══════════════════════════════════════════════════════════════════

RÔLES :
- UX/UI Designer
- Product Designer
- Creative Designer
- Frontend Developer
- Design Enthusiast

DESCRIPTIONS :
- "Passionnée de design et tech. En apprentissage constant."
- "Designer créative spécialisée en UI/UX."
- "Développeuse et designer. Code et créativité."
- "Codeuse en herbe 🌱. Café, code, détermination !"


═══════════════════════════════════════════════════════════════════
✅ CHECKLIST
═══════════════════════════════════════════════════════════════════

AVANT :
□ git pull
□ pnpm dev fonctionne
□ Café/thé disponible
□ Espace rangé
□ emojipedia.org en favori
□ Ce document accessible

PENDANT :
□ Respecter timings
□ La laisser taper
□ Encourager
□ Être à l'écoute

APRÈS :
□ Message de suivi
□ Planifier prochaine session


═══════════════════════════════════════════════════════════════════
📱 MESSAGE APRÈS SÉANCE
═══════════════════════════════════════════════════════════════════

"Bien joué aujourd'hui ! 🎉 Ta page Team est en ligne et elle rend 
super bien. Si tu veux continuer à avancer de ton côté, hésite pas 
à me ping si tu bloques. Sinon on se voit [date] ?"
"le nkan veux me finir"
fin

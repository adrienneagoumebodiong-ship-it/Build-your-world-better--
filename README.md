# Build-your-world-better--
Just a website for a personal school project that helps lower - school seniors ( 5th grade ) get ready for their middle school years 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>L'ÉCHO Lab — Musée & Bureau de Vote Cash Only</title>
    <style>
        :root {
            --ivy-blue: #1d3557;
            --gold-accent: #b79457;
            --light-bg: #f8f9fa;
            --dark-text: #2b2b2b;
            --alert-green: #2a9d8f;
            --purple-teacher: #6d597a;
            --cash-gold: #e9c46a;
        }
        body { font-family: 'Segoe UI', Arial, sans-serif; margin: 0; padding: 0; background-color: var(--light-bg); color: var(--dark-text); }
        header { background-color: var(--ivy-blue); color: white; text-align: center; padding: 2.5rem 1rem; border-bottom: 5px solid var(--gold-accent); }
        header h1 { margin: 0; font-size: 2.2rem; text-transform: uppercase; letter-spacing: 1px; }
        header p { margin: 0.5rem 0 0 0; font-style: italic; color: #cbd5e1; }
        .financial-badge { display: inline-block; background-color: var(--cash-gold); color: var(--ivy-blue); padding: 0.4rem 1.2rem; font-weight: bold; font-size: 0.9rem; border-radius: 50px; margin-top: 0.8rem; border: 2px solid var(--ivy-blue); }
        .container { max-width: 1100px; margin: 2rem auto; padding: 0 1rem; }
        .section-title { color: var(--ivy-blue); border-bottom: 3px solid var(--gold-accent); padding-bottom: 0.5rem; margin-top: 3rem; font-size: 1.8rem; text-transform: uppercase; }
        .museum-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 2rem; margin-top: 1.5rem; }
        .project-card { background: white; border-radius: 8px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.05); border-top: 4px solid var(--gold-accent); }
        .card-content { padding: 1.5rem; }
        .badge { background-color: var(--alert-green); color: white; padding: 0.25rem 0.6rem; font-size: 0.75rem; border-radius: 4px; font-weight: bold; }
        .cash-status { background-color: var(--cash-gold); color: var(--ivy-blue); font-size: 0.7rem; padding: 0.25rem 0.5rem; border-radius: 4px; font-weight: bold; float: right; }
        .project-title { font-size: 1.3rem; margin: 0.8rem 0 0.4rem 0; color: var(--ivy-blue); }
        .student-meta { font-size: 0.9rem; font-weight: bold; color: #64748b; margin-bottom: 1rem; }
        .project-desc { font-size: 0.9rem; line-height: 1.5; color: #475569; }
        .voting-box { background: white; padding: 2rem; border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.08); margin-top: 1.5rem; border-left: 6px solid var(--ivy-blue); }
        .teacher-box { border-left: 6px solid var(--purple-teacher); }
        .vote-item { display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; border-bottom: 1px solid #e2e8f0; }
        .vote-item:last-child { border-bottom: none; }
        .nominee-info h3 { margin: 0; color: var(--ivy-blue); font-size: 1.1rem; }
        .teacher-box .nominee-info h3 { color: var(--purple-teacher); }
        .nominee-info p { margin: 0.2rem 0 0 0; color: #64748b; font-size: 0.85rem; }
        .vote-btn { background-color: var(--ivy-blue); color: white; border: none; padding: 0.6rem 1.2rem; font-weight: bold; border-radius: 4px; cursor: pointer; transition: background 0.2s; }
        .vote-btn:hover { background-color: var(--gold-accent); }
        .teacher-btn { background-color: var(--purple-teacher); }
        .teacher-btn:hover { background-color: var(--dark-text); }
        .vote-count { font-weight: bold; color: var(--ivy-blue); background: #f1f5f9; padding: 0.4rem 0.8rem; border-radius: 4px; font-size: 0.9rem; margin-right: 0.5rem; }
        .teacher-box .vote-count { color: var(--purple-teacher); }
        .reset-container { text-align: right; margin-top: 1.5rem; }
        .reset-btn { background: none; border: none; color: #94a3b8; cursor: pointer; font-size: 0.8rem; text-decoration: underline; }
    </style>
</head>
<body>
    <header>
        <h1>L'ÉCHO Lab : Galerie Trimestrielle</h1>
        <p>Projets de Design et d'Éloquence — Élèves de 4ème & 5ème</p>
        <div class="financial-badge">💵 Paiement en Espèces Uniquement : 10 000 CFA Réglé</div>
    </header>
    <div class="container">
        <h2 class="section-title">🖼️ Le Musée Numérique des Éléves</h2>
        <main class="museum-grid">
            <article class="project-card">
                <div class="card-content">
                    <span class="badge">Bloc 1: Maquette</span> <span class="cash-status">10 000 CFA Espèces Reçu</span>
                    <h2 class="project-title">Analyse Lyrique et Relief 3D</h2>
                    <p class="student-meta">Par : Équipe Alpha (Classe de 5ème)</p>
                    <p class="project-desc">Une déconstruction visuelle des liaisons et des lettres muettes d'une chanson francophone, illustrée par une maquette en carton coloré.</p>
                </div>
            </article>
            <article class="project-card">
                <div class="card-content">
                    <span class="badge">Bloc 2: Éloquence Solo</span> <span class="cash-status">10 000 CFA Espèces Reçu</span>
                    <h2 class="project-title">Les Secrets Techniques du Piano</h2>
                    <p class="student-meta">Par : Cédric (Classe de 4ème)</p>
                    <p class="project-desc">Une présentation mémorisée de 10 minutes, réalisée sans regarder de notes, expliquant le vocabulaire de la musique en français.</p>
                </div>
            </article>
        </main>

        <h2 class="section-title">🗳️ Espace de Vote : Camarades Émulateurs</h2>
        <div class="voting-box">
            <p style="margin-top:0; color:#475569; font-style:italic;">Les élèves utilisent ce panneau pour voter pour les prix de camaraderie, d'esprit d'équipe et d'efforts.</p>
            <div class="vote-item">
                <div class="nominee-info"><h3>Le Grand Prix de la Progression</h3><p>Candidat : Équipe B (Pour avoir surmonté les difficultés initiales de prononciation)</p></div>
                <div><span class="vote-count" id="count-student-progression">0 Vote(s)</span><button class="vote-btn" onclick="castStudentVote('student-progression')">Voter</button></div>
            </div>
            <div class="vote-item">
                <div class="nominee-info"><h3>Le Prix de l'Esprit Sportif</h3><p>Candidat : Équipe Alpha (Aide active apportée aux autres camarades du studio)</p></div>
                <div><span class="vote-count" id="count-student-sportsmanship">0 Vote(s)</span><button class="vote-btn" onclick="castStudentVote('student-sportsmanship')">Voter</button></div>
            </div>
        </div>

        <h2 class="section-title" style="color: var(--purple-teacher);">📋 Espace Évaluation : Corps Enseignant</h2>
        <div class="voting-box teacher-box">
            <p style="margin-top:0; color:#475569; font-style:italic;">Zone réservée aux enseignants. Un mot de passe de vérification académique est requis.</p>
            <div class="vote-item">
                <div class="nominee-info"><h3>L'Ultime MVP Académique L'ÉCHO Lab</h3><p>Nommé : Cédric (Soutenance technique de 10 minutes exécutée entièrement sans fiches)</p></div>
                <div><span class="vote-count" id="count-teacher-mvp">0 Vote(s)</span><button class="vote-btn teacher-btn" onclick="castTeacherVote('teacher-mvp')">Évaluer</button></div>
            </div>
            <div class="vote-item">
                <div class="nominee-info"><h3>Le Prix de l'Intégrité Ivy Standard</h3><p>Nommé : Équipe Alpha (Respect absolu du timing, du nettoyage et des locks)</p></div>
                <div><span class="vote-count" id="count-teacher-integrity">0 Vote(s)</span><button class="vote-btn teacher-btn" onclick="castTeacherVote('teacher-integrity')">Évaluer</button></div>
            </div>
        </div>
        <div class="reset-container"><button class="reset-btn" onclick="resetAllScrutins()">Réinitialiser le scrutin</button></div>
    </div>

    <script>
        const TEACHER_PASSWORD = "VP2026";
        function initCounters() {
            const cats = ['student-progression', 'student-sportsmanship', 'teacher-mvp', 'teacher-integrity'];
            cats.forEach(cat => {
                const saved = localStorage.getItem('echo-log-' + cat) || 0;
                document.getElementById('count-' + cat).innerText = saved + " Vote(s)";
            });
        }
        function castStudentVote(category) {
            let count = parseInt(localStorage.getItem('echo-log-' + category)) || 0;
            count++; localStorage.setItem('echo-log-' + category, count);
            document.getElementById('count-' + category).innerText = count + " Vote(s)";
            alert("Merci ! Ton vote secret de camarade a été comptabilisé.");
        }
        function castTeacherVote(category) {
            const check = prompt("Entrez le mot de passe enseignant :");
            if (check === TEACHER_PASSWORD) {
                let count = parseInt(localStorage.getItem('echo-log-' + category)) || 0;
                count++; localStorage.setItem('echo-log-' + category, count);
                document.getElementById('count-' + category).innerText = count + " Vote(s)";
                alert("Authentification réussie. Votre note de jury a été ajoutée.");
            } else { alert("Erreur : Code incorrect."); }
        }
        function resetAllScrutins() {<img width="227" height="222" alt="images" src="https://github.com/user-attachments/assets/6e167155-849f-466a-86c3-0628e8765d0e" />
<img width="227" height="222" alt="images" src="https://github.com/user-attachments/assets/fde248b8-3bd7-4336-aa2e-900c518b2064" />
<img width="227" height="222" alt="images" src="https://github.com/user-attachments/assets/237821a6-5ef9-4105-9591-e44003a6a635" />

            const check = prompt("Entrez le mot de passe d'administration :");
            if (check === TEACHER_PASSWORD) {
                if (confirm("Voulez-vous effacer définitivement tous les scores ?")) {
                    localStorage.clear(); initCounters(); alert("Registre réinitialisé.");
                }
            } else { alert("Action refusée."); }
        }
        window.onload = initCounters;
    </script>
</body>
</html>


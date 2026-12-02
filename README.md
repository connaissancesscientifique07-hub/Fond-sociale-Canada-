<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fonds Social Canada — Plateforme de Gestion des Fonds</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --navy: #0a192f;
      --navy-light: #112240;
      --teal: #0ea5a4;
      --teal-bright: #14b8a6;
      --canada-red: #d80621;
      --bg: #eef2f6;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      padding-bottom: 3rem;
    }

    /* Barre supérieure */
    header {
      background: linear-gradient(135deg, var(--navy), var(--navy-light));
      color: #ffffff;
      padding: 1.5rem 1.25rem 4rem;
      box-shadow: 0 6px 20px rgba(10, 25, 47, 0.18);
    }

    .header-inner {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.95rem;
    }

    /* Logo Profil Canada */
    .brand-mark {
      position: relative;
      width: 54px;
      height: 54px;
      border-radius: 14px;
      background: #ffffff;
      border: 2px solid var(--canada-red);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 14px rgba(216, 6, 33, 0.35);
      overflow: hidden;
      flex-shrink: 0;
    }

    .brand-mark::before,
    .brand-mark::after {
      content: "";
      position: absolute;
      top: 0;
      bottom: 0;
      width: 11px;
      background: var(--canada-red);
    }

    .brand-mark::before {
      left: 0;
    }

    .brand-mark::after {
      right: 0;
    }

    .brand-mark svg {
      width: 26px;
      height: 26px;
      fill: var(--canada-red);
      z-index: 1;
    }

    .brand h1 {
      font-size: 1.4rem;
      font-weight: 700;
    }

    .brand p {
      font-size: 0.85rem;
      color: #cbd5e1;
    }

    .status-pill {
      background: rgba(20, 184, 166, 0.18);
      border: 1px solid rgba(20, 184, 166, 0.4);
      padding: 0.45rem 0.95rem;
      border-radius: 999px;
      font-size: 0.82rem;
      color: #99f6e4;
      font-weight: 600;
    }

    /* Conteneur principal */
    .container {
      max-width: 1120px;
      margin: -2.6rem auto 0;
      padding: 0 1rem;
    }

    /* Cartes KPI */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .kpi-card {
      background: var(--card);
      border-radius: 14px;
      padding: 1.25rem;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
      border-top: 4px solid var(--teal);
    }

    .kpi-card span {
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--muted);
      letter-spacing: 0.5px;
    }

    .kpi-card h2 {
      font-size: 1.65rem;
      color: var(--navy);
      margin-top: 0.35rem;
    }

    .kpi-card small {
      display: block;
      margin-top: 0.25rem;
      font-size: 0.8rem;
      color: var(--teal);
      font-weight: 600;
    }

    /* Grille de travail */
    .workspace-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    @media (min-width: 860px) {
      .workspace-grid {
        grid-template-columns: 1.15fr 1fr;
      }
    }

    .card {
      background: var(--card);
      border-radius: 14px;
      padding: 1.5rem;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
      border: 1px solid var(--border);
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
      gap: 0.5rem;
    }

    .card-header h3 {
      font-size: 1.15rem;
      color: var(--navy);
    }

    .count-pill {
      background: #f1f5f9;
      color: var(--navy);
      font-size: 0.78rem;
      font-weight: 700;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
    }

    /* Champ de recherche */
    .search-input {
      width: 100%;
      padding: 0.9rem 1rem;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      font-size: 0.98rem;
      margin-bottom: 1rem;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .search-input:focus {
      border-color: var(--teal);
      box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.15);
    }

    /* Liste des membres */
    .members-scroll {
      max-height: 410px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      padding-right: 0.2rem;
    }

    .member-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.85rem 1rem;
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .member-row:hover {
      background: #f0fdfa;
      border-color: var(--teal-bright);
      transform: translateY(-1px);
    }

    .member-meta strong {
      display: block;
      color: var(--navy);
      font-size: 0.96rem;
    }

    .member-meta span {
      font-size: 0.78rem;
      color: var(--muted);
    }

    .btn-open {
      background: var(--navy);
      color: #ffffff;
      border: none;
      padding: 0.5rem 0.9rem;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-open:hover {
      background: var(--teal);
    }

    /* Conteneur Graphique */
    .chart-wrap {
      position: relative;
      height: 250px;
      width: 100%;
    }

    .security-note {
      margin-top: 1.25rem;
      padding: 0.9rem 1rem;
      background: #f8fafc;
      border-left: 3px solid var(--teal);
      border-radius: 6px;
      font-size: 0.83rem;
      color: var(--muted);
    }

    /* Fenêtre Modale PIN */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(10, 25, 47, 0.7);
      display: none;
      place-items: center;
      padding: 1rem;
      z-index: 200;
    }

    .modal-backdrop.show {
      display: grid;
    }

    .modal-card {
      background: #ffffff;
      width: 100%;
      max-width: 410px;
      border-radius: 16px;
      padding: 1.75rem;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.25);
      text-align: center;
    }

    .modal-card h4 {
      color: var(--navy);
      font-size: 1.2rem;
      margin-bottom: 0.3rem;
    }

    .modal-card p {
      color: var(--muted);
      font-size: 0.86rem;
      margin-bottom: 1.2rem;
    }

    .code-field {
      width: 100%;
      padding: 0.85rem;
      font-size: 1.25rem;
      text-align: center;
      letter-spacing: 4px;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      margin-bottom: 0.75rem;
      outline: none;
    }

    .code-field:focus {
      border-color: var(--teal);
    }

    .err-text {
      color: #dc2626;
      font-size: 0.84rem;
      margin-bottom: 0.75rem;
      display: none;
      font-weight: 600;
    }

    .account-box {
      display: none;
      background: #ecfdf5;
      border: 1px solid #6ee7b7;
      border-radius: 12px;
      padding: 1.25rem;
      margin-bottom: 1rem;
    }

    .account-box small {
      color: #065f46;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    .account-box h2 {
      color: #047857;
      font-size: 2rem;
      margin: 0.3rem 0;
    }

    .modal-btns {
      display: flex;
      gap: 0.65rem;
    }

    .modal-btns button {
      flex: 1;
      padding: 0.78rem;
      border: none;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-verify {
      background: var(--teal);
      color: white;
    }

    .btn-close {
      background: #e2e8f0;
      color: var(--text);
    }
  </style>
</head>
<body>

  <header>
    <div class="header-inner">
      <div class="brand">
        <!-- Logo Profil Canada (Drapeau & Feuille d'Érable) -->
        <div class="brand-mark" title="Fonds Social Canada">
          <svg viewBox="0 0 512 512" aria-label="Logo Canada">
            <path d="M256 32l-43 81-49-18 18 99-58-24 12 43-56 19 68 58-15 39 95-12-6 131h28l-6-131 95 12-15-39 68-58-56-19 12-43-58 24 18-99-49 18z"/>
          </svg>
        </div>
        <div>
          <h1>Fonds Social Canada</h1>
          <p>Système de Gestion des Fonds & Comptes Bénéficiaires</p>
        </div>
      </div>
      <div class="status-pill">● Système Actif • 720 Comptes</div>
    </div>
  </header>

  <main class="container">
    <!-- Indicateurs Clés (KPI) -->
    <section class="kpi-grid">
      <div class="kpi-card">
        <span>Total des Comptes du Système</span>
        <h2 id="totalAccounts">720</h2>
        <small>Comptes actifs enregistrés</small>
      </div>
      <div class="kpi-card">
        <span>Devise Principale</span>
        <h2>$ US</h2>
        <small>Dollar Américain (USD)</small>
      </div>
      <div class="kpi-card">
        <span>Contrôle d'Accès</span>
        <h2>Code PIN</h2>
        <small>Authentification individuelle</small>
      </div>
    </section>

    <div class="workspace-grid">
      <!-- Recherche & Répertoire -->
      <section class="card">
        <div class="card-header">
          <h3>Recherche & Liste des Comptes</h3>
          <span class="count-pill" id="resultCount">720 résultats</span>
        </div>
        <input
          type="text"
          id="searchBox"
          class="search-input"
          placeholder="Entrez le nom du titulaire ou l'ID du compte (ex : Alex Price Peter)..."
          autocomplete="off"
        />
        <div class="members-scroll" id="membersContainer"></div>
      </section>

      <!-- Graphique Interactif -->
      <section class="card">
        <div class="card-header">
          <h3>Graphique de Répartition & Évolution</h3>
          <span class="count-pill">2026</span>
        </div>
        <div class="chart-wrap">
          <canvas id="fundsChart"></canvas>
        </div>
        <div class="security-note">
          <strong>Protection du Compte :</strong> Chaque titulaire doit saisir son code secret à 8 chiffres afin de consulter son solde.
        </div>
      </section>
    </div>
  </main>

  <!-- Fenêtre Modale de Vérification PIN -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal-card">
      <h4 id="targetName">Nom du Compte</h4>
      <p id="targetId">ID : #0000</p>

      <div id="authSection">
        <input
          type="password"
          id="pinField"
          class="code-field"
          placeholder="••••••••"
          maxlength="8"
          inputmode="numeric"
        />
        <div class="err-text" id="errText">Ce code ne correspond pas à ce compte.</div>
      </div>

      <div class="account-box" id="accountBox">
        <small>SOLDE DU COMPTE</small>
        <h2 id="targetBalance">$0.00 US</h2>
        <span style="font-size: 0.8rem; color: #065f46;">Accès autorisé ✓</span>
      </div>

      <div class="modal-btns">
        <button class="btn-close" id="closeBtn">Fermer</button>
        <button class="btn-verify" id="verifyBtn">Consulter</button>
      </div>
    </div>
  </div>

  <script>
    // Base de données des comptes (720 comptes au total avec grande variété de personnes)
    const accounts = [
      {
        id: "FSC-0001",
        name: "Alex Price Peter orphelinat",
        pin: "22181741",
        balance: 3713.00
      }
    ];

    const prenoms = [
      "Jean", "Marie", "Pierre", "Sophia", "Marc", "Claire", "David", "Esther",
      "Samuel", "Nathalie", "Lucas", "Sarah", "Daniel", "Ruth", "Kevin", "Laura",
      "Patrick", "Nadège", "Junior", "Stéphanie", "Emmanuel", "Jessica", "Michel", "Rachel",
      "Olivier", "Camille", "Thomas", "Élodie", "Alexandre", "Chloé", "Nicolas", "Amélie",
      "Julien", "Inès", "Mathieu", "Zoé", "Antoine", "Margaux", " Maxime", "Léa",
      " Sébastien", "Manon", "Vincent", "Justine", "Romain", "Océane", "Gabriel", "Audrey",
      "Benoît", "Pauline", "Cédric", "Sabrina", "Guillaume", " Mélanie", "Fabien", "Anaïs"
    ].map(s => s.trim());

    const noms = [
      "Joseph", "Louis", "Charles", "Baptiste", "Pierre", "Paul", "François", "Laurent",
      "Michel", "Saint-Louis", "Desrosiers", "Célestin", "Augustin", "Toussaint", "Beaumont",
      "Étienne", "Germain", "Dorval", "Siméon", "Noël", "Antoine", "Exantus", "Valentin", "Moïse",
      "Tremblay", "Gagnon", "Roy", "Côté", "Bouchard", "Gauthier", "Morin", "Lavoie",
      "Fortin", "Gagné", "Ouellet", "Pelletier", "Bélanger", "Lévesque", "Bergeron", "Leblanc",
      "Paquette", "Girard", "Simard", "Boucher", "Caron", "Beaulieu", "Cloutier", "Dubé",
      "Poirier", "Fournier", "Lapointe", "Mercier", "Thibault", "Renaud", " Pelletier", "Moreau"
    ].map(s => s.trim());

    const suffixes = [
      "", "", "", "Fils", "Aîné", "Jr.", "Centre Espoir", "Fondation Solidaire",
      "Association Jeunesse", "Coopérative Nord", "Maison d'Accueil", ""
    ];

    for (let i = 2; i <= 720; i++) {
      const p = prenoms[(i * 7 + Math.floor(i / 3)) % prenoms.length];
      const n1 = noms[(i * 13 + Math.floor(i / 5)) % noms.length];
      const n2 = noms[(i * 19 + 3) % noms.length];
      const suf = suffixes[(i * 3) % suffixes.length];

      // Vary name formats so each of the 700+ accounts feels distinct
      let fullName = `${p} ${n1}`;
      if (i % 4 === 0 && n1 !== n2) {
        fullName = `${p} ${n1}-${n2}`;
      } else if (i % 7 === 0 && suf) {
        fullName = `${p} ${n1} — ${suf}`;
      } else if (i % 11 === 0) {
        fullName = `${p} ${n1} (${1960 + (i % 45)})`;
      }

      const codeNum = 10000000 + ((i * 7333 + i * 17) % 89999999);
      const safePin = String(codeNum) === "22181741" ? "55443322" : String(codeNum);
      const bal = ((i * 149) % 4200) + 150;

      accounts.push({
        id: `FSC-${String(i).padStart(4, "0")}`,
        name: fullName,
        pin: safePin,
        balance: bal
      });
    }

    const membersContainer = document.getElementById("membersContainer");
    const searchBox = document.getElementById("searchBox");
    const resultCount = document.getElementById("resultCount");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const targetName = document.getElementById("targetName");
    const targetId = document.getElementById("targetId");
    const pinField = document.getElementById("pinField");
    const errText = document.getElementById("errText");
    const accountBox = document.getElementById("accountBox");
    const targetBalance = document.getElementById("targetBalance");
    const authSection = document.getElementById("authSection");
    const verifyBtn = document.getElementById("verifyBtn");
    const closeBtn = document.getElementById("closeBtn");

    let activeAccount = null;

    function renderList(term = "") {
      const q = term.trim().toLowerCase();
      const matches = accounts.filter(acc =>
        acc.name.toLowerCase().includes(q) || acc.id.toLowerCase().includes(q)
      );

      resultCount.textContent = `${matches.length} résultat${matches.length > 1 ? "s" : ""}`;
      membersContainer.innerHTML = "";

      if (!matches.length) {
        membersContainer.innerHTML = `<p style="text-align:center; color:#64748b; padding:1.5rem;">Aucun compte ne correspond à « ${term} ».</p>`;
        return;
      }

      matches.slice(0, 60).forEach(acc => {
        const row = document.createElement("div");
        row.className = "member-row";
        row.innerHTML = `
          <div class="member-meta">
            <strong>${acc.name}</strong>
            <span>ID Compte : ${acc.id}</span>
          </div>
          <button class="btn-open">Voir le Compte</button>
        `;
        row.addEventListener("click", () => openModal(acc));
        membersContainer.appendChild(row);
      });
    }

    function openModal(acc) {
      activeAccount = acc;
      targetName.textContent = acc.name;
      targetId.textContent = `ID Compte : ${acc.id}`;
      pinField.value = "";
      errText.style.display = "none";
      accountBox.style.display = "none";
      authSection.style.display = "block";
      verifyBtn.style.display = "inline-block";
      modalBackdrop.classList.add("show");
      setTimeout(() => pinField.focus(), 100);
    }

    verifyBtn.addEventListener("click", () => {
      if (!activeAccount) return;
      if (pinField.value.trim() === activeAccount.pin) {
        errText.style.display = "none";
        authSection.style.display = "none";
        verifyBtn.style.display = "none";
        targetBalance.textContent = `$${activeAccount.balance.toLocaleString("en-US", {
          minimumFractionDigits: 2,
          maximumFractionDigits: 2
        })} US`;
        accountBox.style.display = "block";
      } else {
        errText.style.display = "block";
      }
    });

    closeBtn.addEventListener("click", () => {
      modalBackdrop.classList.remove("show");
      activeAccount = null;
    });

    searchBox.addEventListener("input", e => renderList(e.target.value));

    // Graphique Chart.js
    const ctx = document.getElementById("fundsChart").getContext("2d");
    new Chart(ctx, {
      type: "bar",
      data: {
        labels: ["Jan", "Fév", "Mar", "Avr", "Mai", "Juin"],
        datasets: [
          {
            label: "Volume des Fonds ($ US)",
            data: [18400, 22900, 21300, 28600, 33200, 38900],
            backgroundColor: "#0ea5a4",
            borderRadius: 8
          },
          {
            label: "Comptes Actifs (x10)",
            data: [52, 56, 59, 64, 68, 72],
            backgroundColor: "#0a192f",
            borderRadius: 8
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: {
            position: "bottom"
          }
        },
        scales: {
          y: {
            beginAtZero: true
          }
        }
      }
    });

    renderList();
  </script>
</body>
</html>

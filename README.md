<!DOCTYPE html>  <html lang="ht">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Fond sociale Canada — Platfòm Jesyon Fon</title>  
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>  
  <style>  
    :root {  
      --navy: #0a192f;  
      --navy-light: #112240;  
      --teal: #0ea5a4;  
      --teal-bright: #14b8a6;  
      --bg: #eef2f6;  
      --card: #ffffff;  
      --text: #0f172a;  
      --muted: #64748b;  
      --border: #e2e8f0;  
    }  * {  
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

/* Top Navbar */  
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
  gap: 0.9rem;  
}  

.brand-mark {  
  width: 48px;  
  height: 48px;  
  border-radius: 12px;  
  background: linear-gradient(135deg, var(--teal), #2563eb);  
  display: grid;  
  place-items: center;  
  font-weight: 800;  
  font-size: 1.15rem;  
  letter-spacing: 0.5px;  
  box-shadow: 0 4px 12px rgba(20, 184, 166, 0.35);  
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

/* Main Container */  
.container {  
  max-width: 1120px;  
  margin: -2.6rem auto 0;  
  padding: 0 1rem;  
}  

/* KPI Cards */  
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

/* Layout Grid */  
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

/* Search Input */  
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

/* Members List */  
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

/* Chart Box */  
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

/* PIN Modal */  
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
<body>    <header>  
    <div class="header-inner">  
      <div class="brand">  
        <div class="brand-mark">FSC</div>  
        <div>  
          <h1>Fond sociale Canada</h1>  
          <p>Sistèm Jesyon Fon & Kont Benefisyè</p>  
        </div>  
      </div>  
      <div class="status-pill">● Sistèm Aktif • 720 Kont</div>  
    </div>  
  </header>    <main class="container">  
    <!-- KPI -->  
    <section class="kpi-grid">  
      <div class="kpi-card">  
        <span>Kont Total Nan Sistèm nan</span>  
        <h2 id="totalAccounts">720</h2>  
        <small>Kont aktif anrejistre</small>  
      </div>  
      <div class="kpi-card">  
        <span>Deviz Prensipal</span>  
        <h2>$ US</h2>  
        <small>Dola Ameriken (USD)</small>  
      </div>  
      <div class="kpi-card">  
        <span>Kontwòl Aksè</span>  
        <h2>Kòd PIN</h2>  
        <small>Otantifikasyon endividyèl</small>  
      </div>  
    </section>  <div class="workspace-grid">  
  <!-- Search & Directory -->  
  <section class="card">  
    <div class="card-header">  
      <h3>Rechèch & Lis Kont</h3>  
      <span class="count-pill" id="resultCount">720 rezilta</span>  
    </div>  
    <input  
      type="text"  
      id="searchBox"  
      class="search-input"  
      placeholder="Tape non moun nan oswa ID kont lan (ex: Alex Price Peter)..."  
      autocomplete="off"  
    />  
    <div class="members-scroll" id="membersContainer"></div>  
  </section>  

  <!-- Interactive Chart -->  
  <section class="card">  
    <div class="card-header">  
      <h3>Grafik Repatisyon & Evolisyon</h3>  
      <span class="count-pill">2026</span>  
    </div>  
    <div class="chart-wrap">  
      <canvas id="fundsChart"></canvas>  
    </div>  
    <div class="security-note">  
      <strong>Pwoteksyon Kont :</strong> Chak titilè kont dwe antre kòd sekrè 8 chif li pou li ka konsilte balans li.  
    </div>  
  </section>  
</div>

  </main>    <!-- PIN Verification Modal -->    <div class="modal-backdrop" id="modalBackdrop">  
    <div class="modal-card">  
      <h4 id="targetName">Non Kont</h4>  
      <p id="targetId">ID : #0000</p>  <div id="authSection">  
    <input  
      type="password"  
      id="pinField"  
      class="code-field"  
      placeholder="••••••••"  
      maxlength="8"  
      inputmode="numeric"  
    />  
    <div class="err-text" id="errText">Kòd sa a pa koresponn ak kont sa a.</div>  
  </div>  

  <div class="account-box" id="accountBox">  
    <small>MONTAN SOU KONT LAN</small>  
    <h2 id="targetBalance">$0.00 US</h2>  
    <span style="font-size: 0.8rem; color: #065f46;">Aksè otorize ✓</span>  
  </div>  

  <div class="modal-btns">  
    <button class="btn-close" id="closeBtn">Fèmen</button>  
    <button class="btn-verify" id="verifyBtn">Konsilte</button>  
  </div>  
</div>

  </div>    <script>  
    // Baz done kont yo (720 kont total)  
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
      "Patrick", "Nadège", "Junior", "Stéphanie", "Emmanuel", "Jessica", "Michel", "Rachel"  
    ];  
  
    const noms = [  
      "Joseph", "Louis", "Charles", "Baptiste", "Pierre", "Paul", "François", "Laurent",  
      "Michel", "Saint-Louis", "Desrosiers", "Célestin", "Augustin", "Toussaint", "Beaumont",  
      "Étienne", "Germain", "Dorval", "Siméon", "Noël", "Antoine", "Exantus", "Valentin", "Moïse"  
    ];  
  
    for (let i = 2; i <= 720; i++) {  
      const p = prenoms[(i * 5) % prenoms.length];  
      const n = noms[(i * 11) % noms.length];  
      const codeNum = 10000000 + ((i * 7333) % 89999999);  
      const safePin = String(codeNum) === "22181741" ? "55443322" : String(codeNum);  
      const bal = ((i * 149) % 4200) + 150;  
  
      accounts.push({  
        id: `FSC-${String(i).padStart(4, "0")}`,  
        name: `${p} ${n} ${i}`,  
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
  
      resultCount.textContent = `${matches.length} rezilta`;  
      membersContainer.innerHTML = "";  
  
      if (!matches.length) {  
        membersContainer.innerHTML = `<p style="text-align:center; color:#64748b; padding:1.5rem;">Pa gen okenn kont ki koresponn ak "${term}".</p>`;  
        return;  
      }  
  
      matches.slice(0, 35).forEach(acc => {  
        const row = document.createElement("div");  
        row.className = "member-row";  
        row.innerHTML = `  
          <div class="member-meta">  
            <strong>${acc.name}</strong>  
            <span>ID Kont : ${acc.id}</span>  
          </div>  
          <button class="btn-open">Wè Kont</button>  
        `;  
        row.addEventListener("click", () => openModal(acc));  
        membersContainer.appendChild(row);  
      });  
    }  
  
    function openModal(acc) {  
      activeAccount = acc;  
      targetName.textContent = acc.name;  
      targetId.textContent = `ID Kont : ${acc.id}`;  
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
  
    // Grafik Chart.js  
    const ctx = document.getElementById("fundsChart").getContext("2d");  
    new Chart(ctx, {  
      type: "bar",  
      data: {  
        labels: ["Jan", "Fev", "Mas", "Avr", "Me", "Jen"],  
        datasets: [  
          {  
            label: "Volim Fon ($ US)",  
            data: [18400, 22900, 21300, 28600, 33200, 38900],  
            backgroundColor: "#0ea5a4",  
            borderRadius: 8  
          },  
          {  
            label: "Kont Aktif (x10)",  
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
  </script>  </body>  
</html>  
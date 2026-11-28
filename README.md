# dhruvgupta0131-ops.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CampusPulse | Discover Opportunities</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.49.4/dist/umd/supabase.min.js"></script>

<style>
:root {
  --bg:#f5f5ff;
  --card:#ffffff;
  --text:#20213a;
  --muted:#85869e;
  --border:#e9e8f3;
  --primary:#6555e9;
  --soft:#efedff;
  --shadow:0 5px 25px rgba(50,40,120,.06);
}
.dark {
  --bg:#111222;
  --card:#1b1c31;
  --text:#f2f1ff;
  --muted:#a2a1bc;
  --border:#303149;
  --primary:#9285ff;
  --soft:#292644;
}
* {box-sizing:border-box}
body {
  margin:0;
  font-family:'Plus Jakarta Sans',sans-serif;
  background:var(--bg);
  color:var(--text);
  transition:.2s;
}
button,input,select {font:inherit}
button {cursor:pointer}

.navbar {
  height:72px;
  background:var(--card);
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 5%;
  position:sticky;
  top:0;
  z-index:20;
}
.logo {display:flex;align-items:center;gap:10px;font-size:21px;font-weight:800}
.logo-icon {
  background:linear-gradient(135deg,#6655ed,#a34eea);
  color:white;padding:9px 12px;border-radius:12px;
}
.logo span:last-child {color:var(--primary)}
.nav-right {display:flex;align-items:center;gap:17px}
.icon-btn {
  border:1px solid var(--border);
  background:var(--card);
  color:var(--text);
  padding:10px 13px;
  border-radius:12px;
}
.avatar {
  width:40px;height:40px;border-radius:50%;
  background:linear-gradient(135deg,#6655ed,#bd69e9);
  color:white;border:0;font-weight:800;
}
.profile-wrap {position:relative}
.profile-popup {
  display:none;position:absolute;right:0;top:52px;
  width:270px;background:var(--card);
  border:1px solid var(--border);
  border-radius:16px;padding:19px;
  box-shadow:var(--shadow);z-index:30;
}
.profile-popup.show {display:block}
.profile-popup h3 {margin:0 0 12px}
.profile-popup p {font-size:12px;color:var(--muted);margin:10px 0}
.profile-popup strong {color:var(--text)}
.profile-popup button {width:100%;margin-top:12px}

.container {max-width:1450px;margin:auto;padding:27px 4%}
.welcome {
  display:flex;justify-content:space-between;
  align-items:center;margin-bottom:25px;
}
.welcome h2 {font-size:25px;margin:0 0 6px}
.welcome p {color:var(--muted);margin:0;font-size:13px}

.stats {
  display:grid;grid-template-columns:repeat(2,1fr);
  gap:15px;margin-bottom:25px;
}
.stat {
  background:var(--card);border:1px solid var(--border);
  padding:17px;border-radius:17px;box-shadow:var(--shadow);
  transition:.2s;
}
.stat.clickable {cursor:pointer}
.stat.clickable:hover,.stat.active {border-color:var(--primary)}
.stat.active {background:var(--soft)}
.stat small {color:var(--muted)}
.stat h2 {margin:8px 0 0;font-size:25px}

.layout {
  display:grid;
  grid-template-columns:255px minmax(0,1fr);
  gap:22px;
  height:calc(100vh - 300px);
  min-height:450px;
}
.sidebar,.feed {
  background:var(--card);
  border:1px solid var(--border);
  border-radius:19px;
  min-height:0;
  box-shadow:var(--shadow);
}
.sidebar {display:flex;flex-direction:column;overflow:hidden}
.side-heading {
  padding:20px 19px 12px;
  font-size:13px;font-weight:800;
}
.category-list {
  overflow-y:auto;
  padding:0 12px 15px;
  flex:1;
}
.category {
  display:flex;align-items:center;gap:11px;
  width:100%;text-align:left;
  padding:12px 13px;margin:3px 0;
  border:0;background:transparent;
  border-radius:11px;color:var(--muted);
  font-size:12px;font-weight:600;
}
.category:hover,.category.active {
  background:var(--soft);color:var(--primary);
}
.cat-icon {font-size:16px;width:20px}

.feed {
  display:flex;flex-direction:column;
  overflow:hidden;
}
.feed.zoomed {
  position:fixed;
  inset:16px;
  z-index:50;
  height:auto;
  box-shadow:0 18px 50px rgba(15,15,40,.35);
}
.feed-header {
  padding:19px 20px 14px;
  border-bottom:1px solid var(--border);
}
.feed-title-row {
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
  margin-bottom:15px;
}
.feed-header h3 {margin:0;font-size:17px}
.zoom-btn {
  border:1px solid var(--border);
  background:var(--card);color:var(--text);
  border-radius:10px;padding:7px 12px;
  font-size:12px;font-weight:700;
  display:inline-flex;align-items:center;gap:6px;
}
.zoom-btn:hover,.zoom-btn.active {background:var(--soft);color:var(--primary)}
.search-row {display:flex;align-items:center;gap:9px}
.search-box {
  display:flex;align-items:center;gap:8px;
  background:var(--bg);border:1px solid var(--border);
  border-radius:11px;padding:0 12px;
  width:min(480px,65%);
}
.search-box input {
  width:100%;padding:12px 0;border:0;
  outline:none;background:transparent;color:var(--text);
  font-size:12px;
}
.filter-btn {
  border:1px solid var(--border);
  background:var(--card);color:var(--text);
  border-radius:11px;padding:11px 15px;
  font-size:12px;font-weight:700;
}
.filter-btn:hover {background:var(--soft);color:var(--primary)}

.filter-panel {
  display:none;
  margin-top:13px;padding:15px;
  background:var(--bg);border:1px solid var(--border);
  border-radius:13px;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:12px;
}
.filter-panel.show {display:grid}
.filter-panel label {
  font-size:11px;font-weight:700;display:block;margin-bottom:7px;
}
.filter-panel select {
  width:100%;padding:10px 8px;
  border-radius:9px;border:1px solid var(--border);
  background:var(--card);color:var(--text);
  font-size:11px;outline:none;
}
.clear-btn {
  background:transparent;border:0;color:var(--primary);
  font-size:11px;font-weight:700;margin-top:10px;
}

/* OPPORTUNITY SCROLL */
.opportunity-scroll {
  flex:1;overflow-y:auto;padding:17px 20px 25px;
  min-height:0;
}

/* UPDATED CARD SIZE */
.opportunity {
  border:1px solid var(--border);
  border-radius:16px;
  padding:20px;
  margin-bottom:15px;
  background:var(--card);
  transition:.2s;
}
.opportunity:hover {
  border-color:var(--primary);
  transform:translateY(-2px);
}
.opp-top {display:flex;justify-content:space-between;gap:10px}
.company {font-size:14px;font-weight:800}
.opp-type {font-size:10px;color:var(--muted);margin-top:5px}
.save {
  background:transparent;border:0;font-size:19px;color:var(--muted);
}
.opp-title {font-size:16px;font-weight:800;margin:15px 0 9px}
.opp-desc {
  font-size:12px;
  color:var(--muted);
  line-height:1.85;
  margin-top:9px;
}
.tags {display:flex;flex-wrap:wrap;gap:8px;margin:15px 0}
.tag {
  background:var(--soft);color:var(--primary);
  padding:7px 10px;border-radius:8px;font-size:10px;
  font-weight:700;
}
.tag.paid {background:#e5f8ed;color:#18864c}
.tag.unpaid {background:#fff0e6;color:#c47736}
.opp-bottom {
  border-top:1px solid var(--border);
  padding-top:13px;margin-top:14px;
  display:flex;justify-content:space-between;
  align-items:center;gap:10px;
}
.deadline {font-size:10px;color:var(--muted)}
.apply {
  background:linear-gradient(135deg,#6655ed,#9554df);
  color:white;border:0;border-radius:9px;
  padding:9px 16px;font-size:11px;font-weight:700;
}
.empty {text-align:center;padding:60px 15px;color:var(--muted)}
.empty h3 {color:var(--text)}

/* LOGIN */
.auth {
  min-height:calc(100vh - 72px);
  display:grid;place-items:center;padding:25px;
}
.auth-card {
  width:min(440px,100%);background:var(--card);
  padding:30px;border:1px solid var(--border);
  border-radius:22px;box-shadow:var(--shadow);
}
.auth-card h2 {margin:0 0 8px}
.auth-card p {color:var(--muted);font-size:12px}
.auth-card input,.auth-card select {
  width:100%;padding:13px;margin:7px 0;
  border:1px solid var(--border);border-radius:10px;
  background:var(--bg);color:var(--text);outline:none;
}
.auth-card button {width:100%;padding:13px;margin-top:12px}
.auth-error {
  margin-top:10px;padding:10px 12px;border-radius:10px;
  background:#ffe9ea;color:#b42318;font-size:12px;font-weight:600;
}
.auth-info {
  margin-top:10px;padding:10px 12px;border-radius:10px;
  background:#e5f8ed;color:#18864c;font-size:12px;font-weight:600;
}
.primary-btn {
  background:linear-gradient(135deg,#6655ed,#9554df);
  color:white;border:0;border-radius:10px;font-weight:800;
}
.auth-tabs {display:flex;gap:10px;margin:20px 0}
.auth-tabs button {
  background:var(--bg);border:1px solid var(--border);
  color:var(--muted);border-radius:9px;
}
.auth-tabs button.active {background:var(--soft);color:var(--primary)}
.hidden {display:none!important}

@media(max-width:800px) {
  .container {padding:20px 3%}
  .layout {grid-template-columns:190px minmax(0,1fr);gap:10px}
  .stats {gap:8px}
  .stat {padding:12px}
}
@media(max-width:600px) {
  .layout {display:flex;flex-direction:column;height:auto}
  .sidebar {height:175px;flex-shrink:0}
  .category-list {display:flex;overflow-x:auto;overflow-y:hidden}
  .category {width:auto;white-space:nowrap}
  .feed {height:650px}
  .stats {grid-template-columns:1fr 1fr}
  .filter-panel {grid-template-columns:1fr}
  .welcome h2 {font-size:19px}
}
</style>
</head>

<body>

<header class="navbar">
  <div class="logo">
    <span class="logo-icon">ϟ</span>
    Campus<span>Pulse</span>
  </div>
  <div class="nav-right">
    <button class="icon-btn" onclick="toggleTheme()">☾</button>
    <div class="profile-wrap hidden" id="profileWrap">
      <button class="avatar" id="avatar" onclick="toggleProfile()">S</button>
      <div class="profile-popup" id="profilePopup">
        <h3>Student Profile</h3>
        <p>Name: <strong id="pName"></strong></p>
        <p>Email: <strong id="pEmail"></strong></p>
        <p>University: <strong id="pUniversity"></strong></p>
        <p>Stream: <strong id="pBranch"></strong></p>
        <p>Year: <strong id="pYear"></strong></p>
        <button class="primary-btn" onclick="logout()">Sign Out</button>
      </div>
    </div>
  </div>
</header>

<!-- AUTHENTICATION -->
<section class="auth" id="auth">
  <div class="auth-card">
    <h2>Welcome to CampusPulse</h2>
    <p>Discover opportunities. Build your future.</p>

    <div class="auth-tabs">
      <button class="active" id="signTab" onclick="showAuth('signin')">Sign In</button>
      <button id="createTab" onclick="showAuth('create')">Create Account</button>
    </div>

    <div class="auth-error hidden" id="authError"></div>
    <div class="auth-info hidden" id="authInfo"></div>

    <form id="signinForm">
      <input id="loginEmail" type="email" placeholder="Email address" required>
      <input id="loginPassword" type="password" placeholder="Password" required>
      <button class="primary-btn" id="signinBtn">Sign In</button>
    </form>

    <form id="createForm" class="hidden">
      <input id="fullName" placeholder="Full Name" required>
      <input id="newEmail" type="email" placeholder="Email address" required>
      <input id="newPassword" type="password" placeholder="Create Password" required>
      <input id="university" placeholder="University / Institution" required>
      <select id="signupBranch" required></select>
      <select id="signupYear" required>
        <option value="">Select Academic Year</option>
        <option>Year 1</option><option>Year 2</option>
        <option>Year 3</option><option>Year 4</option>
      </select>
      <button class="primary-btn" id="createBtn">Create Account</button>
    </form>
    <p style="text-align:center;margin-top:18px">
      Your next opportunity starts here.
    </p>
  </div>
</section>

<!-- DASHBOARD -->
<main class="container hidden" id="dashboard">

  <section class="welcome">
    <div>
      <h2>Welcome back, <span id="studentName">Student</span> 👋</h2>
      <p id="studentDetails">Explore opportunities made for your future.</p>
    </div>
  </section>

  <section class="stats">
    <div class="stat"><small>Available Opportunities</small><h2 id="totalCount">0</h2></div>
    <div class="stat clickable" id="savedStatCard" onclick="toggleSavedView()" title="Click to view saved opportunities"><small>Saved Opportunities (Click to view)</small><h2 id="savedCount">0</h2></div>
  </section>

  <section class="layout">

    <aside class="sidebar">
      <div class="side-heading">DISCOVER</div>
      <div class="category-list" id="categoryList"></div>
    </aside>

    <section class="feed">
      <div class="feed-header">
        <div class="feed-title-row">
          <h3 id="feedTitle">All Opportunities</h3>
          <button class="zoom-btn" id="zoomBtn" onclick="toggleFeedZoom()" title="Zoom / Focus on opportunities">⤢ Zoom</button>
        </div>

        <div class="search-row">
          <div class="search-box">
            <span>⌕</span>
            <input id="searchInput" placeholder="Search opportunities, grants, hackathons...">
          </div>
          <button class="filter-btn" onclick="toggleFilters()">☷ Filter</button>
        </div>

        <div class="filter-panel" id="filterPanel">
          <div>
            <label>STREAM / BRANCH</label>
            <select id="streamFilter" onchange="renderOpportunities()">
              <option value="All">All Engineering Streams</option>
            </select>
          </div>

          <div>
            <label>ELIGIBILITY YEAR</label>
            <select id="yearFilter" onchange="renderOpportunities()">
              <option value="All">All Years</option>
              <option value="Year 1">Year 1</option>
              <option value="Year 2">Year 2</option>
              <option value="Year 3">Year 3</option>
              <option value="Year 4">Year 4</option>
            </select>
          </div>

          <div>
            <label>PAYMENT TYPE</label>
            <select id="paymentFilter" onchange="renderOpportunities()">
              <option value="All">Paid & Unpaid</option>
              <option value="Paid">Paid</option>
              <option value="Unpaid">Unpaid</option>
            </select>
          </div>
        </div>

        <button class="clear-btn" onclick="clearFilters()">Clear all filters ↺</button>
      </div>

      <div class="opportunity-scroll" id="opportunityScroll">
        <div id="opportunityList"></div>
      </div>
    </section>
  </section>
</main>

<script>

// ALL B.TECH STREAMS
const branches = [
 "Computer Science & Engineering (CSE)",
 "Information Technology (IT)",
 "Artificial Intelligence & Machine Learning (AI/ML)",
 "Data Science","Cyber Security",
 "Electronics & Communication Engineering (ECE)",
 "Electrical Engineering (EE)",
 "Electrical & Electronics Engineering (EEE)",
 "Mechanical Engineering","Civil Engineering",
 "Chemical Engineering","Biotechnology",
 "Aerospace Engineering","Automobile Engineering",
 "Mechatronics Engineering","Biomedical Engineering",
 "Engineering Physics","Other Engineering"
];

const categories = [
 ["All Opportunities","✦"],
 ["Research & Labs","🔬"],
 ["Open Source","⌘"],
 ["Hackathons","💻"],
 ["Early Talent","🚀"],
 ["Scholarships","🎓"],
 ["Training & Bootcamps","📚"],
 ["Bug Bounty & CTF","🛡"],
 ["Startup & Grants","💡"],
 ["Internships","💼"]
];

// OPPORTUNITY DATABASE (80 per category = 720 total)
// Details are illustrative. Verify actual eligibility and payment
// on the official opportunity website before applying.

const opportunities = [
  {
    "company": "IIT Research",
    "title": "Undergraduate Research Programme",
    "category": "Research & Labs",
    "desc": "Explore research opportunities at leading academic institutions. Work with faculty members, assist in experiments, explore engineering problems and gain exposure to academic research and innovation.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students; institute-specific criteria",
    "mode": "On-campus / Varies",
    "duration": "Varies by programme",
    "deadline": "Check official institute website",
    "link": "https://www.iitd.ac.in/"
  },
  {
    "company": "ISRO",
    "title": "Engineering Research Opportunities",
    "category": "Research & Labs",
    "desc": "Explore student learning and research-related opportunities connected with space science, satellite technology, electronics, computing and engineering. Check individual programmes for eligibility and application details.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Programme-specific academic criteria",
    "mode": "Varies",
    "duration": "Varies",
    "deadline": "Check official website",
    "link": "https://www.isro.gov.in/"
  },
  {
    "company": "IIT Bombay",
    "title": "IITB Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Work with IIT Bombay faculty on cutting-edge research projects across engineering, computing, and sciences. Selected fellows collaborate directly with research labs on campus.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top-performing undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://www.iitb.ac.in/"
  },
  {
    "company": "IIT Madras",
    "title": "IITM Summer Fellowship Programme",
    "category": "Research & Labs",
    "desc": "Two-month residential research fellowship at IIT Madras designed to enhance awareness and interest in high-quality academic research among young engineering students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "3rd-year B.Tech / B.E. students",
    "mode": "On-campus",
    "duration": "2 months",
    "deadline": "Annual (Mar)",
    "link": "https://sfp.iitm.ac.in/"
  },
  {
    "company": "IIT Kanpur",
    "title": "SURGE Research Programme",
    "category": "Research & Labs",
    "desc": "Students-Undergraduate Research Graduate Excellence (SURGE) at IIT Kanpur enables students to undertake mentored research projects across engineering departments.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students from any institute",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://surge.iitk.ac.in/"
  },
  {
    "company": "IIT Roorkee",
    "title": "SPARK Summer Research Internship",
    "category": "Research & Labs",
    "desc": "IIT Roorkee's SPARK programme offers weekly stipends and accommodation to bright undergraduates working on research problems with institute faculty.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year undergraduates",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://spark.iitr.ac.in/"
  },
  {
    "company": "IIT Guwahati",
    "title": "Summer Research Fellowship",
    "category": "Research & Labs",
    "desc": "Departmental summer research internships at IIT Guwahati covering AI, VLSI, fluid mechanics, biotechnology, and sustainable materials.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate engineering students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Mar)",
    "link": "https://www.iitg.ac.in/"
  },
  {
    "company": "IIT Kharagpur",
    "title": "Undergraduate Research & Summer Projects",
    "category": "Research & Labs",
    "desc": "Engage in mentored lab research across aerospace, computer science, robotics, and energy systems at IIT Kharagpur.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students with strong CGPA",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitkgp.ac.in/"
  },
  {
    "company": "IIT Hyderabad",
    "title": "SURE Summer Undergraduate Research",
    "category": "Research & Labs",
    "desc": "IIT Hyderabad's SURE programme invites external undergraduate students to spend the summer working in advanced research laboratories.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Non-IIT Hyderabad B.Tech students",
    "mode": "On-campus",
    "duration": "1-2 months",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://iith.ac.in/"
  },
  {
    "company": "IIT Gandhinagar",
    "title": "SRIP Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Summer Research Internship Program at IIT Gandhinagar pairs students with faculty mentors for hands-on research and weekly research seminars.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & master's students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Mar)",
    "link": "https://srip.iitgn.ac.in/"
  },
  {
    "company": "IIT Indore",
    "title": "Undergraduate Research Fellowship",
    "category": "Research & Labs",
    "desc": "Participate in summer research across astronomy, materials science, computer science, and mechanical engineering at IIT Indore.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus / Hybrid",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iiti.ac.in/"
  },
  {
    "company": "IIT (BHU) Varanasi",
    "title": "Summer Research Programme",
    "category": "Research & Labs",
    "desc": "Conduct experimental and computational research with IIT (BHU) faculty in mining, metallurgy, electronics, and computer engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering undergraduates",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitbhu.ac.in/"
  },
  {
    "company": "IIT Ropar",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Work in IIT Ropar labs on computer vision, biomedical devices, smart grids, and sustainable civil engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech / B.E. students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://www.iitrpr.ac.in/"
  },
  {
    "company": "IIT Patna",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Mentored research projects at IIT Patna in NLP, cybersecurity, power systems, and mechanical design.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Apr)",
    "link": "https://www.iitp.ac.in/"
  },
  {
    "company": "IIT Mandi",
    "title": "Summer Research in Himalayas",
    "category": "Research & Labs",
    "desc": "Collaborate with IIT Mandi faculty on robotics, bio-engineering, AI, and mountain sustainability research.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitmandi.ac.in/"
  },
  {
    "company": "IIT Jodhpur",
    "title": "Summer Research & Innovation",
    "category": "Research & Labs",
    "desc": "Hands-on research opportunities at IIT Jodhpur across autonomous systems, smart healthcare, and AR/VR.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitj.ac.in/"
  },
  {
    "company": "IIT Tirupati",
    "title": "Undergraduate Summer Research",
    "category": "Research & Labs",
    "desc": "Research internships with IIT Tirupati faculty across civil, electrical, mechanical, and computer science labs.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iittp.ac.in/"
  },
  {
    "company": "IIT Palakkad",
    "title": "Summer Research Programme",
    "category": "Research & Labs",
    "desc": "Gain research exposure at IIT Palakkad working on embedded systems, data science, and structural engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://iitpkd.ac.in/"
  },
  {
    "company": "IIT Bhilai",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Work with faculty mentors at IIT Bhilai on mechatronics, data analytics, and VLSI design.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitbhilai.ac.in/"
  },
  {
    "company": "IIT Goa",
    "title": "Research & Lab Exposure",
    "category": "Research & Labs",
    "desc": "Summer research projects at IIT Goa covering machine learning, thermal engineering, and power electronics.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://iitgoa.ac.in/"
  },
  {
    "company": "IIT Jammu",
    "title": "Undergraduate Research Internship",
    "category": "Research & Labs",
    "desc": "Collaborate on applied research projects in materials, cybersecurity, and smart infrastructure at IIT Jammu.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitjammu.ac.in/"
  },
  {
    "company": "IIT Dharwad",
    "title": "Summer Research Projects",
    "category": "Research & Labs",
    "desc": "Engage with IIT Dharwad research groups in robotics, signal processing, and computational engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iitdh.ac.in/"
  },
  {
    "company": "IISc Bengaluru",
    "title": "Summer Research & IASc-INSA-NASI",
    "category": "Research & Labs",
    "desc": "Conduct cutting-edge scientific and engineering research at the Indian Institute of Science, Bengaluru.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "IASc-INSA-NASI or departmental selection",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Nov-Jan)",
    "link": "https://iisc.ac.in/"
  },
  {
    "company": "IASc-INSA-NASI",
    "title": "Science Academies Summer Research Fellowship",
    "category": "Research & Labs",
    "desc": "Joint fellowship by the three Indian Science Academies placing students with leading scientists and engineers across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / B.Sc / M.Sc students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Nov)",
    "link": "https://webjapps.ias.ac.in/"
  },
  {
    "company": "TIFR Mumbai",
    "title": "Visiting Students' Research Programme (VSRP)",
    "category": "Research & Labs",
    "desc": "Tata Institute of Fundamental Research hosts VSRP for undergraduates in physics, computer science, and systems biology.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Engineering Physics",
      "Biotechnology"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduates in science/engineering",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Jan)",
    "link": "https://www.tifr.res.in/"
  },
  {
    "company": "DRDO",
    "title": "Defence Research Internship Scheme",
    "category": "Research & Labs",
    "desc": "Research training and project work across DRDO laboratories in aerodynamics, radar, cryptography, and materials.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian engineering undergraduates",
    "mode": "On-campus",
    "duration": "4-24 weeks",
    "deadline": "Check specific DRDO lab",
    "link": "https://www.drdo.gov.in/"
  },
  {
    "company": "BARC",
    "title": "Bhabha Atomic Research Centre Project Work",
    "category": "Research & Labs",
    "desc": "Undergraduate project training at BARC in nuclear engineering, instrumentation, robotics, and computational physics.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Final/pre-final year B.Tech students",
    "mode": "On-campus",
    "duration": "2-6 months",
    "deadline": "Check official portal",
    "link": "https://www.barc.gov.in/"
  },
  {
    "company": "CSIR",
    "title": "CSIR Summer Research Training Programme",
    "category": "Research & Labs",
    "desc": "Pan-India research training across 38 CSIR laboratories covering chemical, biological, physical, and engineering sciences.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate & postgraduate students",
    "mode": "Hybrid / On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (May)",
    "link": "https://www.csir.res.in/"
  },
  {
    "company": "IIIT Hyderabad",
    "title": "SRIP & Research Labs Internship",
    "category": "Research & Labs",
    "desc": "Work in renowned IIIT-H labs such as CVIT, LTRC, and Robotics Research Center on AI, vision, and systems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong programming & math background",
    "mode": "On-campus / Hybrid",
    "duration": "8-12 weeks",
    "deadline": "Rolling / Summer",
    "link": "https://www.iiit.ac.in/"
  },
  {
    "company": "IIIT Delhi",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Collaborate with IIIT-Delhi faculty in machine learning, human-centered design, cybersecurity, and computational biology.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus / Hybrid",
    "duration": "8 weeks",
    "deadline": "Annual (Mar)",
    "link": "https://www.iiitd.ac.in/"
  },
  {
    "company": "IIIT Bangalore",
    "title": "Summer Research Programme",
    "category": "Research & Labs",
    "desc": "Explore research in data science, networking, embedded systems, and digital society at IIIT Bangalore.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.iiitb.ac.in/"
  },
  {
    "company": "NIT Trichy",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Conduct engineering research with NIT Tiruchirappalli faculty across core and computing departments.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "External & internal B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Apr)",
    "link": "https://www.nitt.edu/"
  },
  {
    "company": "NIT Surathkal",
    "title": "NITK Summer Research",
    "category": "Research & Labs",
    "desc": "Research training in marine engineering, AI, power systems, and chemical processes at NITK Surathkal.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Apr)",
    "link": "https://www.nitk.ac.in/"
  },
  {
    "company": "NIT Warangal",
    "title": "Summer Research Internship",
    "category": "Research & Labs",
    "desc": "Work with NIT Warangal faculty on structural dynamics, VLSI, software engineering, and renewable energy.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nitw.ac.in/"
  },
  {
    "company": "NIT Rourkela",
    "title": "Summer Research Fellowship",
    "category": "Research & Labs",
    "desc": "Research internships at NIT Rourkela across metallurgy, ceramic engineering, biotech, and computer science.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://www.nitrkl.ac.in/"
  },
  {
    "company": "NIT Calicut",
    "title": "Summer Research Projects",
    "category": "Research & Labs",
    "desc": "Explore laboratory research in robotics, nanotechnology, and civil infrastructure at NIT Calicut.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nitc.ac.in/"
  },
  {
    "company": "MNNIT Allahabad",
    "title": "Summer Training & Research",
    "category": "Research & Labs",
    "desc": "Undergraduate research projects in mechanical design, power electronics, and software systems at MNNIT.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6 weeks",
    "deadline": "Check official website",
    "link": "https://www.mnnit.ac.in/"
  },
  {
    "company": "JNCASR Bengaluru",
    "title": "Summer Research Fellowship Programme",
    "category": "Research & Labs",
    "desc": "Jawaharlal Nehru Centre for Advanced Scientific Research offers fellowships in materials, chemistry, and engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / B.Sc students",
    "mode": "On-campus",
    "duration": "2 months",
    "deadline": "Annual (Nov)",
    "link": "https://www.jncasr.ac.in/"
  },
  {
    "company": "Raman Research Institute",
    "title": "Visiting Student Programme",
    "category": "Research & Labs",
    "desc": "Research opportunities in astrophysics, quantum optics, soft condensed matter, and signal processing at RRI.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Engineering Physics",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & master's students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.rri.res.in/"
  },
  {
    "company": "Saha Institute of Nuclear Physics",
    "title": "Summer Students' Programme",
    "category": "Research & Labs",
    "desc": "Conduct experimental and theoretical physics and instrumentation research at SINP Kolkata.",
    "streams": [
      "Engineering Physics",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / M.Sc students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://www.saha.ac.in/"
  },
  {
    "company": "IUCAA Pune",
    "title": "Vacation Students' Programme",
    "category": "Research & Labs",
    "desc": "Inter-University Centre for Astronomy and Astrophysics hosts undergraduates for astronomy, data analysis, and instrumentation.",
    "streams": [
      "Engineering Physics",
      "Computer Science & Engineering (CSE)",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year undergraduates",
    "mode": "On-campus",
    "duration": "7 weeks",
    "deadline": "Annual (Jan)",
    "link": "https://www.iucaa.in/"
  },
  {
    "company": "NCBS Bengaluru",
    "title": "Undergraduate Research & Internships",
    "category": "Research & Labs",
    "desc": "National Centre for Biological Sciences offers interdisciplinary research in computational biology and bio-imaging.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Life sciences & bioengineering students",
    "mode": "On-campus",
    "duration": "8-12 weeks",
    "deadline": "Check official website",
    "link": "https://www.ncbs.res.in/"
  },
  {
    "company": "Bose Institute",
    "title": "Summer Research Training",
    "category": "Research & Labs",
    "desc": "Research exposure in biophysics, bioinformatics, and physical sciences at Bose Institute Kolkata.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Engineering Physics"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.jcbose.ac.in/"
  },
  {
    "company": "IMSc Chennai",
    "title": "Summer Research Programme",
    "category": "Research & Labs",
    "desc": "Institute of Mathematical Sciences offers summer research in theoretical computer science, algorithms, and physics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Engineering Physics",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong math/CS background",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://www.imsc.res.in/"
  },
  {
    "company": "CMI Chennai",
    "title": "Undergraduate Summer Research",
    "category": "Research & Labs",
    "desc": "Chennai Mathematical Institute hosts summer projects in theoretical computer science, verification, and machine learning.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Data Science",
      "Artificial Intelligence & Machine Learning (AI/ML)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://www.cmi.ac.in/"
  },
  {
    "company": "ISI Kolkata",
    "title": "Summer Internship in Data & CS",
    "category": "Research & Labs",
    "desc": "Indian Statistical Institute offers research internships in machine learning, cryptography, and computer vision.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech / B.Stat / B.Math students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Mar)",
    "link": "https://www.isical.ac.in/"
  },
  {
    "company": "HRI Allahabad",
    "title": "Visiting Students Programme",
    "category": "Research & Labs",
    "desc": "Harish-Chandra Research Institute hosts students for quantum computing, astrophysics, and mathematical physics.",
    "streams": [
      "Engineering Physics",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & master's students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Rolling",
    "link": "https://www.hri.res.in/"
  },
  {
    "company": "NBRC Manesar",
    "title": "Summer Training in Neuroscience",
    "category": "Research & Labs",
    "desc": "National Brain Research Centre offers computational neuroscience and neuroimaging research projects.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Artificial Intelligence & Machine Learning (AI/ML)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech / M.Sc students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nbrc.ac.in/"
  },
  {
    "company": "CSIR-IGIB",
    "title": "Genomics & Integrative Biology Research",
    "category": "Research & Labs",
    "desc": "Summer research training in bioinformatics, genomics, and biomedical data science at CSIR-IGIB Delhi.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Mar)",
    "link": "https://www.igib.res.in/"
  },
  {
    "company": "CSIR-CCMB",
    "title": "Summer Training Programme",
    "category": "Research & Labs",
    "desc": "Centre for Cellular and Molecular Biology offers hands-on lab training in molecular biology and bioengineering.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Biotechnology / Biomedical students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://www.ccmb.res.in/"
  },
  {
    "company": "NII New Delhi",
    "title": "Summer Training in Immunology",
    "category": "Research & Labs",
    "desc": "National Institute of Immunology hosts engineering and biotech students for biomedical research projects.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nii.res.in/"
  },
  {
    "company": "ARIES Nainital",
    "title": "Visiting Student Programme",
    "category": "Research & Labs",
    "desc": "Aryabhatta Research Institute of Observational Sciences offers projects in telescope instrumentation and atmospheric science.",
    "streams": [
      "Engineering Physics",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech / M.Sc students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.aries.res.in/"
  },
  {
    "company": "PRL Ahmedabad",
    "title": "Summer Internship Programme",
    "category": "Research & Labs",
    "desc": "Physical Research Laboratory offers space science, planetary instrumentation, and laser physics internships.",
    "streams": [
      "Engineering Physics",
      "Aerospace Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year undergraduates",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://www.prl.res.in/"
  },
  {
    "company": "VSSC (ISRO)",
    "title": "Vikram Sarabhai Space Centre Project",
    "category": "Research & Labs",
    "desc": "Student project work on launch vehicle structures, avionics, propulsion, and flight software at VSSC Thiruvananthapuram.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian B.Tech students",
    "mode": "On-campus",
    "duration": "4-12 weeks",
    "deadline": "Check official portal",
    "link": "https://www.vssc.gov.in/"
  },
  {
    "company": "SAC (ISRO)",
    "title": "Space Applications Centre Internship",
    "category": "Research & Labs",
    "desc": "Work on satellite payloads, remote sensing image processing, and microwave engineering at SAC Ahmedabad.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-16 weeks",
    "deadline": "Check official portal",
    "link": "https://www.sac.gov.in/"
  },
  {
    "company": "URSC (ISRO)",
    "title": "U R Rao Satellite Centre Project",
    "category": "Research & Labs",
    "desc": "Undergraduate project opportunities in spacecraft design, power systems, and orbital mechanics in Bengaluru.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-12 weeks",
    "deadline": "Check official portal",
    "link": "https://www.ursc.gov.in/"
  },
  {
    "company": "IIRS (ISRO)",
    "title": "Remote Sensing & GIS Training",
    "category": "Research & Labs",
    "desc": "Indian Institute of Remote Sensing offers research and training in geospatial computing and earth observation.",
    "streams": [
      "Civil Engineering",
      "Computer Science & Engineering (CSE)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "Online / On-campus",
    "duration": "4-8 weeks",
    "deadline": "Rolling",
    "link": "https://www.iirs.gov.in/"
  },
  {
    "company": "NIOT Chennai",
    "title": "Ocean Technology Research Internship",
    "category": "Research & Labs",
    "desc": "National Institute of Ocean Technology offers projects in underwater robotics, marine sensors, and coastal engineering.",
    "streams": [
      "Mechanical Engineering",
      "Civil Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "4-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.niot.res.in/"
  },
  {
    "company": "CSIR-NIO Goa",
    "title": "Oceanography & Marine Instrumentation",
    "category": "Research & Labs",
    "desc": "Research projects in marine robotics, ocean data modeling, and coastal engineering at NIO Goa.",
    "streams": [
      "Civil Engineering",
      "Mechanical Engineering",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Rolling",
    "link": "https://www.nio.org/"
  },
  {
    "company": "INCOIS Hyderabad",
    "title": "Ocean Information & Data Modeling",
    "category": "Research & Labs",
    "desc": "Work on tsunami early warning systems, ocean forecasting models, and marine GIS at INCOIS.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Civil Engineering"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://incois.gov.in/"
  },
  {
    "company": "IITM Pune",
    "title": "Tropical Meteorology Research",
    "category": "Research & Labs",
    "desc": "Indian Institute of Tropical Meteorology hosts students for climate modeling, HPC simulations, and atmospheric physics.",
    "streams": [
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Engineering Physics"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "8 weeks",
    "deadline": "Check official website",
    "link": "https://www.tropmet.res.in/"
  },
  {
    "company": "C-DAC",
    "title": "High Performance Computing & AI Research",
    "category": "Research & Labs",
    "desc": "Centre for Development of Advanced Computing offers research projects in PARAM supercomputing, cybersecurity, and embedded systems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-24 weeks",
    "deadline": "Check official website",
    "link": "https://www.cdac.in/"
  },
  {
    "company": "SAMEER",
    "title": "RF, Microwave & Electromagnetics Research",
    "category": "Research & Labs",
    "desc": "Society for Applied Microwave Electronics Engineering and Research offers projects in antennas, medical linear accelerators, and EMC.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ECE / EE / EEE undergraduates",
    "mode": "On-campus",
    "duration": "8-16 weeks",
    "deadline": "Check official website",
    "link": "https://www.sameer.gov.in/"
  },
  {
    "company": "CSIR-CEERI Pilani",
    "title": "Electronics & Semiconductor Research",
    "category": "Research & Labs",
    "desc": "Central Electronics Engineering Research Institute offers internships in MEMS, VLSI, cyber-physical systems, and sensors.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://www.ceeri.res.in/"
  },
  {
    "company": "CSIR-CSIO Chandigarh",
    "title": "Scientific Instruments Research",
    "category": "Research & Labs",
    "desc": "Research training in optical instrumentation, biomedical devices, and precision mechatronics at CSIO.",
    "streams": [
      "Mechatronics Engineering",
      "Biomedical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.csio.res.in/"
  },
  {
    "company": "CSIR-NPL New Delhi",
    "title": "National Physical Laboratory Internship",
    "category": "Research & Labs",
    "desc": "Work on quantum metrology, nanomaterials, and solar photovoltaics at CSIR-NPL.",
    "streams": [
      "Engineering Physics",
      "Chemical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nplindia.org/"
  },
  {
    "company": "CSIR-NML Jamshedpur",
    "title": "Metallurgy & Materials Research",
    "category": "Research & Labs",
    "desc": "National Metallurgical Laboratory offers research projects in alloys, corrosion engineering, and extractive metallurgy.",
    "streams": [
      "Mechanical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-8 weeks",
    "deadline": "Check official website",
    "link": "https://www.nmlindia.org/"
  },
  {
    "company": "CSIR-NAL Bengaluru",
    "title": "National Aerospace Laboratories Training",
    "category": "Research & Labs",
    "desc": "Research exposure in aircraft structures, computational fluid dynamics, composites, and flight control systems.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B.Tech students",
    "mode": "On-campus",
    "duration": "6-12 weeks",
    "deadline": "Check official website",
    "link": "https://www.nal.res.in/"
  },
  {
    "company": "CERN",
    "title": "CERN Openlab Summer Student Programme",
    "category": "Research & Labs",
    "desc": "Work at CERN in Geneva on cutting-edge computing, distributed systems, and physics data infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Engineering Physics"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students completing 3rd year",
    "mode": "On-campus (Geneva)",
    "duration": "9 weeks",
    "deadline": "Annual (Jan)",
    "link": "https://openlab.cern/"
  },
  {
    "company": "Max Planck Institutes",
    "title": "Max Planck Summer Internship",
    "category": "Research & Labs",
    "desc": "Conduct computer science and systems research at Max Planck Institutes in Germany (MPI-SWS, MPI-INF, MPI-IS).",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong academic & CS background",
    "mode": "On-campus (Germany)",
    "duration": "12 weeks",
    "deadline": "Annual (Nov)",
    "link": "https://cis.mpg.de/internships/"
  },
  {
    "company": "ETH Zurich",
    "title": "Student Summer Research Fellowship",
    "category": "Research & Labs",
    "desc": "ETH Zurich Computer Science department hosts undergraduate students for summer research with stipends and travel support.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students in CS/IT",
    "mode": "On-campus (Zurich)",
    "duration": "2 months",
    "deadline": "Annual (Dec)",
    "link": "https://inf.ethz.ch/studies/summer-research-fellowship.html"
  },
  {
    "company": "EPFL",
    "title": "Summer@EPFL Research Fellowship",
    "category": "Research & Labs",
    "desc": "EPFL School of Computer and Communication Sciences offers funded summer research projects in Switzerland.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & master's students",
    "mode": "On-campus (Lausanne)",
    "duration": "2-3 months",
    "deadline": "Annual (Jan)",
    "link": "https://summer.epfl.ch/"
  },
  {
    "company": "Mitacs",
    "title": "Mitacs Globalink Research Internship",
    "category": "Research & Labs",
    "desc": "Funded 12-week summer research internship at Canadian universities for high-achieving undergraduates from India and partner countries.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year B.Tech students (CGPA 8.0+)",
    "mode": "On-campus (Canada)",
    "duration": "12 weeks",
    "deadline": "Annual (Sep)",
    "link": "https://www.mitacs.ca/"
  },
  {
    "company": "DAAD",
    "title": "DAAD WISE Scholarship Programme",
    "category": "Research & Labs",
    "desc": "Working Internships in Science and Engineering (WISE) funds Indian engineering students for summer research at German universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian B.Tech students (5th/6th sem)",
    "mode": "On-campus (Germany)",
    "duration": "2-3 months",
    "deadline": "Annual (Nov)",
    "link": "https://www.daad.in/"
  },
  {
    "company": "Caltech",
    "title": "SURF Summer Undergraduate Research",
    "category": "Research & Labs",
    "desc": "Caltech's Summer Undergraduate Research Fellowships allow students to conduct mentored research across engineering and science.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "International & US undergraduates",
    "mode": "On-campus (USA)",
    "duration": "10 weeks",
    "deadline": "Annual (Feb)",
    "link": "https://sfp.caltech.edu/undergraduate-research/programs/surf"
  },
  {
    "company": "NTU Singapore",
    "title": "NTU-India Connect Research Programme",
    "category": "Research & Labs",
    "desc": "Short-term research attachment at Nanyang Technological University for top Indian engineering undergraduates.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian university undergraduates",
    "mode": "On-campus (Singapore)",
    "duration": "2-6 months",
    "deadline": "Annual (Dec-Jan)",
    "link": "https://www.ntu.edu.sg/"
  },
  {
    "company": "OIST Japan",
    "title": "OIST Research Internship",
    "category": "Research & Labs",
    "desc": "Okinawa Institute of Science and Technology offers funded research internships in AI, robotics, physics, and bioengineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Senior undergraduate & master's students",
    "mode": "On-campus (Japan)",
    "duration": "2-6 months",
    "deadline": "Biannual (Apr/Oct)",
    "link": "https://admissions.oist.jp/oist-research-internship-program"
  },
  {
    "company": "NII Japan",
    "title": "National Institute of Informatics Internship",
    "category": "Research & Labs",
    "desc": "Research internships in Tokyo covering machine learning, security, networking, and human-computer interaction.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students with institutional MOU",
    "mode": "On-campus (Japan)",
    "duration": "2-6 months",
    "deadline": "Biannual",
    "link": "https://www.nii.ac.jp/en/about/international/mou/"
  },
  {
    "company": "KAUST",
    "title": "Visiting Student Research Program (VSRP)",
    "category": "Research & Labs",
    "desc": "Fully funded research internship at King Abdullah University of Science and Technology across AI, energy, and biotech.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "3rd/4th year undergraduates",
    "mode": "On-campus",
    "duration": "3-6 months",
    "deadline": "Rolling",
    "link": "https://vsrp.kaust.edu.sa/"
  },
  {
    "company": "DESY Germany",
    "title": "DESY Summer Student Programme",
    "category": "Research & Labs",
    "desc": "Conduct research in photon science, particle physics, and scientific computing at DESY in Hamburg or Zeuthen.",
    "streams": [
      "Engineering Physics",
      "Computer Science & Engineering (CSE)",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Completed 3 years of study",
    "mode": "On-campus (Germany)",
    "duration": "8 weeks",
    "deadline": "Annual (Jan)",
    "link": "https://summerstudents.desy.de/"
  },
  {
    "company": "Google",
    "title": "Google Summer of Code",
    "category": "Open Source",
    "desc": "Google Summer of Code is a global open-source programme where students work with established organisations and experienced mentors. Participants contribute to real-world software projects, improve their coding skills and gain practical development experience.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students meeting official programme guidelines",
    "mode": "Remote",
    "duration": "As per project schedule",
    "deadline": "Check official website",
    "link": "https://summerofcode.withgoogle.com/"
  },
  {
    "company": "Outreachy",
    "title": "Outreachy Open Source Internships",
    "category": "Open Source",
    "desc": "Paid, remote 3-month internships in free and open-source software for people subject to systemic bias and underrepresentation in tech.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Underrepresented groups in tech",
    "mode": "Remote",
    "duration": "3 months",
    "deadline": "Biannual (Feb / Aug)",
    "link": "https://www.outreachy.org/"
  },
  {
    "company": "Major League Hacking",
    "title": "MLH Fellowship",
    "category": "Open Source",
    "desc": "12-week remote externship alternative where student developers collaborate on real open-source projects with industry mentors.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Enrolled students & early-career devs",
    "mode": "Remote",
    "duration": "12 weeks",
    "deadline": "Rolling (Spring/Summer/Fall)",
    "link": "https://fellowship.mlh.io/"
  },
  {
    "company": "Linux Foundation",
    "title": "LFX Mentorship Programme",
    "category": "Open Source",
    "desc": "Contribute to critical open-source projects hosted by the Linux Foundation, including cloud-native, networking, and blockchain tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students worldwide",
    "mode": "Remote",
    "duration": "12 weeks",
    "deadline": "Three terms per year",
    "link": "https://lfx.linuxfoundation.org/tools/mentorship"
  },
  {
    "company": "CNCF",
    "title": "Cloud Native Computing Foundation Mentoring",
    "category": "Open Source",
    "desc": "Work on Kubernetes, Prometheus, Envoy, and other cloud-native ecosystem projects under CNCF maintainer mentorship.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open-source contributors",
    "mode": "Remote",
    "duration": "12 weeks",
    "deadline": "Quarterly cycles",
    "link": "https://www.cncf.io/"
  },
  {
    "company": "Google",
    "title": "Google Season of Docs",
    "category": "Open Source",
    "desc": "Connects technical writers and developer-communicators with open-source organizations to improve documentation and guides.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Technical writers & student contributors",
    "mode": "Remote",
    "duration": "3-6 months",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://developers.google.com/season-of-docs"
  },
  {
    "company": "GirlScript Foundation",
    "title": "GirlScript Summer of Code (GSSoC)",
    "category": "Open Source",
    "desc": "India's largest beginner-friendly 3-month open-source program connecting students with maintainers across web, AI, and mobile repos.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all students",
    "mode": "Remote",
    "duration": "3 months",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://gssoc.girlscript.tech/"
  },
  {
    "company": "Social Winter of Code",
    "title": "SWOC Open Source Programme",
    "category": "Open Source",
    "desc": "Two-month winter open-source contribution program helping beginners learn Git, pull requests, and collaborative software development.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & beginners",
    "mode": "Remote",
    "duration": "2 months",
    "deadline": "Annual (Nov-Dec)",
    "link": "https://www.socialwinterofcode.com/"
  },
  {
    "company": "DigitalOcean",
    "title": "Hacktoberfest",
    "category": "Open Source",
    "desc": "Annual month-long celebration of open-source software every October encouraging meaningful pull requests across GitHub and GitLab.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to everyone",
    "mode": "Remote",
    "duration": "1 month (Oct)",
    "deadline": "October every year",
    "link": "https://hacktoberfest.com/"
  },
  {
    "company": "Apache Software Foundation",
    "title": "Apache Open Source Contributions",
    "category": "Open Source",
    "desc": "Contribute to over 300 Apache projects including Kafka, Spark, Airflow, and Superset through mailing lists and issue trackers.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all contributors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://community.apache.org/"
  },
  {
    "company": "Python Software Foundation",
    "title": "Python Core & Ecosystem Sprints",
    "category": "Open Source",
    "desc": "Participate in CPython, pip, and scientific Python open-source development through mentored sprints and GSoC slots.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python developers & students",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.python.org/psf/"
  },
  {
    "company": "Mozilla",
    "title": "Mozilla Open Source Community",
    "category": "Open Source",
    "desc": "Contribute code, localization, and security testing to Firefox, Rust tooling, and web standards at Mozilla.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all contributors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://codetribute.mozilla.org/"
  },
  {
    "company": "Rust Foundation",
    "title": "Rust Project Contributions",
    "category": "Open Source",
    "desc": "Join working groups and contribute to the Rust compiler, Cargo, and standard library documentation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Systems & compiler enthusiasts",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.rust-lang.org/community"
  },
  {
    "company": "Kubernetes",
    "title": "Kubernetes Contributor Ladder",
    "category": "Open Source",
    "desc": "Start with Special Interest Groups (SIGs) in Kubernetes, triage issues, write tests, and become an official org member.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Cloud & Go developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.kubernetes.dev/"
  },
  {
    "company": "LLVM Foundation",
    "title": "LLVM Compiler Open Source",
    "category": "Open Source",
    "desc": "Contribute to LLVM, Clang, and MLIR compiler infrastructure through mentored open-source tasks and summer projects.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C++ & compiler learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://llvm.org/"
  },
  {
    "company": "Eclipse Foundation",
    "title": "Eclipse Open Source Projects",
    "category": "Open Source",
    "desc": "Collaborate on Java tooling, automotive software, IoT, and cloud IDE projects under the Eclipse Foundation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.eclipse.org/"
  },
  {
    "company": "Wikimedia Foundation",
    "title": "Wikimedia Technical Contributions",
    "category": "Open Source",
    "desc": "Help build MediaWiki, Wikipedia mobile apps, and Wikimedia Cloud Services used by millions globally.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all contributors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.mediawiki.org/wiki/New_Developers"
  },
  {
    "company": "Django Software Foundation",
    "title": "Django & Djangonaut Space",
    "category": "Open Source",
    "desc": "Mentored program and open-source community helping new contributors land patches in the Django web framework.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python/web developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Cohort-based / Ongoing",
    "link": "https://www.djangoproject.com/community/"
  },
  {
    "company": "NumFOCUS",
    "title": "Scientific Computing Open Source",
    "category": "Open Source",
    "desc": "Contribute to NumPy, Pandas, Matplotlib, Jupyter, and SciPy supported by NumFOCUS.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Data science & Python learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://numfocus.org/"
  },
  {
    "company": "TensorFlow",
    "title": "TensorFlow Open Source Community",
    "category": "Open Source",
    "desc": "Build ML models, fix bugs, and improve tutorials in TensorFlow, Keras, and TensorFlow.js repositories.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ML & Python developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.tensorflow.org/community"
  },
  {
    "company": "PyTorch",
    "title": "PyTorch Open Source Contributors",
    "category": "Open Source",
    "desc": "Contribute kernels, documentation, and domain libraries to the PyTorch deep learning ecosystem.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C++ / Python ML devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://pytorch.org/"
  },
  {
    "company": "Hugging Face",
    "title": "Hugging Face Transformers & Hub",
    "category": "Open Source",
    "desc": "Contribute open-weight model integrations, datasets, and diffusers pipelines to the Hugging Face ecosystem.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "AI/ML developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://huggingface.co/"
  },
  {
    "company": "Godot Engine",
    "title": "Godot Game Engine Open Source",
    "category": "Open Source",
    "desc": "Contribute C++ engine features, shaders, and documentation to the open-source Godot game engine.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Game & graphics developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://godotengine.org/community/"
  },
  {
    "company": "Blender Foundation",
    "title": "Blender 3D Open Source",
    "category": "Open Source",
    "desc": "Contribute C/C++ and Python add-ons or core rendering improvements to the Blender 3D creation suite.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Graphics & C++ developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://developer.blender.org/"
  },
  {
    "company": "The Document Foundation",
    "title": "LibreOffice Open Source",
    "category": "Open Source",
    "desc": "Start with EasyHacks in C++ and UI to improve LibreOffice productivity software.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C++ & UI developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.libreoffice.org/community/get-involved/"
  },
  {
    "company": "KDE Community",
    "title": "Season of KDE",
    "category": "Open Source",
    "desc": "Mentored open-source program for students to contribute code or promo work to KDE applications and Plasma.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & open-source beginners",
    "mode": "Remote",
    "duration": "2-3 months",
    "deadline": "Annual (Dec)",
    "link": "https://season.kde.org/"
  },
  {
    "company": "GNOME Foundation",
    "title": "GNOME Newcomers & Contributions",
    "category": "Open Source",
    "desc": "Build Linux desktop apps in Rust, C, Vala, or Python and join the GNOME contributor community.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Linux & desktop devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://welcome.gnome.org/"
  },
  {
    "company": "Debian Project",
    "title": "Debian Packaging & Maintenance",
    "category": "Open Source",
    "desc": "Learn Linux packaging, bug triaging, and distribution engineering with Debian mentors.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Linux enthusiasts",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.debian.org/intro/help"
  },
  {
    "company": "Fedora Project",
    "title": "Fedora Mentored Projects",
    "category": "Open Source",
    "desc": "Contribute to Fedora Linux engineering, infrastructure, documentation, and design teams.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all contributors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://docs.fedoraproject.org/en-US/mentored-projects/"
  },
  {
    "company": "Canonical",
    "title": "Ubuntu Open Source Contributions",
    "category": "Open Source",
    "desc": "Participate in Ubuntu packaging, Snapcraft, and cloud tooling open-source communities.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Linux developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://ubuntu.com/community/contribute"
  },
  {
    "company": "GitLab",
    "title": "GitLab Community Contributors",
    "category": "Open Source",
    "desc": "Contribute merge requests to GitLab's Ruby/Go codebase and earn contributor recognition.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Full-stack & DevOps devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://about.gitlab.com/community/contribute/"
  },
  {
    "company": "GitHub",
    "title": "GitHub Open Source Guides & Maintainer",
    "category": "Open Source",
    "desc": "Explore curated good-first-issues across GitHub's open-source ecosystem and learn maintainer workflows.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all students",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://opensource.guide/"
  },
  {
    "company": "Red Hat",
    "title": "Red Hat Open Source Communities",
    "category": "Open Source",
    "desc": "Contribute to Fedora, CentOS Stream, Quarkus, and Ansible upstream open-source projects.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Systems & cloud devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.redhat.com/en/about/open-source"
  },
  {
    "company": "HashiCorp",
    "title": "Terraform & Vault Open Source",
    "category": "Open Source",
    "desc": "Build providers, modules, and bug fixes for HashiCorp's infrastructure-as-code ecosystem.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Go & DevOps developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://developer.hashicorp.com/"
  },
  {
    "company": "Grafana Labs",
    "title": "Grafana Open Source Observability",
    "category": "Open Source",
    "desc": "Contribute TypeScript panels, Go plugins, and Loki/Tempo improvements to Grafana.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Frontend & Go developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://grafana.com/oss/"
  },
  {
    "company": "Prometheus",
    "title": "Prometheus Monitoring Open Source",
    "category": "Open Source",
    "desc": "Contribute exporters, alerting rules, and Go core improvements to the Prometheus monitoring system.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Go & cloud developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://prometheus.io/community/"
  },
  {
    "company": "OpenTelemetry",
    "title": "OpenTelemetry Observability",
    "category": "Open Source",
    "desc": "Help standardize traces, metrics, and logs across language SDKs in OpenTelemetry.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Multi-language developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://opentelemetry.io/community/"
  },
  {
    "company": "Jenkins",
    "title": "Jenkins CI/CD Open Source",
    "category": "Open Source",
    "desc": "Develop plugins, pipeline features, and security fixes for the Jenkins automation server.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Java & DevOps learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.jenkins.io/participate/"
  },
  {
    "company": "Ansible",
    "title": "Ansible Automation Community",
    "category": "Open Source",
    "desc": "Write Ansible collections, modules, and documentation for IT automation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & DevOps devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.ansible.com/community"
  },
  {
    "company": "PostgreSQL",
    "title": "PostgreSQL Open Source",
    "category": "Open Source",
    "desc": "Contribute patches, extensions, and documentation to one of the world's most advanced open-source databases.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C & database enthusiasts",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.postgresql.org/developer/"
  },
  {
    "company": "MariaDB Foundation",
    "title": "MariaDB Server Contributions",
    "category": "Open Source",
    "desc": "Work on SQL optimizer, storage engines, and connectors in MariaDB open source.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C++ & database learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://mariadb.org/get-involved/"
  },
  {
    "company": "JuliaLang",
    "title": "Julia Scientific Computing",
    "category": "Open Source",
    "desc": "Contribute packages and compiler improvements to the Julia programming language ecosystem.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Engineering Physics"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Scientific computing devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://julialang.org/contribute/"
  },
  {
    "company": "OpenCV",
    "title": "OpenCV Computer Vision",
    "category": "Open Source",
    "desc": "Contribute C++/Python computer vision algorithms, tutorials, and bug fixes to OpenCV.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "CV & C++/Python devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://opencv.org/get-involved/"
  },
  {
    "company": "Open Robotics",
    "title": "ROS 2 & Gazebo Open Source",
    "category": "Open Source",
    "desc": "Contribute to Robot Operating System (ROS 2) and Gazebo simulation for autonomous robots.",
    "streams": [
      "Mechatronics Engineering",
      "Mechanical Engineering",
      "Aerospace Engineering",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Robotics & C++/Python devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.openrobotics.org/"
  },
  {
    "company": "Dronecode",
    "title": "PX4 Autopilot Open Source",
    "category": "Open Source",
    "desc": "Contribute flight control algorithms and simulation tools to the PX4 open-source drone autopilot.",
    "streams": [
      "Aerospace Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Embedded & aerospace devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://px4.io/"
  },
  {
    "company": "Arduino",
    "title": "Arduino Open Source Hardware & IDE",
    "category": "Open Source",
    "desc": "Contribute libraries, core board support, and IDE improvements to the Arduino ecosystem.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Embedded & C++ makers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.arduino.cc/en/Main/Contribute"
  },
  {
    "company": "Zephyr Project",
    "title": "Zephyr RTOS Open Source",
    "category": "Open Source",
    "desc": "Contribute device drivers and networking stacks to the Zephyr real-time operating system for IoT.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Embedded C developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.zephyrproject.org/"
  },
  {
    "company": "RISC-V International",
    "title": "RISC-V Open Hardware Ecosystem",
    "category": "Open Source",
    "desc": "Join RISC-V open-source toolchain, simulator, and ISA verification communities.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Hardware & architecture devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://riscv.org/"
  },
  {
    "company": "FreeBSD",
    "title": "FreeBSD OS Open Source",
    "category": "Open Source",
    "desc": "Contribute to kernel subsystems, networking, and ports in the FreeBSD operating system.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C & OS enthusiasts",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.freebsd.org/projects/newbies/"
  },
  {
    "company": "VideoLAN",
    "title": "VLC Media Player Open Source",
    "category": "Open Source",
    "desc": "Work on codecs, UI, and streaming modules for VLC and VideoLAN open-source projects.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C/C++ & media devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.videolan.org/contribute.html"
  },
  {
    "company": "FFmpeg",
    "title": "FFmpeg Multimedia Framework",
    "category": "Open Source",
    "desc": "Contribute audio/video codecs, filters, and performance optimizations to FFmpeg.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C & multimedia devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://ffmpeg.org/developer.html"
  },
  {
    "company": "OBS Project",
    "title": "OBS Studio Open Source",
    "category": "Open Source",
    "desc": "Contribute plugins, UI enhancements, and video capture optimizations to OBS Studio.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C/C++ & Qt developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://obsproject.com/contribute"
  },
  {
    "company": "Inkscape",
    "title": "Inkscape Vector Graphics",
    "category": "Open Source",
    "desc": "Improve SVG rendering, UI, and extensions in the open-source Inkscape editor.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C++ & GTK developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://inkscape.org/contribute/"
  },
  {
    "company": "GIMP",
    "title": "GIMP Image Editor Open Source",
    "category": "Open Source",
    "desc": "Contribute GEGL image processing filters and core features to GIMP.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C & graphics developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.gimp.org/develop/"
  },
  {
    "company": "CircuitVerse",
    "title": "CircuitVerse Digital Logic Simulator",
    "category": "Open Source",
    "desc": "Student-friendly open-source digital logic circuit simulator built with Ruby on Rails and JavaScript.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web & ECE students",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://circuitverse.org/contribute"
  },
  {
    "company": "Oppia Foundation",
    "title": "Oppia Interactive Learning",
    "category": "Open Source",
    "desc": "Build accessible, interactive educational lessons and Angular/Python features for Oppia.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web & Python learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://github.com/oppia/oppia/wiki"
  },
  {
    "company": "Sugar Labs",
    "title": "Sugar Learning Platform",
    "category": "Open Source",
    "desc": "Develop educational activities and open-source tools for children with Sugar Labs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & JS contributors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.sugarlabs.org/"
  },
  {
    "company": "OpenMRS",
    "title": "OpenMRS Medical Record System",
    "category": "Open Source",
    "desc": "Contribute Java, React, and FHIR modules to an open-source healthcare platform deployed worldwide.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Biomedical Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Java & React developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://openmrs.org/join-the-community/"
  },
  {
    "company": "AOSSIE",
    "title": "Australian Open Source Software Innovation",
    "category": "Open Source",
    "desc": "Contribute to AI, blockchain, and civic-tech open-source projects mentored by AOSSIE.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Student developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://aossie.org/"
  },
  {
    "company": "SymPy",
    "title": "SymPy Symbolic Mathematics",
    "category": "Open Source",
    "desc": "Contribute algebraic solvers, calculus modules, and physics expressions in pure Python to SymPy.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Engineering Physics"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & math lovers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.sympy.org/en/development.html"
  },
  {
    "company": "SciPy",
    "title": "SciPy Scientific Algorithms",
    "category": "Open Source",
    "desc": "Improve numerical integration, optimization, and signal processing routines in SciPy.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Engineering Physics"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python/Cython/Fortran devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://scipy.org/"
  },
  {
    "company": "scikit-learn",
    "title": "scikit-learn Machine Learning",
    "category": "Open Source",
    "desc": "Contribute ML estimators, documentation, and benchmarks to Python's scikit-learn library.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ML & Python developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://scikit-learn.org/stable/developers/"
  },
  {
    "company": "Jupyter",
    "title": "Project Jupyter Open Source",
    "category": "Open Source",
    "desc": "Contribute to JupyterLab, JupyterHub, and interactive notebook tooling.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "TypeScript & Python devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://jupyter.org/community"
  },
  {
    "company": "R Foundation",
    "title": "R Project & Bioconductor",
    "category": "Open Source",
    "desc": "Develop statistical and bioinformatics open-source packages in R and Bioconductor.",
    "streams": [
      "Data Science",
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "R & stats enthusiasts",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.r-project.org/"
  },
  {
    "company": "React",
    "title": "React & Meta Open Source",
    "category": "Open Source",
    "desc": "Explore React, Jest, and Docusaurus open-source repositories and community RFCs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "JavaScript/TypeScript devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://opensource.fb.com/"
  },
  {
    "company": "Vue.js",
    "title": "Vue.js & Vite Open Source",
    "category": "Open Source",
    "desc": "Contribute to Vue, Vite, Pinia, and Nuxt frontend ecosystem repositories.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Frontend developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://vuejs.org/about/community-guide.html"
  },
  {
    "company": "Angular",
    "title": "Angular Open Source",
    "category": "Open Source",
    "desc": "Contribute bug fixes, docs, and tooling improvements to the Angular web framework.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "TypeScript developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://angular.dev/"
  },
  {
    "company": "Node.js",
    "title": "Node.js Runtime Contributions",
    "category": "Open Source",
    "desc": "Help improve Node.js core APIs, tests, and documentation alongside core collaborators.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "JavaScript & C++ devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://nodejs.org/en/get-involved"
  },
  {
    "company": "Deno",
    "title": "Deno JavaScript Runtime",
    "category": "Open Source",
    "desc": "Contribute Rust and TypeScript improvements to the Deno runtime and Fresh framework.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Rust & TS developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://deno.com/"
  },
  {
    "company": "Next.js",
    "title": "Next.js & Vercel Open Source",
    "category": "Open Source",
    "desc": "Contribute examples, bug fixes, and documentation to Next.js and Turborepo.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "React & TS developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://nextjs.org/"
  },
  {
    "company": "Supabase",
    "title": "Supabase Open Source Backend",
    "category": "Open Source",
    "desc": "Contribute to Postgres tooling, Auth, Edge Functions, and client SDKs at Supabase.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Full-stack developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://supabase.com/open-source"
  },
  {
    "company": "Appwrite",
    "title": "Appwrite Open Source",
    "category": "Open Source",
    "desc": "Contribute to Appwrite's open-source backend-as-a-service in PHP, TypeScript, and Flutter.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Backend & web devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://appwrite.io/"
  },
  {
    "company": "Rocket.Chat",
    "title": "Rocket.Chat Open Source",
    "category": "Open Source",
    "desc": "Build TypeScript and React features for the open-source Rocket.Chat communications platform.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "TypeScript developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://developer.rocket.chat/"
  },
  {
    "company": "Zulip",
    "title": "Zulip Open Source Team Chat",
    "category": "Open Source",
    "desc": "Beginner-friendly Python/Django and TypeScript codebase with active mentorship for student contributors.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & JS learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://zulip.readthedocs.io/en/latest/contributing/contributing.html"
  },
  {
    "company": "Matrix.org",
    "title": "Matrix Open Communications",
    "category": "Open Source",
    "desc": "Contribute to Synapse, Element, and Matrix SDKs for decentralized encrypted messaging.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python, Rust, TS devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://matrix.org/"
  },
  {
    "company": "OWASP",
    "title": "OWASP Open Source Security Projects",
    "category": "Open Source",
    "desc": "Contribute to OWASP ZAP, Juice Shop, and security standards used by AppSec engineers globally.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security & web devs",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://owasp.org/projects/"
  },
  {
    "company": "Metasploit",
    "title": "Metasploit Framework Open Source",
    "category": "Open Source",
    "desc": "Write exploit modules, scanners, and documentation for the open-source Metasploit project.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Ruby & security learners",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.metasploit.com/"
  },
  {
    "company": "Wireshark",
    "title": "Wireshark Network Analyzer",
    "category": "Open Source",
    "desc": "Contribute protocol dissectors and C/Qt improvements to the Wireshark packet analyzer.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "C & networking students",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.wireshark.org/develop.html"
  },
  {
    "company": "Home Assistant",
    "title": "Home Assistant Smart Home",
    "category": "Open Source",
    "desc": "Build Python integrations for IoT devices on the world's largest open-source home automation platform.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & IoT makers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://developers.home-assistant.io/"
  },
  {
    "company": "KiCad",
    "title": "KiCad Open Source PCB Design",
    "category": "Open Source",
    "desc": "Contribute C++ schematic/PCB features and component libraries to KiCad EDA.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ECE & C++ developers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.kicad.org/community/"
  },
  {
    "company": "Smart India Hackathon",
    "title": "Smart India Hackathon",
    "category": "Hackathons",
    "desc": "A national-level innovation initiative where students collaborate in teams to develop technology-based solutions for real-world challenges. An opportunity to demonstrate creativity, programming and problem-solving skills.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students meeting the current edition's team guidelines",
    "mode": "Hybrid / Event-based",
    "duration": "As per event schedule",
    "deadline": "Check official website",
    "link": "https://www.sih.gov.in/"
  },
  {
    "company": "Major League Hacking",
    "title": "MLH Global Hackathons",
    "category": "Hackathons",
    "desc": "Student hackathon league hosting hundreds of weekend hackathons worldwide with workshops, hardware labs, and prizes.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & recent graduates",
    "mode": "Online / In-person",
    "duration": "24-48 hours",
    "deadline": "Weekly events",
    "link": "https://mlh.io/seasons/2026/events"
  },
  {
    "company": "Devpost",
    "title": "Devpost Global Hackathons",
    "category": "Hackathons",
    "desc": "Discover thousands of online and in-person software, AI, cloud, and hardware hackathons hosted by top tech companies.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to students & developers",
    "mode": "Online / Hybrid",
    "duration": "Weekend to multi-week",
    "deadline": "Rolling",
    "link": "https://devpost.com/hackathons"
  },
  {
    "company": "Devfolio",
    "title": "Devfolio India Hackathons",
    "category": "Hackathons",
    "desc": "India's leading hackathon platform featuring university hackathons, Web3 buildathons, and national coding events.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & builders",
    "mode": "Online / In-person",
    "duration": "24-48 hours",
    "deadline": "Rolling",
    "link": "https://devfolio.co/hackathons"
  },
  {
    "company": "Unstop",
    "title": "Unstop Corporate & Campus Hackathons",
    "category": "Hackathons",
    "desc": "Participate in flagship corporate hackathons, case competitions, and engineering challenges across Indian campuses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian college students",
    "mode": "Online / Hybrid",
    "duration": "Multi-round",
    "deadline": "Rolling",
    "link": "https://unstop.com/hackathons"
  },
  {
    "company": "HackerEarth",
    "title": "HackerEarth Coding & AI Hackathons",
    "category": "Hackathons",
    "desc": "Compete in company-sponsored hiring hackathons, machine learning challenges, and developer contests.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & professionals",
    "mode": "Online",
    "duration": "Multi-day / Weekend",
    "deadline": "Rolling",
    "link": "https://www.hackerearth.com/challenges/hackathon/"
  },
  {
    "company": "ETHGlobal",
    "title": "ETHGlobal Hackathons",
    "category": "Hackathons",
    "desc": "Build decentralized apps, zero-knowledge proofs, and Web3 infrastructure with bounties and mentorship.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Web3 builders & students",
    "mode": "Online / Global cities",
    "duration": "36-48 hours",
    "deadline": "Monthly events",
    "link": "https://ethglobal.com/"
  },
  {
    "company": "ETHIndia",
    "title": "ETHIndia Hackathon",
    "category": "Hackathons",
    "desc": "Asia's largest Ethereum hackathon in Bengaluru bringing together student builders, researchers, and mentors.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Application-based",
    "mode": "In-person (Bengaluru)",
    "duration": "36 hours",
    "deadline": "Annual (Nov-Dec)",
    "link": "https://ethindia.co/"
  },
  {
    "company": "MIT",
    "title": "HackMIT",
    "category": "Hackathons",
    "desc": "MIT's premier annual student-run hackathon welcoming undergraduates from around the world.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "In-person / Hybrid",
    "duration": "24-36 hours",
    "deadline": "Annual (Jul-Aug)",
    "link": "https://hackmit.org/"
  },
  {
    "company": "Stanford University",
    "title": "TreeHacks",
    "category": "Hackathons",
    "desc": "Stanford's flagship hackathon focused on impact across healthcare, sustainability, AI, and fintech.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "In-person (Stanford)",
    "duration": "36 hours",
    "deadline": "Annual (Nov-Dec)",
    "link": "https://www.treehacks.com/"
  },
  {
    "company": "University of Pennsylvania",
    "title": "PennApps",
    "category": "Hackathons",
    "desc": "The nation's first college hackathon at UPenn featuring hardware, AI, and social impact tracks.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "University students",
    "mode": "In-person (Philadelphia)",
    "duration": "36 hours",
    "deadline": "Annual (Jul)",
    "link": "https://pennapps.com/"
  },
  {
    "company": "UC Berkeley",
    "title": "CalHacks",
    "category": "Hackathons",
    "desc": "One of the world's largest collegiate hackathons hosted at UC Berkeley with AI and systems tracks.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "In-person (Berkeley)",
    "duration": "36 hours",
    "deadline": "Annual (Sep-Oct)",
    "link": "https://calhacks.io/"
  },
  {
    "company": "NASA",
    "title": "NASA Space Apps Challenge",
    "category": "Hackathons",
    "desc": "Global 48-hour hackathon where teams use NASA's open data to solve challenges on Earth and in space.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Hybrid / Local hubs",
    "duration": "48 hours",
    "deadline": "Annual (Oct)",
    "link": "https://www.spaceappschallenge.org/"
  },
  {
    "company": "Google",
    "title": "Google Solution Challenge",
    "category": "Hackathons",
    "desc": "Annual global contest inviting university students to build solutions for UN Sustainable Development Goals using Google tech.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "University students",
    "mode": "Online",
    "duration": "Multi-month",
    "deadline": "Annual (Jan-Feb)",
    "link": "https://developers.google.com/community/gdsc-solution-challenge"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Imagine Cup",
    "category": "Hackathons",
    "desc": "Global student technology competition to build AI-powered startups and win mentorship and cash prizes.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students aged 18+",
    "mode": "Online / Global Finals",
    "duration": "Multi-round",
    "deadline": "Annual (Jan)",
    "link": "https://imaginecup.microsoft.com/"
  },
  {
    "company": "Flipkart",
    "title": "Flipkart GRiD",
    "category": "Hackathons",
    "desc": "Flipkart's flagship engineering campus challenge with software development, robotics, and information security tracks.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / M.Tech students in India",
    "mode": "Online / Finals",
    "duration": "Multi-round",
    "deadline": "Annual (Jul-Aug)",
    "link": "https://unstop.com/"
  },
  {
    "company": "Amazon",
    "title": "Amazon HackOn",
    "category": "Hackathons",
    "desc": "National coding and problem-solving hackathon for engineering students across India with PPO/internship opportunities.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian engineering students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (May-Jun)",
    "link": "https://www.amazon.jobs/"
  },
  {
    "company": "Walmart Global Tech",
    "title": "Walmart Sparkplug",
    "category": "Hackathons",
    "desc": "Campus engineering challenge inviting B.Tech students to solve retail-scale distributed systems and AI problems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final / Final year students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (Aug)",
    "link": "https://careers.walmart.com/"
  },
  {
    "company": "JPMorgan Chase",
    "title": "Code for Good",
    "category": "Hackathons",
    "desc": "24-hour social-good hackathon where students build tech solutions for nonprofits alongside JPMorgan engineers.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "In-person / Hybrid",
    "duration": "24 hours",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://careers.jpmorgan.com/"
  },
  {
    "company": "Goldman Sachs",
    "title": "Engineering Campus Hiring Challenge",
    "category": "Hackathons",
    "desc": "Technical assessment and problem-solving challenge for engineering students targeting summer internships.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering undergraduates",
    "mode": "Online",
    "duration": "Multi-stage",
    "deadline": "Annual (Aug)",
    "link": "https://www.goldmansachs.com/careers/students"
  },
  {
    "company": "Morgan Stanley",
    "title": "Code to Give Hackathon",
    "category": "Hackathons",
    "desc": "Collaborative hackathon where students build technology products for partner charitable organizations.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "University students",
    "mode": "Hybrid",
    "duration": "Multi-day",
    "deadline": "Annual",
    "link": "https://www.morganstanley.com/people-opportunities/students-graduates"
  },
  {
    "company": "American Express",
    "title": "Amex Makeathon",
    "category": "Hackathons",
    "desc": "Campus innovation hackathon focused on fintech, payments, and data-driven customer experiences.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year B.Tech students",
    "mode": "Online / Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual (Apr-May)",
    "link": "https://www.americanexpress.com/en-us/careers/"
  },
  {
    "company": "Visa",
    "title": "Visa Code Your Way",
    "category": "Hackathons",
    "desc": "Coding and product ideation challenge for engineering students interested in payments and fintech.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian B.Tech students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (Sep-Oct)",
    "link": "https://www.visa.co.in/careers.html"
  },
  {
    "company": "Uber",
    "title": "Uber HackTag",
    "category": "Hackathons",
    "desc": "Nationwide coding challenge for engineering students in India with mentorship and internship interviews.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / M.Tech students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://www.uber.com/us/en/careers/teams/university/"
  },
  {
    "company": "TCS",
    "title": "TCS CodeVita",
    "category": "Hackathons",
    "desc": "Guinness-record global programming competition for students to test algorithmic coding skills and earn job interviews.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduating students",
    "mode": "Online",
    "duration": "6-hour coding rounds",
    "deadline": "Annual (Aug-Nov)",
    "link": "https://codevita.tcsapps.com/"
  },
  {
    "company": "Infosys",
    "title": "HackWithInfy",
    "category": "Hackathons",
    "desc": "Pan-India coding competition for B.E./B.Tech students leading to Specialist Programmer and DSE roles.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final / Final year students",
    "mode": "Online / Grand Finale",
    "duration": "Multi-round",
    "deadline": "Annual (Mar-May)",
    "link": "https://www.infosys.com/careers/hackwithinfy.html"
  },
  {
    "company": "IBM",
    "title": "Call for Code Global Challenge",
    "category": "Hackathons",
    "desc": "Annual global tech-for-good hackathon building AI and cloud solutions for sustainability and disaster resilience.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students 18+",
    "mode": "Online",
    "duration": "Multi-month",
    "deadline": "Annual",
    "link": "https://developer.ibm.com/callforcode/"
  },
  {
    "company": "Intel",
    "title": "Intel oneAPI Hackathon",
    "category": "Hackathons",
    "desc": "Optimize AI and high-performance computing workloads using Intel oneAPI toolkits for cash prizes.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & developers",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA AI & Omniverse Hackathons",
    "category": "Hackathons",
    "desc": "Build accelerated AI, robotics simulation, and graphics applications using NVIDIA CUDA and Omniverse.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & researchers",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://www.nvidia.com/en-us/events/"
  },
  {
    "company": "Qualcomm",
    "title": "Qualcomm Innovate in India Challenge",
    "category": "Hackathons",
    "desc": "Hardware and edge-AI innovation challenge supporting Indian student startups and prototypes.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students & startups",
    "mode": "Hybrid",
    "duration": "Multi-month",
    "deadline": "Annual",
    "link": "https://www.qualcomm.com/company/locations/india/innovate-in-india"
  },
  {
    "company": "Samsung",
    "title": "Samsung Solve for Tomorrow",
    "category": "Hackathons",
    "desc": "National education and innovation competition inviting Indian youth to solve real-world problems with tech.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian youth aged 14-22",
    "mode": "Hybrid",
    "duration": "Multi-month",
    "deadline": "Annual (Apr-May)",
    "link": "https://www.samsung.com/in/solvefortomorrow/"
  },
  {
    "company": "Cisco",
    "title": "Cisco ThingQbator Ideathon",
    "category": "Hackathons",
    "desc": "IoT and digital maker hackathon across Indian engineering campuses building hardware prototypes.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students in India",
    "mode": "Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://thingqbator.nasscomfoundation.org/"
  },
  {
    "company": "Adobe",
    "title": "Adobe India Hackathon",
    "category": "Hackathons",
    "desc": "Coding and creative-tech hackathon for engineering students in India building next-gen digital media tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech / M.Tech students",
    "mode": "Online / Finale",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.adobe.com/careers/university.html"
  },
  {
    "company": "Atlassian",
    "title": "Codegeist Unleashed",
    "category": "Hackathons",
    "desc": "Atlassian's annual app-building hackathon using Forge to extend Jira, Confluence, and Bitbucket.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students 18+",
    "mode": "Online",
    "duration": "4-6 weeks",
    "deadline": "Annual (Sep-Oct)",
    "link": "https://codegeist.devpost.com/"
  },
  {
    "company": "Meta",
    "title": "Meta Hacker Cup",
    "category": "Hackathons",
    "desc": "Meta's annual open algorithmic programming competition featuring multi-round online contests.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all coders",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.facebook.com/codingcompetitions/hacker-cup"
  },
  {
    "company": "Google",
    "title": "Google Girl Hackathon",
    "category": "Hackathons",
    "desc": "Program for women students in computer science and allied branches in India featuring coding and ideation rounds.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women B.Tech/M.Tech students",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://buildyourfuture.withgoogle.com/"
  },
  {
    "company": "Myntra",
    "title": "Myntra HackerRamp: WeForShe",
    "category": "Hackathons",
    "desc": "Fashion-tech hackathon for women engineering students in India with mentorship and internship opportunities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women engineering students",
    "mode": "Online / Finale",
    "duration": "Multi-round",
    "deadline": "Annual (Mar)",
    "link": "https://careers.myntra.com/"
  },
  {
    "company": "CodeChef",
    "title": "CodeChef Starters & Cook-Off",
    "category": "Hackathons",
    "desc": "Weekly competitive programming contests to sharpen data structures, algorithms, and speed.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all programmers",
    "mode": "Online",
    "duration": "2-3 hours",
    "deadline": "Weekly",
    "link": "https://www.codechef.com/contests"
  },
  {
    "company": "Codeforces",
    "title": "Codeforces Rated Rounds",
    "category": "Hackathons",
    "desc": "Regular international competitive programming contests rated across Div 1, Div 2, Div 3, and Div 4.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "2 hours",
    "deadline": "Multiple times weekly",
    "link": "https://codeforces.com/contests"
  },
  {
    "company": "Kaggle",
    "title": "Kaggle Machine Learning Competitions",
    "category": "Hackathons",
    "desc": "Compete on real-world tabular, NLP, and computer vision datasets for medals, rankings, and cash prizes.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all data scientists",
    "mode": "Online",
    "duration": "1-3 months",
    "deadline": "Rolling",
    "link": "https://www.kaggle.com/competitions"
  },
  {
    "company": "DrivenData",
    "title": "DrivenData Social Impact Competitions",
    "category": "Hackathons",
    "desc": "Data science competitions tackling climate, health, and education problems for cash awards.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "2-3 months",
    "deadline": "Rolling",
    "link": "https://www.drivendata.org/competitions/"
  },
  {
    "company": "Zindi",
    "title": "Zindi Data Science Hackathons",
    "category": "Hackathons",
    "desc": "Competitive data science challenges focused on real-world emerging-market datasets.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Rolling",
    "link": "https://zindi.africa/competitions"
  },
  {
    "company": "ICPC",
    "title": "International Collegiate Programming Contest",
    "category": "Hackathons",
    "desc": "The oldest, largest, and most prestigious team algorithmic programming contest for university students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Enrolled university teams of 3",
    "mode": "Regional / World Finals",
    "duration": "5 hours",
    "deadline": "Annual (Sep-Nov)",
    "link": "https://icpc.global/"
  },
  {
    "company": "IEEE",
    "title": "IEEEXtreme 24-Hour Programming Competition",
    "category": "Hackathons",
    "desc": "Global 24-hour online coding challenge for IEEE student branch teams.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "IEEE student members",
    "mode": "Online",
    "duration": "24 hours",
    "deadline": "Annual (Oct)",
    "link": "https://ieeextreme.org/"
  },
  {
    "company": "Postman",
    "title": "Postman API Hackathons",
    "category": "Hackathons",
    "desc": "Build innovative APIs, AI agents, and developer workflows using Postman collections and flows.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://www.postman.com/events/"
  },
  {
    "company": "Chainlink",
    "title": "Chainlink Block Magic Hackathon",
    "category": "Hackathons",
    "desc": "Build cross-chain smart contracts, DeFi, and tokenized real-world asset apps with Chainlink oracles.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to builders",
    "mode": "Online",
    "duration": "4 weeks",
    "deadline": "Biannual",
    "link": "https://chain.link/hackathon"
  },
  {
    "company": "Solana",
    "title": "Solana Global Hackathons",
    "category": "Hackathons",
    "desc": "High-throughput Web3 hackathons organized by Solana Foundation and Colosseum for consumer and DeFi apps.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all developers",
    "mode": "Online",
    "duration": "5 weeks",
    "deadline": "Biannual",
    "link": "https://solana.com/hackathon"
  },
  {
    "company": "Polygon",
    "title": "Polygon BUIDL IT Hackathons",
    "category": "Hackathons",
    "desc": "Build scalable Ethereum Layer-2 applications on Polygon PoS and zkEVM with grants and prizes.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & Web3 devs",
    "mode": "Online / Hybrid",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://polygon.technology/"
  },
  {
    "company": "IIT Bombay",
    "title": "Techfest Competitions & Hackathons",
    "category": "Hackathons",
    "desc": "Asia's largest science and technology festival featuring Robowars, Meshmerize, and coding hackathons.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Mumbai)",
    "duration": "3 days",
    "deadline": "Annual (Dec)",
    "link": "https://techfest.org/"
  },
  {
    "company": "IIT Delhi",
    "title": "Tryst Tech Festival Hackathons",
    "category": "Hackathons",
    "desc": "North India's premier tech fest at IIT Delhi hosting robotics, AI, and aerospace design challenges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (New Delhi)",
    "duration": "3 days",
    "deadline": "Annual (Mar)",
    "link": "https://www.tryst-iitd.org/"
  },
  {
    "company": "IIT Madras",
    "title": "Shaastra Technical Competitions",
    "category": "Hackathons",
    "desc": "IIT Madras's ISO-certified tech fest featuring hardware hackathons, AI challenges, and aero modeling.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Chennai)",
    "duration": "4 days",
    "deadline": "Annual (Jan)",
    "link": "https://shaastra.org/"
  },
  {
    "company": "IIT Kanpur",
    "title": "Techkriti Competitions",
    "category": "Hackathons",
    "desc": "Annual technical and entrepreneurial festival at IIT Kanpur with robotics, finance, and software contests.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Kanpur)",
    "duration": "4 days",
    "deadline": "Annual (Mar)",
    "link": "https://techkriti.org/"
  },
  {
    "company": "IIT Kharagpur",
    "title": "Kshitij Techno-Management Fest",
    "category": "Hackathons",
    "desc": "Asia's largest techno-management fest at IIT Kharagpur featuring coding, robotics, and case challenges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Kharagpur)",
    "duration": "3 days",
    "deadline": "Annual (Jan)",
    "link": "https://ktj.in/"
  },
  {
    "company": "IIT Roorkee",
    "title": "Cognizance Tech Fest",
    "category": "Hackathons",
    "desc": "Annual technical fest at IIT Roorkee with 150+ events across software, core engineering, and robotics.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Roorkee)",
    "duration": "3 days",
    "deadline": "Annual (Mar)",
    "link": "https://cognizance.org.in/"
  },
  {
    "company": "IIT Guwahati",
    "title": "Techniche Festival",
    "category": "Hackathons",
    "desc": "IIT Guwahati's annual techno-management fest featuring Escalade robotics and coding hackathons.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Guwahati)",
    "duration": "3 days",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://techniche.org.in/"
  },
  {
    "company": "BITS Pilani",
    "title": "APOGEE Tech Fest",
    "category": "Hackathons",
    "desc": "BITS Pilani's international technical festival featuring kernel-level coding, robotics, and paper presentations.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Pilani)",
    "duration": "4 days",
    "deadline": "Annual (Mar-Apr)",
    "link": "https://bits-apogee.org/"
  },
  {
    "company": "NIT Trichy",
    "title": "Pragyan Techno-Management Fest",
    "category": "Hackathons",
    "desc": "NIT Trichy's annual tech fest hosting hackathons, hardware design, and algorithmic contests.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Trichy)",
    "duration": "3 days",
    "deadline": "Annual (Mar)",
    "link": "https://pragyan.org/"
  },
  {
    "company": "DTU Delhi",
    "title": "Invictus Tech Fest",
    "category": "Hackathons",
    "desc": "Delhi Technological University's flagship technical festival with hackathons and competitive coding.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (New Delhi)",
    "duration": "3 days",
    "deadline": "Annual (Feb)",
    "link": "https://www.dtu.ac.in/"
  },
  {
    "company": "NSUT Delhi",
    "title": "Moksha-Innovision Tech Fest",
    "category": "Hackathons",
    "desc": "Netaji Subhas University of Technology's annual tech and innovation festival with coding marathons.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (New Delhi)",
    "duration": "3 days",
    "deadline": "Annual (Mar)",
    "link": "https://www.nsut.ac.in/"
  },
  {
    "company": "IIIT Hyderabad",
    "title": "Felicity Tech & Coding Contests",
    "category": "Hackathons",
    "desc": "IIIT-H's annual festival featuring Gordian Knot, BreakIn CTF, and AI hackathons.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to students",
    "mode": "Hybrid / In-person",
    "duration": "3 days",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://felicity.iiit.ac.in/"
  },
  {
    "company": "VIT Vellore",
    "title": "GraVITas Techno-Management Fest",
    "category": "Hackathons",
    "desc": "International knowledge carnival at VIT featuring 24-hour hackathons and engineering workshops.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Vellore)",
    "duration": "3 days",
    "deadline": "Annual (Sep)",
    "link": "https://gravitas.vit.ac.in/"
  },
  {
    "company": "SRM IST",
    "title": "Aaruush Tech Fest",
    "category": "Hackathons",
    "desc": "National-level techno-management fest at SRM hosting hackathons and robotics competitions.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Chennai)",
    "duration": "4 days",
    "deadline": "Annual (Sep-Oct)",
    "link": "https://aaruush.org/"
  },
  {
    "company": "BITS Goa",
    "title": "Quark Technical Festival",
    "category": "Hackathons",
    "desc": "Annual technical fest at BITS Pilani Goa campus featuring RoboWars, hackathons, and design challenges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Goa)",
    "duration": "3 days",
    "deadline": "Annual (Feb)",
    "link": "https://bits-quark.org/"
  },
  {
    "company": "Manipal MIT",
    "title": "TechTatva Festival",
    "category": "Hackathons",
    "desc": "Manipal Institute of Technology's annual technical fest with coding, aeromodeling, and mechatronics events.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "In-person (Manipal)",
    "duration": "4 days",
    "deadline": "Annual (Oct)",
    "link": "https://manipal.edu/"
  },
  {
    "company": "Capgemini",
    "title": "Capgemini Tech Challenge",
    "category": "Hackathons",
    "desc": "Annual coding and tech innovation contest across cloud, AI, cybersecurity, and full-stack tracks.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students & techies",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.capgemini.com/in-en/"
  },
  {
    "company": "Wipro",
    "title": "Wipro Earthian & Tech Contests",
    "category": "Hackathons",
    "desc": "Sustainability and technology problem-solving challenges for college students across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.wipro.com/"
  },
  {
    "company": "Accenture",
    "title": "Accenture Innovation Challenge",
    "category": "Hackathons",
    "desc": "National innovation competition for Indian college students to prototype disruptive tech solutions.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & PG students",
    "mode": "Online / Finale",
    "duration": "Multi-round",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.accenture.com/in-en/careers"
  },
  {
    "company": "Paytm",
    "title": "Paytm Build for India Hackathon",
    "category": "Hackathons",
    "desc": "Fintech and consumer-scale engineering hackathon for students building payment and commerce tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & developers",
    "mode": "Online / Hybrid",
    "duration": "Weekend",
    "deadline": "Seasonal",
    "link": "https://paytm.com/"
  },
  {
    "company": "Razorpay",
    "title": "Razorpay FTX Hackathon",
    "category": "Hackathons",
    "desc": "Fintech engineering hackathon building APIs, checkout flows, and banking infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students",
    "mode": "In-person / Online",
    "duration": "36 hours",
    "deadline": "Annual",
    "link": "https://razorpay.com/"
  },
  {
    "company": "PhonePe",
    "title": "PhonePe Tech Scholars & Hack",
    "category": "Hackathons",
    "desc": "Engineering challenges focused on high-throughput distributed systems and mobile payments.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.phonepe.com/careers/"
  },
  {
    "company": "Swiggy",
    "title": "Swiggy Launchpad Hackathon",
    "category": "Hackathons",
    "desc": "Hyperlocal logistics, ML routing, and consumer app hackathon for Indian engineering students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "Online / Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://careers.swiggy.com/"
  },
  {
    "company": "Meesho",
    "title": "Meesho Dice Challenge",
    "category": "Hackathons",
    "desc": "Product and engineering campus challenge solving e-commerce scale problems for Bharat.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final / Final year students",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.meesho.io/"
  },
  {
    "company": "Salesforce",
    "title": "Salesforce TrailblazerDX Hackathon",
    "category": "Hackathons",
    "desc": "Build AI agents, CRM apps, and enterprise automations on the Salesforce platform.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & students",
    "mode": "Online / Hybrid",
    "duration": "Multi-week",
    "deadline": "Annual",
    "link": "https://developer.salesforce.com/"
  },
  {
    "company": "Cloudflare",
    "title": "Cloudflare Developer Challenge",
    "category": "Hackathons",
    "desc": "Build serverless edge apps using Cloudflare Workers, D1, and Workers AI.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to developers",
    "mode": "Online",
    "duration": "4 weeks",
    "deadline": "Seasonal",
    "link": "https://developers.cloudflare.com/"
  },
  {
    "company": "Vercel",
    "title": "Vercel AI Hackathon",
    "category": "Hackathons",
    "desc": "Build full-stack generative AI web applications using Next.js and the Vercel AI SDK.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Web & AI developers",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://vercel.com/"
  },
  {
    "company": "Lablab.ai",
    "title": "Lablab.ai Global AI Hackathons",
    "category": "Hackathons",
    "desc": "Weekly and weekend global AI hackathons using leading LLMs, multimodal models, and agent frameworks.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all AI builders",
    "mode": "Online",
    "duration": "2-7 days",
    "deadline": "Weekly",
    "link": "https://lablab.ai/event"
  },
  {
    "company": "Topcoder",
    "title": "Topcoder Open & Algorithm Rounds",
    "category": "Hackathons",
    "desc": "Single Round Matches (SRMs) and marathon matches in algorithms, UI/UX, and software development.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all coders",
    "mode": "Online",
    "duration": "75 mins - 2 weeks",
    "deadline": "Ongoing",
    "link": "https://www.topcoder.com/challenges"
  },
  {
    "company": "GeeksforGeeks",
    "title": "GFG Job-A-Thon & Hackathons",
    "category": "Hackathons",
    "desc": "Monthly hiring coding contests and themed hackathons for engineering students across India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & freshers",
    "mode": "Online",
    "duration": "2.5 hours / Multi-day",
    "deadline": "Monthly",
    "link": "https://www.geeksforgeeks.org/events"
  },
  {
    "company": "Coding Ninjas",
    "title": "CodeKaze National Coding Contest",
    "category": "Hackathons",
    "desc": "Pan-India competitive coding event for college students with internship and placement prizes.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students in India",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Biannual",
    "link": "https://www.codingninjas.com/"
  },
  {
    "company": "BAJA SAEINDIA",
    "title": "BAJA SAE Engineering Design Competition",
    "category": "Hackathons",
    "desc": "National collegiate competition where engineering students design, build, and race all-terrain vehicles.",
    "streams": [
      "Mechanical Engineering",
      "Automobile Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "SAEINDIA student teams",
    "mode": "In-person (Pithampur/Ropar)",
    "duration": "Year-long build",
    "deadline": "Annual",
    "link": "https://bajasaeindia.org/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Student Opportunities",
    "category": "Early Talent",
    "desc": "Explore Microsoft's student-focused programmes, technical learning opportunities and early-career initiatives. Develop industry-relevant skills and discover pathways into technology careers.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Varies by individual programme",
    "mode": "Online / Varies",
    "duration": "Varies",
    "deadline": "Varies by programme",
    "link": "https://careers.microsoft.com/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Learn Student Ambassadors",
    "category": "Early Talent",
    "desc": "Global community of campus leaders who host workshops, mentor peers on Azure and AI, and connect with Microsoft engineers.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Enrolled college students 16+",
    "mode": "Online / Campus",
    "duration": "1 year (renewable)",
    "deadline": "Rolling",
    "link": "https://mvp.microsoft.com/studentambassadors"
  },
  {
    "company": "GitHub",
    "title": "GitHub Campus Experts",
    "category": "Early Talent",
    "desc": "Training and support program for student leaders building inclusive technical communities on their university campuses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students 18+ enrolled in higher ed",
    "mode": "Remote / Campus",
    "duration": "1 year+",
    "deadline": "Biannual (Feb / Aug)",
    "link": "https://education.github.com/experts"
  },
  {
    "company": "Google",
    "title": "Google Developer Groups on Campus",
    "category": "Early Talent",
    "desc": "Lead or join peer-to-peer developer communities on campus focused on Android, Cloud, Web, and AI technologies.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "University students",
    "mode": "Campus / Hybrid",
    "duration": "1 academic year",
    "deadline": "Annual (May-Jun)",
    "link": "https://developers.google.com/community/gdg"
  },
  {
    "company": "AWS",
    "title": "AWS Cloud Clubs",
    "category": "Early Talent",
    "desc": "Student-led user groups focused on cloud computing, serverless architectures, and AWS certifications.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students aged 18+",
    "mode": "Campus / Online",
    "duration": "1 year",
    "deadline": "Biannual",
    "link": "https://aws.amazon.com/developer/community/students/cloudclubs/"
  },
  {
    "company": "Postman",
    "title": "Postman Student Expert & Leader",
    "category": "Early Talent",
    "desc": "Free self-paced API certification and campus leadership program teaching REST, GraphQL, and automated testing.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://www.postman.com/student-program/"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA Deep Learning Institute Ambassador",
    "category": "Early Talent",
    "desc": "University students and faculty certified to teach accelerated computing and deep learning workshops.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Strong AI/CUDA background",
    "mode": "Hybrid",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://www.nvidia.com/en-us/training/educators/"
  },
  {
    "company": "Intel",
    "title": "Intel Student Ambassador Program",
    "category": "Early Talent",
    "desc": "Connect with Intel engineers, access AI/oneAPI hardware resources, and host campus technical sessions.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate & PG students",
    "mode": "Hybrid",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.intel.com/content/www/us/en/developer/tools/oneapi/ambassadors.html"
  },
  {
    "company": "Figma",
    "title": "Figma Campus Leaders",
    "category": "Early Talent",
    "desc": "Student designers and product builders hosting design-thinking and prototyping workshops on campus.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Enrolled university students",
    "mode": "Campus / Remote",
    "duration": "1 academic year",
    "deadline": "Annual",
    "link": "https://www.figma.com/education/campus-leaders/"
  },
  {
    "company": "Notion",
    "title": "Notion Campus Leaders",
    "category": "Early Talent",
    "desc": "Build productivity workflows, host campus events, and connect with Notion's global student ambassador network.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "Campus / Online",
    "duration": "1 year",
    "deadline": "Seasonal",
    "link": "https://www.notion.so/students"
  },
  {
    "company": "MongoDB",
    "title": "MongoDB Student Ambassadors",
    "category": "Early Talent",
    "desc": "Learn NoSQL database architecture and lead developer workshops on your campus with MongoDB resources.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Enrolled students",
    "mode": "Campus / Remote",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.mongodb.com/students"
  },
  {
    "company": "GeeksforGeeks",
    "title": "GFG Campus Mantri",
    "category": "Early Talent",
    "desc": "Represent GeeksforGeeks at your college, organize coding contests, and earn mentorship and goodies.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian college students",
    "mode": "Campus",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.geeksforgeeks.org/campus-ambassador-program-by-geeksforgeeks/"
  },
  {
    "company": "Internshala",
    "title": "Internshala Student Partner (ISP)",
    "category": "Early Talent",
    "desc": "Campus leadership program helping peers discover internships and trainings while building marketing and leadership skills.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students in India",
    "mode": "Remote / Campus",
    "duration": "2-3 months",
    "deadline": "Quarterly",
    "link": "https://isp.internshala.com/"
  },
  {
    "company": "Unstop",
    "title": "Unstop Igniters Club",
    "category": "Early Talent",
    "desc": "Campus ambassador community organizing competitions, quizzes, and career prep sessions across Indian colleges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian college students",
    "mode": "Campus",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://unstop.com/"
  },
  {
    "company": "Coding Ninjas",
    "title": "Ninja Entrepreneur Campus Ambassador",
    "category": "Early Talent",
    "desc": "Promote coding culture on campus, host webinars, and develop leadership and community-building skills.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "Campus",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.codingninjas.com/"
  },
  {
    "company": "Red Hat",
    "title": "Red Hat Academy Student Program",
    "category": "Early Talent",
    "desc": "Access enterprise Linux, Ansible, and OpenShift curriculum through partnered universities.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students at partner institutions",
    "mode": "Online / Campus",
    "duration": "Course-based",
    "deadline": "Rolling",
    "link": "https://www.redhat.com/en/services/training/red-hat-academy"
  },
  {
    "company": "Cisco",
    "title": "Cisco Networking Academy",
    "category": "Early Talent",
    "desc": "Early-career pathway into networking, cybersecurity, and IoT with industry-recognized badges.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & learners",
    "mode": "Online / Hybrid",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://www.netacad.com/"
  },
  {
    "company": "IBM",
    "title": "IBM SkillsBuild for Students",
    "category": "Early Talent",
    "desc": "Free digital credentials, mentorship, and career readiness in AI, cybersecurity, and cloud computing.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "High school & college students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://skillsbuild.org/"
  },
  {
    "company": "Salesforce",
    "title": "Salesforce Trailhead Student Journey",
    "category": "Early Talent",
    "desc": "Gamified learning and early-talent networking for students exploring CRM engineering and cloud admin roles.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://trailhead.salesforce.com/"
  },
  {
    "company": "Oracle",
    "title": "Oracle Academy Student Member",
    "category": "Early Talent",
    "desc": "Build foundational skills in Java, SQL, and cloud infrastructure via Oracle Academy resources.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students at member institutions",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://academy.oracle.com/"
  },
  {
    "company": "SAP",
    "title": "SAP Young Thinkers",
    "category": "Early Talent",
    "desc": "Early-talent program introducing students to enterprise software, data analytics, and digital transformation.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & young learners",
    "mode": "Online / Events",
    "duration": "Event-based",
    "deadline": "Rolling",
    "link": "https://www.sap.com/about/company/innovation/young-thinkers.html"
  },
  {
    "company": "Google",
    "title": "Google STEP Internship",
    "category": "Early Talent",
    "desc": "Student Training in Engineering Program (STEP) is a developmental internship for 1st and 2nd-year CS students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2"
    ],
    "payment": "Paid",
    "eligibility": "1st/2nd year B.Tech CS students",
    "mode": "On-site",
    "duration": "10-12 weeks",
    "deadline": "Annual (Oct-Dec)",
    "link": "https://buildyourfuture.withgoogle.com/programs/step"
  },
  {
    "company": "Meta",
    "title": "Meta University",
    "category": "Early Talent",
    "desc": "Hands-on early-career summer immersion program for underclassmen in software engineering and analytics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2"
    ],
    "payment": "Paid",
    "eligibility": "2nd-year CS students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.metacareers.com/students"
  },
  {
    "company": "Amazon",
    "title": "Amazon Future Engineer",
    "category": "Early Talent",
    "desc": "Comprehensive childhood-to-career program offering scholarships, bootcamps, and early internships in India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2"
    ],
    "payment": "Paid",
    "eligibility": "1st/2nd year engineering students",
    "mode": "Hybrid",
    "duration": "Multi-year",
    "deadline": "Annual (Nov-Jan)",
    "link": "https://www.amazonfutureengineer.in/"
  },
  {
    "company": "Uber",
    "title": "UberSTAR Internship Program",
    "category": "Early Talent",
    "desc": "Early-career engineering and product internship designed for sophomore students from diverse backgrounds.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2"
    ],
    "payment": "Paid",
    "eligibility": "2nd-year undergraduates",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.uber.com/us/en/careers/teams/university/"
  },
  {
    "company": "Stripe",
    "title": "Stripe University Early Career",
    "category": "Early Talent",
    "desc": "Mentored engineering internships and new-grad pathways building global internet economic infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-site / Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://stripe.com/jobs/university"
  },
  {
    "company": "Shopify",
    "title": "Shopify Dev Degree",
    "category": "Early Talent",
    "desc": "Work-integrated learning program combining a CS degree with paid software development experience at Shopify.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Incoming CS undergraduates",
    "mode": "Remote / Hybrid",
    "duration": "4 years",
    "deadline": "Annual (Jan-Feb)",
    "link": "https://devdegree.ca/"
  },
  {
    "company": "Palantir",
    "title": "Palantir Path Internship",
    "category": "Early Talent",
    "desc": "Developmental summer internship for rising juniors to explore software engineering and forward-deployed roles.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduates in CS/Engineering",
    "mode": "On-site",
    "duration": "10-12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.palantir.com/careers/students/"
  },
  {
    "company": "Goldman Sachs",
    "title": "Goldman Sachs Engineering Possibilities",
    "category": "Early Talent",
    "desc": "Interactive early-insight summit introducing 1st and 2nd-year engineering students to financial technology.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2"
    ],
    "payment": "Unpaid",
    "eligibility": "Early-year B.Tech students",
    "mode": "Virtual / On-site",
    "duration": "1-3 days",
    "deadline": "Annual (Spring)",
    "link": "https://www.goldmansachs.com/careers/students"
  },
  {
    "company": "JPMorgan Chase",
    "title": "JPMorgan Tech Connect",
    "category": "Early Talent",
    "desc": "Training and full-time conversion pathway into software engineering for graduates from STEM backgrounds.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year STEM students",
    "mode": "On-site",
    "duration": "6-12 months",
    "deadline": "Annual",
    "link": "https://careers.jpmorgan.com/"
  },
  {
    "company": "Morgan Stanley",
    "title": "Early Insights Programme",
    "category": "Early Talent",
    "desc": "Multi-day workshops and networking for sophomore and junior students interested in technology at Morgan Stanley.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3"
    ],
    "payment": "Unpaid",
    "eligibility": "2nd/3rd year students",
    "mode": "Virtual / Hybrid",
    "duration": "2-3 days",
    "deadline": "Annual",
    "link": "https://www.morganstanley.com/people-opportunities/students-graduates"
  },
  {
    "company": "Bank of America",
    "title": "Campus Early Career Insights",
    "category": "Early Talent",
    "desc": "Insight days and summer analyst pipelines for engineering students exploring enterprise fintech.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-site / Virtual",
    "duration": "Varies",
    "deadline": "Annual",
    "link": "https://campus.bankofamerica.com/"
  },
  {
    "company": "Citi",
    "title": "Citi Early ID Leadership Program",
    "category": "Early Talent",
    "desc": "Mentorship and accelerated recruiting track for sophomore students interested in technology and analytics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2"
    ],
    "payment": "Unpaid",
    "eligibility": "2nd-year students",
    "mode": "Virtual",
    "duration": "6 weeks",
    "deadline": "Annual (Spring)",
    "link": "https://jobs.citi.com/students-and-graduates"
  },
  {
    "company": "Barclays",
    "title": "Barclays Rising Stars",
    "category": "Early Talent",
    "desc": "Early-career tech insight and graduate analyst program across cloud, security, and software engineering.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year students",
    "mode": "On-site",
    "duration": "10 weeks / Full-time",
    "deadline": "Annual",
    "link": "https://home.barclays/careers/"
  },
  {
    "company": "Deutsche Bank",
    "title": "db Graduate & Intern Programme",
    "category": "Early Talent",
    "desc": "Technology graduate and internship tracks in Pune and Bengaluru for engineering students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual",
    "link": "https://careers.db.com/students-graduates/"
  },
  {
    "company": "BlackRock",
    "title": "BlackRock Founders & Analysts",
    "category": "Early Talent",
    "desc": "Summer analyst and engineering insight programs working on Aladdin financial technology.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Penultimate-year students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://careers.blackrock.com/early-careers"
  },
  {
    "company": "Deloitte",
    "title": "Deloitte Campus Maverick",
    "category": "Early Talent",
    "desc": "Campus engagement and early-talent hiring program across technology consulting and cyber risk.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian college students",
    "mode": "Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www2.deloitte.com/in/en/careers/students.html"
  },
  {
    "company": "PwC",
    "title": "PwC Start & Campus Careers",
    "category": "Early Talent",
    "desc": "Early-identification internship and advisory tech pathways for undergraduate students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "Hybrid",
    "duration": "8-10 weeks",
    "deadline": "Annual",
    "link": "https://www.pwc.com/gx/en/careers.html"
  },
  {
    "company": "EY",
    "title": "EY Tech Early Career",
    "category": "Early Talent",
    "desc": "Explore cybersecurity, cloud, and data analytics careers through EY campus programs and internships.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid",
    "duration": "Varies",
    "deadline": "Annual",
    "link": "https://www.ey.com/en_in/careers/students"
  },
  {
    "company": "KPMG",
    "title": "KPMG Campus & Ideation Challenge",
    "category": "Early Talent",
    "desc": "International case and innovation competition leading to mentorship and early-career opportunities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & PG students",
    "mode": "Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://kpmg.com/in/en/home/careers.html"
  },
  {
    "company": "McKinsey & Company",
    "title": "Next Generation Women Leaders",
    "category": "Early Talent",
    "desc": "Interactive leadership workshop and mentorship program for women students in STEM and business.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Women university students",
    "mode": "Virtual / In-person",
    "duration": "3 days",
    "deadline": "Annual (Mar)",
    "link": "https://www.mckinsey.com/careers/students"
  },
  {
    "company": "BCG",
    "title": "Bridge to BCG & Early Talent",
    "category": "Early Talent",
    "desc": "Exploratory workshop for advanced-degree and STEM students interested in strategy and tech consulting.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Final-year / PG students",
    "mode": "Hybrid",
    "duration": "2-3 days",
    "deadline": "Annual",
    "link": "https://careers.bcg.com/students"
  },
  {
    "company": "Bain & Company",
    "title": "Bain Belong & Campus Programs",
    "category": "Early Talent",
    "desc": "Early-career networking, case prep, and internship tracks for undergraduate students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate students",
    "mode": "Hybrid",
    "duration": "Event-based",
    "deadline": "Annual",
    "link": "https://www.bain.com/careers/"
  },
  {
    "company": "Accenture",
    "title": "Accenture Student Empowerment",
    "category": "Early Talent",
    "desc": "Early-career learning and campus hiring track for B.Tech students across software and cloud.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduating B.Tech students",
    "mode": "On-site / Hybrid",
    "duration": "Full-time / Intern",
    "deadline": "Annual",
    "link": "https://www.accenture.com/in-en/careers"
  },
  {
    "company": "TCS",
    "title": "TCS NextStep Campus Portal",
    "category": "Early Talent",
    "desc": "Official early-talent registration portal for TCS Ninja, Digital, and Prime campus hiring drives.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year engineering students",
    "mode": "On-site",
    "duration": "Full-time",
    "deadline": "Annual",
    "link": "https://nextstep.tcs.com/campus/"
  },
  {
    "company": "Infosys",
    "title": "Infosys InStep Internship",
    "category": "Early Talent",
    "desc": "Flagship global internship program at Infosys pairing students with live R&D and enterprise projects.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top university students globally",
    "mode": "On-site / Hybrid",
    "duration": "8-24 weeks",
    "deadline": "Rolling",
    "link": "https://www.infosys.com/careers/instep.html"
  },
  {
    "company": "Wipro",
    "title": "Wipro Elite National Talent Hunt",
    "category": "Early Talent",
    "desc": "Nationwide fresher hiring program for B.E./B.Tech graduates entering software and infrastructure roles.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year B.Tech students",
    "mode": "On-site",
    "duration": "Full-time",
    "deadline": "Annual",
    "link": "https://careers.wipro.com/elite"
  },
  {
    "company": "HCLTech",
    "title": "HCL TechBee & Campus",
    "category": "Early Talent",
    "desc": "Early-career IT engineering training and campus hiring pathways across India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Class 12 / B.Tech students",
    "mode": "Hybrid",
    "duration": "12 months / Full-time",
    "deadline": "Rolling",
    "link": "https://www.hcltechbee.com/"
  },
  {
    "company": "Larsen & Toubro",
    "title": "L&T Build India Scholarship",
    "category": "Early Talent",
    "desc": "Sponsored M.Tech in Construction Technology at IITs/NITs followed by placement at L&T for civil/electrical grads.",
    "streams": [
      "Civil Engineering",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year Civil/EE students",
    "mode": "On-campus",
    "duration": "24 months",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://www.lntecc.com/"
  },
  {
    "company": "Reliance Industries",
    "title": "Reliance Emerging Leaders",
    "category": "Early Talent",
    "desc": "Graduate Engineering Trainee (GET) and early-career leadership tracks across energy, digital, and retail.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year B.Tech students",
    "mode": "On-site",
    "duration": "Full-time",
    "deadline": "Annual",
    "link": "https://careers.ril.com/"
  },
  {
    "company": "Tata Group",
    "title": "Tata Imagination Challenge",
    "category": "Early Talent",
    "desc": "Pan-India ideation competition for college students offering mentorship and fast-track TAS interviews.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students in India",
    "mode": "Online / Finale",
    "duration": "Multi-round",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.tata.com/careers"
  },
  {
    "company": "Mahindra Group",
    "title": "Mahindra Rise Early Career",
    "category": "Early Talent",
    "desc": "Campus engineering trainee and innovation challenges across automotive, farm tech, and EVs.",
    "streams": [
      "Mechanical Engineering",
      "Automobile Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "Full-time / Intern",
    "deadline": "Annual",
    "link": "https://www.mahindra.com/careers"
  },
  {
    "company": "Hindustan Unilever",
    "title": "HUL ULIP & LIME",
    "category": "Early Talent",
    "desc": "Supply chain, manufacturing, and digital engineering campus challenges and summer internships.",
    "streams": [
      "Mechanical Engineering",
      "Chemical Engineering",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering & management students",
    "mode": "Hybrid",
    "duration": "8 weeks",
    "deadline": "Annual",
    "link": "https://careers.unilever.com/"
  },
  {
    "company": "Procter & Gamble",
    "title": "P&G Emerging Leaders",
    "category": "Early Talent",
    "desc": "Early-career engineering internships in manufacturing, supply chain, and IT across Indian plants.",
    "streams": [
      "Mechanical Engineering",
      "Chemical Engineering",
      "Electrical Engineering (EE)",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual",
    "link": "https://www.pgcareers.com/"
  },
  {
    "company": "Bosch",
    "title": "Bosch Discover & Campus Trainee",
    "category": "Early Talent",
    "desc": "Early-talent pathways in automotive embedded systems, autonomous driving, and industrial IoT.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering",
      "Mechanical Engineering",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "6 months / Full-time",
    "deadline": "Rolling",
    "link": "https://www.bosch.in/careers/"
  },
  {
    "company": "Siemens",
    "title": "Siemens Student Program",
    "category": "Early Talent",
    "desc": "Work-study and early-career engineering opportunities in industrial automation, smart grids, and EDA.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechanical Engineering",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-site / Hybrid",
    "duration": "3-6 months",
    "deadline": "Rolling",
    "link": "https://www.siemens.com/global/en/company/jobs/students-and-graduates.html"
  },
  {
    "company": "Schneider Electric",
    "title": "Go Green Student Competition",
    "category": "Early Talent",
    "desc": "Global student competition creating bold ideas for sustainable energy management and smart cities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "University students 18+",
    "mode": "Online",
    "duration": "Multi-round",
    "deadline": "Annual (Jan-Feb)",
    "link": "https://gogreen.se.com/"
  },
  {
    "company": "ABB",
    "title": "ABB Early Career & Trainee Program",
    "category": "Early Talent",
    "desc": "Graduate engineering tracks in robotics, electrification, and process automation.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering",
      "Mechanical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year B.Tech students",
    "mode": "On-site",
    "duration": "12 months",
    "deadline": "Annual",
    "link": "https://global.abb/group/en/careers"
  },
  {
    "company": "Honeywell",
    "title": "Honeywell Early Career Engineering",
    "category": "Early Talent",
    "desc": "Campus recruitment and internship pathways in aerospace avionics, building automation, and IIoT.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "6 months / Full-time",
    "deadline": "Annual",
    "link": "https://careers.honeywell.com/"
  },
  {
    "company": "Texas Instruments",
    "title": "TI India University Program",
    "category": "Early Talent",
    "desc": "Analog and embedded processing design contests, labs, and early-talent hiring across Indian campuses.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "ECE/EE/EEE students",
    "mode": "Hybrid",
    "duration": "Multi-month",
    "deadline": "Annual",
    "link": "https://www.ti.com/university-program"
  },
  {
    "company": "ARM",
    "title": "ARM University & Student Developer",
    "category": "Early Talent",
    "desc": "Access ARM architecture learning kits, workshops, and early-career silicon engineering roles.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://www.arm.com/resources/education"
  },
  {
    "company": "Qualcomm",
    "title": "Qualcomm Student & Campus Programs",
    "category": "Early Talent",
    "desc": "Campus workshops, hackathons, and early-career roles in 5G, modem firmware, and SoC design.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site / Hybrid",
    "duration": "Varies",
    "deadline": "Annual",
    "link": "https://www.qualcomm.com/company/careers/students-and-recent-graduates"
  },
  {
    "company": "LinkedIn",
    "title": "LinkedIn Campus & Student Careers",
    "category": "Early Talent",
    "desc": "Early-career software engineering and SRE apprenticeships and summer internships.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://careers.linkedin.com/students"
  },
  {
    "company": "Adobe",
    "title": "Adobe Career Academy",
    "category": "Early Talent",
    "desc": "Mentorship and technical interview prep for underrepresented students in computer science.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3"
    ],
    "payment": "Unpaid",
    "eligibility": "Undergraduate CS students",
    "mode": "Virtual",
    "duration": "Multi-week",
    "deadline": "Annual",
    "link": "https://www.adobe.com/careers/university.html"
  },
  {
    "company": "Atlassian",
    "title": "Atlassian Grad & Early Talent",
    "category": "Early Talent",
    "desc": "Early-career software engineering internships and graduate programs building collaboration tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final / Final year students",
    "mode": "Hybrid / Remote",
    "duration": "12 weeks",
    "deadline": "Annual",
    "link": "https://www.atlassian.com/company/careers/students"
  },
  {
    "company": "Databricks",
    "title": "Databricks University Recruiting",
    "category": "Early Talent",
    "desc": "Early-career roles and internships building lakehouse, Apache Spark, and enterprise AI platforms.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate CS students",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.databricks.com/company/careers/university-recruiting"
  },
  {
    "company": "Snowflake",
    "title": "Snowflake Early Career",
    "category": "Early Talent",
    "desc": "Summer internships and new-grad engineering roles building the AI Data Cloud.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate students",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://careers.snowflake.com/"
  },
  {
    "company": "Cloudflare",
    "title": "Cloudflare Emerging Talent",
    "category": "Early Talent",
    "desc": "Early-career internships in systems, security, and edge networking across global offices.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students & recent grads",
    "mode": "Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual",
    "link": "https://www.cloudflare.com/careers/students/"
  },
  {
    "company": "Twilio",
    "title": "Twilio Hatch Apprenticeship",
    "category": "Early Talent",
    "desc": "6-month software engineering apprenticeship designed for non-traditional and early-career developers.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-career developers",
    "mode": "Remote / Hybrid",
    "duration": "6 months",
    "deadline": "Cohort-based",
    "link": "https://www.twilio.com/en-us/company/jobs"
  },
  {
    "company": "Canva",
    "title": "Canva Campus Ambassador",
    "category": "Early Talent",
    "desc": "Student creators and tech leads running design and AI workshops across university campuses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "Campus",
    "duration": "1 semester / year",
    "deadline": "Seasonal",
    "link": "https://www.canva.com/"
  },
  {
    "company": "Auth0 (Okta)",
    "title": "Auth0 Ambassador Program",
    "category": "Early Talent",
    "desc": "Developer advocates and student speakers sharing identity and application security best practices.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security & web devs",
    "mode": "Remote / Events",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://auth0.com/ambassadors"
  },
  {
    "company": "Docker",
    "title": "Docker Campus & Community Leaders",
    "category": "Early Talent",
    "desc": "Lead containerization and DevOps workshops on campus and connect with Docker Captains.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "DevOps & cloud students",
    "mode": "Campus / Online",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://www.docker.com/community/"
  },
  {
    "company": "HashiCorp",
    "title": "HashiCorp Ambassador Program",
    "category": "Early Talent",
    "desc": "Recognizes community builders creating content and workshops on Terraform, Vault, and Nomad.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Active cloud contributors",
    "mode": "Remote",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.hashicorp.com/ambassadors"
  },
  {
    "company": "JetBrains",
    "title": "JetBrains Student Pack & Ambassadors",
    "category": "Early Talent",
    "desc": "Free professional IDEs for students plus campus outreach opportunities for developer communities.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Enrolled students",
    "mode": "Online",
    "duration": "1 year (renewable)",
    "deadline": "Ongoing",
    "link": "https://www.jetbrains.com/community/education/"
  },
  {
    "company": "IEEE",
    "title": "IEEE Student Branch Leadership",
    "category": "Early Talent",
    "desc": "Serve as student branch chair, IEEE Xtreme ambassador, or regional student representative.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "IEEE Student Members",
    "mode": "Campus / Global",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://students.ieee.org/"
  },
  {
    "company": "ACM",
    "title": "ACM Student Chapters",
    "category": "Early Talent",
    "desc": "Lead computing seminars, coding contests, and research colloquia through official ACM student chapters.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "University CS students",
    "mode": "Campus",
    "duration": "1 year",
    "deadline": "Ongoing",
    "link": "https://www.acm.org/chapters/students"
  },
  {
    "company": "ASME",
    "title": "ASME Student Section Leadership",
    "category": "Early Talent",
    "desc": "Connect with mechanical engineering peers, organize E-Fests, and compete in human-powered vehicle challenges.",
    "streams": [
      "Mechanical Engineering",
      "Aerospace Engineering",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Mechanical engineering students",
    "mode": "Campus / Regional",
    "duration": "1 year",
    "deadline": "Ongoing",
    "link": "https://www.asme.org/"
  },
  {
    "company": "SAE International",
    "title": "SAE Collegiate Chapters",
    "category": "Early Talent",
    "desc": "Lead Formula SAE, Aero Design, and BAJA teams while networking with mobility industry mentors.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Aerospace Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Campus",
    "duration": "1 year",
    "deadline": "Ongoing",
    "link": "https://www.sae.org/"
  },
  {
    "company": "AnitaB.org",
    "title": "Grace Hopper Celebration Student Track",
    "category": "Early Talent",
    "desc": "Connect with thousands of women technologists, mentors, and recruiters at the annual GHC event.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Women & non-binary students",
    "mode": "Hybrid / In-person",
    "duration": "3-4 days",
    "deadline": "Annual",
    "link": "https://ghc.anitab.org/"
  },
  {
    "company": "Society of Women Engineers",
    "title": "SWE Collegiate Leadership",
    "category": "Early Talent",
    "desc": "Global network offering mentorship, leadership training, and career fairs for women in engineering.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Campus / Global",
    "duration": "1 year",
    "deadline": "Ongoing",
    "link": "https://swe.org/"
  },
  {
    "company": "Government of India",
    "title": "National Scholarship Portal",
    "category": "Scholarships",
    "desc": "Discover government scholarship schemes designed to support eligible students in higher education. Explore available financial assistance and check the requirements for different scholarship programmes.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Scheme-specific academic and income criteria",
    "mode": "Online",
    "duration": "As per scholarship scheme",
    "deadline": "Check portal",
    "link": "https://scholarships.gov.in/"
  },
  {
    "company": "Reliance Foundation",
    "title": "Reliance Foundation Undergraduate Scholarships",
    "category": "Scholarships",
    "desc": "Merit-cum-means scholarship awarding up to INR 2 lakh to 5,000 first-year undergraduate students across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year UG students (household income criteria)",
    "mode": "Online",
    "duration": "Duration of degree",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.scholarships.reliancefoundation.org/"
  },
  {
    "company": "Tata Trusts",
    "title": "Tata Trusts Means Grant & Scholarships",
    "category": "Scholarships",
    "desc": "Financial assistance for meritorious Indian engineering and medical students pursuing undergraduate degrees.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Merit & family income criteria",
    "mode": "Online",
    "duration": "Annual",
    "deadline": "Annual (Oct-Dec)",
    "link": "https://www.tatatrusts.org/our-work/individual-grants-programme/education-grants"
  },
  {
    "company": "Infosys Foundation",
    "title": "Infosys Foundation STEM Stars",
    "category": "Scholarships",
    "desc": "Supports girl students pursuing 4-year undergraduate STEM degrees in India with tuition and living expense coverage.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Female 1st-year B.Tech students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.infosys.com/infosys-foundation/initiatives/stem-stars-scholarship.html"
  },
  {
    "company": "HDFC Bank",
    "title": "Parivartan's ECSS Programme",
    "category": "Scholarships",
    "desc": "Educational Crisis Scholarship Support providing financial aid to meritorious students facing personal or family financial crisis.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Merit-cum-means criteria",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Jul-Sep)",
    "link": "https://www.hdfcbank.com/personal/about-us/corporate-social-responsibility/parivartan"
  },
  {
    "company": "Kotak Education Foundation",
    "title": "Kotak Kanya Scholarship",
    "category": "Scholarships",
    "desc": "Supports meritorious girl students from underprivileged families pursuing professional degrees like B.Tech and MBBS.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Female 1st-year students (85%+ in 12th)",
    "mode": "Online",
    "duration": "Duration of degree",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://kotakeducation.org/kotak-kanya-scholarship/"
  },
  {
    "company": "Bharti Airtel Foundation",
    "title": "Bharti Airtel Scholarship Program",
    "category": "Scholarships",
    "desc": "Covers 100% of college fees and laptop support for deserving students admitted to top 50 NIRF engineering institutes.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year B.Tech at top 50 NIRF colleges",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Jul-Aug)",
    "link": "https://bhartifoundation.org/"
  },
  {
    "company": "ONGC Foundation",
    "title": "ONGC Scholarship to Meritorious Students",
    "category": "Scholarships",
    "desc": "Awards INR 48,000 per annum to meritorious SC/ST, OBC, and General EWS engineering students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year B.Tech students (60%+ in 12th)",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual",
    "link": "https://ongcscholar.org/"
  },
  {
    "company": "IndianOil",
    "title": "IOCL Educational Scholarship Scheme",
    "category": "Scholarships",
    "desc": "Merit-cum-means scholarships for full-time engineering students across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year B.Tech students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual",
    "link": "https://iocl.com/scholarships"
  },
  {
    "company": "NTPC",
    "title": "NTPC Utkarsh Scholarship",
    "category": "Scholarships",
    "desc": "Financial support for engineering students from economically weaker sections and project-affected areas.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering undergraduates",
    "mode": "Online",
    "duration": "Annual",
    "deadline": "Annual",
    "link": "https://www.ntpc.co.in/"
  },
  {
    "company": "LIC",
    "title": "LIC Golden Jubilee Scholarship",
    "category": "Scholarships",
    "desc": "Supports economically weaker students pursuing higher education in engineering, medicine, and technical diplomas.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "60%+ in Class 12 & income criteria",
    "mode": "Online",
    "duration": "Duration of course",
    "deadline": "Annual (Dec)",
    "link": "https://licindia.in/golden-jubilee-foundation"
  },
  {
    "company": "SBI Foundation",
    "title": "SBI Asha Scholarship Program",
    "category": "Scholarships",
    "desc": "Financial aid for meritorious students from low-income families studying in IITs, IIMs, and premier colleges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top NIRF / IIT students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.sbifoundation.in/"
  },
  {
    "company": "Aditya Birla Group",
    "title": "Aditya Birla Scholarship Programme",
    "category": "Scholarships",
    "desc": "Prestigious merit scholarship for top rankers entering premier IITs, BITS Pilani, and IIMs.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year students at select IITs/BITS",
    "mode": "Online / Interview",
    "duration": "Duration of degree",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.adityabirlascholars.net/"
  },
  {
    "company": "OP Jindal Group",
    "title": "OP Jindal Engineering & Management Scholarship",
    "category": "Scholarships",
    "desc": "Merit-cum-leadership scholarship for students at premier engineering institutions in India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top-ranked students at partner institutes",
    "mode": "Online / Interview",
    "duration": "1 year",
    "deadline": "Annual (Aug)",
    "link": "https://www.opjems.com/"
  },
  {
    "company": "DST India",
    "title": "INSPIRE Scholarship (SHE)",
    "category": "Scholarships",
    "desc": "Department of Science & Technology scholarship for top 1% Class 12 students pursuing basic and natural sciences.",
    "streams": [
      "Engineering Physics",
      "Biotechnology"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Top 1% in Class 12 / JEE / NEET",
    "mode": "Online",
    "duration": "5 years",
    "deadline": "Annual (Nov-Dec)",
    "link": "https://www.online-inspire.gov.in/"
  },
  {
    "company": "AICTE",
    "title": "AICTE Pragati Scholarship for Girls",
    "category": "Scholarships",
    "desc": "Provides INR 50,000 per annum to girl students admitted to AICTE-approved degree and diploma technical courses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2"
    ],
    "payment": "Paid",
    "eligibility": "Female students in AICTE colleges",
    "mode": "Online (NSP)",
    "duration": "4 years",
    "deadline": "Annual (Oct-Dec)",
    "link": "https://www.aicte-india.org/schemes/students-development-schemes/Pragati"
  },
  {
    "company": "AICTE",
    "title": "AICTE Saksham Scholarship",
    "category": "Scholarships",
    "desc": "Supports differently-abled students pursuing technical education in AICTE-approved institutions.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Students with >=40% disability",
    "mode": "Online (NSP)",
    "duration": "4 years",
    "deadline": "Annual (Oct-Dec)",
    "link": "https://www.aicte-india.org/schemes/students-development-schemes/Saksham"
  },
  {
    "company": "AICTE",
    "title": "AICTE Swanath Scholarship Scheme",
    "category": "Scholarships",
    "desc": "Financial assistance for orphans, wards of martyred armed forces personnel, and COVID-affected families in technical courses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Eligible students in AICTE institutes",
    "mode": "Online (NSP)",
    "duration": "4 years",
    "deadline": "Annual",
    "link": "https://www.aicte-india.org/"
  },
  {
    "company": "KSB India",
    "title": "Prime Minister's Scholarship Scheme (PMSS)",
    "category": "Scholarships",
    "desc": "Supports dependent wards and widows of Ex-Servicemen and Coast Guard personnel pursuing professional technical degrees.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Wards of Ex-Servicemen",
    "mode": "Online (KSB)",
    "duration": "Duration of course",
    "deadline": "Annual (Oct-Nov)",
    "link": "https://ksb.gov.in/pm-scholarship.htm"
  },
  {
    "company": "Ministry of Education",
    "title": "Central Sector Scheme of Scholarships (CSSS)",
    "category": "Scholarships",
    "desc": "Merit-cum-means scholarship for college and university students ranking in the top 20th percentile of Class 12 boards.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Top 20th percentile in Class 12",
    "mode": "Online (NSP)",
    "duration": "Up to 5 years",
    "deadline": "Annual (Oct-Dec)",
    "link": "https://scholarships.gov.in/"
  },
  {
    "company": "UGC",
    "title": "Ishan Uday Special Scholarship",
    "category": "Scholarships",
    "desc": "Special scholarship scheme for students from the North Eastern Region pursuing general or technical degree courses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Domicile of North East India",
    "mode": "Online (NSP)",
    "duration": "Duration of degree",
    "deadline": "Annual",
    "link": "https://www.ugc.gov.in/"
  },
  {
    "company": "Buddy4Study",
    "title": "Buddy4Study Scholarship Aggregator",
    "category": "Scholarships",
    "desc": "Curated portal listing hundreds of CSR, government, and international scholarships for Indian engineering students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Scheme-specific criteria",
    "mode": "Online",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://www.buddy4study.com/"
  },
  {
    "company": "Protean eGov",
    "title": "Vidyasaarathi Scholarship Portal",
    "category": "Scholarships",
    "desc": "Technology-enabled platform connecting students with corporate-funded educational scholarships across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Scheme-specific criteria",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.vidyasaarathi.co.in/"
  },
  {
    "company": "Narotam Sekhsaria Foundation",
    "title": "PG Scholarship Programme",
    "category": "Scholarships",
    "desc": "Interest-free loan scholarship for Indian students pursuing postgraduate studies at top global and Indian universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian graduates under 30",
    "mode": "Online / Interview",
    "duration": "PG duration",
    "deadline": "Annual (Jan-Mar)",
    "link": "https://pg.nsfoundation.co.in/"
  },
  {
    "company": "Inlaks Shivdasani Foundation",
    "title": "Inlaks Scholarships",
    "category": "Scholarships",
    "desc": "Funds talented Indian students for master's and doctoral degrees at top-ranked universities in the US, UK, and Europe.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian citizens with top offers",
    "mode": "Online / Interview",
    "duration": "PG duration",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://www.inlaksfoundation.org/"
  },
  {
    "company": "JN Tata Endowment",
    "title": "JN Tata Endowment Loan Scholarship",
    "category": "Scholarships",
    "desc": "Supports Indian graduates pursuing higher studies abroad across engineering, sciences, and management.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian graduates",
    "mode": "Online / Interview",
    "duration": "PG duration",
    "deadline": "Annual (Jan-Mar)",
    "link": "https://jntataendowment.org/"
  },
  {
    "company": "KC Mahindra Trust",
    "title": "KC Mahindra Scholarships for Post-Graduate Studies",
    "category": "Scholarships",
    "desc": "Interest-free loan scholarships for Indian students admitted to reputable universities abroad.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "First-class degree holders",
    "mode": "Online / Interview",
    "duration": "PG duration",
    "deadline": "Annual (Mar)",
    "link": "https://www.kcmet.org/"
  },
  {
    "company": "Sitaram Jindal Foundation",
    "title": "Sitaram Jindal Scholarship",
    "category": "Scholarships",
    "desc": "Merit-cum-means scholarship for engineering, medical, and diploma students from low-income households.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Income & marks criteria",
    "mode": "Offline / Online",
    "duration": "Duration of course",
    "deadline": "Rolling",
    "link": "https://www.sitaramjindalfoundation.org/"
  },
  {
    "company": "Swami Dayanand Foundation",
    "title": "Merit-cum-Means Engineering Scholarship",
    "category": "Scholarships",
    "desc": "Supports talented B.Tech students at government and private colleges across India with annual tuition grants.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "80%+ in 12th & JEE rank",
    "mode": "Online",
    "duration": "1 year (renewable)",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.swamidayanand.org/"
  },
  {
    "company": "Foundation For Excellence",
    "title": "FFE Engineering Scholarship",
    "category": "Scholarships",
    "desc": "Provides full tuition, mentoring, and placement training to academically bright, financially constrained B.Tech students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year B.Tech with strong JEE/state rank",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Aug-Dec)",
    "link": "https://ffe.org/"
  },
  {
    "company": "Dakshana Foundation",
    "title": "Dakshana Scholars Program",
    "category": "Scholarships",
    "desc": "Supports gifted students from rural and low-income backgrounds preparing for IIT-JEE and higher STEM education.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "JNV / government school students",
    "mode": "Residential / Online",
    "duration": "1-2 years",
    "deadline": "Annual",
    "link": "https://www.dakshana.org/"
  },
  {
    "company": "L'Oréal India",
    "title": "For Young Women in Science Scholarship",
    "category": "Scholarships",
    "desc": "Awards INR 2.5 lakh to young women pursuing graduation in science, engineering, or medicine.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Female Class 12 passouts (85%+)",
    "mode": "Online / Interview",
    "duration": "Graduation duration",
    "deadline": "Annual (Dec-Jan)",
    "link": "https://www.loreal.com/en/india/articles/commitments/for-young-women-in-science/"
  },
  {
    "company": "Amazon",
    "title": "Amazon Future Engineer Scholarship India",
    "category": "Scholarships",
    "desc": "Awards INR 2 lakh over 4 years, a laptop, and mentorship to female 1st-year CS/IT engineering students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Female 1st-year CS/IT students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Nov-Jan)",
    "link": "https://www.amazonfutureengineer.in/"
  },
  {
    "company": "Google",
    "title": "Generation Google Scholarship (APAC)",
    "category": "Scholarships",
    "desc": "Supports women in computer science across Asia-Pacific with cash awards based on academic excellence and leadership.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3"
    ],
    "payment": "Paid",
    "eligibility": "Women in CS/CE/related fields",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Apr)",
    "link": "https://buildyourfuture.withgoogle.com/scholarships/generation-google-scholarship-apac"
  },
  {
    "company": "Adobe",
    "title": "Adobe India Women-in-Technology Scholarship",
    "category": "Scholarships",
    "desc": "Recognizes outstanding female undergraduates in CS/IT/ECE with tuition coverage, mentorship, and internship opportunity.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Female pre-final year students",
    "mode": "Online / Interview",
    "duration": "1 year",
    "deadline": "Annual (Sep-Oct)",
    "link": "https://www.adobe.com/in/lead/creativecloud/women-in-technology.html"
  },
  {
    "company": "Palantir",
    "title": "Palantir Women in Technology Scholarship",
    "category": "Scholarships",
    "desc": "Grants and mentorship for female undergraduate students studying computer science and software engineering.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women in CS/Engineering",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Spring)",
    "link": "https://www.palantir.com/careers/students/scholarship/"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA Graduate Fellowship",
    "category": "Scholarships",
    "desc": "Supports PhD students conducting outstanding research in GPU computing, AI, and graphics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduating students entering PhD",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Sep)",
    "link": "https://research.nvidia.com/graduate-fellowships"
  },
  {
    "company": "Qualcomm",
    "title": "Qualcomm Innovation Fellowship India",
    "category": "Scholarships",
    "desc": "Funds PhD and master's student research proposals in wireless, AI, and semiconductor engineering.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "PG / PhD students at partner IITs/IISc",
    "mode": "Online / Pitch",
    "duration": "1 year",
    "deadline": "Annual (Feb)",
    "link": "https://www.qualcomm.com/research/university-relations/innovation-fellowship"
  },
  {
    "company": "USIEF",
    "title": "Fulbright-Nehru Master's Fellowships",
    "category": "Scholarships",
    "desc": "Fully funded fellowships for outstanding Indians to pursue master's degrees at top US universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian citizens with degree & leadership",
    "mode": "Online / Interview",
    "duration": "1-2 years",
    "deadline": "Annual (May)",
    "link": "https://www.usief.org.in/"
  },
  {
    "company": "UK FCDO",
    "title": "Chevening Scholarships",
    "category": "Scholarships",
    "desc": "UK government's global scholarship programme covering full tuition and living costs for a 1-year master's in the UK.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduates with 2 years work exp",
    "mode": "Online / Interview",
    "duration": "1 year",
    "deadline": "Annual (Nov)",
    "link": "https://www.chevening.org/"
  },
  {
    "company": "CSC UK",
    "title": "Commonwealth Scholarships",
    "category": "Scholarships",
    "desc": "Funded master's and PhD scholarships in the UK for citizens of Commonwealth countries including India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian citizens with UG degree",
    "mode": "Online",
    "duration": "1-3 years",
    "deadline": "Annual (Oct)",
    "link": "https://cscuk.fcdo.gov.uk/"
  },
  {
    "company": "Rhodes Trust",
    "title": "Rhodes Scholarship for India",
    "category": "Scholarships",
    "desc": "World's oldest international scholarship funding postgraduate study at the University of Oxford.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian citizens aged 18-24",
    "mode": "Online / Interview",
    "duration": "2-3 years",
    "deadline": "Annual (Jul)",
    "link": "https://www.rhodeshouse.ox.ac.uk/"
  },
  {
    "company": "Gates Cambridge",
    "title": "Gates Cambridge Scholarship",
    "category": "Scholarships",
    "desc": "Full-cost scholarship for outstanding applicants from outside the UK to pursue a postgraduate degree at Cambridge.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "International PG applicants",
    "mode": "Online / Interview",
    "duration": "1-4 years",
    "deadline": "Annual (Oct/Dec)",
    "link": "https://www.gatescambridge.org/"
  },
  {
    "company": "European Union",
    "title": "Erasmus Mundus Joint Masters",
    "category": "Scholarships",
    "desc": "Full scholarships for international students to study joint master's degrees across multiple European universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Bachelor's degree holders",
    "mode": "Online",
    "duration": "2 years",
    "deadline": "Annual (Nov-Feb)",
    "link": "https://erasmus-plus.ec.europa.eu/"
  },
  {
    "company": "DAAD",
    "title": "DAAD Study Scholarships for STEM",
    "category": "Scholarships",
    "desc": "Funds international graduates to pursue master's degrees in engineering and sciences in Germany.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Bachelor's graduates",
    "mode": "Online",
    "duration": "10-24 months",
    "deadline": "Annual (Oct-Nov)",
    "link": "https://www.daad.in/"
  },
  {
    "company": "MEXT Japan",
    "title": "MEXT Japanese Government Scholarship",
    "category": "Scholarships",
    "desc": "Full tuition, monthly stipend, and airfare for undergraduate and research students studying in Japan.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian citizens meeting age/academic rules",
    "mode": "Embassy / University",
    "duration": "2-5 years",
    "deadline": "Annual (May)",
    "link": "https://www.in.emb-japan.go.jp/"
  },
  {
    "company": "Campus France",
    "title": "Eiffel Excellence Scholarship",
    "category": "Scholarships",
    "desc": "French Ministry of Europe and Foreign Affairs scholarship for top international master's and PhD students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Nominated by French universities",
    "mode": "University-nominated",
    "duration": "12-36 months",
    "deadline": "Annual (Jan)",
    "link": "https://www.campusfrance.org/en/eiffel-scholarship-program-of-excellence"
  },
  {
    "company": "Swiss Government",
    "title": "Swiss Government Excellence Scholarships",
    "category": "Scholarships",
    "desc": "Research fellowships and PhD scholarships for foreign scholars at Swiss public universities and ETH/EPFL.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Master's / PhD candidates",
    "mode": "Embassy",
    "duration": "1-3 years",
    "deadline": "Annual (Nov)",
    "link": "https://www.sbfi.admin.ch/"
  },
  {
    "company": "Stanford University",
    "title": "Knight-Hennessy Scholars",
    "category": "Scholarships",
    "desc": "Full funding for graduate education at Stanford University across engineering, business, and sciences.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Applicants to Stanford grad programs",
    "mode": "Online / Immersion",
    "duration": "Up to 3 years",
    "deadline": "Annual (Oct)",
    "link": "https://knight-hennessy.stanford.edu/"
  },
  {
    "company": "Tsinghua University",
    "title": "Schwarzman Scholars",
    "category": "Scholarships",
    "desc": "Fully funded 1-year master's in global affairs at Schwarzman College in Beijing for future tech and policy leaders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate degree holders",
    "mode": "Online / Interview",
    "duration": "1 year",
    "deadline": "Annual (Sep)",
    "link": "https://www.schwarzmanscholars.org/"
  },
  {
    "company": "University of Toronto",
    "title": "Lester B. Pearson International Scholarship",
    "category": "Scholarships",
    "desc": "Covers tuition, books, and residence for 4 years at the University of Toronto for exceptional international students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "School-nominated incoming students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Nov)",
    "link": "https://future.utoronto.ca/pearson/about/"
  },
  {
    "company": "Rotary International",
    "title": "Rotary Foundation Global Grant",
    "category": "Scholarships",
    "desc": "Funds graduate-level coursework or research in areas like clean water, environment, and technology.",
    "streams": [
      "Civil Engineering",
      "Biotechnology",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduate study applicants",
    "mode": "Club-sponsored",
    "duration": "1-4 years",
    "deadline": "Rolling",
    "link": "https://www.rotary.org/en/our-programs/scholarships"
  },
  {
    "company": "Zonta International",
    "title": "Amelia Earhart Fellowship",
    "category": "Scholarships",
    "desc": "USD 10,000 fellowship for women pursuing PhD/doctoral degrees in aerospace engineering and space sciences.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women in aerospace PhD",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Nov)",
    "link": "https://www.zonta.org/"
  },
  {
    "company": "AAUW",
    "title": "AAUW International Fellowships",
    "category": "Scholarships",
    "desc": "Supports women who are not US citizens pursuing full-time graduate or postgraduate study in the United States.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women international grad students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Nov)",
    "link": "https://www.aauw.org/resources/programs/fellowships-grants/current-opportunities/international/"
  },
  {
    "company": "Schlumberger Foundation",
    "title": "Faculty for the Future Fellowship",
    "category": "Scholarships",
    "desc": "Supports women from developing countries pursuing PhD or post-doc studies in STEM at top global universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women in STEM PhD/Postdoc",
    "mode": "Online",
    "duration": "1 year (renewable)",
    "deadline": "Annual (Nov)",
    "link": "https://www.facultyforthefuture.net/"
  },
  {
    "company": "IEEE Computer Society",
    "title": "Richard E. Merwin Student Scholarship",
    "category": "Scholarships",
    "desc": "Awards USD 1,000+ to active IEEE Computer Society student members demonstrating academic excellence and leadership.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "IEEE CS student members",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Biannual (Apr / Sep)",
    "link": "https://www.computer.org/volunteering/awards/scholarships/merwin"
  },
  {
    "company": "ACM SIGHPC",
    "title": "Computational & Data Science Fellowships",
    "category": "Scholarships",
    "desc": "USD 15,000 annual stipend for underrepresented students pursuing graduate degrees in data science and HPC.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduate students in HPC/Data",
    "mode": "Online",
    "duration": "Up to 2 years",
    "deadline": "Annual (Apr)",
    "link": "https://www.sighpc.org/for-your-career/fellowships"
  },
  {
    "company": "ASME",
    "title": "ASME Engineering Scholarships",
    "category": "Scholarships",
    "desc": "Multiple annual scholarships for undergraduate mechanical engineering students who are ASME student members.",
    "streams": [
      "Mechanical Engineering",
      "Aerospace Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "ASME student members",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Mar)",
    "link": "https://www.asme.org/asme-programs/students-and-faculty/scholarships"
  },
  {
    "company": "SAE International",
    "title": "SAE Engineering Scholarships",
    "category": "Scholarships",
    "desc": "Merit scholarships for incoming and current undergraduate mobility and automotive engineering students.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Aerospace Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering undergraduates",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Mar)",
    "link": "https://www.sae.org/participate/scholarships"
  },
  {
    "company": "AIAA Foundation",
    "title": "AIAA Undergraduate Scholarships",
    "category": "Scholarships",
    "desc": "Supports undergraduate students majoring in aerospace engineering and related sciences.",
    "streams": [
      "Aerospace Engineering"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "AIAA student members",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Jan)",
    "link": "https://www.aiaa.org/get-involved/students-educators/scholarships-graduate-awards"
  },
  {
    "company": "ASHRAE",
    "title": "ASHRAE Undergraduate Engineering Grants",
    "category": "Scholarships",
    "desc": "Scholarships and senior design project grants for mechanical and HVAC engineering students.",
    "streams": [
      "Mechanical Engineering",
      "Civil Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "ASHRAE student members",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Dec/May)",
    "link": "https://www.ashrae.org/communities/student-zone/scholarships-and-grants"
  },
  {
    "company": "Society of Women Engineers",
    "title": "SWE Scholarships",
    "category": "Scholarships",
    "desc": "Over USD 1.5M awarded annually to women pursuing ABET-accredited or equivalent engineering degrees.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Women in engineering",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Biannual (Feb / May)",
    "link": "https://swe.org/scholarships/"
  },
  {
    "company": "Tata Capital",
    "title": "Tata Capital Pankh Scholarship",
    "category": "Scholarships",
    "desc": "Supports students from economically weaker sections pursuing undergraduate degrees and diplomas in India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students (60%+ marks)",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual (Sep-Nov)",
    "link": "https://www.tatacapital.com/"
  },
  {
    "company": "Siemens India",
    "title": "Siemens Scholarship Program",
    "category": "Scholarships",
    "desc": "Covers tuition, books, and mentoring for meritorious 1st-year engineering students at government colleges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year govt engineering students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual (Dec-Jan)",
    "link": "https://www.siemens.com/in/en/company/sustainability/corporate-citizenship/siemens-scholarship-program.html"
  },
  {
    "company": "Rolls-Royce India",
    "title": "Rolls-Royce Unnati Scholarship",
    "category": "Scholarships",
    "desc": "Supports female engineering students in India pursuing undergraduate degrees in aerospace, marine, or CS.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Female B.Tech students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.rolls-royce.com/"
  },
  {
    "company": "Schaeffler India",
    "title": "Schaeffler Hope Engineering Scholarship",
    "category": "Scholarships",
    "desc": "Financial assistance for engineering students from economically weaker backgrounds across India.",
    "streams": [
      "Mechanical Engineering",
      "Automobile Engineering",
      "Electrical Engineering (EE)"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "1st-year engineering students",
    "mode": "Online",
    "duration": "4 years",
    "deadline": "Annual",
    "link": "https://www.schaeffler.co.in/"
  },
  {
    "company": "Keep India Smiling",
    "title": "Colgate Keep India Smiling Scholarship",
    "category": "Scholarships",
    "desc": "Supports meritorious students in technical and vocational streams with financial grants and mentorship.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students (60%+ marks)",
    "mode": "Online",
    "duration": "1-3 years",
    "deadline": "Annual",
    "link": "https://www.colgatepalmolive.co.in/"
  },
  {
    "company": "Nikon India",
    "title": "Nikon Scholarship Program",
    "category": "Scholarships",
    "desc": "Financial aid for students from underprivileged families pursuing technical or creative courses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Family income criteria",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.nikon.co.in/"
  },
  {
    "company": "NSDL",
    "title": "NSDL Shiksha Sahyog Scholarship",
    "category": "Scholarships",
    "desc": "Supports students pursuing higher education in engineering, management, and sciences.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://nsdl.co.in/"
  },
  {
    "company": "G.P. Birla Foundation",
    "title": "G.P. Birla Scholarship",
    "category": "Scholarships",
    "desc": "Merit-cum-means scholarship for West Bengal Class 12 toppers entering engineering and medical colleges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "West Bengal Class 12 toppers",
    "mode": "Online",
    "duration": "Duration of degree",
    "deadline": "Annual (Jul-Aug)",
    "link": "https://www.gpbirlafoundation.com/"
  },
  {
    "company": "Santoor",
    "title": "Santoor Women's Scholarship",
    "category": "Scholarships",
    "desc": "Supports young women from Andhra Pradesh, Telangana, Karnataka, and Chhattisgarh pursuing higher education.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Young women from eligible states",
    "mode": "Online",
    "duration": "3-4 years",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.santoorscholarships.com/"
  },
  {
    "company": "Legrand",
    "title": "Legrand Empowering Scholarship",
    "category": "Scholarships",
    "desc": "Supports meritorious girl students pursuing B.Tech, B.E., or B.Arch across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1"
    ],
    "payment": "Paid",
    "eligibility": "Female B.Tech students (70%+ in 12th)",
    "mode": "Online",
    "duration": "Duration of degree",
    "deadline": "Annual (Aug)",
    "link": "https://www.legrand.co.in/"
  },
  {
    "company": "Virtusa",
    "title": "Virtusa Engineering Excellence Scholarship",
    "category": "Scholarships",
    "desc": "Merit scholarships for computer science and IT undergraduates demonstrating strong coding skills.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "CS/IT undergraduates",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.virtusa.com/"
  },
  {
    "company": "Eaton",
    "title": "Eaton Pratibha Awards",
    "category": "Scholarships",
    "desc": "Recognizes and rewards high-performing women engineering students across India.",
    "streams": [
      "Mechanical Engineering",
      "Electrical Engineering (EE)",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Female engineering students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.eaton.com/"
  },
  {
    "company": "Infineon",
    "title": "Infineon Engineering Scholarship",
    "category": "Scholarships",
    "desc": "Supports top semiconductor and electronics engineering students with financial aid and mentorship.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "ECE/EEE students",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://www.infineon.com/"
  },
  {
    "company": "Aga Khan Foundation",
    "title": "International Scholarship Programme",
    "category": "Scholarships",
    "desc": "50% grant / 50% loan scholarships for outstanding postgraduate students from developing countries.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "PG students with financial need",
    "mode": "Local office",
    "duration": "2 years",
    "deadline": "Annual (Mar)",
    "link": "https://the.akdn/en/what-we-do/developing-human-capacity/education/international-scholarship-programme"
  },
  {
    "company": "JN Endowment",
    "title": "Sir Ratan Tata Trust Post-Graduate",
    "category": "Scholarships",
    "desc": "Scholarships for Indian graduates pursuing specialized master's and research degrees.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian graduates",
    "mode": "Online",
    "duration": "PG duration",
    "deadline": "Annual",
    "link": "https://www.tatatrusts.org/"
  },
  {
    "company": "University of Oxford",
    "title": "Weidenfeld-Hoffmann Scholarships",
    "category": "Scholarships",
    "desc": "Full tuition and living stipend for graduate students from emerging economies studying at Oxford.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Oxford PG applicants",
    "mode": "Online",
    "duration": "1-2 years",
    "deadline": "Annual (Dec-Jan)",
    "link": "https://www.ox.ac.uk/admissions/graduate/fees-and-funding/fees-funding-and-scholarship-search/weidenfeld-hoffmann-scholarships-and-leadership-programme"
  },
  {
    "company": "University of Melbourne",
    "title": "Melbourne Graduate Research Scholarships",
    "category": "Scholarships",
    "desc": "Full fee offset and living allowance for international master's and PhD research students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Research degree applicants",
    "mode": "Online",
    "duration": "2-3.5 years",
    "deadline": "Rolling",
    "link": "https://scholarships.unimelb.edu.au/"
  },
  {
    "company": "Australian Government",
    "title": "Australia Awards Scholarships",
    "category": "Scholarships",
    "desc": "Long-term development awards administered by DFAT for study at participating Australian universities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Eligible partner country citizens",
    "mode": "Online",
    "duration": "PG duration",
    "deadline": "Annual (Apr)",
    "link": "https://www.dfat.gov.au/people-to-people/australia-awards"
  },
  {
    "company": "NPTEL",
    "title": "Engineering Online Courses",
    "category": "Training & Bootcamps",
    "desc": "Learn engineering, science and technology subjects through structured online courses created by faculty members from leading institutions. Build technical knowledge and strengthen your academic foundation.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Generally open to interested learners",
    "mode": "Online",
    "duration": "Course-specific",
    "deadline": "Multiple enrolment cycles",
    "link": "https://nptel.ac.in/"
  },
  {
    "company": "SWAYAM",
    "title": "SWAYAM National MOOCs",
    "category": "Training & Bootcamps",
    "desc": "Government of India platform offering free credit-transferable engineering courses from IITs, NITs, and UGC.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all students",
    "mode": "Online",
    "duration": "4-12 weeks",
    "deadline": "Biannual (Jan / Jul)",
    "link": "https://swayam.gov.in/"
  },
  {
    "company": "Coursera",
    "title": "Coursera for Campus & Financial Aid",
    "category": "Training & Bootcamps",
    "desc": "University-grade specializations in machine learning, cloud, algorithms, and core engineering with financial aid.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://www.coursera.org/"
  },
  {
    "company": "edX",
    "title": "edX MicroBachelors & Engineering Courses",
    "category": "Training & Bootcamps",
    "desc": "Free audit access to engineering and computer science courses from MIT, Harvard, Berkeley, and TU Delft.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://www.edx.org/"
  },
  {
    "company": "MIT",
    "title": "MIT OpenCourseWare (OCW)",
    "category": "Training & Bootcamps",
    "desc": "Free lecture notes, problem sets, exams, and videos from virtually every MIT undergraduate engineering course.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to everyone",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://ocw.mit.edu/"
  },
  {
    "company": "Harvard University",
    "title": "CS50: Introduction to Computer Science",
    "category": "Training & Bootcamps",
    "desc": "World-famous introductory CS bootcamp covering C, Python, SQL, and web development with free certificate options.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all beginners",
    "mode": "Online",
    "duration": "12 weeks (self-paced)",
    "deadline": "Ongoing",
    "link": "https://cs50.harvard.edu/x/"
  },
  {
    "company": "freeCodeCamp",
    "title": "freeCodeCamp Full-Stack Curriculum",
    "category": "Training & Bootcamps",
    "desc": "100% free interactive coding bootcamp covering responsive web design, JavaScript, Python, and data science.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.freecodecamp.org/"
  },
  {
    "company": "The Odin Project",
    "title": "The Odin Project Full-Stack Path",
    "category": "Training & Bootcamps",
    "desc": "Project-based open-source curriculum teaching HTML, CSS, JavaScript, React, Node.js, and Ruby on Rails.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Self-taught & student devs",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.theodinproject.com/"
  },
  {
    "company": "University of Helsinki",
    "title": "Full Stack Open",
    "category": "Training & Bootcamps",
    "desc": "Deep-dive modern web development course covering React, Redux, Node.js, GraphQL, TypeScript, and Docker.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Basic programming knowledge",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://fullstackopen.com/en/"
  },
  {
    "company": "fast.ai",
    "title": "Practical Deep Learning for Coders",
    "category": "Training & Bootcamps",
    "desc": "Top-down, code-first deep learning bootcamp using PyTorch and Hugging Face without heavy math prerequisites.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "1 year of Python coding",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://course.fast.ai/"
  },
  {
    "company": "DeepLearning.AI",
    "title": "Generative AI & ML Specializations",
    "category": "Training & Bootcamps",
    "desc": "Short courses and specializations on LLMs, RAG, agentic AI, and deep learning taught by Andrew Ng and partners.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python programmers",
    "mode": "Online",
    "duration": "1-12 weeks",
    "deadline": "Ongoing",
    "link": "https://www.deeplearning.ai/"
  },
  {
    "company": "Hugging Face",
    "title": "Hugging Face NLP, RL & Audio Courses",
    "category": "Training & Bootcamps",
    "desc": "Free community-driven courses on Transformers, Diffusion models, Deep Reinforcement Learning, and AI Agents.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Python & PyTorch learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://huggingface.co/learn"
  },
  {
    "company": "Kaggle",
    "title": "Kaggle Learn Micro-Courses",
    "category": "Training & Bootcamps",
    "desc": "Fast, hands-on micro-courses in Python, Pandas, SQL, feature engineering, and computer vision.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "4-6 hours each",
    "deadline": "Ongoing",
    "link": "https://www.kaggle.com/learn"
  },
  {
    "company": "Google Cloud",
    "title": "Google Cloud Skills Boost",
    "category": "Training & Bootcamps",
    "desc": "Hands-on labs, quest badges, and certification prep for Google Cloud architecture, Kubernetes, and Vertex AI.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & cloud learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.cloudskillsboost.google/"
  },
  {
    "company": "AWS",
    "title": "AWS Skill Builder",
    "category": "Training & Bootcamps",
    "desc": "Over 600 free digital courses, Cloud Quest role-playing games, and AWS Certified Cloud Practitioner prep.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://skillbuilder.aws/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Learn Training Paths",
    "category": "Training & Bootcamps",
    "desc": "Free interactive learning modules for Azure, .NET, Power BI, GitHub Copilot, and cybersecurity fundamentals.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://learn.microsoft.com/"
  },
  {
    "company": "Cisco",
    "title": "Cisco Skills for All",
    "category": "Training & Bootcamps",
    "desc": "Free self-paced courses in networking, ethical hacking, Python, and data analytics from Cisco.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://skillsforall.com/"
  },
  {
    "company": "Linux Foundation",
    "title": "Linux Foundation Free Training",
    "category": "Training & Bootcamps",
    "desc": "Introductory courses on Linux, Kubernetes, Open Source licensing, and DevOps fundamentals.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://training.linuxfoundation.org/resources/free-courses/"
  },
  {
    "company": "MongoDB",
    "title": "MongoDB University",
    "category": "Training & Bootcamps",
    "desc": "Free official courses and developer certification prep for MongoDB Atlas, aggregation, and schema design.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://learn.mongodb.com/"
  },
  {
    "company": "Neo4j",
    "title": "Neo4j GraphAcademy",
    "category": "Training & Bootcamps",
    "desc": "Free self-paced courses on graph databases, Cypher query language, and GraphRAG for LLMs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://graphacademy.neo4j.com/"
  },
  {
    "company": "Databricks",
    "title": "Databricks Academy & Lakehouse Training",
    "category": "Training & Bootcamps",
    "desc": "Learn Apache Spark, Delta Lake, and Generative AI engineering on the Databricks platform.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & data engineers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.databricks.com/learn/training/home"
  },
  {
    "company": "Snowflake",
    "title": "Snowflake University Essentials",
    "category": "Training & Bootcamps",
    "desc": "Free hands-on badges covering data warehousing, Snowpark, and cloud data engineering.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://learn.snowflake.com/"
  },
  {
    "company": "HashiCorp",
    "title": "HashiCorp Developer Tutorials",
    "category": "Training & Bootcamps",
    "desc": "Step-by-step interactive labs for Terraform, Vault, Consul, and Packer.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "DevOps learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://developer.hashicorp.com/tutorials"
  },
  {
    "company": "Docker",
    "title": "Docker Labs & Workshops",
    "category": "Training & Bootcamps",
    "desc": "Hands-on tutorials for containerizing apps, Docker Compose, and multi-stage builds.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers & students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://docs.docker.com/get-started/"
  },
  {
    "company": "GitHub",
    "title": "GitHub Skills Interactive Courses",
    "category": "Training & Bootcamps",
    "desc": "Learn Git, pull requests, GitHub Actions, and Copilot directly inside real GitHub repositories.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "1-2 hours each",
    "deadline": "Ongoing",
    "link": "https://skills.github.com/"
  },
  {
    "company": "Exercism",
    "title": "Exercism Coding Practice & Mentoring",
    "category": "Training & Bootcamps",
    "desc": "Free coding exercises and human mentorship across 65+ programming languages.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://exercism.org/"
  },
  {
    "company": "Roadmap.sh",
    "title": "Developer Roadmaps & Guides",
    "category": "Training & Bootcamps",
    "desc": "Community-curated step-by-step learning paths for Frontend, Backend, DevOps, AI, and Cybersecurity.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://roadmap.sh/"
  },
  {
    "company": "Nand2Tetris",
    "title": "From Nand to Tetris",
    "category": "Training & Bootcamps",
    "desc": "Build a modern computer system from basic logic gates up to an operating system and Tetris game.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "CS/ECE students",
    "mode": "Online",
    "duration": "12 weeks",
    "deadline": "Ongoing",
    "link": "https://www.nand2tetris.org/"
  },
  {
    "company": "MIT",
    "title": "The Missing Semester of Your CS Education",
    "category": "Training & Bootcamps",
    "desc": "Master shell scripting, Vim, Git, debugging, profiling, and security tools often skipped in lectures.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "11 lectures",
    "deadline": "Ongoing",
    "link": "https://missing.csail.mit.edu/"
  },
  {
    "company": "UC Berkeley",
    "title": "CS61A & CS61B Open Materials",
    "category": "Training & Bootcamps",
    "desc": "Access UC Berkeley's renowned Structure and Interpretation of Computer Programs and Data Structures courses.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://cs61a.org/"
  },
  {
    "company": "Stanford Online",
    "title": "Stanford Engineering Everywhere",
    "category": "Training & Bootcamps",
    "desc": "Free lecture videos and assignments for Stanford's core CS, AI, and linear systems courses.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://see.stanford.edu/"
  },
  {
    "company": "CMU",
    "title": "Carnegie Mellon Open Learning Initiative",
    "category": "Training & Bootcamps",
    "desc": "Free open courses in logic, statistics, computer systems, and STEM readiness from CMU.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://oli.cmu.edu/"
  },
  {
    "company": "MathWorks",
    "title": "MATLAB & Simulink Onramp",
    "category": "Training & Bootcamps",
    "desc": "Free interactive 2-hour onramps for MATLAB, Simulink, Control Design, and Signal Processing.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechanical Engineering",
      "Civil Engineering",
      "Chemical Engineering",
      "Aerospace Engineering",
      "Automobile Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "2 hours each",
    "deadline": "Ongoing",
    "link": "https://matlabacademy.mathworks.com/"
  },
  {
    "company": "ANSYS",
    "title": "Ansys Innovation Courses",
    "category": "Training & Bootcamps",
    "desc": "Free simulation courses covering FEA, CFD, electromagnetics, and thermal analysis for engineering students.",
    "streams": [
      "Mechanical Engineering",
      "Aerospace Engineering",
      "Civil Engineering",
      "Automobile Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://courses.ansys.com/"
  },
  {
    "company": "Autodesk",
    "title": "Autodesk Design & CAD Learning",
    "category": "Training & Bootcamps",
    "desc": "Free Fusion 360, AutoCAD, and Revit training pathways with student software licenses.",
    "streams": [
      "Mechanical Engineering",
      "Civil Engineering",
      "Automobile Engineering",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.autodesk.com/learn"
  },
  {
    "company": "SolidWorks",
    "title": "MySolidWorks Student Training",
    "category": "Training & Bootcamps",
    "desc": "CAD modeling, simulation, and CSWA certification preparation modules for mechanical engineers.",
    "streams": [
      "Mechanical Engineering",
      "Automobile Engineering",
      "Mechatronics Engineering",
      "Aerospace Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://my.solidworks.com/"
  },
  {
    "company": "NIELIT",
    "title": "NIELIT Digital & VLSI Bootcamps",
    "category": "Training & Bootcamps",
    "desc": "Government-backed training in embedded systems, IoT, VLSI, and cybersecurity across India.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian students",
    "mode": "Online / Centers",
    "duration": "4-16 weeks",
    "deadline": "Rolling",
    "link": "https://www.nielit.gov.in/"
  },
  {
    "company": "IIT Madras",
    "title": "IITM BS / NPTEL Data Science Prep",
    "category": "Training & Bootcamps",
    "desc": "Open foundational curriculum in statistics, Python, and machine learning from IIT Madras.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Rolling",
    "link": "https://study.iitm.ac.in/ds/"
  },
  {
    "company": "Scaler",
    "title": "Scaler Free Masterclasses",
    "category": "Training & Bootcamps",
    "desc": "Live masterclasses on system design, dynamic programming, LLD, and backend engineering.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students & devs",
    "mode": "Online",
    "duration": "2-3 hours",
    "deadline": "Weekly",
    "link": "https://www.scaler.com/events/"
  },
  {
    "company": "Crio.Do",
    "title": "Crio Winter of Doing & Projects",
    "category": "Training & Bootcamps",
    "desc": "Learn-by-doing software externships and micro-experiences in backend, REST APIs, and full-stack.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Seasonal",
    "link": "https://www.crio.do/"
  },
  {
    "company": "Masai School",
    "title": "Masai Coding & Web Bootcamps",
    "category": "Training & Bootcamps",
    "desc": "Outcome-driven full-stack web development and data analytics training programs in India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Graduating students",
    "mode": "Online",
    "duration": "30 weeks",
    "deadline": "Monthly cohorts",
    "link": "https://www.masaischool.com/"
  },
  {
    "company": "Newton School",
    "title": "Newton School Coding Bootcamp",
    "category": "Training & Bootcamps",
    "desc": "Structured full-stack and data science bootcamp with live mentorship and mock interviews.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & graduates",
    "mode": "Online",
    "duration": "6 months",
    "deadline": "Monthly cohorts",
    "link": "https://www.newtonschool.co/"
  },
  {
    "company": "LeetCode",
    "title": "LeetCode Explore Cards",
    "category": "Training & Bootcamps",
    "desc": "Interactive study plans for arrays, graphs, dynamic programming, and SQL interview prep.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://leetcode.com/explore/"
  },
  {
    "company": "HackerRank",
    "title": "HackerRank Skills Certification",
    "category": "Training & Bootcamps",
    "desc": "Timed skill assessments and prep kits in Python, Java, C++, SQL, and problem solving.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.hackerrank.com/skills-verification"
  },
  {
    "company": "GeeksforGeeks",
    "title": "GFG Must-Do DSA & Core CS",
    "category": "Training & Bootcamps",
    "desc": "Structured self-paced sheets covering OS, DBMS, Computer Networks, and Data Structures.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "CS/IT students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.geeksforgeeks.org/"
  },
  {
    "company": "Codecademy",
    "title": "Codecademy Free Coding Courses",
    "category": "Training & Bootcamps",
    "desc": "Interactive browser-based lessons for Python, JavaScript, SQL, Git, and Bash.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners & students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.codecademy.com/"
  },
  {
    "company": "Scrimba",
    "title": "Scrimba Interactive Frontend Courses",
    "category": "Training & Bootcamps",
    "desc": "Interactive screencast courses teaching HTML, CSS, JavaScript, React, and Tailwind.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://scrimba.com/"
  },
  {
    "company": "Frontend Masters",
    "title": "Frontend Masters Free Bootcamp",
    "category": "Training & Bootcamps",
    "desc": "Free introductory web development bootcamp covering HTML, CSS, and JavaScript fundamentals.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://frontendmasters.com/bootcamp/"
  },
  {
    "company": "Udacity",
    "title": "Udacity Free Tech Courses",
    "category": "Training & Bootcamps",
    "desc": "Free courses in Android, Git, Intro to Operating Systems, and Machine Learning.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.udacity.com/courses/all"
  },
  {
    "company": "Khan Academy",
    "title": "Khan Academy Computing & Math",
    "category": "Training & Bootcamps",
    "desc": "Master linear algebra, calculus, probability, and foundational algorithms interactively.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.khanacademy.org/"
  },
  {
    "company": "3Blue1Brown",
    "title": "Linear Algebra, Calculus & Neural Nets",
    "category": "Training & Bootcamps",
    "desc": "Visual, intuitive mathematical foundations for machine learning, Fourier transforms, and differential equations.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.3blue1brown.com/"
  },
  {
    "company": "OpenAI",
    "title": "OpenAI Cookbook & Prompting Guides",
    "category": "Training & Bootcamps",
    "desc": "Code examples and best practices for building LLM applications, embeddings, and evaluations.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://cookbook.openai.com/"
  },
  {
    "company": "Anthropic",
    "title": "Anthropic Prompt Engineering Interactive Tutorial",
    "category": "Training & Bootcamps",
    "desc": "Structured notebooks and guides for building reliable AI systems and tool-use workflows.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers & students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://docs.anthropic.com/en/docs/welcome"
  },
  {
    "company": "Google",
    "title": "Machine Learning Crash Course",
    "category": "Training & Bootcamps",
    "desc": "Google's fast-paced, practical introduction to machine learning with TensorFlow and interactive visualizations.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Basic Python knowledge",
    "mode": "Online",
    "duration": "15 hours",
    "deadline": "Ongoing",
    "link": "https://developers.google.com/machine-learning/crash-course"
  },
  {
    "company": "Google",
    "title": "Android Basics with Compose",
    "category": "Training & Bootcamps",
    "desc": "Official free course teaching Kotlin and Jetpack Compose for modern Android app development.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners & CS students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://developer.android.com/courses/android-basics-compose/course"
  },
  {
    "company": "Apple",
    "title": "Develop in Swift Tutorials",
    "category": "Training & Bootcamps",
    "desc": "Official Apple tutorials for learning Swift, SwiftUI, and Xcode app development.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://developer.apple.com/tutorials/develop-in-swift"
  },
  {
    "company": "Flutter",
    "title": "Flutter Codelabs & Learning Path",
    "category": "Training & Bootcamps",
    "desc": "Build cross-platform mobile, web, and desktop apps using Dart and Flutter.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://docs.flutter.dev/learn/pathway"
  },
  {
    "company": "Oracle",
    "title": "Oracle Java Learning Path",
    "category": "Training & Bootcamps",
    "desc": "Official tutorials and certification prep for modern Java SE, streams, and JVM tooling.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Java learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://dev.java/learn/"
  },
  {
    "company": "Rust Lang",
    "title": "The Rust Programming Language Book",
    "category": "Training & Bootcamps",
    "desc": "Official interactive book and Rustlings exercises for systems programming in Rust.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Programmers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://doc.rust-lang.org/book/"
  },
  {
    "company": "Go Dev",
    "title": "A Tour of Go",
    "category": "Training & Bootcamps",
    "desc": "Official interactive introduction to Go concurrency, interfaces, and backend programming.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Programmers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://go.dev/tour/"
  },
  {
    "company": "TypeScript",
    "title": "TypeScript Handbook & Playground",
    "category": "Training & Bootcamps",
    "desc": "Official guide to static typing, generics, and type-safe JavaScript development.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "JS developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.typescriptlang.org/docs/"
  },
  {
    "company": "SQLBolt",
    "title": "SQLBolt Interactive SQL Lessons",
    "category": "Training & Bootcamps",
    "desc": "Learn SQL queries, joins, aggregations, and schema design directly in the browser.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://sqlbolt.com/"
  },
  {
    "company": "RegexOne",
    "title": "RegexOne Interactive Regex",
    "category": "Training & Bootcamps",
    "desc": "Concise interactive exercises to master regular expressions for parsing and validation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "1-2 hours",
    "deadline": "Ongoing",
    "link": "https://regexone.com/"
  },
  {
    "company": "Learn Git Branching",
    "title": "Visual Interactive Git Tutorial",
    "category": "Training & Bootcamps",
    "desc": "Gamified browser sandbox for mastering Git branching, rebasing, and cherry-picking.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "2-3 hours",
    "deadline": "Ongoing",
    "link": "https://learngitbranching.js.org/"
  },
  {
    "company": "Cyfrin Updraft",
    "title": "Web3 & Smart Contract Security Bootcamp",
    "category": "Training & Bootcamps",
    "desc": "Free Solidity, Foundry, and smart-contract auditing courses by security researchers.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://updraft.cyfrin.io/"
  },
  {
    "company": "Alchemy University",
    "title": "Ethereum & Web3 Developer Bootcamp",
    "category": "Training & Bootcamps",
    "desc": "Free structured bootcamps covering cryptography, Solidity, and full-stack dApp development.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "JS developers",
    "mode": "Online",
    "duration": "7 weeks (self-paced)",
    "deadline": "Ongoing",
    "link": "https://www.alchemy.com/university"
  },
  {
    "company": "Espressif",
    "title": "ESP32 & Embedded IoT Learning",
    "category": "Training & Bootcamps",
    "desc": "Official ESP-IDF tutorials and hardware guides for Wi-Fi/BLE microcontroller projects.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ECE & IoT students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://docs.espressif.com/"
  },
  {
    "company": "STMicroelectronics",
    "title": "STM32 MOOCs & Embedded Training",
    "category": "Training & Bootcamps",
    "desc": "Free microcontroller, RTOS, and motor-control training modules from STMicroelectronics.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Embedded learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.st.com/content/st_com/en/support/learning/stm32-education.html"
  },
  {
    "company": "Cadence",
    "title": "Cadence Academic Network Training",
    "category": "Training & Bootcamps",
    "desc": "VLSI, RTL synthesis, and PCB design training courses available to university students.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "ECE/EEE students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.cadence.com/en_US/home/training.html"
  },
  {
    "company": "Synopsys",
    "title": "Synopsys Academic & Research Alliances",
    "category": "Training & Bootcamps",
    "desc": "Educational resources in ASIC design, verification, and EDA tooling for engineering campuses.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "University students",
    "mode": "Online / Campus",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.synopsys.com/academic-research.html"
  },
  {
    "company": "IEEE",
    "title": "IEEE Learning Network",
    "category": "Training & Bootcamps",
    "desc": "Technical webinars and continuing education courses across power systems, 5G, and AI.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "IEEE members & learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://iln.ieee.org/"
  },
  {
    "company": "GeeksforGeeks",
    "title": "Gfg 160 / DSA Bootcamps",
    "category": "Training & Bootcamps",
    "desc": "Structured 160-day coding challenge and interview preparation tracks for B.Tech students.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Engineering students",
    "mode": "Online",
    "duration": "160 days",
    "deadline": "Rolling",
    "link": "https://www.geeksforgeeks.org/"
  },
  {
    "company": "Internshala",
    "title": "Internshala Free Career Webinars",
    "category": "Training & Bootcamps",
    "desc": "Short workshops on resume building, Git, Python, and placement readiness for Indian students.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "Online",
    "duration": "1-2 hours",
    "deadline": "Weekly",
    "link": "https://trainings.internshala.com/"
  },
  {
    "company": "IBM",
    "title": "Cognitive Class Free Courses",
    "category": "Training & Bootcamps",
    "desc": "Free badges and hands-on labs in Data Science, Docker, Kubernetes, and Spark.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://cognitiveclass.ai/"
  },
  {
    "company": "Splunk",
    "title": "Splunk Free Fundamentals",
    "category": "Training & Bootcamps",
    "desc": "Learn log analysis, SIEM dashboards, and security operations using Splunk.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "IT & security students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.splunk.com/en_us/training/free-courses/overview.html"
  },
  {
    "company": "Elastic",
    "title": "Elastic Training Free Courses",
    "category": "Training & Bootcamps",
    "desc": "Free quick-starts on Elasticsearch, Kibana, and vector search for AI applications.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.elastic.co/training/free"
  },
  {
    "company": "Confluent",
    "title": "Confluent Kafka Developer Courses",
    "category": "Training & Bootcamps",
    "desc": "Free video courses and hands-on labs for Apache Kafka, event streaming, and Flink.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Backend developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://developer.confluent.io/courses/"
  },
  {
    "company": "Redis",
    "title": "Redis University",
    "category": "Training & Bootcamps",
    "desc": "Free online courses on in-memory caching, Redis Streams, and vector databases.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Backend developers",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://university.redis.io/"
  },
  {
    "company": "Linux Journey",
    "title": "Linux Journey Interactive Guide",
    "category": "Training & Bootcamps",
    "desc": "Bite-sized interactive lessons covering Linux command line, networking, and kernel basics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://linuxjourney.com/"
  },
  {
    "company": "CS Unplugged",
    "title": "System Design Primer",
    "category": "Training & Bootcamps",
    "desc": "Open-source guide to scalable distributed systems, load balancing, sharding, and caching.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "CS students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://github.com/donnemartin/system-design-primer"
  },
  {
    "company": "HackerOne",
    "title": "Bug Bounty Programme",
    "category": "Bug Bounty & CTF",
    "desc": "Explore ethical hacking and responsible vulnerability disclosure. Learn how security researchers identify vulnerabilities and report them to organisations. Eligible reports may receive financial rewards.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Depends on individual programme rules",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing programmes",
    "link": "https://www.hackerone.com/"
  },
  {
    "company": "Bugcrowd",
    "title": "Bugcrowd Vulnerability Disclosure",
    "category": "Bug Bounty & CTF",
    "desc": "Crowdsourced cybersecurity platform connecting ethical hackers with enterprise bug bounty programs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers 18+",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.bugcrowd.com/"
  },
  {
    "company": "Intigriti",
    "title": "Intigriti Bug Bounty Platform",
    "category": "Bug Bounty & CTF",
    "desc": "European ethical hacking and bug bounty platform featuring web, mobile, and API targets.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Registered researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.intigriti.com/"
  },
  {
    "company": "YesWeHack",
    "title": "YesWeHack Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Global bug bounty and vulnerability management platform with Dojo learning challenges.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Ethical hackers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.yeswehack.com/"
  },
  {
    "company": "Synack",
    "title": "Synack Red Team",
    "category": "Bug Bounty & CTF",
    "desc": "Vetted security researcher community conducting continuous penetration testing for enterprises.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Application & skills assessment",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://www.synack.com/red-team/"
  },
  {
    "company": "Immunefi",
    "title": "Immunefi Web3 Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Leading Web3 bug bounty platform protecting smart contracts and DeFi protocols with high-value bounties.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Smart contract auditors",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://immunefi.com/"
  },
  {
    "company": "Code4rena",
    "title": "Code4rena Audit Contests",
    "category": "Bug Bounty & CTF",
    "desc": "Competitive smart contract security auditing contests where wardens split prize pools for finding bugs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Solidity/Rust security devs",
    "mode": "Remote",
    "duration": "3-14 days per contest",
    "deadline": "Weekly",
    "link": "https://code4rena.com/"
  },
  {
    "company": "Sherlock",
    "title": "Sherlock Web3 Audit Contests",
    "category": "Bug Bounty & CTF",
    "desc": "Competitive audit platform rewarding security researchers for discovering protocol vulnerabilities.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Smart contract auditors",
    "mode": "Remote",
    "duration": "1-2 weeks",
    "deadline": "Weekly",
    "link": "https://www.sherlock.xyz/"
  },
  {
    "company": "Cantina",
    "title": "Cantina Security Competitions",
    "category": "Bug Bounty & CTF",
    "desc": "Web3 security marketplace hosting public audit competitions and bug bounties.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "1-3 weeks",
    "deadline": "Rolling",
    "link": "https://cantina.xyz/"
  },
  {
    "company": "HackenProof",
    "title": "HackenProof Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Web3 and Web2 bug bounty platform for crypto exchanges, wallets, and decentralized apps.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackenproof.com/"
  },
  {
    "company": "Google",
    "title": "Google Vulnerability Reward Program",
    "category": "Bug Bounty & CTF",
    "desc": "Report security vulnerabilities in Google web apps, Android, Chrome, and open-source software for rewards.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Global security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bughunters.google.com/"
  },
  {
    "company": "Apple",
    "title": "Apple Security Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Rewards researchers for discovering vulnerabilities in iOS, macOS, iCloud, and Apple Silicon.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://security.apple.com/bounty/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Bug Bounty Programs",
    "category": "Bug Bounty & CTF",
    "desc": "Earn bounties for qualifying vulnerabilities in Azure, Microsoft 365, Edge, Windows, and AI services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Global researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.microsoft.com/en-us/msrc/bounty"
  },
  {
    "company": "Meta",
    "title": "Meta Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Responsible disclosure program covering Facebook, Instagram, WhatsApp, and Meta Quest.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.facebook.com/whitehat"
  },
  {
    "company": "GitHub",
    "title": "GitHub Security Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Earn rewards for finding security flaws in GitHub.com, GitHub Enterprise, and Actions.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bounty.github.com/"
  },
  {
    "company": "GitLab",
    "title": "GitLab Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Public bug bounty program rewarding vulnerabilities in GitLab's self-managed and SaaS platforms.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://about.gitlab.com/security/"
  },
  {
    "company": "Mozilla",
    "title": "Mozilla Security Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report security bugs in Firefox, Thunderbird, and Mozilla web services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.mozilla.org/en-US/security/bug-bounty/"
  },
  {
    "company": "Cloudflare",
    "title": "Cloudflare Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities in Cloudflare's edge network, Workers, and Zero Trust products.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.cloudflare.com/disclosure/"
  },
  {
    "company": "Stripe",
    "title": "Stripe Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Responsible disclosure program for payment infrastructure and API security.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/stripe"
  },
  {
    "company": "Coinbase",
    "title": "Coinbase Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Rewards for identifying security vulnerabilities in Coinbase exchange, wallet, and smart contracts.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/coinbase"
  },
  {
    "company": "PayPal",
    "title": "PayPal Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Report security issues in PayPal, Venmo, and Braintree payment platforms.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/paypal"
  },
  {
    "company": "Shopify",
    "title": "Shopify Whitehat Program",
    "category": "Bug Bounty & CTF",
    "desc": "Earn bounties for finding vulnerabilities in Shopify's commerce platform and APIs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/shopify"
  },
  {
    "company": "Uber",
    "title": "Uber Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Rewarding ethical hackers for securing Uber's mobility and delivery platforms.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/uber"
  },
  {
    "company": "Airbnb",
    "title": "Airbnb Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Responsible vulnerability disclosure program for Airbnb web and mobile applications.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/airbnb"
  },
  {
    "company": "Dropbox",
    "title": "Dropbox Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report security flaws in Dropbox cloud storage and desktop/mobile clients.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/dropbox"
  },
  {
    "company": "Slack",
    "title": "Slack Security Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Earn rewards for finding vulnerabilities in Slack workspaces, APIs, and desktop apps.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/slack"
  },
  {
    "company": "Zoom",
    "title": "Zoom Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Vulnerability reward program covering Zoom video communications, SDKs, and web portals.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/zoom"
  },
  {
    "company": "Atlassian",
    "title": "Atlassian Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities across Jira, Confluence, Trello, and Bitbucket.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bugcrowd.com/atlassian"
  },
  {
    "company": "Tesla",
    "title": "Tesla Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities in Tesla vehicles, energy products, and web services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Automobile Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bugcrowd.com/tesla"
  },
  {
    "company": "Netflix",
    "title": "Netflix Vulnerability Disclosure",
    "category": "Bug Bounty & CTF",
    "desc": "Security vulnerability reporting program for Netflix streaming services and open-source tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bugcrowd.com/netflix"
  },
  {
    "company": "Intel",
    "title": "Intel Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Earn bounties for hardware, firmware, and software vulnerabilities in Intel products.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Hardware/firmware researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.intel.com/content/www/us/en/security-center/bug-bounty-program.html"
  },
  {
    "company": "AMD",
    "title": "AMD Product Security Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Responsible disclosure for AMD CPUs, GPUs, and firmware security.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.amd.com/en/resources/product-security.html"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA Product Security",
    "category": "Bug Bounty & CTF",
    "desc": "Report security vulnerabilities in NVIDIA GPU drivers, Jetson, and AI software.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.nvidia.com/en-us/security/"
  },
  {
    "company": "Qualcomm",
    "title": "Qualcomm Vulnerability Rewards",
    "category": "Bug Bounty & CTF",
    "desc": "Bounties for identifying security issues in Snapdragon chipsets, modems, and firmware.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Mobile/firmware researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.qualcomm.com/company/product-security"
  },
  {
    "company": "Samsung",
    "title": "Samsung Mobile Security Rewards",
    "category": "Bug Bounty & CTF",
    "desc": "Earn rewards for finding vulnerabilities in Galaxy devices, One UI, and Knox.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Mobile security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://security.samsungmobile.com/rewardsProgram.smsb"
  },
  {
    "company": "Valve",
    "title": "Valve Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities in Steam, Counter-Strike, Dota 2, and Valve web services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/valve"
  },
  {
    "company": "Riot Games",
    "title": "Riot Games Security Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Earn bounties for securing League of Legends, Valorant, and Riot infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/riot"
  },
  {
    "company": "Nintendo",
    "title": "Nintendo Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Rewards for vulnerabilities affecting Nintendo Switch and online services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/nintendo"
  },
  {
    "company": "Sony",
    "title": "PlayStation Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report security vulnerabilities in PlayStation 5, PS4, and PlayStation Network.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/playstation"
  },
  {
    "company": "NCIIPC India",
    "title": "NCIIPC Responsible Vulnerability Disclosure",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities in India's Critical Information Infrastructure to the National Critical Information Infrastructure Protection Centre.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://nciipc.gov.in/"
  },
  {
    "company": "CERT-In",
    "title": "CERT-In Vulnerability Reporting",
    "category": "Bug Bounty & CTF",
    "desc": "Indian Computer Emergency Response Team portal for coordinating responsible vulnerability disclosures.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.cert-in.org.in/"
  },
  {
    "company": "Carnegie Mellon",
    "title": "picoCTF",
    "category": "Bug Bounty & CTF",
    "desc": "Beginner-friendly Capture The Flag cybersecurity competition and year-round practice gym by CMU.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & beginners",
    "mode": "Online",
    "duration": "2 weeks / Year-round gym",
    "deadline": "Annual (Mar)",
    "link": "https://picoctf.org/"
  },
  {
    "company": "Hack The Box",
    "title": "Hack The Box Labs & CTFs",
    "category": "Bug Bounty & CTF",
    "desc": "Gamified cybersecurity upskilling platform with vulnerable machines, Sherlock challenges, and University CTF.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Students & pentesters",
    "mode": "Online",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.hackthebox.com/"
  },
  {
    "company": "TryHackMe",
    "title": "TryHackMe Cyber Training & CTFs",
    "category": "Bug Bounty & CTF",
    "desc": "Browser-based guided cybersecurity rooms covering Linux, web hacking, SOC, and red teaming.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners & students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://tryhackme.com/"
  },
  {
    "company": "CTFtime",
    "title": "CTFtime Global CTF Calendar",
    "category": "Bug Bounty & CTF",
    "desc": "Central directory and global team leaderboard for upcoming Jeopardy and Attack-Defense CTF competitions.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all CTF teams",
    "mode": "Online",
    "duration": "24-48 hours per event",
    "deadline": "Weekly",
    "link": "https://ctftime.org/"
  },
  {
    "company": "PortSwigger",
    "title": "Web Security Academy",
    "category": "Bug Bounty & CTF",
    "desc": "Free interactive labs covering SQLi, XSS, SSRF, OAuth, and Burp Suite web penetration testing.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://portswigger.net/web-security"
  },
  {
    "company": "OverTheWire",
    "title": "OverTheWire Wargames",
    "category": "Bug Bounty & CTF",
    "desc": "Classic SSH-based wargames (Bandit, Natas, Leviathan) teaching Linux security and exploitation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://overthewire.org/wargames/"
  },
  {
    "company": "Root-Me",
    "title": "Root-Me Hacking Challenges",
    "category": "Bug Bounty & CTF",
    "desc": "Over 500 cybersecurity challenges across web, crypto, reverse engineering, and forensics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.root-me.org/"
  },
  {
    "company": "CryptoHack",
    "title": "CryptoHack Cryptography CTF",
    "category": "Bug Bounty & CTF",
    "desc": "Interactive platform for learning modern cryptography by breaking weak implementations in Python.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Crypto & math enthusiasts",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://cryptohack.org/"
  },
  {
    "company": "Pwnable.kr",
    "title": "Pwnable.kr Binary Exploitation",
    "category": "Bug Bounty & CTF",
    "desc": "Wargame focused on Linux binary exploitation, buffer overflows, and heap pwn challenges.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Systems security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://pwnable.kr/"
  },
  {
    "company": "PentesterLab",
    "title": "PentesterLab Hands-on Exercises",
    "category": "Bug Bounty & CTF",
    "desc": "Learn web penetration testing and code review through realistic vulnerable environments.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://pentesterlab.com/"
  },
  {
    "company": "VulnHub",
    "title": "VulnHub Vulnerable VMs",
    "category": "Bug Bounty & CTF",
    "desc": "Downloadable vulnerable virtual machines for offline penetration testing practice.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Pentesters & students",
    "mode": "Offline / VM",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.vulnhub.com/"
  },
  {
    "company": "CyberDefenders",
    "title": "CyberDefenders Blue Team Labs",
    "category": "Bug Bounty & CTF",
    "desc": "DFIR, malware analysis, and threat hunting CTF challenges for aspiring SOC analysts.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Blue team learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://cyberdefenders.org/"
  },
  {
    "company": "LetsDefend",
    "title": "LetsDefend SOC Analyst Training",
    "category": "Bug Bounty & CTF",
    "desc": "Simulated Security Operations Center (SOC) alerts for practicing incident response.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Blue team beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://letsdefend.io/"
  },
  {
    "company": "Blue Team Labs Online",
    "title": "BTLO Defensive Challenges",
    "category": "Bug Bounty & CTF",
    "desc": "Gamified defensive cybersecurity labs covering packet analysis, OSINT, and forensics.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security students",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://blueteamlabs.online/"
  },
  {
    "company": "Google",
    "title": "Google CTF",
    "category": "Bug Bounty & CTF",
    "desc": "Annual elite Capture The Flag competition featuring web, pwn, crypto, and hardware challenges.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all CTF teams",
    "mode": "Online",
    "duration": "48 hours",
    "deadline": "Annual (Jun)",
    "link": "https://capturetheflag.withgoogle.com/"
  },
  {
    "company": "DEF CON",
    "title": "DEF CON CTF Quals",
    "category": "Bug Bounty & CTF",
    "desc": "The 'Olympics of Hacking' Capture The Flag competition held alongside DEF CON in Las Vegas.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Global CTF teams",
    "mode": "Online / Las Vegas",
    "duration": "48 hours",
    "deadline": "Annual (May / Aug)",
    "link": "https://defcon.org/"
  },
  {
    "company": "PPP (CMU)",
    "title": "PlaidCTF",
    "category": "Bug Bounty & CTF",
    "desc": "Renowned annual CTF hosted by Carnegie Mellon's Plaid Parliament of Pwning.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all teams",
    "mode": "Online",
    "duration": "48 hours",
    "deadline": "Annual (Apr)",
    "link": "https://plaidctf.com/"
  },
  {
    "company": "NYU Tandon",
    "title": "CSAW CTF",
    "category": "Bug Bounty & CTF",
    "desc": "One of the largest student-run cybersecurity games with regional finals including IIT Kanpur in India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Undergraduate & grad teams",
    "mode": "Online / Regional",
    "duration": "48 hours + Finals",
    "deadline": "Annual (Sep / Nov)",
    "link": "https://www.csaw.io/ctf"
  },
  {
    "company": "Amrita Vishwa Vidyapeetham",
    "title": "InCTF (India's Flagship CTF)",
    "category": "Bug Bounty & CTF",
    "desc": "India's premier national Capture The Flag and cybersecurity learning contest by team bi0s.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian students",
    "mode": "Online / Finals",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://inctf.in/"
  },
  {
    "company": "Nullcon",
    "title": "Nullcon HackIM CTF",
    "category": "Bug Bounty & CTF",
    "desc": "International CTF hosted ahead of Nullcon Goa covering reverse engineering, web, and crypto.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all teams",
    "mode": "Online",
    "duration": "48 hours",
    "deadline": "Annual",
    "link": "https://nullcon.net/"
  },
  {
    "company": "SANS Institute",
    "title": "SANS Holiday Hack Challenge",
    "category": "Bug Bounty & CTF",
    "desc": "Free annual festive cybersecurity challenge with interactive virtual worlds and beginner-to-pro tasks.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Multi-week",
    "deadline": "Annual (Dec)",
    "link": "https://www.sans.org/mlp/holiday-hack-challenge/"
  },
  {
    "company": "CloudSec",
    "title": "flAWS & flAWS2 Cloud Security CTF",
    "category": "Bug Bounty & CTF",
    "desc": "Hands-on AWS misconfiguration challenges teaching cloud security auditing.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Cloud & security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "http://flaws.cloud/"
  },
  {
    "company": "Microcorruption",
    "title": "Microcorruption Embedded Security CTF",
    "category": "Bug Bounty & CTF",
    "desc": "Assembly-level MSP430 embedded reverse engineering and lock-picking CTF.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Low-level security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://microcorruption.com/"
  },
  {
    "company": "Crackmes.one",
    "title": "Crackmes Reverse Engineering",
    "category": "Bug Bounty & CTF",
    "desc": "Community repository of reverse-engineering binaries rated from beginner to expert.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Reverse engineering learners",
    "mode": "Offline",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://crackmes.one/"
  },
  {
    "company": "pwn.college",
    "title": "pwn.college Cybersecurity Education",
    "category": "Bug Bounty & CTF",
    "desc": "Arizona State University's free modular cybersecurity dojo covering assembly, sandboxing, and kernel pwn.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Open to all",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://pwn.college/"
  },
  {
    "company": "RingZer0",
    "title": "RingZer0 CTF Online",
    "category": "Bug Bounty & CTF",
    "desc": "Over 300 persistent security challenges across coding, forensics, jail escaping, and SQLi.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://ringzer0ctf.com/"
  },
  {
    "company": "Hack This Site",
    "title": "Hack This Site Challenges",
    "category": "Bug Bounty & CTF",
    "desc": "Classic free training ground for web, stegano, and application security challenges.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Beginners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.hackthissite.org/"
  },
  {
    "company": "OWASP",
    "title": "OWASP Juice Shop",
    "category": "Bug Bounty & CTF",
    "desc": "Modern insecure web application built for security training, CTFs, and AppSec workshops.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web & security students",
    "mode": "Self-hosted / Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://owasp.org/www-project-juice-shop/"
  },
  {
    "company": "Binance",
    "title": "Binance Bug Bounty Program",
    "category": "Bug Bounty & CTF",
    "desc": "Earn bounties for discovering vulnerabilities in Binance web, mobile, and BNB Chain infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://bugcrowd.com/binance"
  },
  {
    "company": "Kraken",
    "title": "Kraken Security Labs Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Vulnerability disclosure program protecting cryptocurrency exchange and hardware wallet systems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.kraken.com/features/security/bug-bounty"
  },
  {
    "company": "Cisco",
    "title": "Cisco PSIRT Vulnerability Reporting",
    "category": "Bug Bounty & CTF",
    "desc": "Coordinated vulnerability disclosure for Cisco networking, IOS XE, and enterprise security products.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://sec.cloudapps.cisco.com/security/center/home.x"
  },
  {
    "company": "Oracle",
    "title": "Oracle Security Vulnerability Reporting",
    "category": "Bug Bounty & CTF",
    "desc": "Report security flaws in Java, MySQL, Oracle Cloud, and enterprise software.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.oracle.com/security-alerts/"
  },
  {
    "company": "Salesforce",
    "title": "Salesforce Security Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report vulnerabilities across Salesforce Cloud, Heroku, MuleSoft, and Slack.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://security.salesforce.com/"
  },
  {
    "company": "Xiaomi",
    "title": "Xiaomi Security Center",
    "category": "Bug Bounty & CTF",
    "desc": "Earn rewards for finding security bugs in Xiaomi HyperOS, smartphones, and IoT devices.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://trust.mi.com/"
  },
  {
    "company": "Epic Games",
    "title": "Epic Games Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Report security vulnerabilities in Unreal Engine, Fortnite, and Epic Games Store.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/epicgames"
  },
  {
    "company": "EA",
    "title": "Electronic Arts Bug Bounty",
    "category": "Bug Bounty & CTF",
    "desc": "Responsible disclosure program for EA games, Origin/EA App, and online services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://hackerone.com/ea"
  },
  {
    "company": "CISA",
    "title": "CISA Vulnerability Disclosure Policy",
    "category": "Bug Bounty & CTF",
    "desc": "Coordinate vulnerability disclosures across US federal civilian executive branch systems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Security researchers",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Ongoing",
    "link": "https://www.cisa.gov/vulnerability-disclosure-policy-vdp-platform"
  },
  {
    "company": "Ethernaut",
    "title": "OpenZeppelin Ethernaut",
    "category": "Bug Bounty & CTF",
    "desc": "Web3/Solidity-based wargame played in the Ethereum Virtual Machine to learn smart-contract hacking.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Solidity learners",
    "mode": "Online",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://ethernaut.openzeppelin.com/"
  },
  {
    "company": "Damn Vulnerable DeFi",
    "title": "Damn Vulnerable DeFi Challenges",
    "category": "Bug Bounty & CTF",
    "desc": "Offensive security wargame for learning flash-loan attacks, oracle manipulation, and DeFi auditing.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Web3 security learners",
    "mode": "Offline / Foundry",
    "duration": "Self-paced",
    "deadline": "Ongoing",
    "link": "https://www.damnvulnerabledefi.xyz/"
  },
  {
    "company": "Startup India",
    "title": "Startup India Opportunities",
    "category": "Startup & Grants",
    "desc": "Discover entrepreneurship programmes, startup support initiatives, innovation challenges and funding opportunities. Explore resources that help students transform ideas into potential businesses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Programme-specific eligibility",
    "mode": "Online / Hybrid",
    "duration": "Varies",
    "deadline": "Varies",
    "link": "https://www.startupindia.gov.in/"
  },
  {
    "company": "Atal Innovation Mission",
    "title": "Atal Incubation Centres (AIC)",
    "category": "Startup & Grants",
    "desc": "NITI Aayog's flagship network of incubators supporting student and early-stage deep-tech startups across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage innovators & students",
    "mode": "Hybrid / On-campus",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://aim.gov.in/"
  },
  {
    "company": "DST India",
    "title": "NIDHI-PRAYAS Prototype Grant",
    "category": "Startup & Grants",
    "desc": "Provides up to INR 10 lakh grant to young innovators and student founders to convert ideas into physical prototypes.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian innovators aged 18+",
    "mode": "Incubator-hosted",
    "duration": "18 months",
    "deadline": "Rolling via PMUs",
    "link": "https://www.nidhi-prayas.in/"
  },
  {
    "company": "DST India",
    "title": "NIDHI-EIR Entrepreneur Fellowship",
    "category": "Startup & Grants",
    "desc": "Monthly fellowship of up to INR 30,000 for 12 months supporting graduating students pursuing entrepreneurship.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Graduating STEM students",
    "mode": "Incubator-hosted",
    "duration": "12 months",
    "deadline": "Rolling",
    "link": "https://www.nidhi-eir.in/"
  },
  {
    "company": "BIRAC",
    "title": "Biotechnology Ignition Grant (BIG)",
    "category": "Startup & Grants",
    "desc": "Grants up to INR 50 lakh for biotech, medtech, and bioinformatics startups at proof-of-concept stage.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian biotech entrepreneurs",
    "mode": "Incubator-hosted",
    "duration": "18 months",
    "deadline": "Biannual (Jan / Jul)",
    "link": "https://birac.nic.in/"
  },
  {
    "company": "MeitY",
    "title": "TIDE 2.0 Technology Incubation",
    "category": "Startup & Grants",
    "desc": "Financial and technical support for ICT startups working in IoT, AI, blockchain, and robotics.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Tech startups & student founders",
    "mode": "Incubator-hosted",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://msh.meity.gov.in/"
  },
  {
    "company": "MeitY",
    "title": "SAMRIDH Accelerator Program",
    "category": "Startup & Grants",
    "desc": "Matching funding up to INR 40 lakh and mentorship for software product startups scaling across India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Registered Indian startups",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Cohort-based",
    "link": "https://msh.meity.gov.in/"
  },
  {
    "company": "DPIIT",
    "title": "Startup India Seed Fund Scheme (SISFS)",
    "category": "Startup & Grants",
    "desc": "Seed funding for proof of concept, prototype development, and market entry via approved incubators.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "DPIIT-recognized startups",
    "mode": "Online",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://seedfund.startupindia.gov.in/"
  },
  {
    "company": "NASSCOM",
    "title": "NASSCOM 10,000 Startups",
    "category": "Startup & Grants",
    "desc": "Mentorship, co-working warehouses, and investor connect for early-stage Indian tech startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Early-stage tech founders",
    "mode": "Hybrid",
    "duration": "6-12 months",
    "deadline": "Rolling",
    "link": "https://10000startups.com/"
  },
  {
    "company": "T-Hub",
    "title": "T-Hub Hyderabad Incubation",
    "category": "Startup & Grants",
    "desc": "India's largest innovation hub offering Lab32, T-Angel, and student entrepreneurship programs.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Startups & student founders",
    "mode": "Hybrid (Hyderabad)",
    "duration": "3-6 months",
    "deadline": "Cohort-based",
    "link": "https://t-hub.co/"
  },
  {
    "company": "IIM Bangalore",
    "title": "NSRCEL Launchpad & Incubation",
    "category": "Startup & Grants",
    "desc": "Startup incubation, women entrepreneurship, and student venture programs at IIM Bangalore.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Early-stage founders",
    "mode": "Hybrid (Bengaluru)",
    "duration": "3-12 months",
    "deadline": "Cohort-based",
    "link": "https://nsrcel.org/"
  },
  {
    "company": "IIMA Ventures",
    "title": "CIIE.CO Incubation & Seed",
    "category": "Startup & Grants",
    "desc": "Incubation, acceleration, and seed capital for climate-tech, deep-tech, and fintech startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage founders",
    "mode": "Hybrid (Ahmedabad)",
    "duration": "6-12 months",
    "deadline": "Rolling",
    "link": "https://iimaventures.com/"
  },
  {
    "company": "IIT Bombay",
    "title": "SINE Technology Business Incubator",
    "category": "Startup & Grants",
    "desc": "Society for Innovation and Entrepreneurship at IIT Bombay supporting deep-tech student and faculty ventures.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Tech startups & IITB ecosystem",
    "mode": "On-campus / Hybrid",
    "duration": "1-3 years",
    "deadline": "Rolling",
    "link": "https://www.sineiitb.org/"
  },
  {
    "company": "IIT Madras",
    "title": "IITM Incubation Cell",
    "category": "Startup & Grants",
    "desc": "Deep-tech incubator supporting hardware, EV, space-tech, and AI startups with labs and seed funds.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Deep-tech founders",
    "mode": "On-campus (Chennai)",
    "duration": "1-3 years",
    "deadline": "Rolling",
    "link": "https://www.incubation.iitm.ac.in/"
  },
  {
    "company": "IIT Delhi",
    "title": "FITT Technology Business Incubation",
    "category": "Startup & Grants",
    "desc": "Foundation for Innovation and Technology Transfer at IIT Delhi supporting prototype grants and startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Innovators & startups",
    "mode": "On-campus (New Delhi)",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://fitt-iitd.in/"
  },
  {
    "company": "IIT Kanpur",
    "title": "SIIC Startup Incubation & Innovation",
    "category": "Startup & Grants",
    "desc": "Startup Incubation and Innovation Centre at IIT Kanpur hosting NIDHI, BIRAC, and defence grants.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Tech & medtech startups",
    "mode": "On-campus (Kanpur)",
    "duration": "1-3 years",
    "deadline": "Rolling",
    "link": "https://siic.iitk.ac.in/"
  },
  {
    "company": "IIT Kharagpur",
    "title": "STEP Technology Business Incubator",
    "category": "Startup & Grants",
    "desc": "Science & Technology Entrepreneurs' Park at IIT Kharagpur supporting hardware and software ventures.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student & external founders",
    "mode": "On-campus",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://www.iitkgp.ac.in/"
  },
  {
    "company": "IIT Roorkee",
    "title": "TIDES Business Incubator",
    "category": "Startup & Grants",
    "desc": "Technology Incubation and Entrepreneurship Development Society offering seed grants and workspace.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "On-campus (Roorkee)",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://tides.iitr.ac.in/"
  },
  {
    "company": "IIIT Hyderabad",
    "title": "CIE IIIT-H Deep-Tech Incubator",
    "category": "Startup & Grants",
    "desc": "Centre for Innovation and Entrepreneurship backing AI, robotics, and medtech startups from labs.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Deep-tech founders",
    "mode": "On-campus (Hyderabad)",
    "duration": "6-18 months",
    "deadline": "Rolling",
    "link": "https://cie.iiit.ac.in/"
  },
  {
    "company": "Wadhwani Foundation",
    "title": "Wadhwani NEN Entrepreneurship",
    "category": "Startup & Grants",
    "desc": "Student entrepreneurship curriculum, venture mentoring, and global pitch competitions across Indian campuses.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "College students",
    "mode": "Campus / Online",
    "duration": "1-2 semesters",
    "deadline": "Rolling",
    "link": "https://wadhwanifoundation.org/"
  },
  {
    "company": "TiE Global",
    "title": "TiE University Pitch Competition",
    "category": "Startup & Grants",
    "desc": "Global university startup pitch competition offering mentorship, equity-free cash prizes, and Silicon Valley exposure.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Enrolled college student teams",
    "mode": "Regional / Global",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.tieuniversity.org/"
  },
  {
    "company": "Y Combinator",
    "title": "Y Combinator Startup Accelerator",
    "category": "Startup & Grants",
    "desc": "World-renowned twice-yearly startup accelerator investing USD 500k in early-stage founders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Founders with tech startups",
    "mode": "In-person (San Francisco)",
    "duration": "3 months",
    "deadline": "Biannual",
    "link": "https://www.ycombinator.com/apply"
  },
  {
    "company": "Techstars",
    "title": "Techstars Startup Accelerators",
    "category": "Startup & Grants",
    "desc": "Global network of mentorship-driven startup accelerators investing in pre-seed founders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "In-person / Hybrid",
    "duration": "3 months",
    "deadline": "Rolling",
    "link": "https://www.techstars.com/accelerators"
  },
  {
    "company": "500 Global",
    "title": "500 Global Flagship Accelerator",
    "category": "Startup & Grants",
    "desc": "Seed capital and growth-marketing accelerator for high-potential technology startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "In-person / Hybrid",
    "duration": "4 months",
    "deadline": "Rolling",
    "link": "https://500.co/accelerators"
  },
  {
    "company": "Antler",
    "title": "Antler India Residency",
    "category": "Startup & Grants",
    "desc": "Co-founder matching and pre-seed investment residency for ambitious builders in Bengaluru.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Aspiring & early founders",
    "mode": "In-person (Bengaluru)",
    "duration": "10 weeks",
    "deadline": "Cohort-based",
    "link": "https://www.antler.co/location/india"
  },
  {
    "company": "Entrepreneur First",
    "title": "EF Talent Investing Residency",
    "category": "Startup & Grants",
    "desc": "Helps technical individuals find co-founders and build deep-tech companies from scratch.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Technical builders & grads",
    "mode": "In-person",
    "duration": "3-6 months",
    "deadline": "Cohort-based",
    "link": "https://www.joinef.com/"
  },
  {
    "company": "Peak XV",
    "title": "Surge Startup Accelerator",
    "category": "Startup & Grants",
    "desc": "Rapid scale-up program for early-stage startups in India and Southeast Asia.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Seed-stage startups",
    "mode": "Hybrid",
    "duration": "16 weeks",
    "deadline": "Biannual",
    "link": "https://www.peakxv.com/surge/"
  },
  {
    "company": "Accel",
    "title": "Accel Atoms Pre-Seed Program",
    "category": "Startup & Grants",
    "desc": "Non-dilutive and equity support for pre-seed founders in India building AI and Industry 5.0.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage founders",
    "mode": "Hybrid",
    "duration": "3 months",
    "deadline": "Cohort-based",
    "link": "https://atoms.accel.com/"
  },
  {
    "company": "Campus Fund",
    "title": "Campus Fund Student VC",
    "category": "Startup & Grants",
    "desc": "India's first student-run venture fund investing exclusively in student-led startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Enrolled college student founders",
    "mode": "Remote / Hybrid",
    "duration": "Seed investment",
    "deadline": "Rolling",
    "link": "https://www.yourcampusfund.com/"
  },
  {
    "company": "GradCapital",
    "title": "GradCapital Student Venture Fund",
    "category": "Startup & Grants",
    "desc": "Invests USD 40k in college student startups and runs the Atomic Fellowship.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student founders in India",
    "mode": "Hybrid",
    "duration": "Cohort / Rolling",
    "deadline": "Rolling",
    "link": "https://www.gradcapital.in/"
  },
  {
    "company": "100X.VC",
    "title": "100X.VC First Cheque",
    "category": "Startup & Grants",
    "desc": "Invests INR 1.25 Cr via iSAFE notes as the first institutional check in early Indian startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage Indian startups",
    "mode": "Hybrid",
    "duration": "Cohort-based",
    "deadline": "Rolling",
    "link": "https://www.100x.vc/"
  },
  {
    "company": "Emergent Ventures",
    "title": "Emergent Ventures India Grants",
    "category": "Startup & Grants",
    "desc": "Fast, zero-bureaucracy grants for ambitious young Indian builders, researchers, and founders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "High-agency builders & students",
    "mode": "Remote",
    "duration": "Project-based",
    "deadline": "Rolling",
    "link": "https://www.mercatus.org/emergent-ventures"
  },
  {
    "company": "Thiel Foundation",
    "title": "Thiel Fellowship",
    "category": "Startup & Grants",
    "desc": "USD 100,000 two-year grant for young builders aged 22 or younger to build companies or research outside school.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Founders aged <= 22",
    "mode": "Global / Remote",
    "duration": "2 years",
    "deadline": "Rolling",
    "link": "https://thielfellowship.org/"
  },
  {
    "company": "Hult Prize",
    "title": "Hult Prize Student Social Venture",
    "category": "Startup & Grants",
    "desc": "Annual USD 1M global student competition challenging teams to launch sustainable social enterprises.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "University student teams",
    "mode": "Campus / Global",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.hultprize.org/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft for Startups Founders Hub",
    "category": "Startup & Grants",
    "desc": "Up to USD 150,000 in free Azure credits, OpenAI API access, and GitHub Enterprise for startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups (no funding req)",
    "mode": "Online",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://www.microsoft.com/en-us/startups"
  },
  {
    "company": "Google",
    "title": "Google for Startups Cloud Program",
    "category": "Startup & Grants",
    "desc": "Up to USD 200,000 in Google Cloud and Firebase credits plus technical mentorship for AI startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "Online",
    "duration": "2 years",
    "deadline": "Rolling",
    "link": "https://cloud.google.com/startup"
  },
  {
    "company": "AWS",
    "title": "AWS Activate for Startups",
    "category": "Startup & Grants",
    "desc": "Free AWS cloud credits, technical support, and architecture reviews for student and early founders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Bootstrapped & funded startups",
    "mode": "Online",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://aws.amazon.com/activate/"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA Inception Program",
    "category": "Startup & Grants",
    "desc": "Free program supporting AI and data science startups with GPU credits, DLI training, and VC intros.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "AI/ML startups",
    "mode": "Online",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://www.nvidia.com/en-us/startups/"
  },
  {
    "company": "Cloudflare",
    "title": "Cloudflare for Startups",
    "category": "Startup & Grants",
    "desc": "Up to USD 250k in Cloudflare credits for Workers, R2, and security tools for early startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Partner-referred startups",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.cloudflare.com/forstartups/"
  },
  {
    "company": "GitHub",
    "title": "GitHub for Startups",
    "category": "Startup & Grants",
    "desc": "20 seats of GitHub Enterprise free for 12 months plus Copilot and security tooling.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Early-stage startups",
    "mode": "Online",
    "duration": "12 months",
    "deadline": "Rolling",
    "link": "https://github.com/enterprise/startups"
  },
  {
    "company": "Notion",
    "title": "Notion for Startups",
    "category": "Startup & Grants",
    "desc": "Up to 6 months free of Notion Plus with AI for early-stage startups and student ventures.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Startups",
    "mode": "Online",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.notion.so/startups"
  },
  {
    "company": "MongoDB",
    "title": "MongoDB for Startups",
    "category": "Startup & Grants",
    "desc": "Free MongoDB Atlas credits and dedicated solution-architect office hours for early startups.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.mongodb.com/startups"
  },
  {
    "company": "DigitalOcean",
    "title": "DigitalOcean Hatch",
    "category": "Startup & Grants",
    "desc": "Cloud infrastructure credits and technical mentorship for early-stage startups.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Seed/pre-seed startups",
    "mode": "Online",
    "duration": "12 months",
    "deadline": "Rolling",
    "link": "https://www.digitalocean.com/hatch"
  },
  {
    "company": "Cisco",
    "title": "Cisco LaunchPad Accelerator",
    "category": "Startup & Grants",
    "desc": "Deep-tech B2B startup accelerator in Bengaluru providing enterprise go-to-market and mentoring.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "B2B tech startups",
    "mode": "Hybrid (Bengaluru)",
    "duration": "4 months",
    "deadline": "Cohort-based",
    "link": "https://www.cisco.com/c/en_in/about/launchpad.html"
  },
  {
    "company": "Intel",
    "title": "Intel Ignite Accelerator",
    "category": "Startup & Grants",
    "desc": "Global deep-tech accelerator helping early-stage startups scale engineering and enterprise sales.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Deep-tech startups",
    "mode": "Hybrid",
    "duration": "12 weeks",
    "deadline": "Biannual",
    "link": "https://www.intelignite.com/"
  },
  {
    "company": "Flipkart",
    "title": "Flipkart Leap Ahead",
    "category": "Startup & Grants",
    "desc": "Equity investment and mentorship program for early-stage consumer internet and retail-tech startups in India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Seed-stage Indian startups",
    "mode": "Hybrid",
    "duration": "4 months",
    "deadline": "Cohort-based",
    "link": "https://www.flipkartleap.com/"
  },
  {
    "company": "Reliance Jio",
    "title": "JioGenNext Startup Accelerator",
    "category": "Startup & Grants",
    "desc": "Mentorship and ecosystem access for Indian tech startups building enterprise and consumer products.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Early-stage startups",
    "mode": "Hybrid (Mumbai)",
    "duration": "3 months",
    "deadline": "Cohort-based",
    "link": "https://www.jiogennext.com/"
  },
  {
    "company": "Tata Group",
    "title": "Tata Social Enterprise Challenge",
    "category": "Startup & Grants",
    "desc": "Joint initiative by Tata Group and IIM Calcutta supporting early-stage social enterprises in India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Social entrepreneurs",
    "mode": "Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.tatasechallenge.org/"
  },
  {
    "company": "Villgro",
    "title": "Villgro Social Innovation Incubation",
    "category": "Startup & Grants",
    "desc": "India's oldest social enterprise incubator backing agritech, climate, and healthcare startups.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Impact startups",
    "mode": "Hybrid",
    "duration": "12 months",
    "deadline": "Rolling",
    "link": "https://www.villgro.org/"
  },
  {
    "company": "Social Alpha",
    "title": "Social Alpha Deep-Tech Impact",
    "category": "Startup & Grants",
    "desc": "Supports science and technology startups solving climate, health, and livelihood challenges.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Science & impact founders",
    "mode": "Hybrid",
    "duration": "Multi-year",
    "deadline": "Rolling",
    "link": "https://www.socialalpha.org/"
  },
  {
    "company": "UNICEF",
    "title": "UNICEF Venture Fund",
    "category": "Startup & Grants",
    "desc": "Up to USD 100,000 equity-free funding for open-source tech startups improving children's lives.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Registered startups in program countries",
    "mode": "Remote",
    "duration": "12 months",
    "deadline": "Rolling themes",
    "link": "https://www.unicef.org/innovation/venturefund"
  },
  {
    "company": "Bill & Melinda Gates Foundation",
    "title": "Grand Challenges Explorations",
    "category": "Startup & Grants",
    "desc": "Grants starting at USD 100,000 for bold, unconventional ideas in global health and development.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Researchers & innovators",
    "mode": "Remote",
    "duration": "18 months",
    "deadline": "Periodic RFPs",
    "link": "https://gcgh.grandchallenges.org/"
  },
  {
    "company": "Pioneer",
    "title": "Pioneer Startup Tournament",
    "category": "Startup & Grants",
    "desc": "Online global tournament identifying and funding ambitious young founders and solo builders.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open to all builders",
    "mode": "Remote",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://pioneer.app/"
  },
  {
    "company": "Gitcoin",
    "title": "Gitcoin Open Source Grants",
    "category": "Startup & Grants",
    "desc": "Quadratic funding rounds supporting open-source developers, public goods, and climate tooling.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open-source builders",
    "mode": "Remote",
    "duration": "Quarterly rounds",
    "deadline": "Quarterly",
    "link": "https://www.gitcoin.co/"
  },
  {
    "company": "Ethereum Foundation",
    "title": "Ecosystem Support Program (ESP)",
    "category": "Startup & Grants",
    "desc": "Grants for open-source research, developer tools, and community initiatives in the Ethereum ecosystem.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open-source teams & researchers",
    "mode": "Remote",
    "duration": "Project-based",
    "deadline": "Rolling",
    "link": "https://esp.ethereum.foundation/"
  },
  {
    "company": "Mozilla",
    "title": "Mozilla Technology Fund",
    "category": "Startup & Grants",
    "desc": "Grants for technologists building open-source AI transparency, privacy, and digital rights tools.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Researchers & builders",
    "mode": "Remote",
    "duration": "1 year",
    "deadline": "Annual",
    "link": "https://foundation.mozilla.org/en/what-we-fund/"
  },
  {
    "company": "Protocol Labs",
    "title": "Protocol Labs Grants",
    "category": "Startup & Grants",
    "desc": "Funding for projects advancing IPFS, Filecoin, libp2p, and decentralized storage networks.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Developers & researchers",
    "mode": "Remote",
    "duration": "Project-based",
    "deadline": "Rolling",
    "link": "https://grants.protocol.ai/"
  },
  {
    "company": "Solana Foundation",
    "title": "Solana Developer Grants",
    "category": "Startup & Grants",
    "desc": "Milestone-based grants for open-source tooling, developer education, and public goods on Solana.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Builders & students",
    "mode": "Remote",
    "duration": "Project-based",
    "deadline": "Rolling",
    "link": "https://solana.org/grants"
  },
  {
    "company": "NLnet Foundation",
    "title": "NGI0 Commons & Entrust Grants",
    "category": "Startup & Grants",
    "desc": "Grants from EUR 5,000 to EUR 50,000 for open-source internet infrastructure and privacy software.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Open-source developers globally",
    "mode": "Remote",
    "duration": "6-12 months",
    "deadline": "Bimonthly",
    "link": "https://nlnet.nl/"
  },
  {
    "company": "Sovereign Tech Fund",
    "title": "Sovereign Tech Fund",
    "category": "Startup & Grants",
    "desc": "Supports maintenance and resilience of foundational open-source digital infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Maintainers & OSS teams",
    "mode": "Remote",
    "duration": "Project-based",
    "deadline": "Rolling",
    "link": "https://www.sovereigntechfund.de/"
  },
  {
    "company": "IIT Madras",
    "title": "E-Cell IITM Entrepreneurship Summit",
    "category": "Startup & Grants",
    "desc": "Elevate pitch competition and startup bootcamp connecting student ventures with angel investors.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student founders",
    "mode": "In-person (Chennai)",
    "duration": "Multi-round",
    "deadline": "Annual (Feb-Mar)",
    "link": "https://ecell.iitm.ac.in/"
  },
  {
    "company": "IIT Bombay",
    "title": "E-Cell Eureka! Business Model Competition",
    "category": "Startup & Grants",
    "desc": "Asia's largest business model competition mentoring thousands of student startups to funding.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student & early-stage startups",
    "mode": "Online / Finale",
    "duration": "5 months",
    "deadline": "Annual (Aug-Sep)",
    "link": "https://www.ecell.in/eureka/"
  },
  {
    "company": "IIT Delhi",
    "title": "eDC IIT Delhi Startup Conclave",
    "category": "Startup & Grants",
    "desc": "Campus entrepreneurship summit featuring Startup Clinic, pitch battles, and VC networking.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student founders",
    "mode": "In-person (New Delhi)",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://edc-iitd.org/"
  },
  {
    "company": "IIT Kharagpur",
    "title": "E-Cell Empresario",
    "category": "Startup & Grants",
    "desc": "Global business model competition with mentorship from TiE and incubation opportunities.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student teams",
    "mode": "Online / Finale",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.ecell-iitkgp.org/"
  },
  {
    "company": "IIT Kanpur",
    "title": "E-Cell UpStart",
    "category": "Startup & Grants",
    "desc": "Nationwide business model pitching competition with mentoring and seed funding access.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student & early startups",
    "mode": "Hybrid",
    "duration": "Multi-round",
    "deadline": "Annual",
    "link": "https://www.ecelliitk.org/"
  },
  {
    "company": "BITS Pilani",
    "title": "PIEDS Conquest Startup Conclave",
    "category": "Startup & Grants",
    "desc": "India's largest student-run startup accelerator and pitch competition with equity-free cash grants.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Early-stage startups",
    "mode": "Hybrid",
    "duration": "6 weeks",
    "deadline": "Annual (Apr-May)",
    "link": "https://www.conquest.org.in/"
  },
  {
    "company": "Kerala Startup Mission",
    "title": "KSUM Idea Grant",
    "category": "Startup & Grants",
    "desc": "Provides idea grants up to INR 12 lakh to student and early-stage innovators in Kerala.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Innovators in Kerala",
    "mode": "Online / Pitch",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://startupmission.kerala.gov.in/"
  },
  {
    "company": "iStart Rajasthan",
    "title": "iStart Student Startup Program",
    "category": "Startup & Grants",
    "desc": "Rajasthan government's flagship platform offering incubation, sustenance allowance, and seed grants.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Rajasthan students & startups",
    "mode": "Hybrid",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://istart.rajasthan.gov.in/"
  },
  {
    "company": "StartinUP",
    "title": "UP Startup Policy Grants",
    "category": "Startup & Grants",
    "desc": "Uttar Pradesh government's prototype and seed marketing grants through recognized state incubators.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "UP-registered startups",
    "mode": "Incubator-hosted",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://startinup.up.gov.in/"
  },
  {
    "company": "Karnataka Digital Economy",
    "title": "Elevate Karnataka Grant",
    "category": "Startup & Grants",
    "desc": "Idea2PoC grant-in-aid up to INR 50 lakh for innovative tech startups registered in Karnataka.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Karnataka startups",
    "mode": "Online / Pitch",
    "duration": "1-2 years",
    "deadline": "Annual",
    "link": "https://www.missionstartupkarnataka.org/"
  },
  {
    "company": "Gujarat SSIP",
    "title": "Student Startup & Innovation Policy",
    "category": "Startup & Grants",
    "desc": "Provides PoC prototype grants up to INR 2.5 lakh directly to college students in Gujarat.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students in Gujarat institutes",
    "mode": "Campus",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.ssipgujarat.in/"
  },
  {
    "company": "Startup Odisha",
    "title": "Startup Odisha Monthly Allowance & Seed",
    "category": "Startup & Grants",
    "desc": "Monthly sustenance allowance and product development grants for recognized startups in Odisha.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Odisha-based startups",
    "mode": "Online",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://startupodisha.gov.in/"
  },
  {
    "company": "iCreate",
    "title": "iCreate EV & CleanTech Grants",
    "category": "Startup & Grants",
    "desc": "International Centre for Entrepreneurship and Technology backing EV, drone, and deep-tech startups.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Tech innovators",
    "mode": "In-person (Ahmedabad)",
    "duration": "6-12 months",
    "deadline": "Rolling",
    "link": "https://www.icreate.org.in/"
  },
  {
    "company": "FORGE Coimbatore",
    "title": "FORGE Industrial Tech Grants",
    "category": "Startup & Grants",
    "desc": "Hardware and industrial automation incubator managing BIRAC and MeitY prototype grants.",
    "streams": [
      "Mechatronics Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Hardware founders",
    "mode": "Hybrid (Coimbatore)",
    "duration": "6-12 months",
    "deadline": "Rolling",
    "link": "https://www.forgeforward.in/"
  },
  {
    "company": "Maker Village",
    "title": "Maker Village Hardware Incubator",
    "category": "Startup & Grants",
    "desc": "India's largest electronics hardware incubator in Kochi supporting IoT, robotics, and medtech.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechatronics Engineering",
      "Biomedical Engineering"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Hardware startups",
    "mode": "On-campus (Kochi)",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://makervillage.in/"
  },
  {
    "company": "C-CAMP",
    "title": "C-CAMP Biotech & MedTech Grants",
    "category": "Startup & Grants",
    "desc": "Centre for Cellular and Molecular Platforms supporting life-science startups with lab access and BIG grants.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Biotech/MedTech innovators",
    "mode": "On-campus (Bengaluru)",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://www.ccamp.res.in/"
  },
  {
    "company": "IKP Knowledge Park",
    "title": "IKP MedTech & Biotech Incubation",
    "category": "Startup & Grants",
    "desc": "Supports healthcare hardware, diagnostics, and biotech startups in Hyderabad and Bengaluru.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Life science founders",
    "mode": "On-campus",
    "duration": "1-2 years",
    "deadline": "Rolling",
    "link": "https://www.ikpknowledgepark.com/"
  },
  {
    "company": "AGNIi",
    "title": "AGNIi Mission Tech Commercialization",
    "category": "Startup & Grants",
    "desc": "Office of the Principal Scientific Adviser program connecting Indian tech innovators with government & industry.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Indian tech startups",
    "mode": "Online",
    "duration": "Ongoing",
    "deadline": "Rolling",
    "link": "https://www.agnii.gov.in/"
  },
  {
    "company": "NIDHI-GCC",
    "title": "NIDHI Centres of Excellence",
    "category": "Startup & Grants",
    "desc": "National centers providing high-end prototyping equipment and seed support to student ventures.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Student & early startups",
    "mode": "On-campus",
    "duration": "1 year",
    "deadline": "Rolling",
    "link": "https://www.nidhi-coe.in/"
  },
  {
    "company": "Draper University",
    "title": "Draper University Hero Training",
    "category": "Startup & Grants",
    "desc": "Intensive Silicon Valley entrepreneurship residency with pitch competitions and scholarship options.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Unpaid",
    "eligibility": "Aspiring founders",
    "mode": "In-person / Online",
    "duration": "5 weeks",
    "deadline": "Cohort-based",
    "link": "https://www.draperuniversity.com/"
  },
  {
    "company": "Internshala",
    "title": "Engineering Internships",
    "category": "Internships",
    "desc": "Discover internships across software development, core engineering, research, electronics and other technical domains. Compare opportunities based on skills, eligibility, duration and stipend.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Depends on individual internship listing",
    "mode": "Remote / On-site / Hybrid",
    "duration": "Varies by internship",
    "deadline": "Varies",
    "link": "https://internshala.com/"
  },
  {
    "company": "Google",
    "title": "Google Software Engineering Intern",
    "category": "Internships",
    "desc": "Work on Google Search, Cloud, Android, or AI infrastructure alongside full-time software engineers.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Penultimate-year B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "10-12 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.google.com/about/careers/applications/students/"
  },
  {
    "company": "Microsoft",
    "title": "Microsoft Software Engineering Intern",
    "category": "Internships",
    "desc": "Build production features across Azure, Windows, Office, or Copilot with mentorship and PPO evaluation.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site / Hybrid",
    "duration": "8-12 weeks",
    "deadline": "Annual (Jul-Sep)",
    "link": "https://careers.microsoft.com/students/us/en/"
  },
  {
    "company": "Amazon",
    "title": "Amazon SDE Intern",
    "category": "Internships",
    "desc": "Design and ship scalable distributed systems for AWS or Amazon retail during a 2-month or 6-month internship.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.amazon.jobs/en/teams/internships-for-students"
  },
  {
    "company": "Meta",
    "title": "Meta Software Engineer Intern",
    "category": "Internships",
    "desc": "12-week summer internship building products and infrastructure for billions of users across Meta's apps.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Returning students",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Sep-Nov)",
    "link": "https://www.metacareers.com/students"
  },
  {
    "company": "Apple",
    "title": "Apple Hardware & Software Internships",
    "category": "Internships",
    "desc": "Work on silicon design, iOS/macOS, machine learning, or mechanical engineering in Apple's core teams.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechanical Engineering"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Enrolled students",
    "mode": "On-site",
    "duration": "12-24 weeks",
    "deadline": "Rolling",
    "link": "https://www.apple.com/careers/in/students.html"
  },
  {
    "company": "Netflix",
    "title": "Netflix Summer Software Engineering Intern",
    "category": "Internships",
    "desc": "Embed with Netflix streaming, UI, or studio engineering teams for a high-impact summer project.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Penultimate-year students",
    "mode": "On-site / Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://jobs.netflix.com/internships"
  },
  {
    "company": "NVIDIA",
    "title": "NVIDIA Deep Learning & Hardware Intern",
    "category": "Internships",
    "desc": "Internships in GPU architecture, CUDA kernels, autonomous driving, and generative AI across Bengaluru and Pune.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.nvidia.com/en-us/about-nvidia/careers/university-recruiting/"
  },
  {
    "company": "Intel",
    "title": "Intel Engineering Internships",
    "category": "Internships",
    "desc": "Work on SoC verification, RTL design, firmware, and compiler optimization at Intel India.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "On-site / Hybrid",
    "duration": "6-12 months",
    "deadline": "Rolling",
    "link": "https://www.intel.com/content/www/us/en/jobs/locations/india/students.html"
  },
  {
    "company": "Qualcomm",
    "title": "Qualcomm Interim Engineering Intern",
    "category": "Internships",
    "desc": "Hands-on internships in 5G modem, multimedia, AI acceleration, and VLSI design in Hyderabad/Bengaluru.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.qualcomm.com/company/careers/students-and-recent-graduates"
  },
  {
    "company": "AMD",
    "title": "AMD Silicon & Software Intern",
    "category": "Internships",
    "desc": "Work on CPU/GPU RTL, physical design, ROCm drivers, and verification engineering at AMD.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://careers.amd.com/students-and-graduates"
  },
  {
    "company": "Texas Instruments",
    "title": "TI Analog, Digital & Embedded Intern",
    "category": "Internships",
    "desc": "Premier semiconductor internships in analog design, digital verification, and embedded software in Bengaluru.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "3rd-year ECE/EE/EEE students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://careers.ti.com/students-and-graduates/"
  },
  {
    "company": "Cisco",
    "title": "Cisco Technical Internships",
    "category": "Internships",
    "desc": "Internships in networking OS, cloud security, and full-stack automation at Cisco Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid",
    "duration": "2-6 months",
    "deadline": "Annual",
    "link": "https://www.cisco.com/c/en/us/about/careers/working-at-cisco/students-and-new-graduate-programs.html"
  },
  {
    "company": "IBM",
    "title": "IBM Research & Software Intern",
    "category": "Internships",
    "desc": "Collaborate with IBM India Research Lab or Software Labs on AI, hybrid cloud, and quantum computing.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "Hybrid",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.ibm.com/in-en/employment/entrylevel/"
  },
  {
    "company": "Oracle",
    "title": "Oracle Server Tech & OCI Intern",
    "category": "Internships",
    "desc": "Build database internals, cloud networking, and enterprise SaaS services at Oracle India.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "2-6 months",
    "deadline": "Annual",
    "link": "https://www.oracle.com/careers/students-grads/"
  },
  {
    "company": "SAP Labs",
    "title": "SAP iXp Internship Experience",
    "category": "Internships",
    "desc": "Structured internship program combining real enterprise engineering work with executive speaker series.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Enrolled students",
    "mode": "Hybrid",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.sap.com/about/careers/your-career/students-and-graduates/ixp.html"
  },
  {
    "company": "Adobe",
    "title": "Adobe Product & Research Intern",
    "category": "Internships",
    "desc": "Work on Creative Cloud, Document Cloud, or Adobe Research AI algorithms in Noida or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site / Hybrid",
    "duration": "10-12 weeks",
    "deadline": "Annual (Aug-Nov)",
    "link": "https://www.adobe.com/careers/university.html"
  },
  {
    "company": "Salesforce",
    "title": "Salesforce Futureforce Intern",
    "category": "Internships",
    "desc": "12-week software engineering internship building AI-powered CRM and cloud infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Penultimate-year students",
    "mode": "Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://careers.salesforce.com/en/university/"
  },
  {
    "company": "Atlassian",
    "title": "Atlassian Software Engineering Intern",
    "category": "Internships",
    "desc": "Remote-friendly engineering internship building Jira, Confluence, and Bitbucket cloud services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "Remote / Hybrid",
    "duration": "8-12 weeks",
    "deadline": "Annual (Jul-Sep)",
    "link": "https://www.atlassian.com/company/careers/students"
  },
  {
    "company": "Uber",
    "title": "Uber Software Engineering Intern",
    "category": "Internships",
    "desc": "Build real-time dispatch, payments, and mapping microservices during Uber's summer internship.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year B.Tech students",
    "mode": "On-site",
    "duration": "8-12 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.uber.com/us/en/careers/teams/university/"
  },
  {
    "company": "Stripe",
    "title": "Stripe Software Engineering Intern",
    "category": "Internships",
    "desc": "Work on global payment APIs, fraud detection, and financial infrastructure with dedicated mentors.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site / Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://stripe.com/jobs/university"
  },
  {
    "company": "Databricks",
    "title": "Databricks Software Engineering Intern",
    "category": "Internships",
    "desc": "Contribute to distributed query engines, MLflow, and cloud platform services.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.databricks.com/company/careers/university-recruiting"
  },
  {
    "company": "Goldman Sachs",
    "title": "Goldman Sachs Summer Analyst",
    "category": "Internships",
    "desc": "Engineering summer internship building quantitative trading, risk, and cloud platforms in Bengaluru/Hyderabad.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.goldmansachs.com/careers/students/programs-and-internships"
  },
  {
    "company": "JPMorgan Chase",
    "title": "JPMorgan Software Engineer Intern",
    "category": "Internships",
    "desc": "Work on global banking, payments, and AI engineering teams in Mumbai, Bengaluru, or Hyderabad.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://careers.jpmorgan.com/us/en/students/programs/software-engineer-summer"
  },
  {
    "company": "Morgan Stanley",
    "title": "Technology Summer Analyst",
    "category": "Internships",
    "desc": "10-week internship in low-latency systems, cybersecurity, and enterprise data at Morgan Stanley.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "10 weeks",
    "deadline": "Annual (Aug-Oct)",
    "link": "https://www.morganstanley.com/people-opportunities/students-graduates"
  },
  {
    "company": "D.E. Shaw",
    "title": "D.E. Shaw Software & Systems Intern",
    "category": "Internships",
    "desc": "High-impact software engineering and quantitative systems internship in Hyderabad or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top CS/EE undergraduates",
    "mode": "On-site",
    "duration": "8-10 weeks",
    "deadline": "Annual",
    "link": "https://www.deshawindia.com/careers"
  },
  {
    "company": "Tower Research Capital",
    "title": "Tower Research Engineering Intern",
    "category": "Internships",
    "desc": "Work on ultra-low-latency C++ trading systems and FPGA infrastructure.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong C++ & systems skills",
    "mode": "On-site",
    "duration": "8-12 weeks",
    "deadline": "Annual",
    "link": "https://www.tower-research.com/positions"
  },
  {
    "company": "Jane Street",
    "title": "Jane Street Software Engineer Intern",
    "category": "Internships",
    "desc": "Build functional programming systems in OCaml for global quantitative trading.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong algorithms & systems",
    "mode": "On-site",
    "duration": "10-12 weeks",
    "deadline": "Annual (Fall)",
    "link": "https://www.janestreet.com/join-jane-street/internships/"
  },
  {
    "company": "Sprinklr",
    "title": "Sprinklr Product Engineering Intern",
    "category": "Internships",
    "desc": "Build AI-driven unified customer experience software in Gurugram or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "8 weeks",
    "deadline": "Annual",
    "link": "https://www.sprinklr.com/careers/"
  },
  {
    "company": "Intuit",
    "title": "Intuit Summer Software Intern",
    "category": "Internships",
    "desc": "Work on fintech and AI products powering TurboTax and QuickBooks in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "Hybrid",
    "duration": "8-12 weeks",
    "deadline": "Annual",
    "link": "https://www.intuit.com/careers/university/"
  },
  {
    "company": "PayPal",
    "title": "PayPal Technology Intern",
    "category": "Internships",
    "desc": "Develop scalable payment, risk, and mobile engineering solutions in Chennai or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "Hybrid",
    "duration": "2-6 months",
    "deadline": "Annual",
    "link": "https://careers.pypl.com/"
  },
  {
    "company": "Visa",
    "title": "Visa Software Engineering Intern",
    "category": "Internships",
    "desc": "Build high-availability payment processing and security systems at Visa Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "10-12 weeks",
    "deadline": "Annual",
    "link": "https://www.visa.co.in/careers.html"
  },
  {
    "company": "Mastercard",
    "title": "Mastercard Tech Intern",
    "category": "Internships",
    "desc": "Internships across AI, cybersecurity, and payment gateways in Pune and Gurugram.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "Hybrid",
    "duration": "8-12 weeks",
    "deadline": "Annual",
    "link": "https://careers.mastercard.com/"
  },
  {
    "company": "American Express",
    "title": "Amex Technology Intern",
    "category": "Internships",
    "desc": "Work on big data, credit risk ML, and digital banking platforms in Gurugram or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "Hybrid",
    "duration": "8 weeks",
    "deadline": "Annual",
    "link": "https://www.americanexpress.com/en-us/careers/"
  },
  {
    "company": "Flipkart",
    "title": "Flipkart Software Development Intern",
    "category": "Internships",
    "desc": "Build e-commerce supply chain, search, and checkout systems at Flipkart Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "On-site",
    "duration": "2-6 months",
    "deadline": "Annual",
    "link": "https://www.flipkartcareers.com/"
  },
  {
    "company": "Swiggy",
    "title": "Swiggy Tech Intern",
    "category": "Internships",
    "desc": "Work on real-time delivery routing, backend services, and mobile apps at Swiggy.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://careers.swiggy.com/"
  },
  {
    "company": "Zomato",
    "title": "Zomato Engineering Intern",
    "category": "Internships",
    "desc": "Build high-scale food delivery and quick-commerce systems in Gurugram.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong DSA & backend skills",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.zomato.com/careers"
  },
  {
    "company": "Razorpay",
    "title": "Razorpay Engineering Intern",
    "category": "Internships",
    "desc": "Work on payment gateways, RazorpayX banking APIs, and distributed ledger systems.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "On-site / Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://razorpay.com/jobs/"
  },
  {
    "company": "CRED",
    "title": "CRED Engineering Intern",
    "category": "Internships",
    "desc": "Build fintech products with a strong focus on design, mobile, and backend reliability in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong portfolio & projects",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://careers.cred.club/"
  },
  {
    "company": "PhonePe",
    "title": "PhonePe Software Engineering Intern",
    "category": "Internships",
    "desc": "Work on UPI-scale payments, wealth management, and merchant platforms in Bengaluru/Pune.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.phonepe.com/careers/"
  },
  {
    "company": "Meesho",
    "title": "Meesho SDE Intern",
    "category": "Internships",
    "desc": "Build e-commerce personalization, logistics, and catalog AI systems in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.meesho.io/jobs"
  },
  {
    "company": "Groww",
    "title": "Groww Software Engineering Intern",
    "category": "Internships",
    "desc": "Work on stock broking, mutual funds, and high-concurrency fintech systems in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year B.Tech students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://groww.in/careers"
  },
  {
    "company": "Zerodha",
    "title": "Zerodha Tech Internships",
    "category": "Internships",
    "desc": "Contribute to Kite, Console, and open-source fintech tooling at Zerodha Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong systems & FOSS skills",
    "mode": "On-site / Hybrid",
    "duration": "3-6 months",
    "deadline": "Rolling",
    "link": "https://zerodha.com/careers/"
  },
  {
    "company": "Ola Electric",
    "title": "Ola Electric EV Engineering Intern",
    "category": "Internships",
    "desc": "Internships in battery management systems, motor control, embedded firmware, and vehicle design.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site (Bengaluru/Krishnagiri)",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.olaelectric.com/careers"
  },
  {
    "company": "Ather Energy",
    "title": "Ather Energy R&D Intern",
    "category": "Internships",
    "desc": "Work on EV powertrains, thermal management, embedded Linux, and connected vehicle dashboards.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Engineering students",
    "mode": "On-site (Bengaluru)",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.atherenergy.com/careers"
  },
  {
    "company": "Tata Motors",
    "title": "Tata Motors Engineering Intern",
    "category": "Internships",
    "desc": "Industrial and R&D internships in automotive design, EV architecture, and manufacturing.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Mechatronics Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site (Pune/Jamshedpur)",
    "duration": "2-6 months",
    "deadline": "Annual",
    "link": "https://www.tatamotors.com/careers/"
  },
  {
    "company": "Mahindra & Mahindra",
    "title": "Mahindra Automotive & Farm Tech Intern",
    "category": "Internships",
    "desc": "Summer internships at Mahindra Research Valley in Chennai working on vehicle dynamics and EVs.",
    "streams": [
      "Automobile Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site (Chennai/Mumbai)",
    "duration": "8 weeks",
    "deadline": "Annual",
    "link": "https://www.mahindra.com/careers"
  },
  {
    "company": "Maruti Suzuki",
    "title": "Maruti Suzuki Summer Internship",
    "category": "Internships",
    "desc": "Work in production engineering, quality assurance, and R&D at Gurugram and Manesar plants.",
    "streams": [
      "Mechanical Engineering",
      "Automobile Engineering",
      "Electrical Engineering (EE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site",
    "duration": "8 weeks",
    "deadline": "Annual",
    "link": "https://www.marutisuzuki.com/corporate/careers"
  },
  {
    "company": "Larsen & Toubro",
    "title": "L&T Core Engineering Internships",
    "category": "Internships",
    "desc": "Site and design engineering internships across infrastructure, power, defence, and hydrocarbon.",
    "streams": [
      "Civil Engineering",
      "Mechanical Engineering",
      "Electrical Engineering (EE)",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "6-8 weeks",
    "deadline": "Annual",
    "link": "https://www.larsentoubro.com/corporate/careers/"
  },
  {
    "company": "Siemens India",
    "title": "Siemens Engineering Internships",
    "category": "Internships",
    "desc": "Internships in industrial automation, digital grid software, and mechanical CAD simulation.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Mechanical Engineering",
      "Computer Science & Engineering (CSE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site / Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.siemens.com/in/en/company/jobs.html"
  },
  {
    "company": "Bosch India",
    "title": "Bosch Project Trainee / Intern",
    "category": "Internships",
    "desc": "Work on automotive ECUs, ADAS computer vision, and embedded C++ across Bengaluru and Coimbatore.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Mechanical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.bosch.in/careers/"
  },
  {
    "company": "Schneider Electric",
    "title": "Schneider Electric Intern",
    "category": "Internships",
    "desc": "Internships in smart grid automation, power electronics, and IoT energy software.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.se.com/in/en/about-us/careers/students.jsp"
  },
  {
    "company": "Honeywell",
    "title": "Honeywell Aerospace & Automation Intern",
    "category": "Internships",
    "desc": "Work on flight management systems, industrial cybersecurity, and process control in Bengaluru/Hyderabad.",
    "streams": [
      "Aerospace Engineering",
      "Chemical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://careers.honeywell.com/"
  },
  {
    "company": "GE Aerospace",
    "title": "GE Aerospace Edison / Engineering Intern",
    "category": "Internships",
    "desc": "Work on jet engine turbomachinery, CFD analysis, and avionics software at JFWTC Bengaluru.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "On-site (Bengaluru)",
    "duration": "8-10 weeks",
    "deadline": "Annual",
    "link": "https://careers.geaerospace.com/"
  },
  {
    "company": "Airbus India",
    "title": "Airbus Engineering & Digital Intern",
    "category": "Internships",
    "desc": "Internships in aircraft structures, flight physics, and aviation data analytics in Bengaluru.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site (Bengaluru)",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.airbus.com/en/careers/students-and-graduates"
  },
  {
    "company": "Boeing India",
    "title": "Boeing Engineering Intern",
    "category": "Internships",
    "desc": "Work on aerospace systems, structural analysis, and flight software at Boeing India Engineering Center.",
    "streams": [
      "Aerospace Engineering",
      "Mechanical Engineering",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "On-site (Bengaluru/Chennai)",
    "duration": "8-12 weeks",
    "deadline": "Annual",
    "link": "https://jobs.boeing.com/india"
  },
  {
    "company": "AICTE",
    "title": "AICTE National Internship Portal",
    "category": "Internships",
    "desc": "Official Government of India portal connecting engineering students with public and private sector internships.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Indian college students",
    "mode": "Remote / On-site",
    "duration": "4-24 weeks",
    "deadline": "Rolling",
    "link": "https://internship.aicte-india.org/"
  },
  {
    "company": "Unstop",
    "title": "Unstop Internships Portal",
    "category": "Internships",
    "desc": "Find verified corporate, startup, and competition-linked internships across India.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "Remote / Hybrid",
    "duration": "1-6 months",
    "deadline": "Rolling",
    "link": "https://unstop.com/internships"
  },
  {
    "company": "LinkedIn",
    "title": "LinkedIn Engineering Internships",
    "category": "Internships",
    "desc": "Search thousands of verified software, hardware, and core engineering internships globally.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Varies by company",
    "mode": "Remote / On-site",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.linkedin.com/jobs/internship-jobs/"
  },
  {
    "company": "Wellfound",
    "title": "Wellfound (AngelList) Startup Internships",
    "category": "Internships",
    "desc": "Apply directly to founders and engineering leads at high-growth global and Indian startups.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Builders & students",
    "mode": "Remote / On-site",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://wellfound.com/jobs"
  },
  {
    "company": "Cuvette",
    "title": "Cuvette Tech Internships",
    "category": "Internships",
    "desc": "Curated software, frontend, backend, and ML internships at Indian startups with guaranteed stipends.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students in India",
    "mode": "Remote / Hybrid",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://cuvette.tech/"
  },
  {
    "company": "Naukri",
    "title": "Naukri Campus Internships",
    "category": "Internships",
    "desc": "Browse engineering and IT internships across MNCs and Indian enterprises.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "College students",
    "mode": "On-site / Hybrid",
    "duration": "2-6 months",
    "deadline": "Rolling",
    "link": "https://www.naukri.com/internship-jobs"
  },
  {
    "company": "Indeed",
    "title": "Indeed Engineering Internships",
    "category": "Internships",
    "desc": "Aggregated engineering internship listings across software, mechanical, civil, and electrical roles.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Varies by employer",
    "mode": "On-site / Remote",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://in.indeed.com/"
  },
  {
    "company": "Glassdoor",
    "title": "Glassdoor Internship Explorer",
    "category": "Internships",
    "desc": "Compare internship stipends, interview reviews, and open roles across top engineering employers.",
    "streams": [
      "All"
    ],
    "years": [
      "Year 1",
      "Year 2",
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Students",
    "mode": "On-site / Hybrid",
    "duration": "Varies",
    "deadline": "Rolling",
    "link": "https://www.glassdoor.co.in/"
  },
  {
    "company": "Postman",
    "title": "Postman Software Engineering Intern",
    "category": "Internships",
    "desc": "Build API platform tools, developer workflows, and cloud services in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid (Bengaluru)",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.postman.com/company/careers/"
  },
  {
    "company": "BrowserStack",
    "title": "BrowserStack Engineering Intern",
    "category": "Internships",
    "desc": "Work on large-scale cloud testing infrastructure, virtualization, and distributed systems in Mumbai.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year students",
    "mode": "Remote / Hybrid",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.browserstack.com/careers"
  },
  {
    "company": "Freshworks",
    "title": "Freshworks Software Intern",
    "category": "Internships",
    "desc": "Build SaaS CRM, ITSM, and AI customer-support products in Chennai or Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.freshworks.com/company/careers/"
  },
  {
    "company": "Zoho",
    "title": "Zoho Summer & Project Internships",
    "category": "Internships",
    "desc": "Work on Zoho's suite of 55+ cloud business applications in Chennai and Tenkasi.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year students",
    "mode": "On-site",
    "duration": "3-6 months",
    "deadline": "Annual",
    "link": "https://www.zoho.com/careers/"
  },
  {
    "company": "Nutanix",
    "title": "Nutanix Systems & Cloud Intern",
    "category": "Internships",
    "desc": "Work on hyperconverged infrastructure, distributed storage, and Kubernetes in Bengaluru/Pune.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.nutanix.com/company/careers"
  },
  {
    "company": "VMware (Broadcom)",
    "title": "Broadcom / VMware R&D Intern",
    "category": "Internships",
    "desc": "Internships in virtualization, networking, and enterprise silicon/software engineering.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://careers.broadcom.com/"
  },
  {
    "company": "ServiceNow",
    "title": "ServiceNow Software Engineering Intern",
    "category": "Internships",
    "desc": "Build enterprise workflow automation and AI agents in Hyderabad.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final year students",
    "mode": "Hybrid (Hyderabad)",
    "duration": "10-12 weeks",
    "deadline": "Annual",
    "link": "https://careers.servicenow.com/"
  },
  {
    "company": "Palo Alto Networks",
    "title": "Palo Alto Networks Cybersecurity Intern",
    "category": "Internships",
    "desc": "Work on cloud security, threat intelligence, and next-gen firewall engineering in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Pre-final/Final year students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://jobs.paloaltonetworks.com/"
  },
  {
    "company": "CrowdStrike",
    "title": "CrowdStrike Security Engineering Intern",
    "category": "Internships",
    "desc": "Internships in endpoint detection, cloud security, and threat hunting in Pune/Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "CS/Cybersecurity students",
    "mode": "Remote / Hybrid",
    "duration": "12 weeks",
    "deadline": "Annual",
    "link": "https://www.crowdstrike.com/careers/"
  },
  {
    "company": "Zscaler",
    "title": "Zscaler Cloud Security Intern",
    "category": "Internships",
    "desc": "Build zero-trust network security proxies and high-throughput packet inspection in Chandigarh/Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.zscaler.com/careers"
  },
  {
    "company": "Rubrik",
    "title": "Rubrik Data Security Intern",
    "category": "Internships",
    "desc": "Work on distributed backup systems, ransomware detection, and cloud data security in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Cyber Security"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Top CS students",
    "mode": "On-site (Bengaluru)",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.rubrik.com/company/careers"
  },
  {
    "company": "Cohesity",
    "title": "Cohesity Systems Engineering Intern",
    "category": "Internships",
    "desc": "Build distributed file systems and AI-powered data management in Pune/Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final/pre-final year students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.cohesity.com/company/careers/"
  },
  {
    "company": "Arista Networks",
    "title": "Arista Networks Embedded & Cloud Intern",
    "category": "Internships",
    "desc": "Work on EOS networking OS, Linux kernel, and high-speed switching ASICs in Bengaluru/Pune.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Strong C/C++ & networking",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://www.arista.com/en/careers"
  },
  {
    "company": "Juniper Networks",
    "title": "Juniper Networking & AI Intern",
    "category": "Internships",
    "desc": "Internships in routing protocols, Junos OS, and AI-native networking in Bengaluru.",
    "streams": [
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science",
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "B.Tech/M.Tech students",
    "mode": "Hybrid",
    "duration": "6 months",
    "deadline": "Annual",
    "link": "https://careers.juniper.net/"
  },
  {
    "company": "Tata Elxsi",
    "title": "Tata Elxsi Embedded & AI Intern",
    "category": "Internships",
    "desc": "Work on automotive ADAS, medical devices, and broadcast media engineering.",
    "streams": [
      "Electronics & Communication Engineering (ECE)",
      "Electrical Engineering (EE)",
      "Electrical & Electronics Engineering (EEE)",
      "Biomedical Engineering",
      "Automobile Engineering",
      "Computer Science & Engineering (CSE)",
      "Information Technology (IT)",
      "Artificial Intelligence & Machine Learning (AI/ML)",
      "Data Science"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Final-year students",
    "mode": "On-site",
    "duration": "6 months",
    "deadline": "Rolling",
    "link": "https://www.tataelxsi.com/careers"
  },
  {
    "company": "Biocon",
    "title": "Biocon Biopharma & Biotech Intern",
    "category": "Internships",
    "desc": "Industrial internships in bioprocessing, fermentation, and quality control in Bengaluru.",
    "streams": [
      "Biotechnology",
      "Biomedical Engineering",
      "Chemical Engineering"
    ],
    "years": [
      "Year 3",
      "Year 4"
    ],
    "payment": "Paid",
    "eligibility": "Biotech / Chemical students",
    "mode": "On-site (Bengaluru)",
    "duration": "3-6 months",
    "deadline": "Rolling",
    "link": "https://www.biocon.com/careers/"
  }
];

let selectedCategory = "All Opportunities";
let showSavedOnly = false;
let saved = [];
try { saved = JSON.parse(localStorage.getItem("campusSaved")||"[]"); } catch(err) {}
let currentUser = null;

// POPULATE BRANCH DROPDOWNS
function populateBranches() {
 const signup = document.getElementById("signupBranch");
 const filter = document.getElementById("streamFilter");

 branches.forEach(branch => {
   signup.add(new Option(branch,branch));
   filter.add(new Option(branch,branch));
 });
}
populateBranches();

// CATEGORY MENU
function buildCategories() {
 const list = document.getElementById("categoryList");
 list.innerHTML = "";

 categories.forEach(([name,icon]) => {
   const button = document.createElement("button");
   button.className = "category" +
      (selectedCategory === name ? " active" : "");

   button.innerHTML = `<span class="cat-icon">${icon}</span><span>${name}</span>`;

   button.onclick = () => {
     showSavedOnly = false;
     document.getElementById("savedStatCard").classList.remove("active");
     selectedCategory = name;
     document.getElementById("feedTitle").textContent = name;
     buildCategories();
     renderOpportunities();
   };

   list.appendChild(button);
 });
}
buildCategories();

// SUPABASE CLIENT
const SUPABASE_URL = "https://aqafgjainqosozbvtljv.supabase.co";
const SUPABASE_KEY = "sb_publishable_cCg51uxjqDluxB9fDWsojA_yG_aJfv0";
const sb = window.supabase ? window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY) : null;

function setAuthMessage(msg, isError) {
 const errBox = document.getElementById("authError");
 const infoBox = document.getElementById("authInfo");
 errBox.classList.add("hidden");
 infoBox.classList.add("hidden");
 if(!msg) return;
 const target = isError ? errBox : infoBox;
 target.textContent = msg;
 target.classList.remove("hidden");
}

// AUTH TABS
function showAuth(type) {
 document.getElementById("signinForm").classList.toggle("hidden",type!=="signin");
 document.getElementById("createForm").classList.toggle("hidden",type!=="create");
 document.getElementById("signTab").classList.toggle("active",type==="signin");
 document.getElementById("createTab").classList.toggle("active",type==="create");
 setAuthMessage("", true);
}

async function loadUserData(authUser, fallbackProfile) {
 let profile = fallbackProfile || null;
 if(sb && authUser) {
   const { data: dbProfile } = await sb
     .from("profiles")
     .select("*")
     .eq("id", authUser.id)
     .maybeSingle();

   if(dbProfile) {
     profile = dbProfile;
   } else {
     const meta = authUser.user_metadata || {};
     profile = {
       id: authUser.id,
       name: meta.name || authUser.email.split("@")[0],
       email: authUser.email,
       university: meta.university || "University",
       branch: meta.branch || "Other Engineering",
       year: meta.year || "Year 1"
     };
     await sb.from("profiles").upsert(profile);
   }

   const { data: savedRows } = await sb
     .from("saved_opportunities")
     .select("opportunity_index")
     .eq("user_id", authUser.id);
   if(savedRows) {
     saved = savedRows.map(r => r.opportunity_index);
     try { localStorage.setItem("campusSaved",JSON.stringify(saved)); } catch(err) {}
   }
 }
 return profile;
}

// CREATE ACCOUNT
document.getElementById("createForm").addEventListener("submit", async e=>{
 e.preventDefault();
 setAuthMessage("", true);

 const name = document.getElementById("fullName").value.trim();
 const email = document.getElementById("newEmail").value.trim();
 const password = document.getElementById("newPassword").value;
 const university = document.getElementById("university").value.trim();
 const branch = document.getElementById("signupBranch").value;
 const year = document.getElementById("signupYear").value;

 if(!name) return;

 const btn = document.getElementById("createBtn");
 btn.disabled = true;
 btn.textContent = "Creating Account...";

 try {
   if(!sb) throw new Error("Database connection unavailable. Please refresh and try again.");
   const { data, error } = await sb.auth.signUp({
     email,
     password,
     options: { data: { name, university, branch, year } }
   });
   if(error) throw error;

   if(data.session && data.user) {
     const profile = { id: data.user.id, name, email, university, branch, year };
     await sb.from("profiles").upsert(profile);
     saved = [];
     loginUser(profile);
   } else {
     showAuth("signin");
     setAuthMessage("Account created! Please check your email to confirm, then sign in.", false);
   }
 } catch(err) {
   setAuthMessage(err.message || "Could not create account.", true);
 } finally {
   btn.disabled = false;
   btn.textContent = "Create Account";
 }
});

// SIGN IN
document.getElementById("signinForm").addEventListener("submit", async e=>{
 e.preventDefault();
 setAuthMessage("", true);

 const email = document.getElementById("loginEmail").value.trim();
 const password = document.getElementById("loginPassword").value;

 const btn = document.getElementById("signinBtn");
 btn.disabled = true;
 btn.textContent = "Signing In...";

 try {
   if(!sb) throw new Error("Database connection unavailable. Please refresh and try again.");
   const { data, error } = await sb.auth.signInWithPassword({ email, password });
   if(error) throw error;

   const profile = await loadUserData(data.user);
   loginUser(profile);
 } catch(err) {
   setAuthMessage(err.message || "Account not found or incorrect password.", true);
 } finally {
   btn.disabled = false;
   btn.textContent = "Sign In";
 }
});

function loginUser(user) {
 currentUser = user;

 document.getElementById("auth").classList.add("hidden");
 document.getElementById("dashboard").classList.remove("hidden");
 document.getElementById("profileWrap").classList.remove("hidden");

 document.getElementById("studentName").textContent = user.name;

 document.getElementById("studentDetails").textContent =
   user.university+" • "+user.branch+" • "+user.year;

 document.getElementById("avatar").textContent =
   user.name.charAt(0).toUpperCase();

 document.getElementById("pName").textContent=user.name;
 document.getElementById("pEmail").textContent=user.email;
 document.getElementById("pUniversity").textContent=user.university;
 document.getElementById("pBranch").textContent=user.branch;
 document.getElementById("pYear").textContent=user.year;

 renderOpportunities();
}

async function logout() {
 if(sb) { try { await sb.auth.signOut(); } catch(err) {} }
 currentUser=null;
 saved=[];
 showSavedOnly=false;
 document.getElementById("savedStatCard").classList.remove("active");
 document.getElementById("dashboard").classList.add("hidden");
 document.getElementById("auth").classList.remove("hidden");
 document.getElementById("profileWrap").classList.add("hidden");
 document.getElementById("profilePopup").classList.remove("show");
}

function toggleProfile() {
 document.getElementById("profilePopup").classList.toggle("show");
}

function toggleTheme() {
 document.body.classList.toggle("dark");
}

function toggleFeedZoom() {
 const feed = document.querySelector(".feed");
 const btn = document.getElementById("zoomBtn");
 const isZoomed = feed.classList.toggle("zoomed");
 btn.classList.toggle("active", isZoomed);
 btn.textContent = isZoomed ? "⤡ Exit Zoom" : "⤢ Zoom";
}

document.addEventListener("keydown", e => {
 if (e.key === "Escape") {
   const feed = document.querySelector(".feed");
   if (feed && feed.classList.contains("zoomed")) toggleFeedZoom();
 }
});

// FILTER PANEL
function toggleFilters() {
 document.getElementById("filterPanel").classList.toggle("show");
}

function toggleSavedView() {
 showSavedOnly = !showSavedOnly;
 document.getElementById("savedStatCard").classList.toggle("active", showSavedOnly);
 document.getElementById("feedTitle").textContent = showSavedOnly ? "Saved Opportunities ♥" : selectedCategory;
 renderOpportunities();
}

function clearFilters() {
 document.getElementById("streamFilter").value="All";
 document.getElementById("yearFilter").value="All";
 document.getElementById("paymentFilter").value="All";
 document.getElementById("searchInput").value="";

 showSavedOnly = false;
 document.getElementById("savedStatCard").classList.remove("active");
 selectedCategory="All Opportunities";

 document.getElementById("feedTitle").textContent=selectedCategory;

 buildCategories();
 renderOpportunities();
}

// SEARCH
document.getElementById("searchInput").addEventListener("input",renderOpportunities);

// RENDER OPPORTUNITIES
function renderOpportunities() {

 const search = document.getElementById("searchInput").value.toLowerCase();
 const stream = document.getElementById("streamFilter").value;
 const year = document.getElementById("yearFilter").value;
 const payment = document.getElementById("paymentFilter").value;

 const filtered = opportunities.filter((item, idx) => {

   const matchesSaved =
     !showSavedOnly || saved.includes(idx);

   const matchesCategory =
     showSavedOnly ||
     selectedCategory==="All Opportunities" ||
     item.category===selectedCategory;

   const matchesSearch =
     (item.title+" "+item.company+" "+item.desc+" "+item.category)
     .toLowerCase().includes(search);

   const matchesStream =
     stream==="All" || item.streams.includes("All") ||
     item.streams.includes(stream);

   const matchesYear =
     year==="All" || item.years.includes(year);

   const matchesPayment =
     payment==="All" || item.payment===payment;

   return matchesSaved && matchesCategory && matchesSearch &&
          matchesStream && matchesYear && matchesPayment;
 });

 document.getElementById("totalCount").textContent=filtered.length;
 document.getElementById("savedCount").textContent=saved.length;

 const list=document.getElementById("opportunityList");
 list.innerHTML="";

 if(filtered.length===0) {
   list.innerHTML=`
    <div class="empty">
      <h3>No opportunities found</h3>
      <p>Try changing your search or filters.</p>
    </div>`;
   return;
 }

 const fragment = document.createDocumentFragment();
 filtered.forEach(item=>{

   const index=opportunities.indexOf(item);
   const isSaved=saved.includes(index);

   const card=document.createElement("article");
   card.className="opportunity";

   const top=document.createElement("div");
   top.className="opp-top";

   const company=document.createElement("div");
   company.innerHTML=`<div class="company"></div><div class="opp-type"></div>`;

   company.querySelector(".company").textContent=item.company;
   company.querySelector(".opp-type").textContent=item.category;

   const save=document.createElement("button");
   save.className="save";
   save.textContent=isSaved?"♥":"♡";
   save.title="Save opportunity";

   save.onclick=async ()=>{
     const wasSaved = saved.includes(index);
     if(wasSaved) {
       saved=saved.filter(x=>x!==index);
     } else {
       saved.push(index);
     }
     try { localStorage.setItem("campusSaved",JSON.stringify(saved)); } catch(err) {}
     renderOpportunities();

     if(sb && currentUser && currentUser.id) {
       try {
         if(wasSaved) {
           await sb.from("saved_opportunities").delete().eq("user_id", currentUser.id).eq("opportunity_index", index);
         } else {
           await sb.from("saved_opportunities").upsert({ user_id: currentUser.id, opportunity_index: index });
         }
       } catch(err) {}
     }
   };

   top.append(company,save);

   const title=document.createElement("div");
   title.className="opp-title";
   title.textContent=item.title;

   const desc=document.createElement("div");
   desc.className="opp-desc";
   desc.textContent=item.desc;

   // UPDATED OPPORTUNITY DETAILS
   const tags=document.createElement("div");
   tags.className="tags";

   const details = [
     "Eligibility: "+item.eligibility,
     "Branches: "+(
       item.streams.includes("All")
       ? "All B.Tech branches"
       : item.streams.join(", ")
     ),
     "Year: "+item.years.join(", "),
     "Payment: "+item.payment,
     "Mode: "+item.mode,
     "Duration: "+item.duration
   ];

   details.forEach((value,i)=>{

     const tag=document.createElement("span");

     tag.className="tag"+
       (i===3?" "+item.payment.toLowerCase():"");

     tag.textContent=value;

     tags.appendChild(tag);
   });

   const bottom=document.createElement("div");
   bottom.className="opp-bottom";

   const deadline=document.createElement("div");
   deadline.className="deadline";
   deadline.textContent="Deadline: "+item.deadline;

   const apply=document.createElement("button");
   apply.className="apply";
   apply.textContent="View Opportunity ↗";

   apply.onclick=()=>{
     window.open(item.link,"_blank","noopener");
   };

   bottom.append(deadline,apply);

   card.append(top,title,desc,tags,bottom);
   fragment.appendChild(card);
 });
 list.appendChild(fragment);
}

// RESTORE EXISTING SUPABASE SESSION
(async ()=>{
 if(!sb) return;
 try {
   const { data: { session } } = await sb.auth.getSession();
   if(session && session.user) {
     const profile = await loadUserData(session.user);
     if(profile) loginUser(profile);
   }
 } catch(err) {}
})();

</script>
</body>
</html>

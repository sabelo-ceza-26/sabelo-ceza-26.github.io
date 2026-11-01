<style>
/* ---------- White page background ---------- */
html,
body,
.markdown-body {
  background: #ffffff !important;
  color-scheme: light !important;
}

.markdown-body {
  color: #1f2937;
}

.charter-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.charter-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.charter-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.charter-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

h1.charter-title,
h2.charter-title {
  margin: 0;
  padding-bottom: 0;
  border-bottom: 0;
  font-size: 24px;
  font-weight: 700;
  line-height: 1.25;
  color: #0f172a;
}

h1.charter-title-lg {
  font-size: 30px;
}

.charter-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.charter-body {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-body > :first-child {
  margin-top: 0;
}

.charter-body > :last-child {
  margin-bottom: 0;
}

.charter-body p {
  margin: 0 0 0.9rem;
}

.charter-body p:last-child {
  margin-bottom: 0;
}

.charter-body ul,
.charter-body ol {
  margin: 0 0 0.9rem;
  padding-left: 1.2rem;
}

.charter-body li {
  margin-bottom: 0.4rem;
}

.charter-body li:last-child {
  margin-bottom: 0;
}

.charter-body strong {
  color: #1e293b;
}

.charter-body em {
  color: #0f766e;
  font-style: italic;
}

.charter-body a {
  color: #0f766e;
  font-weight: 600;
  text-decoration: none;
}

.charter-body a:hover {
  text-decoration: underline;
}

.charter-body h3 {
  margin: 1.2rem 0 0.6rem;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.charter-note {
  margin: 0 0 1rem;
  color: #64748b;
  font-size: 14px;
}

.charter-day + .charter-day {
  margin-top: 1.6rem;
  padding-top: 1.6rem;
  border-top: 1px solid #eef2f7;
}

.charter-day h3:first-child {
  margin-top: 0;
}

.charter-tasks {
  list-style: none;
  margin: 0.4rem 0 0.9rem;
  padding-left: 0;
}

.charter-tasks li {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14px;
  margin: 0;
  padding: 8px 0;
  border-bottom: 1px dashed #eef2f7;
}

.charter-tasks li:last-child {
  border-bottom: 0;
}

.charter-owner {
  flex: 0 0 auto;
  padding: 2px 10px;
  border-radius: 999px;
  background: rgba(66, 185, 131, 0.1);
  border: 1px solid rgba(66, 185, 131, 0.25);
  color: #0f766e;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
}

.charter-cell-list {
  list-style: none;
  margin: 0;
  padding-left: 0;
}

.charter-cell-list li {
  position: relative;
  margin: 0 0 4px;
  padding-left: 14px;
}

.charter-cell-list li:last-child {
  margin-bottom: 0;
}

.charter-cell-list li::before {
  content: "";
  position: absolute;
  top: 0.7em;
  left: 0;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #42b983;
}

.charter-table-wrap {
  margin: 0.6rem 0 1rem;
  overflow-x: auto;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  background: #ffffff;
}

.charter-table {
  display: table;
  width: 100%;
  min-width: 860px;
  margin: 0;
  border: 0;
  border-collapse: collapse;
  font-size: 14px;
}

.charter-table thead th {
  padding: 12px 18px;
  border: 0;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  text-align: left;
  text-transform: uppercase;
  white-space: nowrap;
}

.charter-table tbody td {
  padding: 14px 18px;
  border: 0;
  border-top: 1px solid #f1f5f9;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
}

.charter-table tbody td:first-child {
  color: #1e293b;
  font-weight: 700;
  white-space: nowrap;
}

.charter-doc-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  margin: 2rem 0;
  padding: 26px 32px;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
}

.charter-doc-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.charter-doc-label {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.charter-doc-text {
  margin: 0;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.charter-doc-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 12px;
  margin: 0.6rem 0 1rem;
}

.charter-doc-link {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 20px;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #1e293b !important;
  font-weight: 600;
  text-decoration: none !important;
  box-shadow: 0 16px 40px -30px rgba(15, 23, 42, 0.9);
  transition: all 0.25s ease;
}

.charter-doc-link:hover {
  border-color: rgba(66, 185, 131, 0.9);
  color: #0f766e !important;
  box-shadow: 0 24px 60px -28px rgba(66, 185, 131, 0.4);
}

.charter-doc-link svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .charter-card-content {
    padding: 22px;
  }

  .charter-title {
    font-size: 20px;
  }

  h1.charter-title-lg {
    font-size: 24px;
  }

  .charter-table {
    min-width: 760px;
  }

  .charter-tasks li {
    flex-direction: column;
    gap: 4px;
  }

  .charter-owner {
    align-self: flex-start;
  }

  .charter-doc-card {
    padding: 22px;
  }
}
</style>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h1 class="charter-title charter-title-lg">Agile Logbooks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook Documents</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note">The signed weekly logbook PDFs are available below. The written entries follow.</p>
<div class="charter-doc-grid">
<a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2014%20JULY%20-%2017%20JULY%202026.pdf" target="_blank" rel="noopener">
<span>14 – 17 July 2026</span>
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
</a>
<a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2021%20-%2024%20JULY%202026.pdf" target="_blank" rel="noopener">
<span>21 – 24 July 2026</span>
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
</a>
<a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2028%20-%2031%20JULY%202026.pdf" target="_blank" rel="noopener">
<span>28 – 31 July 2026</span>
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
</a>
<a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20%284%20-7%20AUGUST%202026%29.pdf" target="_blank" rel="noopener">
<span>4 – 7 August 2026</span>
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
</a>
<a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20%2811%20-14%20AUGUST%202026%29.pdf" target="_blank" rel="noopener">
<span>11 – 14 August 2026</span>
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
</a>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Taskboard</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note">This logbook follows the Agile Logbook template provided for the subject Professional Presentation. It includes a taskboard, a walkthrough and the daily stand-up entries.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Product Backlog</th>
</tr>
</thead>
<tbody>
<tr>
<td>The product backlog contains nine user stories covering project planning, business analysis, design, development, testing, and deployment. Each user story includes tasks that need to be completed during the project.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Product Backlog</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">

<h3>User Story 1: Define the Project Scope</h3>
<p>As a team member, I want to define the project scope and gather user requirements so that the development process has a clear direction and foundation.</p>
<p><strong>Sprint 1 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Problem Definition</span></li>
<li><span>Agile Team Charter</span></li>
<li><span>Communication Plan</span></li>
<li><span>Conduct User Research</span></li>
<li><span>Summary of Findings</span></li>
</ul>
<h3>User Story 2: Analyse the Market</h3>
<p>As a business owner, I want to analyse competitors and define the value proposition so that the service can compete effectively in the market.</p>
<p><strong>Sprint 2 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Competitor Analysis</span></li>
<li><span>Project Feasibility</span></li>
<li><span>Project Risk Analysis</span></li>
<li><span>Marketing Strategies</span></li>
<li><span>Value Proposition</span></li>
<li><span>Requirements Document (functional and non-functional)</span></li>
</ul>
<h3>User Story 3: Plan and Organise the Project</h3>
<p>As a project team, we want to plan and organise the project effectively so that development is structured, requirements are clearly understood, and the project is completed successfully and on time.</p>
<p><strong>Sprint 3 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Work Breakdown Structure</span></li>
<li><span>Sprint Plans</span></li>
<li><span>User Stories</span></li>
<li><span>UML Diagrams</span></li>
<li><span>Progress Report</span></li>
</ul>
<h3>User Story 4: Present the Business Overview</h3>
<p>As a team member, I want to present the project's business overview so that the lecturer understands the problem we are solving and the service we are offering.</p>
<p><strong>Sprint 1 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>PowerPoint Presentation Slides</span></li>
<li><span>Business Overview and Problem Statement</span></li>
<li><span>Presentation Rehearsal</span></li>
<li><span>Presentation Delivery</span></li>
</ul>
<h3>User Story 5: Design and Prototype the Application</h3>
<p>As a team member, I want to plan and identify the application features, design the user interface, and create a prototype so that the app is ready for development.</p>
<p><strong>Sprint 5 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Trello Board Setup and Management</span></li>
<li><span>Application Features</span></li>
<li><span>Wireframes</span></li>
<li><span>UI/UX Design</span></li>
<li><span>Prototype Development</span></li>
</ul>
<h3>User Story 6: Plan Database and Security</h3>
<p>As a developer, I want to plan a secure database, authentication, and security system so that customer information is protected and the application is safe to use.</p>
<p>As a customer, I want my information and account to be secure so that I can trust the application and use it safely.</p>
<p><strong>Sprint 6 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Database Planning</span></li>
<li><span>Authentication Planning</span></li>
<li><span>Security Planning</span></li>
<li><span>Security Requirements</span></li>
</ul>
<h3>User Story 7: Develop the Application</h3>
<p>As a customer, I want an easy-to-use and well-designed application so that I can book laundry services quickly and without confusion.</p>
<p>As a software developer, I want to build a well-designed application so that customers can easily use the system.</p>
<p><strong>Sprint 7 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Project and GitHub Setup</span></li>
<li><span>Screen Design</span></li>
<li><span>GPS and Location Services Integration</span></li>
<li><span>API Integration</span></li>
</ul>
<h3>User Story 8: Test and Improve the Application</h3>
<p>As a software developer, I want to test and improve the application so that it is reliable, secure, and ready for release.</p>
<p>As a customer, I want to test the application before it is released so that I can confirm it meets my requirements.</p>
<p><strong>Sprint 8 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Unit Testing</span></li>
<li><span>System Testing</span></li>
<li><span>Database Testing</span></li>
<li><span>Debugging</span></li>
<li><span>Final Testing</span></li>
</ul>
<h3>User Story 9: Document and Deploy the Application</h3>
<p>As a software developer, I want to document, deploy, and improve the application so that customers can use a reliable system and future updates can be made easily.</p>
<p>As a customer, I want the application to be available online so that I can book and manage my laundry orders anytime and anywhere.</p>
<p><strong>Sprint 9 Tasks:</strong></p>
<ul class="charter-tasks">
<li><span>Project Documentation</span></li>
<li><span>System Deployment</span></li>
<li><span>Review and Improvement</span></li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Walkthrough</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What do we need to do to advance this piece of work?</td>
<td>Form a group, elect a group leader, assign tasks to all team members, complete the product backlog tasks, update weekly logbooks, and attend daily stand-ups consistently.</td>
</tr>
<tr>
<td>Is anyone working on anything that is not on the board?</td>
<td>No, Everyone is working on this project.</td>
</tr>
<tr>
<td>What do we need to finish as a team?</td>
<td>The goal is to work through the product backlog and complete all the tasks it contains.</td>
</tr>
<tr>
<td>Are there any bottlenecks or blockers to the flow of work?</td>
<td>Time management, delayed feedback from team members, internet connectivity issues, difficulties integrating system components, limited experience with some technologies, scheduling conflicts, bugs, changing requirements, database design problems, testing delays, limited resources, version control conflicts, UI/UX changes, database connection problems, learning new tools, deployment issues, uneven workload distribution, and limited testing data or user feedback.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 14 – 17 July 2026</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 14 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the PowerPoint slides and added the business overview, problem statement, and the main points that needed to be presented to the lecturer.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to improve the slides by including only the necessary information so that the presentation would be clear and easy to understand.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I had limited time to work on the presentation because of other commitments.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 15 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I improved the presentation slides and reorganised the content so that it could be presented in a clear and logical order.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the presentation and make changes based on my team members' suggestions so that it would be clear and ready for the final presentation.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from group members.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 16 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the presentation, made the necessary changes, and checked that all the slides were ready for the final presentation.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to assist the two speakers by sharing the presentation slides, making any last-minute changes if needed, and supporting the team during the presentation.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced a poor internet connection.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 17 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I assisted the two speakers during the presentation by sharing the slides and making the necessary last-minute changes.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to update my Agile logbook and prepare for the next sprint activities.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems after the presentation was completed.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 21 – 24 July 2026</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 21 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I updated my Agile logbook and prepared for Sprint 5. I organised the Trello board, created tasks and subtasks, and identified the application features with my team.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to organise the project into clear tasks and subtasks on Trello and review the application features with my team. I also planned to make sure tasks were assigned to the right team members and that all important features were included.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>We took longer than expected to agree on some application features.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 22 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Entry</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I finalised the application features with my team and made sure all the necessary features were included. I also organised the project into tasks and subtasks.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start designing the wireframes, define the layout of the application screens, and make sure all the required screens were included.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from group members about the screen layout.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 23 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I designed the wireframes, planned the screen layouts, made changes suggested by my team members, and checked that all the required screens were included.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to create a prototype, check that the screens were linked properly, and improve the appearance of the application.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There was a power outage for the entire morning, which delayed my work on improving the application's appearance.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 24 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the prototype, tested the flow between screens, and improved the design based on my team's feedback.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to design the database tables and set up database policies in Supabase so that the application could store data correctly and securely before development began.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems after I completed the prototype.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 28 – 31 July 2026</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 28 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the database requirements and planned the database structure needed for the application instead of creating the database tables directly in Supabase. I identified the necessary keys to support the application.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the authentication plan and make sure the login process and user access were secure to prevent unauthorised users from accessing customers' personal information.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I faced time management challenges because of multiple academic tasks. Frequent team meetings also made it take longer than expected to complete my work.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 29 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the authentication plan and made sure the login process and user access were clear and secure to help prevent unauthorised access to customer accounts and personal information.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to work on the secure payment handling plan to protect customer payment information during online electronic payments.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Planning secure payment handling was challenging because I had not worked on a payment plan before. I needed to make sure the plan was carefully prepared because customer payments involve financial information that must be protected.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 30 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I completed the secure payment handling plan by identifying ways to protect payment information during online payments and reduce the risk of unauthorised access and fraud.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to review the database plan with my team, ask for feedback, check the relationships, attributes, and keys, and make any necessary changes before finalising the database plan.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>I experienced delays in receiving feedback from team members.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 31 July 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I updated the database plan based on my team's feedback. I checked the relationships, attributes, and keys, made the necessary changes, and reviewed the plan to make sure it was ready to be finalised.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to set up the project workspace in VS Code, create the GitHub repository, organise the project files, and prepare to begin developing the application screens.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were no major problems. I needed to make sure the database plan was complete before starting development.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 4 – 7 August 2026</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 4 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I made the final changes to the database and security planning. I also planned the project setup and identified the screens that needed to be developed.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to prepare the project workspace in VS Code, organise the source code files, and create a GitHub repository for the team.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The project setup took longer than expected because different tools and dependencies needed to be configured correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 5 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I created the application workspace and a GitHub repository that all team members could access. I also started implementing the application screens.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue developing the customer-side screens and their functionality. I also planned to check that the login and registration screens worked properly.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>There were compatibility issues between project dependencies, which made testing difficult.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 6 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued developing the customer-side screens and their functionality. I also tested the login and registration screens and fixed some issues I found.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to develop the order tracking screens and add GPS and live location services so customers could track their laundry orders in real time.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The live location feature was difficult to implement because it depended on location permissions.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 7 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I started working on the order tracking screens and explored how GPS and live location services could be added to the application.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue developing the order tracking screens, improve the live location features, and test the screens to make sure the tracking information was accurate and updated correctly.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Live location tracking was not updating immediately, so the feature needed further work and testing.</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Logbook 11 – 14 August 2026</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">

<h3>Tuesday, 11 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued developing the customer-side screens and worked on their functionality. I also reviewed the login and registration screens to make sure they worked correctly.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue working on the order tracking screens and improve the GPS and live location features.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Live location tracking was not updating immediately. I needed more time to check and improve the feature.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 12 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued working on the order tracking screens and tested the live location feature. I also checked how tracking information was displayed to customers.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to improve the location tracking feature and test the screens to make sure the tracking information was accurate.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The live location feature was difficult to get working correctly. I needed to check location permissions and location updates.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 13 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I continued improving the order tracking screens and testing the GPS and live location features. I also checked for errors that could affect tracking.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue testing the application screens, fix any remaining errors, and review the progress made on the customer-side features.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Some location updates were delayed, making it difficult to confirm that the feature was working correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 14 August 2026</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Stand-up Question</th>
<th>Answer</th>
</tr>
</thead>
<tbody>
<tr>
<td>What did I complete since the last stand-up?</td>
<td>I reviewed the progress made on the customer-side screens and order tracking feature. I also tested the application and identified areas that needed improvement.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue improving the application screens, fix outstanding issues, and prepare for the next development tasks.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The main challenge was getting the live location feature to update correctly. More testing and improvements were needed.</td>
</tr>
</tbody>
</table>
</div>
<ul class="charter-tasks">
<li><span><a href="https://sabelo-ceza-26.github.io/PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2014%20JULY%20-%2017%20JULY%202026.pdf">Agile Logbook - 14–17 July 2026</a></span></li>
<li><span><a href="https://sabelo-ceza-26.github.io/PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2021%20-%2024%20JULY%202026.pdf">Agile Logbook - 21–24 July 2026</a></span></li>
<li><span><a href="https://sabelo-ceza-26.github.io/PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20-%2028%20-%2031%20JULY%202026.pdf">Agile Logbook - 28–31 July 2026</a></span></li>
<li><span><a href="https://sabelo-ceza-26.github.io/PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20%284%20-7%20AUGUST%202026%29.pdf">Agile Logbook - 4–7 August 2026</a></span></li>
<li><span><a href="https://sabelo-ceza-26.github.io/PROJECT%20DOCUMENTS/Agile%20Logbook%20-%20CEZA%20SABELO%20%2811%20-14%20AUGUST%202026%29.pdf">Agile Logbook - 11–14 August 2026</a></span></li>
</ul>
    </div>
  </div>
</div>

<style>
.reflection-card {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  background: radial-gradient(circle at top, rgba(66, 185, 131, 0.14), transparent 55%), linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
  border: 1px solid #e5e7eb;
  box-shadow: 0 40px 70px -50px rgba(15, 23, 42, 0.9);
  margin: 2rem 0;
}

.reflection-card-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px;
}

.reflection-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.reflection-title-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.reflection-subtitle {
  text-transform: uppercase;
  letter-spacing: 7px;
  font-size: 10px;
  color: #94a3b8;
}

.reflection-title {
  font-size: 26px;
  font-weight: 700;
  color: #0f172a;
}

.reflection-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, #42b983 0%, #527d7a 100%);
  color: #ffffff;
  box-shadow: 0 24px 50px -24px rgba(66, 185, 131, 0.95);
}

.reflection-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  background: #ffffff;
}

.reflection-table thead th {
  text-align: left;
  padding: 14px 22px;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 6px;
  font-size: 10px;
}

.reflection-table tbody tr:not(:last-child) td {
  border-bottom: 1px solid #f1f5f9;
}

.reflection-table tbody td {
  padding: 18px 22px;
  color: #475569;
  line-height: 1.9;
  vertical-align: top;
}

.reflection-table tbody td:first-child {
  width: 140px;
  font-weight: 700;
  color: #1e293b;
}
</style>

<div class="reflection-card">
  <div class="reflection-card-content">
    <div class="reflection-header">
      <div class="reflection-title-group">
        <span class="reflection-subtitle">Laundry Pickup Pro</span>
        <h2 class="reflection-title">Agile Logbooks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"/></svg>
      </div>
    </div>
    <table class="reflection-table">
      <thead>
        <tr>
          <th>Element</th>
          <th>Reflection</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Situation</td>
          <td>Throughout the Laundry Pickup Pro project, I had to keep track of my daily work, tasks completed, blockers, and contributions to the team. As the Agile Lead, keeping an accurate logbook was important to track progress for both myself and the team.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to update my logbook daily with accurate information about what I worked on, what I learned, any challenges I faced, and how I supported the team.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>At the end of each working day, I reviewed what I had done and recorded it in the logbook. I noted the tasks I completed, any blockers I encountered, the steps I took to resolve them, and what I planned to do the next day. I also made sure to record any meetings I led or facilitated as the Agile Lead.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Keeping the logbook helped me stay accountable and organised. It allowed me to track my progress over time, reflect on what I was learning, and have accurate records to refer to during stand-ups and reviews. It also helped me see how much I was growing as both a developer and an Agile Lead throughout the project.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

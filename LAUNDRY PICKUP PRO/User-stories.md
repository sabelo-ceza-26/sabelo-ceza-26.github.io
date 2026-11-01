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
        <h1 class="charter-title charter-title-lg">User Stories and Tasks</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Problem Definition</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to clearly define the problem our service aims to solve so that we can build a solution that addresses our target customers' needs and provides value to the business.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify the problem</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Problem objectives</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Problem scope</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Identify key problem areas</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify target audience</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Agile Team Charter</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create an Agile team charter so that everyone understands the project's purpose,vision,  roles, responsibilities, and team commitments.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Purpose and vision</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Core values and behaviours</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Definition of Done</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Role assignment</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Team Commitments</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Communication Plan</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create a communication plan so that everyone knows how, when, and where we will communicate, collaborate, and share project information as a group.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify communication tools</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Document communication plan</span><span class="charter-owner">Bayise Wendy</span></li>
<li><span>Communication responsibilities</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Establish Communication Schedule</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Establish Feedback Process</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Conduct User Research</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to conduct user research so that we can understand the needs of our customers/ target market and develop a service that meets their expectations.</p>
<p><strong>Customer User Story</strong></p>
<p>As a potential customer, I want to complete a survey questionnaire so that I can share my laundry needs, preferences, and expectations to help improve the service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare research questions</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Create survey questionnaire</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Distribute survey</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define User Requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Compile research report</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Summary of Findings</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to analyze, summarize and organize the research findings so that we can identify user needs and improve our service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify user needs</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Analyze survey responses- Charmaine Dlamini</span></li>
<li><span>Review research results</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Organize collected data</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Summarize key findings</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Competitor Analysis</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to analyse competitors and define the value proposition so that the service can compete effectively in the market.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify competitors</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Competitor Comparison</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Analyze strengths and weeknesses</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify market gaps</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document findings</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Project Feasibility</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to identify the required resources, estimate project costs, and evaluate the project's feasibility so that I can determine whether the laundry pickup and drop-off service is practical, affordable, and viable to implement.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify the required resources</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Estimate product costs</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Evaluate project viability</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Document feasibility findings</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review feasibility result</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Project Risk Analysis</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to identify and assess potential project risks so that I can develop strategies to reduce potential problems and make informed decisions.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Market risk</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Financial risk</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Operational risk</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Technical risk</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document risk mitigation plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Marketing Strategy</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to create a marketing strategy so that more people know about our service.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create marketing plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Choose marketing channels</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Set marketing budget</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Plan promotional  campaigns</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Research marketing methods and channels</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Value Proposition</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to define the value proposition so that our service stands out from competitors and attracts more customers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Define the business unique value</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Emotional Benefit</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Functional Benefit</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Financial / Time-Saving Benefit</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Document findings</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: Requirements document (Functional and Non-functional)</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to define and document  the functional and non-functional requirements so that the development team understands what needs to be built.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify fuctional and non-functional requirements</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Validate all requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Prioritize requirements</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Compile and review findings</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Finalize requirements document</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Work Breakdown Structure (WBS)</h3>
<p><strong>User Story</strong></p>
<p>As a project manager, I want to create a Work Breakdown Structure so that the project is organised into manageable tasks and completed efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify major project deliverables</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify project milestones</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Break deliverables into smaller tasks</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Categorize tasks</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Identify task dependencies</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Assign responsibilities</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Set task durations</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review WBS</span><span class="charter-owner">Zacharia Dipudi &amp; Wendy Bayise</span></li>
<li><span>Finalize WBS</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Sprint Plans</h3>
<p><strong>User Story</strong></p>
<p>As a Scrum master, I want to create sprint plans so that the team clearly understands the sprint goals and the tasks to be completed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Define sprint goals</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Create sprint backlog</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Prioritize sprint tasks</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Assess team capacity</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize sprint plan- Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: User Stories</h3>
<p><strong>User Story</strong></p>
<p>As a project manager, I want to create user stories so that the team clearly understands the project requirements and deliverables.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify system users</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Write user stories</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Define acceptance criteria</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review user stories</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Double check and finalise user stories</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: UML Diagrams</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to create UML diagrams so that I can clearly understand the system's structure and functionality before development begins.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Draw use case diagram</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Draw activity diagram</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Draw sequence diagram</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Draw class diagram</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize UML diagrams</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Progress Report</h3>
<p><strong>User Story</strong></p>
<p>As a business owner, I want to review a progress report so that I can monitor the project's progress and make changes if needed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Record sprint achievements</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Summarize completed tasks</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Identify challenges</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Document solutions</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Update project progress and finalize progress report</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Powerpoint Presentation Slides</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to prepare a business overview powerpoint presentation so that we can clearly present our business idea to the lecturer.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Gather all the required content/ information</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Create presentation slides</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Explain key features</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review and finalise content</span><span class="charter-owner">Chramaine Dlamini</span></li>
<li><span>Finalize presentation slides</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Business Overview and Problem Statement</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create a business overview and problem statement so that everyone understands our project and what is required.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Research business background</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Define the business overview</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify the problem Statement</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify target audience</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Review and refine content</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Presentation Delivery</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to deliver the business overview presentation so that the lecturer understands our business and provides feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Assign presenters</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Schedule rehearsal</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Practice presentation</span><span class="charter-owner">Imaan and Wendy</span></li>
<li><span>Make final improvements</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Present to the lecturer</span><span class="charter-owner">Imaan and Wendy</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Presentation Update</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to update the powerpoint presentation so that we can improve it based on the lecturer's feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Review presentation content</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect team feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Update presentation slides</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review and finalize presentation</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Presentation submission</span><span class="charter-owner">Zacharia, Charmaine, Imaan, Wendy, Sabelo</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 5</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Trello Board Setup and Management</h3>
<p><strong>User Story</strong></p>
<p>As a Scrum Master, I want to set up and manage the Trello board so that the team can track sprint progress and manage tasks effectively.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Organize the project into clear tasks and subtasks</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Group tasks into the correct stages of the project</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Add deadlines, priorities, and task details.</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Track the progress of each task and update its status</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review the board regularly and improve the task plan when needed</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Application features</h3>
<p><strong>User Story</strong></p>
<p>As a product owner, I want to define the application features so that the development team has a clear understanding of the functionality to implement.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Brainstorm core features</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Define feature requirements</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Features priority</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>List optional features</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalise feature list</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Low Fidelity Wireframes</h3>
<p><strong>User Story</strong></p>
<p>As a member of the team, I want to create the application low fidelity wireframes so that the team has a clear visual representation of the system's layout and user interface before development begins.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify required application screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Sketch low-fidelity wireframes</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define screen layout</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review wireframes</span><span class="charter-owner">Imaan  Achmat</span></li>
<li><span>Update low fidelity wireframes based on team feedback- Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: High Fidelity User interface Design (UI/UX)</h3>
<p><strong>User Story</strong></p>
<p>As a UI/UX designer, I want to create a simple and attractive application high fidelity wireframe design so that users can easily use the application.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Select colour scheme, fonts and icons</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Design detailed user interface screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Create consistent design style</span><span class="charter-owner">Zachari Dipudi</span></li>
<li><span>Review UI designs</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Improve user experience</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 6</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Interactive Figma Prototype</h3>
<p><strong>User Story</strong></p>
<p>As a team member, I want to create a working prototype so that we can show how the application will work and look before we start building it.</p>
<p>As a customer, I want to try a prototype of the application so that I can check if it is simple and easy to use before it is implemented.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create clickable prototype</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Add screen interactions</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Test the prototype flow</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Improve prototype based on feedback</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Prototype Testing</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to test the prototype so that we can identify and fix any usability issues before development.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Test screen navigation</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test interactive elements</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Identify usability issues</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Collect team feedback</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Record testing results</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Prototype Demonstration</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to demonstrate this prototype so that the users can review the design and provide feedback.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare prototype walkthrough</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Demonstrate application features</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Explain user flow</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Gather lecturer feedback</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Record improvement suggestions</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Prototype Improvements</h3>
<p><strong>User Story</strong></p>
<p>As a member of this team, I want to improve the prototype based on feedback so that the application is ready for the next stage of development.</p>
<p>As a customer, I want an easy to use and visually appealing application so that I can complete my tasks quickly and without confusion</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Apply lecturer feedback</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Improve screen navigation</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Fix prototype issues</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Improve user experience</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Finalise prototype</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 7</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Database Planning</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to plan the database structure so that the application stores and manages data efficiently, securely, and accurately.</p>
<p>As a customer, I want my personal information and laundry orders to be stored securely so that I can trust the application with my details.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>List database tables  with attributes</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Identify entities and relationships</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Create ERD / tables</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Define primary and foreign keys</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document database planning requirements</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Authentication Planning</h3>
<p><strong>User Story</strong></p>
<p>As a resident (customer), I want to log in securely so that my personal information and orders are protected.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify authentication requirement</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Define password and account security rules</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Define user roles and access levels</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Research and select  authentication method</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Review and finalize authentication plan</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Security Planning</h3>
<p><strong>User Story</strong></p>
<p>As a system analyst, I want to plan the application's security measures so that user data and system resources are protected from unauthorized access and potential security threats.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Security requirements</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Plan user account and personal data security</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Plan backup and recovery</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Plan secure payment handling</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Review and finalize security plan</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Database Review and Finalisation</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to review and finalise the database design so that it is accurate, complete, and ready for implementation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Review the database schema</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review ERD/tables</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Verfity tables relationships and contraints</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Apply team feedback and make improvements</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Finalise database design</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 8</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Project &amp; GitHub Setup</h3>
<p><strong>User Story</strong></p>
<p>As a team member, I want to set up the project and GitHub repository so that the team can collaborate efficiently and maintain version control throughout the project.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Project and GitHub Repository Creation</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Set Up Supabase Backend Integration</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Project Structure &amp; Navigation Setup</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Project Documentation</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Application Configuration &amp; Dependency Installation</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to design the application screens so that users have a consistent, intuitive, and visually appealing interface to interact with the system.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Registration and Login  screen</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Landing screen</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>User Home screen</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Pickup &amp; Delivery Address Screen</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Profile screen</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a customer, I want well-designed application screens so that I can easily navigate the system and complete my laundry bookings without confusion.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Forgot password and reset screen</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Booking screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Order Details and Confirmation Screen</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Order history screen</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Edit profile screen</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As a driver, I want a dashboard that displays my assigned pick-ups and deliveries so that I can efficiently manage my daily routes and update order statuses.</p>
<p>As a customer, I want to make secure payments through the application so that my payment information is protected and my booking is completed safely.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Payment Screen and functionality</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Live Order Tracking Screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Notifications Screen and functionality</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Help &amp; Support Screen and functionality</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Driver Dashboard</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Screen Design</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want clear and organized management screens so that I can manage customer accounts, orders, and deliveries efficiently while assisting users when needed.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Admin Dashboard</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Customer Management Screen and functionality</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Driver Management Screen and functionality</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Order Management Screen and functionality</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Navigation/Route Screen and functionality</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 9</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Unit Testing</h3>
<p><strong>User Story</strong></p>
<p>As a software tester, I want to perform unit testing on individual application components so that defects can be identified early and each component functions correctly before integration.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Payment Testing</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test User Authentication</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Test Database Operations</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Record test results</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify and Fix bugs</span><span class="charter-owner">Wendy Bayise and Imaan Achmat</span></li>
<li><span>Test Navigation Between Screens</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>User Acceptance Testing</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Test across multiple devices</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: System Testing</h3>
<p><strong>User Story</strong></p>
<p>As a tester, I want to test all the application features so that I can find and fix problems before the application is released.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Prepare Test Environment</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Create System and integration Test Cases</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Test User Authentication and Authorization</span><span class="charter-owner">Charmain Dlamini</span></li>
<li><span>Test Frontend and Supabase Integration</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Log and Fix Defects</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Database Testing</h3>
<p><strong>User Story</strong></p>
<p>As a database administrator, I want to test the database so that data is stored, retrieved, and managed accurately, securely, and efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Test Real-Time Features</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Test Data Validation</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Verify Security Policies</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test API Endpoints</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Document Test Results</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Debugging</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to debug the application so that errors are identified and resolved, ensuring the system functions correctly and efficiently.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Identify Bugs</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Fix Code Issues</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Debug Database Errors</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Debug API Integration</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Update Bug Log</span><span class="charter-owner">Zacharia Dipudi</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Final Testing</h3>
<p><strong>User Story</strong></p>
<p>As a software tester, I want to perform final testing so that the application is fully functional, meets all requirements, and is ready for deployment.</p>
<p>As a customer, I want to use a fully tested application so that I can book, track, and manage my laundry orders without problems.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Perform End-to-End Testing</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Verify All Features</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Verify Database Operations</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Test Performance</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Perform User Acceptance Testing (UAT)</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Confirm Deployment Readiness</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Prepare Final Test Report</span><span class="charter-owner">Wendy Bayise</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Sprint 10</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Project documentation</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to prepare the system documentation so that the system's architecture, functionality, and technical implementation are clearly documented for maintenance and future development.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Document system overview and project objectives</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Document the system architecture</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Document the database structure and API endpoints</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Combine the documents</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Review and finalize all project documentation</span><span class="charter-owner">Imaan Achmat</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: System deployment</h3>
<p><strong>User Story</strong></p>
<p>As a software developer, I want to deploy the system so that the application is available to users in a secure, stable, and production-ready environment.</p>
<p>As a customer, I want the application to be available online so that I can book and manage my laundry orders anytime and anywhere.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Set up the production database</span><span class="charter-owner">Wendy Bayise</span></li>
<li><span>Configure security settings and environment variables</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Configure the production/server environment</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Deploy the application to the server</span><span class="charter-owner">Sabelo Ceza</span></li>
<li><span>Verify that the deployed system is working correctly</span><span class="charter-owner">Charmaine Dlamini</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Review and Improvement</h3>
<p><strong>User Story</strong></p>
<p>As a resident, I want to provide feedback on the application so that future improvements address my needs and enhance my experience.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Gather feedback from users</span><span class="charter-owner">Imaan Achmat</span></li>
<li><span>Identify bugs and performance issues</span><span class="charter-owner">Charmaine Dlamini</span></li>
<li><span>Implement improvements and bug fixes</span><span class="charter-owner">Zacharia Dipudi</span></li>
<li><span>Update documentation based on the improvements</span><span class="charter-owner">Sabelo Ceza</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-doc-card">
  <div class="charter-doc-info">
    <span class="charter-doc-label">Trello Board</span>
    <p class="charter-doc-text">You can view the User Stories and Tasks on the Trello board.</p>
  </div>
  <a class="charter-doc-link" href="https://trello.com/b/D6tnqbrx/project-presentation-3" target="_blank" rel="noopener">
    <span>Laundry Pickup Pro Trello Board</span>
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/></svg>
  </a>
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
        <h2 class="reflection-title">User Stories and Tasks – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z"/></svg>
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
          <td>My team and I had to write user stories and tasks for all 10 sprints. Each day of a sprint had to have its own user story, which explained who needed what and why. Each user story also needed to have a short list of tasks assigned to every member of the team. We needed clear tasks because a big project is hard to finish if nobody knows who is doing what. We had to use those user stories and tasks to get the work done.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the user stories and tasks to organise my own work. I had to find the tasks with my name on them, understand what each one needed, and finish them in the right sprint and on the right day. I also had to make sure my work fitted with my teammates' tasks, because many days depended on everyone finishing their part.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>Before I started a task, I first read the user story for that day. This helped me understand what the work was for and who it was meant to help. Then I looked for the tasks with my name on them, because every task had a name next to it, I knew exactly what I was responsible for, and I did not have to guess or wait to be told. I could see how much work I had in each sprint and spread it out, instead of leaving everything to the last minute.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The user stories and tasks made it much easier for me to stay organised. I always knew what task I had to do and when it was due. It stopped me from forgetting tasks, and it made me responsible for my own work, because my name was beside each task.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


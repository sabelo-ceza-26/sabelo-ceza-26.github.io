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
        <h1 class="charter-title charter-title-lg">Sprint Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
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
<p class="charter-note"><strong>Focus:</strong> Problem Definition and Research</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB01</td>
<td>Day 1: Problem Definition</td>
<td>As a team member, I want to define the problem so that the service meets customer needs.</td>
<td><ul class="charter-cell-list"><li>Identify the problem</li><li>Define problem objectives</li><li>Define problem scope</li><li>Identify key problem areas</li><li>Identify target audience</li></ul></td>
<td><ul class="charter-cell-list"><li>The problem, objectives, scope, and key problem areas are documented.</li><li>The target audience is clearly identified.</li></ul></td>
</tr>
<tr>
<td>SB02</td>
<td>Day 2: Agile Team Charter</td>
<td>As a team member, I want to create an Agile team charter so that everyone understands the project and team responsibilities.</td>
<td><ul class="charter-cell-list"><li>Purpose and vision</li><li>Core values and behaviours</li><li>Definition of Done</li><li>Role assignment</li><li>Team commitments</li></ul></td>
<td><ul class="charter-cell-list"><li>The charter includes the project purpose, vision, values, and Definition of Done.</li><li>Team roles, responsibilities, and commitments are documented.</li></ul></td>
</tr>
<tr>
<td>SB03</td>
<td>Day 3: Communication Plan</td>
<td>As a team member, I want to create a communication plan so that the team knows how and when to communicate.</td>
<td><ul class="charter-cell-list"><li>Identify communication tools</li><li>Document communication plan</li><li>Define communication responsibilities</li><li>Establish communication schedule</li><li>Establish feedback process</li></ul></td>
<td><ul class="charter-cell-list"><li>Communication tools, responsibilities, and schedules are documented.</li><li>A process for sharing information and giving feedback is established.</li></ul></td>
</tr>
<tr>
<td>SB04</td>
<td>Day 4: Conduct User Research</td>
<td>As a team member, I want to conduct user research so that the service meets customer expectations.</td>
<td><ul class="charter-cell-list"><li>Prepare research questions</li><li>Create survey questionnaire</li><li>Distribute survey</li><li>Define user requirements</li><li>Compile research report</li></ul></td>
<td><ul class="charter-cell-list"><li>Survey questions are prepared and distributed to potential customers.</li><li>User requirements and research findings are documented.</li></ul></td>
</tr>
<tr>
<td>SB05</td>
<td>Day 5: Summary of Findings</td>
<td>As a team member, I want to analyse research findings so that we can identify customer needs.</td>
<td><ul class="charter-cell-list"><li>Identify user needs</li><li>Analyse survey responses</li><li>Review research results</li><li>Organise collected data</li><li>Summarise key findings</li></ul></td>
<td><ul class="charter-cell-list"><li>Survey responses are organised and analysed.</li><li>A summary of the main customer needs and findings is completed.</li></ul></td>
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
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Business Analysis and Requirements</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB06</td>
<td>Day 1: Competitor Analysis</td>
<td>As a business owner, I want to analyse competitors so that the service can compete effectively.</td>
<td><ul class="charter-cell-list"><li>Identify competitors</li><li>Compare competitors</li><li>Analyse strengths and weaknesses</li><li>Identify market gaps</li><li>Document findings</li></ul></td>
<td><ul class="charter-cell-list"><li>Competitors and their strengths and weaknesses are documented.</li><li>Market gaps and opportunities are identified.</li></ul></td>
</tr>
<tr>
<td>SB07</td>
<td>Day 2: Project Feasibility</td>
<td>As a business owner, I want to assess project costs and resources so that I can determine whether the service is practical.</td>
<td><ul class="charter-cell-list"><li>Identify required resources</li><li>Estimate project costs</li><li>Evaluate project viability</li><li>Document feasibility findings</li><li>Review feasibility results</li></ul></td>
<td><ul class="charter-cell-list"><li>Required resources and estimated project costs are documented.</li><li>Feasibility findings are reviewed to assess whether the project is practical.</li></ul></td>
</tr>
<tr>
<td>SB08</td>
<td>Day 3: Project Risk Analysis</td>
<td>As a business owner, I want to identify project risks so that I can plan how to reduce them.</td>
<td><ul class="charter-cell-list"><li>Identify market risks</li><li>Identify financial risks</li><li>Identify operational risks</li><li>Identify technical risks</li><li>Document risk mitigation plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Market, financial, operational, and technical risks are recorded.</li><li>A risk mitigation plan includes actions to reduce identified risks.</li></ul></td>
</tr>
<tr>
<td>SB09</td>
<td>Day 4: Marketing Strategy</td>
<td>As a business owner, I want to create a marketing strategy so that more people know about the service.</td>
<td><ul class="charter-cell-list"><li>Create marketing plan</li><li>Choose marketing channels</li><li>Set marketing budget</li><li>Plan promotional campaigns</li><li>Research marketing methods and channels</li></ul></td>
<td><ul class="charter-cell-list"><li>The marketing plan identifies suitable channels and promotional activities.</li><li>The marketing budget and planned campaigns are documented.</li></ul></td>
</tr>
<tr>
<td>SB10</td>
<td>Day 5: Value Proposition</td>
<td>As a business owner, I want to define the value proposition so that the service stands out from competitors.</td>
<td><ul class="charter-cell-list"><li>Define unique business value</li><li>Identify emotional benefits</li><li>Identify functional benefits</li><li>Identify financial and time-saving benefits</li><li>Document findings</li></ul></td>
<td><ul class="charter-cell-list"><li>The service's unique value and main customer benefits are documented.</li><li>The value proposition explains how the service benefits customers compared with alternatives.</li></ul></td>
</tr>
<tr>
<td>SB11</td>
<td>Day 6: Functional and Non-functional Requirements</td>
<td>As a business owner, I want to document system requirements so that developers understand what to build.</td>
<td><ul class="charter-cell-list"><li>Identify functional and non-functional requirements</li><li>Validate requirements</li><li>Prioritise requirements</li><li>Compile and review findings</li><li>Finalise requirements document</li></ul></td>
<td><ul class="charter-cell-list"><li>Functional and non-functional requirements are documented and validated.</li><li>Requirements are prioritised and included in the final document.</li></ul></td>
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
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Project Planning and Documentation</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB12</td>
<td>Day 1: Work Breakdown Structure</td>
<td>As a project manager, I want to create a WBS so that project work is divided into manageable tasks.</td>
<td><ul class="charter-cell-list"><li>Identify major deliverables</li><li>Identify milestones</li><li>Break deliverables into smaller tasks</li><li>Categorise tasks</li><li>Identify dependencies</li><li>Assign responsibilities</li><li>Set task durations</li><li>Review WBS</li><li>Finalise WBS</li></ul></td>
<td><ul class="charter-cell-list"><li>Deliverables are divided into tasks with milestones, dependencies, durations, and responsibilities.</li><li>The WBS is reviewed and finalised by the team.</li></ul></td>
</tr>
<tr>
<td>SB13</td>
<td>Day 2: Sprint Plans</td>
<td>As a Scrum Master, I want to create sprint plans so that the team understands its goals and tasks.</td>
<td><ul class="charter-cell-list"><li>Define sprint goals</li><li>Create sprint backlog</li><li>Prioritise sprint tasks</li><li>Assess team capacity</li><li>Review and finalise sprint plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Sprint goals, tasks, and priorities are documented.</li><li>Team capacity is considered and the sprint plan is reviewed.</li></ul></td>
</tr>
<tr>
<td>SB14</td>
<td>Day 3: User Stories</td>
<td>As a project manager, I want to create user stories so that the team understands the project requirements.</td>
<td><ul class="charter-cell-list"><li>Identify system users</li><li>Write user stories</li><li>Define acceptance criteria</li><li>Review user stories</li><li>Finalise user stories</li></ul></td>
<td><ul class="charter-cell-list"><li>User stories describe the needs of the identified system users.</li><li>Acceptance criteria are included and the stories are reviewed and finalised.</li></ul></td>
</tr>
<tr>
<td>SB15</td>
<td>Day 4: UML Diagrams</td>
<td>As a software developer, I want to create UML diagrams so that the system structure and behaviour are clear before development.</td>
<td><ul class="charter-cell-list"><li>Draw use case diagram</li><li>Draw activity diagram</li><li>Draw sequence diagram</li><li>Draw class diagram</li><li>Review and finalise diagrams</li></ul></td>
<td><ul class="charter-cell-list"><li>Use case, activity, sequence, and class diagrams are created.</li><li>The diagrams are reviewed and updated where needed.</li></ul></td>
</tr>
<tr>
<td>SB16</td>
<td>Day 5: Progress Report</td>
<td>As a business owner, I want to review a progress report so that I can monitor project progress.</td>
<td><ul class="charter-cell-list"><li>Record sprint achievements</li><li>Summarise completed tasks</li><li>Identify challenges</li><li>Document solutions</li><li>Update progress and finalise report</li></ul></td>
<td><ul class="charter-cell-list"><li>Completed tasks, achievements, and challenges are recorded.</li><li>Solutions and the current project progress are included in the final report.</li></ul></td>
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
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Business Presentation</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB17</td>
<td>Day 1: PowerPoint Presentation Slides</td>
<td>As a team member, I want to prepare a business presentation so that we can explain our idea to the lecturer.</td>
<td><ul class="charter-cell-list"><li>Gather required information</li><li>Create presentation slides</li><li>Explain key features</li><li>Review and finalise content</li><li>Finalise slides</li></ul></td>
<td><ul class="charter-cell-list"><li>The slides contain the required business information and key features.</li><li>The presentation is reviewed and finalised by the team.</li></ul></td>
</tr>
<tr>
<td>SB18</td>
<td>Day 2: Business Overview and Problem Statement</td>
<td>As a team member, I want to prepare a business overview and problem statement so that the project is clearly explained.</td>
<td><ul class="charter-cell-list"><li>Research business background</li><li>Define business overview</li><li>Identify problem statement</li><li>Identify target audience</li><li>Review and refine content</li></ul></td>
<td><ul class="charter-cell-list"><li>The business background, overview, problem, and target audience are documented.</li><li>The content is reviewed and refined for the presentation.</li></ul></td>
</tr>
<tr>
<td>SB19</td>
<td>Day 3: Presentation Delivery</td>
<td>As a team member, I want to deliver the presentation so that the lecturer understands the business and can provide feedback.</td>
<td><ul class="charter-cell-list"><li>Assign presenters</li><li>Schedule rehearsal</li><li>Practise presentation</li><li>Make final improvements</li><li>Present to lecturer and</li></ul></td>
<td><ul class="charter-cell-list"><li>Presenters are assigned and the presentation is rehearsed.</li><li>The presentation is delivered to the lecturer and feedback is collected.</li></ul></td>
</tr>
<tr>
<td>SB20</td>
<td>Day 4: Presentation Update</td>
<td>As a team member, I want to update the presentation using feedback so that the final version is improved.</td>
<td><ul class="charter-cell-list"><li>Review presentation content</li><li>Collect team feedback</li><li>Update slides</li><li>Review and finalise presentation</li><li>Submit presentation, , , , and</li></ul></td>
<td><ul class="charter-cell-list"><li>Feedback is reviewed and relevant changes are made to the slides.</li><li>The final presentation is reviewed and submitted.</li></ul></td>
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
        <h2 class="charter-title">Sprint 5</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Trello, Features, and UI/UX Design</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB21</td>
<td>Day 1: Trello Board Setup and Management</td>
<td>As a Scrum Master, I want to manage the Trello board so that the team can track its work.</td>
<td><ul class="charter-cell-list"><li>Organise tasks and subtasks</li><li>Group tasks into project stages</li><li>Add deadlines, priorities, and details</li><li>Track task progress and status</li><li>Review and improve the board</li></ul></td>
<td><ul class="charter-cell-list"><li>Tasks are grouped and include relevant details, priorities, and deadlines.</li><li>Task statuses are updated and the board is reviewed regularly.</li></ul></td>
</tr>
<tr>
<td>SB22</td>
<td>Day 2: Application Features</td>
<td>As a product owner, I want to define application features so that developers understand the required functionality.</td>
<td><ul class="charter-cell-list"><li>Brainstorm core features</li><li>Define feature requirements</li><li>Prioritise features</li><li>List optional features</li><li>Review and finalise feature list</li></ul></td>
<td><ul class="charter-cell-list"><li>Core and optional features are identified and documented.</li><li>Features are prioritised and the final list is reviewed.</li></ul></td>
</tr>
<tr>
<td>SB23</td>
<td>Day 3: Low-fidelity Wireframes</td>
<td>As a team member, I want to create low-fidelity wireframes so that the screen layouts are clear before development.</td>
<td><ul class="charter-cell-list"><li>Identify required screens</li><li>Sketch wireframes</li><li>Define screen layouts</li><li>Review wireframes</li><li>Update wireframes using feedback</li></ul></td>
<td><ul class="charter-cell-list"><li>Wireframes show the planned screens and their basic layouts.</li><li>Team feedback is considered and the wireframes are updated.</li></ul></td>
</tr>
<tr>
<td>SB24</td>
<td>Day 4: High-fidelity UI/UX Design</td>
<td>As a UI/UX designer, I want to create detailed screen designs so that the application is attractive and easy to use.</td>
<td><ul class="charter-cell-list"><li>Select colours, fonts, and icons</li><li>Design detailed screens</li><li>Create a consistent design style</li><li>Review UI designs</li><li>Improve user experience</li></ul></td>
<td><ul class="charter-cell-list"><li>The screens use a consistent design style, including colours, fonts, and icons.</li><li>Designs are reviewed and improved to support easy navigation and use.</li></ul></td>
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
        <h2 class="charter-title">Sprint 6</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Prototype Development and Testing</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB25</td>
<td>Day 1: Interactive Figma Prototype</td>
<td>As a team member and customer, I want to try an interactive prototype so that I can understand and review how the application works.</td>
<td><ul class="charter-cell-list"><li>Create clickable prototype</li><li>Add screen interactions</li><li>Test prototype flow</li><li>Collect feedback</li><li>Improve prototype</li></ul></td>
<td><ul class="charter-cell-list"><li>The prototype links the planned screens and demonstrates the main user flow.</li><li>Feedback is collected and used to improve the prototype.</li></ul></td>
</tr>
<tr>
<td>SB26</td>
<td>Day 2: Prototype Testing</td>
<td>As a team member, I want to test the prototype so that usability problems can be identified before development.</td>
<td><ul class="charter-cell-list"><li>Test screen navigation</li><li>Test interactive elements</li><li>Identify usability issues</li><li>Collect team feedback</li><li>Record testing results</li></ul></td>
<td><ul class="charter-cell-list"><li>Screen navigation and interactive elements are tested.</li><li>Usability issues, feedback, and test results are recorded.</li></ul></td>
</tr>
<tr>
<td>SB27</td>
<td>Day 3: Prototype Demonstration</td>
<td>As a team member, I want to demonstrate the prototype so that users can review the design and provide feedback.</td>
<td><ul class="charter-cell-list"><li>Prepare prototype walkthrough</li><li>Demonstrate application features</li><li>Explain user flow</li><li>Gather lecturer feedback</li><li>Record improvement suggestions</li></ul></td>
<td><ul class="charter-cell-list"><li>The prototype walkthrough demonstrates the main features and user flow.</li><li>Lecturer feedback and suggested improvements are documented.</li></ul></td>
</tr>
<tr>
<td>SB28</td>
<td>Day 4: Prototype Improvements</td>
<td>As a team member and customer, I want an improved and easy-to-use prototype so that tasks can be completed without confusion.</td>
<td><ul class="charter-cell-list"><li>Apply lecturer feedback</li><li>Improve screen navigation</li><li>Fix prototype issues</li><li>Improve user experience</li><li>Finalise prototype</li></ul></td>
<td><ul class="charter-cell-list"><li>Agreed feedback is applied and identified prototype issues are addressed.</li><li>The updated prototype is reviewed and finalised.</li></ul></td>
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
        <h2 class="charter-title">Sprint 7</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Database, Authentication, and Security Planning</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB29</td>
<td>Day 1: Database Planning</td>
<td>As a database administrator and customer, I want a well-planned database so that customer details and laundry orders are stored securely and accurately.</td>
<td><ul class="charter-cell-list"><li>List database tables and attributes</li><li>Identify entities and relationships</li><li>Create ERD and tables</li><li>Define primary and foreign keys</li><li>Document database requirements</li></ul></td>
<td><ul class="charter-cell-list"><li>Database tables, attributes, entities, relationships, and keys are documented.</li><li>The database plan considers accurate storage and protection of customer and order information.</li></ul></td>
</tr>
<tr>
<td>SB30</td>
<td>Day 2: Authentication Planning</td>
<td>As a customer, I want to log in securely so that my personal information and orders are protected.</td>
<td><ul class="charter-cell-list"><li>Identify authentication requirements</li><li>Define password and account security rules</li><li>Define user roles and access levels</li><li>Research authentication methods</li><li>Review and finalise plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Authentication requirements, password rules, and user roles are documented.</li><li>An authentication method and access rules are reviewed and selected for implementation.</li></ul></td>
</tr>
<tr>
<td>SB31</td>
<td>Day 3: Security Planning</td>
<td>As a system analyst, I want to plan security measures so that user data and system resources are protected.</td>
<td><ul class="charter-cell-list"><li>Define security requirements</li><li>Plan account and personal data security</li><li>Plan backup and recovery</li><li>Plan secure payment handling</li><li>Review and finalise security plan</li></ul></td>
<td><ul class="charter-cell-list"><li>Security measures for accounts, personal data, payments, and system access are documented.</li><li>Backup and recovery plans are included in the reviewed security plan.</li></ul></td>
</tr>
<tr>
<td>SB32</td>
<td>Day 4: Database Review and Finalisation</td>
<td>As a database administrator, I want to review the database design so that it is ready for implementation.</td>
<td><ul class="charter-cell-list"><li>Review database schema</li><li>Review ERD and tables</li><li>Verify relationships and constraints</li><li>Apply team feedback</li><li>Finalise database design</li></ul></td>
<td><ul class="charter-cell-list"><li>Tables, relationships, keys, and constraints are checked for accuracy.</li><li>Team feedback is considered and the final database design is documented.</li></ul></td>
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
        <h2 class="charter-title">Sprint 8</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Project Setup and Application Development</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB33</td>
<td>Day 1: Project and GitHub Setup</td>
<td>As a team member, I want to set up the project and GitHub repository so that the team can collaborate and manage code changes.</td>
<td><ul class="charter-cell-list"><li>Create project and GitHub repository</li><li>Set up Supabase backend integration</li><li>Set up project structure and navigation</li><li>Prepare project documentation</li><li>Configure the application and install dependencies</li></ul></td>
<td><ul class="charter-cell-list"><li>The project workspace, GitHub repository, and required dependencies are set up.</li><li>Supabase integration and project structure are configured and documented.</li></ul></td>
</tr>
<tr>
<td>SB34</td>
<td>Day 2: Screen Design</td>
<td>As a software developer, I want to design the main application screens so that users can interact with the system easily.</td>
<td><ul class="charter-cell-list"><li>Registration and login screens</li><li>Landing screen</li><li>User home screen</li><li>Pickup and delivery address screen</li><li>Profile screen</li></ul></td>
<td><ul class="charter-cell-list"><li>The registration, login, landing, home, address, and profile screens are created.</li><li>The screens follow the planned design and support clear navigation.</li></ul></td>
</tr>
<tr>
<td>SB35</td>
<td>Day 3: Screen Design</td>
<td>As a customer, I want to navigate the application and manage my bookings so that I can use the laundry service easily.</td>
<td><ul class="charter-cell-list"><li>Forgot password and reset screen</li><li>Booking screen and functionality</li><li>Order details and confirmation screen</li><li>Order history screen</li><li>Edit profile screen</li></ul></td>
<td><ul class="charter-cell-list"><li>The planned password recovery, booking, order, history, and profile editing screens are created.</li><li>The relevant screens support their planned functions and navigation.</li></ul></td>
</tr>
<tr>
<td>SB36</td>
<td>Day 4: Tracking, Payments, and Driver Dashboard</td>
<td>As a driver and customer, I want to manage deliveries, track orders, and make secure payments so that orders can be handled efficiently.</td>
<td><ul class="charter-cell-list"><li>Payment screen and functionality</li><li>Live order tracking screen and functionality</li><li>Notifications screen and functionality</li><li>Help and support screen and functionality</li><li>Driver dashboard</li></ul></td>
<td><ul class="charter-cell-list"><li>Payment, tracking, notification, help, and driver dashboard screens are created according to requirements.</li><li>The relevant features are tested for correct behaviour and secure handling of information.</li></ul></td>
</tr>
<tr>
<td>SB37</td>
<td>Day 5: Administrator Screens</td>
<td>As an administrator, I want organised management screens so that I can manage customers, drivers, orders, and routes.</td>
<td><ul class="charter-cell-list"><li>Admin dashboard</li><li>Customer management screen and functionality</li><li>Driver management screen and functionality</li><li>Order management screen and functionality</li><li>Navigation and route screen and functionality</li></ul></td>
<td><ul class="charter-cell-list"><li>The planned administrator, customer, driver, order, and route screens are created.</li><li>The screens support the intended management functions and navigation.</li></ul></td>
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
        <h2 class="charter-title">Sprint 9</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Testing and Debugging</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB38</td>
<td>Day 1: Unit Testing</td>
<td>As a software tester, I want to test individual components so that defects can be identified early.</td>
<td><ul class="charter-cell-list"><li>Test payments</li><li>Test user authentication</li><li>Test database operations</li><li>Record test results</li><li>Identify and fix bugs</li><li>Test navigation between screens</li><li>Perform user acceptance testing</li><li>Test across multiple devices</li></ul></td>
<td><ul class="charter-cell-list"><li>Individual components, authentication, database operations, payments, and navigation are tested.</li><li>Test results and defects are recorded, and identified bugs are addressed.</li></ul></td>
</tr>
<tr>
<td>SB39</td>
<td>Day 2: System Testing</td>
<td>As a tester, I want to test the application features together so that problems can be found before release.</td>
<td><ul class="charter-cell-list"><li>Prepare test environment</li><li>Create system and integration test cases</li><li>Test authentication and authorisation</li><li>Test frontend and Supabase integration</li><li>Log and fix defects</li></ul></td>
<td><ul class="charter-cell-list"><li>The test environment and system and integration test cases are prepared.</li><li>Authentication, authorisation, and frontend-to-Supabase integration are tested, and defects are recorded.</li></ul></td>
</tr>
<tr>
<td>SB40</td>
<td>Day 3: Database Testing</td>
<td>As a database administrator, I want to test the database so that information is stored, retrieved, and managed correctly.</td>
<td><ul class="charter-cell-list"><li>Test real-time features</li><li>Test data validation</li><li>Verify security policies</li><li>Test API endpoints</li><li>Document test results</li></ul></td>
<td><ul class="charter-cell-list"><li>Data validation, real-time features, security policies, and API endpoints are tested.</li><li>Database test results and identified issues are documented.</li></ul></td>
</tr>
<tr>
<td>SB41</td>
<td>Day 4: Debugging</td>
<td>As a software developer, I want to identify and fix application errors so that the system works correctly.</td>
<td><ul class="charter-cell-list"><li>Identify bugs</li><li>Fix code issues</li><li>Debug database errors</li><li>Debug API integration</li><li>Update bug log</li></ul></td>
<td><ul class="charter-cell-list"><li>Code, database, and API errors are investigated and fixed where possible.</li><li>The bug log is updated with identified issues and their status.</li></ul></td>
</tr>
<tr>
<td>SB42</td>
<td>Day 5: Final Testing</td>
<td>As a software tester and customer, I want the application to be tested so that I can book, track, and manage laundry orders reliably.</td>
<td><ul class="charter-cell-list"><li>Perform end-to-end testing</li><li>Verify all features</li><li>Verify database operations</li><li>Test performance</li><li>Perform user acceptance testing</li><li>Confirm deployment readiness</li><li>Prepare final test report</li></ul></td>
<td><ul class="charter-cell-list"><li>End-to-end tests, feature checks, database tests, performance tests, and user acceptance tests are completed.</li><li>Test results are documented and deployment readiness is reviewed.</li></ul></td>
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
        <h2 class="charter-title">Sprint 10</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Documentation, Deployment, and Improvement</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>ID</th>
<th>Day / Activity</th>
<th>User Story</th>
<th>Tasks</th>
<th>Acceptance Criteria</th>
</tr>
</thead>
<tbody>
<tr>
<td>SB43</td>
<td>Day 1: Project Documentation</td>
<td>As a software developer, I want to prepare system documentation so that the system can be understood and maintained in the future.</td>
<td><ul class="charter-cell-list"><li>Document system overview and objectives</li><li>Document system architecture</li><li>Document database structure and API endpoints</li><li>Combine the documents</li><li>Review and finalise documentation</li></ul></td>
<td><ul class="charter-cell-list"><li>The system overview, objectives, architecture, database structure, and API endpoints are documented.</li><li>All documentation is combined, reviewed, and finalised.</li></ul></td>
</tr>
<tr>
<td>SB44</td>
<td>Day 2: System Deployment</td>
<td>As a software developer and customer, I want the application to be deployed securely so that users can access the laundry service online.</td>
<td><ul class="charter-cell-list"><li>Set up production database</li><li>Configure security settings and environment variables</li><li>Configure production/server environment</li><li>Deploy application to the server</li><li>Verify the deployed system</li></ul></td>
<td><ul class="charter-cell-list"><li>The production database, security settings, and server environment are configured.</li><li>The application is deployed and checked to confirm that it works correctly.</li></ul></td>
</tr>
<tr>
<td>SB45</td>
<td>Day 3: Review and Improvement</td>
<td>As a customer, I want to provide feedback so that future improvements can address my needs.</td>
<td><ul class="charter-cell-list"><li>Gather user feedback</li><li>Identify bugs and performance issues</li><li>Implement improvements and bug fixes</li><li>Update documentation</li></ul></td>
<td><ul class="charter-cell-list"><li>User feedback and identified bugs or performance issues are documented.</li><li>Agreed improvements are implemented where possible, and the documentation is updated.</li></ul></td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-doc-card">
  <div class="charter-doc-info">
    <span class="charter-doc-label">Trello Board</span>
    <p class="charter-doc-text">You can view the Sprint Backlog on the Trello board.</p>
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
        <h2 class="reflection-title">Sprint Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z"/></svg>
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
          <td>For the Laundry Pickup Pro project, my team and I used a sprint backlog. It breaks the product backlog into smaller pieces of work that can be finished in short sprints. Each item had a day, a user story, and a list of tasks. We need a sprint backlog because the product backlog on its own is too big to work from day to day. The sprint backlog shows what we must finish in each sprint, and on which day, so the work feels manageable and nobody is unsure about what comes next.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the sprint backlog to plan and organise my work. I had to read each item carefully, understand the tasks allocated to me, and check the acceptance criteria so I knew exactly what was required from me. I also had to follow the order of the sprints and keep up with the daily schedule.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I used the sprint backlog as my daily plan. This meant I only had to focus on one thing at a time instead of worrying about the whole project. Before working on a sprint, I read the user story to fully understand it. Then I went through the task list to check what was allocated to me and used it as a checklist. The acceptance criteria told me exactly what had to be true before I could say my work was done. When I finished a task, I checked it against these criteria to make sure I had not missed anything.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The sprint backlog made it much easier for me to stay organised. I always knew what to work on each day, and I knew what a finished task looked like. It stopped me from forgetting tasks and from doing work in the wrong order. It also made the big project feel smaller, because I only had to think about one sprint at a time. It helped the team too, because everyone was working from the same plan. I learned that breaking a big project into small parts saves time and reduces stress.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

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

.bug-state {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
}

.bug-state-qa {
  background: rgba(66, 185, 131, 0.1);
  border: 1px solid rgba(66, 185, 131, 0.25);
  color: #0f766e;
}

.bug-state-dev {
  background: rgba(245, 158, 11, 0.1);
  border: 1px solid rgba(245, 158, 11, 0.3);
  color: #b45309;
}

.bug-state-new {
  background: rgba(148, 163, 184, 0.12);
  border: 1px solid rgba(148, 163, 184, 0.3);
  color: #475569;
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
        <span class="charter-subtitle">ATKV</span>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Walkthrough</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr><th>Question</th><th>Answer</th></tr>
</thead>
<tbody>
<tr><td>What do we need to do to advance this piece of work?</td><td>Work through the prioritised ATKV product backlog, keep the Kanban board updated, attend the daily stand-up, and test every feature in both English and Afrikaans before it is added to the application.</td></tr>
<tr><td>Is anyone working on anything that is not on the board?</td><td>No. Development, testing, analysis and documentation work are all tracked on the board.</td></tr>
<tr><td>What do we need to finish as a team?</td><td>Complete the 33 backlog items and hand over a tested, bilingual application that is connected to the ATKV systems.</td></tr>
<tr><td>Are there any bottlenecks or blockers to the flow of work?</td><td>Delays in stakeholder feedback, access to ATKV systems, asynchronous iMIS responses, bilingual content sign-off, large recording uploads, and enough testing time for the booking and adjudication flows.</td></tr>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 1 – Onboarding</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 14 – 20 September 2026</p>
<h3>Thursday, 17 September 2026</h3>
<p class="charter-note">Induction and First Day</p>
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
<td>I attended the Full Stack induction, met my mentor and the ATKV team, received my laptop and account details, and was introduced to the project.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to read the project briefing and learn how the ATKV app fits into the wider ATKV systems.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>My repository access was still being approved, so I could not open the code yet and used the day to take notes instead.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 18 September 2026</h3>
<p class="charter-note">Project Briefing and Team Roles</p>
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
<td>I went through the project briefing with Scott, met Kate, Andile and Dephne, learned who does what, and reviewed the main modules of the app: resorts, accommodation, bookings, projects, adjudication and daily games.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to set up my development environment so that I could run the app myself.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The briefing covered many ATKV business rules at once, so I kept notes and booked time with Dephne to confirm the parts I did not fully understand.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 2 – Setup and Cloning</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 21 – 27 September 2026</p>
<h3>Monday, 21 September 2026</h3>
<p class="charter-note">Development Environment Setup</p>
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
<td>I installed the required tools, cloned the repository, restored the project and ran the application locally for the first time.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to connect my environment to the test data and read the coding standards and branching rules.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The local build failed because a configuration file was missing from the repository, so I had to get the values from Kate before the app would start.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 22 September 2026</h3>
<p class="charter-note">ATKV Systems and iMIS Overview</p>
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
<td>I learned how the app connects to iMIS for member details, invoices and payments, reviewed the integration points, and tested a member lookup in the test environment.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to learn the Kanban board and the team way of working before picking up work.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The test iMIS environment was slow and timed out a few times, which made the member lookups unreliable while I was learning.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 23 September 2026</h3>
<p class="charter-note">Agile Ways of Working and the Kanban Board</p>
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
<td>I went through the Kanban board with Scott, learned how a card moves from the backlog to done, joined my first daily stand-up, and picked up my first small task.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start on the defects the testers had logged for the existing screens.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Some older cards on the board were not labelled clearly, so Scott and I tidied them up before I could choose work with confidence.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 25 September 2026</h3>
<p class="charter-note">Bilingual Publishing Validation Bug</p>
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
<td>I fixed the defect that allowed an article to be published with only one language completed by adding the missing validation to both save paths, and I confirmed the fix with Andile.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the province filter defect next.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The content screen used two different save routes, so the validation had to be added in both before the defect could be closed.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 3 – Bug Fixes</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 28 September – 4 October 2026</p>
<h3>Monday, 28 September 2026</h3>
<p class="charter-note">Province Content Filter Bug</p>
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
<td>I closed the first defect of the week: national content disappeared from the member view whenever a province was selected. I corrected the filter so national items are always included and tested it with a member who has no province set.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to take the resort facility image upload defect so the admin portal could publish resort content without workarounds.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The province values stored in the database did not match the labels on the screen, so I had to map the old values before the filter behaved correctly.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 29 September 2026</h3>
<p class="charter-note">Resort Facility Image Upload Bug</p>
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
<td>I fixed the upload defect that rejected large facility images and saved phone photos sideways by adding a size check and correcting the image orientation, and I tested uploads from a phone.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the accommodation price and capacity display so resort pages showed accurate pricing.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The sideways image only appeared with photos taken on a phone, so I needed sample files from Andile before I could reproduce it.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 30 September 2026</h3>
<p class="charter-note">Accommodation Price and Capacity Display Bug</p>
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
<td>I fixed the price and capacity display: the price now shows a per-night label and the guest capacity is hidden when the value is zero, with the wording corrected in both languages.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to fix the navigation defect on the booking search screen.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The price format in the app differed from the format used by iMIS, so I confirmed the correct ATKV format with Dephne before changing it.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 1 October 2026</h3>
<p class="charter-note">Booking Search Navigation Bug</p>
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
<td>I fixed the navigation defect that sent members back to the home page when they left the accommodation search by restoring the return path and the filter state, and I tested it with a member who had no previous bookings.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to close the week with the accommodation availability defect.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The navigation history was being rebuilt on every render, so I had to move the state handling before the fix held.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 2 October 2026</h3>
<p class="charter-note">Accommodation Availability Bug</p>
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
<td>I closed the week by fixing the availability check that showed a stay as available when it overlapped an existing booking, comparing the full date range and confirming the overlap cases with Andile.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to start the next week by implementing the bilingual content and resort management features from the product backlog.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The availability check only compared the check-in date, so I had to change the query and re-test every date combination.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 4 – Content, Resorts and Booking</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 5 – 11 October 2026</p>
<h3>Monday, 5 October 2026</h3>
<p class="charter-note">Bilingual Content Management</p>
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
<td>I added English and Afrikaans fields for each content type, a language switch for administrators, saving both languages, a check that both languages are completed before publishing, and display in the member's selected language.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add province-based content so that members only see information relevant to their area.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Facilities, entertainment and accommodation each needed their own bilingual fields, so I built one shared content form so the rule is applied in the same place everywhere.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 6 October 2026</h3>
<p class="charter-note">Province-Based Content</p>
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
<td>I added a province selection, allowed content to target one or more provinces, set national as the default, saved the selection with the content, displayed content to members in the selected provinces, and added content tags.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build resort facilities and entertainment.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Existing content had no province values, so I wrote a migration that marked all of it as national before the filter was switched on.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 7 October 2026</h3>
<p class="charter-note">Resort Facilities and Entertainment</p>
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
<td>I added and edited resort facilities, added entertainment activities and nearby attractions, added English and Afrikaans descriptions, added picture uploads, allowed administrators to upload and replace PDF programmes, and displayed the section on the resort page.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build accommodation management for each resort.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>A resort keeps one PDF programme, so a replacement had to keep the old file available until the new upload had finished.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 8 October 2026</h3>
<p class="charter-note">Resort Accommodation Management</p>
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
<td>I added accommodation types, names and descriptions in both languages, guest capacity and starting price, picture upload and ordering, a featured type per resort, amenities for each type, and display in the app.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the accommodation search with sorting, details and availability.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Only one accommodation type may be featured per resort, so I added a rule that clears the previous featured type when a new one is set.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 9 October 2026</h3>
<p class="charter-note">Accommodation Search, Sorting and Availability</p>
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
<td>I added sorting by price, guests and availability, kept all types visible while sorting, reset the default sorting when the resort or dates changed, displayed the name, pictures, starting price and capacity, allowed pictures to be browsed without leaving the results, checked availability for the selected dates, marked partly booked types as booked, and updated availability when the dates changed.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue with the project-season screens next week.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Checking every date in the range for every accommodation type slowed the search down, so I cached the resort's booking calendar for the duration of a search.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 5 – Project Seasons and Daily Games</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 12 – 18 October 2026</p>
<h3>Monday, 12 October 2026</h3>
<p class="charter-note">Set Season Requirements</p>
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
<td>I added entry categories, the entry fee, submission requirements, length and file size limits, the closing date, pre-upload limit messages, file size validation and closing-date reminders.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add the close-season option and the entry locking that follows it.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Reminder scheduling needed an existing notification service, so I confirmed with Scott which ATKV channel should send the reminders.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 13 October 2026</h3>
<p class="charter-note">Close a Project Season</p>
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
<td>I added the close-season option, blocked new entries and changes after closure, kept unfinished entries visible to members, excluded them from judging, and prevented reopening.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the screen that allocates closed-season entries to adjudicators.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Unfinished entries had to remain visible but could not be judged, so I added a separate filter and checked it with Andile.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 14 October 2026</h3>
<p class="charter-note">Allocate Entries to Adjudicators</p>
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
<td>I displayed closed-season entries, added assignment and reassignment, removed access when an entry was reassigned, showed unassigned entries, and blocked reassignment after an outcome was recorded.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the project entries and judging progress view.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Removing an adjudicator's access did not take effect until their session refreshed, so I added a cache refresh and tested it with Andile.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 15 October 2026</h3>
<p class="charter-note">View Project Entries and Progress</p>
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
<td>I displayed the total entries, grouped them by category, showed judged and pending entries, separated unfinished entries, displayed auto-scored answers and scores, and ranked entrants where applicable.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to close the week with the daily game offer content.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>The ranking rule for tied scores was not defined, so Scott and Dephne confirmed the tie behaviour before I finalised the view.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 16 October 2026</h3>
<p class="charter-note">Manage Daily Game Offers</p>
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
<td>I added the game description and picture upload, saved and displayed the information, allowed updates without a release, and hid the offer block when no content had been added.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to continue with the playing-streak setting next week.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Game pictures arrived in different aspect ratios, so I added a crop preview before upload.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Week 6 – Daily Games and Adjudication</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Week of 19 – 25 October 2026</p>
<h3>Monday, 19 October 2026</h3>
<p class="charter-note">Set the Required Playing Streak</p>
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
<td>I added the streak-length setting, saved and applied it when measuring member streaks, validated that it is a positive whole number, and kept existing play records unchanged.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the removal of submitted entry material after judging.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Changing the setting could not be allowed to rewrite history, so I kept the stored play records immutable and applied the new value only to future measurements.</td>
</tr>
</tbody>
</table>
</div>
<h3>Tuesday, 20 October 2026</h3>
<p class="charter-note">Remove Submitted Entry Material</p>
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
<td>I added material removal for a whole season or a single entry, a confirmation step, a block while entries still need judging, retention of entry details and certificates, member notification, and permanent deletion.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to add season cancellation and payment refunds.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Deleting large recordings took a long time and timed out the request, so I moved the deletion to a background job and confirmed completion afterwards.</td>
</tr>
</tbody>
</table>
</div>
<h3>Wednesday, 21 October 2026</h3>
<p class="charter-note">Cancel a Project Season and Refund Payments</p>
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
<td>I added season cancellation with confirmation, requested invoice reversals through iMIS, refunded paid fees, blocked judging of cancelled entries, notified members, displayed refund information, and blocked cancellation after an outcome.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to restrict adjudicators to their assigned entries.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>iMIS processed invoice reversals asynchronously, so I added status polling and showed the member that the refund was in progress.</td>
</tr>
</tbody>
</table>
</div>
<h3>Thursday, 22 October 2026</h3>
<p class="charter-note">Control Adjudicator Access</p>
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
<td>I restricted adjudicators to their assigned entries, blocked direct access to other entries, added an empty-state message, limited them to the adjudication section, and removed access when entries were reassigned.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to build the adjudicator entry view with recordings and documents.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Deep links could bypass the menu, so I added route guards and repeated the assignment check on the server.</td>
</tr>
</tbody>
</table>
</div>
<h3>Friday, 23 October 2026</h3>
<p class="charter-note">View and Open Submitted Entries</p>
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
<td>I displayed entry details and category, opened recordings in the portal, added document and artwork viewing, showed auto-scored answers, the entrant's name, the latest submission and the category eligibility confirmation.</td>
</tr>
<tr>
<td>What am I planning to complete between now and the next stand-up?</td>
<td>I planned to support regression testing and hand over the completed project-season and adjudication features to the ATKV team.</td>
</tr>
<tr>
<td>What are my impediments (risks or problems)?</td>
<td>Large video files buffered slowly in the browser, so I added a streaming viewer and a loading indicator.</td>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Bugs I Worked On</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p class="charter-note">Bugs I worked on during my industry placement at Full Stack, across the admin portal, member app and UAT environments.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr><th>ID</th><th>Issue / Bug Title</th><th>State</th></tr>
</thead>
<tbody>
<tr><td>102336</td><td>Download Resort Rates – Raw XML is offered instead of a formatted file</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>105945</td><td>Android app (UAT): Browser address bar showing the UAT website address</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106814</td><td>Admin portal: The member's view and EN/AF buttons scroll under the page</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106765</td><td>Admin portal: The left menu scrolls with the page on Resort Admin</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>103210</td><td>UAT &amp; Toep iOS apps and UAT &amp; STG websites: You can scroll the dimmed background</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>106274</td><td>Sign-in password field shows a second eye icon in Edge after typing</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>103258</td><td>English text appears on the Oorde (Resorts) pages and resort facilities</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>105276</td><td>App: Wallet transaction-details popup does not lock the background</td><td><span class="bug-state bug-state-qa">Ready for QA</span></td></tr>
<tr><td>107259</td><td>Member app: The resorts page says "Seven destinations across South..."</td><td><span class="bug-state bug-state-dev">Ready for Development</span></td></tr>
<tr><td>107373</td><td>Profile &gt; Edit: The phone field "+27" box and number box are not aligned</td><td><span class="bug-state bug-state-dev">Ready for Development</span></td></tr>
<tr><td>107374</td><td>Resorts &gt; Rates: Download rates fails with "Couldn't download the rat..."</td><td><span class="bug-state bug-state-new">New</span></td></tr>
</tbody>
</table>
</div>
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
        <span class="reflection-subtitle">ATKV</span>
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
          <td>Throughout the ATKV project, I had to keep track of my daily work, tasks completed, blockers, and contributions to the team. The logbook was used to record this consistently.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to update my logbook daily with accurate information about what I worked on, what I learned, any challenges I faced, and how I worked with the team.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>At the end of each working day, I reviewed what I had done and recorded it in the logbook. I noted the tasks I completed, any blockers I encountered, the steps I took to resolve them, and what I planned to do the next day.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Keeping the logbook helped me stay accountable and organised. It allowed me to track my progress over time, reflect on what I was learning, and have accurate records to refer to during stand-ups and reviews. It also helped me see how much I was growing throughout the project.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

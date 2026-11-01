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
        <h1 class="charter-title charter-title-lg">Team Agile Charter</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Team Purpose &amp; Vision</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p><strong>Why do we exist as a team?</strong></p>
<p>We exist to design and develop a solution that addresses the lack of convenient laundry access for residents in Maitland, Observatory, and Woodstock.</p>
<p><strong>Team mission</strong></p>
<p>To create a reliable and affordable laundry pick-up and drop-off service that saves time, reduces effort, and improves the daily lives of residents.</p>
<p>We are solving the problem of inconvenient and inaccessible laundry services for working adults with busy schedules, elderly residents who struggle with physical tasks, and people living in apartments without laundry facilities.</p>
<p><strong>Success definition</strong></p>
<p>We will be successful when our final product is:</p>
<ul>
<li>Fully developed and functional.</li>
<li>The solution clearly addresses the problem people are facing.</li>
<li>The system is usable, practical and meets user needs.</li>
</ul>
<p><strong>Product / Service</strong></p>
<p>We are responsible for delivering a laundry pick-up and drop-off service that includes:</p>
<ul>
<li>Booking system</li>
<li>Laundry collection and delivery process</li>
<li>Integration with laundromat owners</li>
<li>Affordable prices</li>
<li>Convenient scheduling</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Team Members &amp; Roles</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Name</th>
<th>Role</th>
<th>Key Responsibilities</th>
</tr>
</thead>
<tbody>
<tr>
<td>Imaan Achmat</td>
<td>Product Owner</td>
<td>The Product Owner comes up with the main idea, keeps the backlog organised and decides what should be done first. Their main focus is making sure that the team builds something useful that people actually need.</td>
</tr>
<tr>
<td>Sabelo Ceza</td>
<td>Agile Lead</td>
<td>The main responsibility is to keep the team organized and make sure that everyone knows what to work on. An Agile leader also leads meetings in a clear way so no one feels confused, helps solve problems when the team encounters one, and makes sure everyone stays on track and works well together.</td>
</tr>
<tr>
<td>Zacharia Dipudi</td>
<td>UI/UX Designer</td>
<td>The UI/UX Designer makes sure the app is simple and easy to use. The designer plans how users will move through the app and design screens that make sense before coding starts. The main goal is to make the navigation of the app smooth so that users do not get confused or stuck.</td>
</tr>
<tr>
<td>Charmaine Dlamini</td>
<td>Developer / Analyst / Tester</td>
<td>The main responsibility is to build the system and make sure the code works perfectly. They also help decide how things should work in a simple and proper way, tests the features of the system to make sure everything runs smoothly, and fixes any bugs when something breaks.</td>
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
        <h2 class="charter-title">Ways of Working</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p><strong>How we work together day to day</strong></p>
<h3>3.1 Agile Framework</h3>
<ul>
<li>Our team follows the Agile methodology. We use a product backlog to list and prioritise tasks, and a logbook to track task progress, updates, and team contributions.</li>
</ul>
<h3>3.2 Ceremonies</h3>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Ceremony</th>
<th>Frequency</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td>Daily Stand-up</td>
<td>Every working day</td>
<td>Team members share what they completed, what they are working on, and any challenges or obstacles they are facing.</td>
</tr>
<tr>
<td>Planning</td>
<td>Once a week</td>
<td>Plan upcoming tasks, assign responsibilities, and set priorities for the week</td>
</tr>
<tr>
<td>Review / Demo</td>
<td>End of each milestone or sprint</td>
<td>Show completed tasks, features and gather feedback from the team members</td>
</tr>
<tr>
<td>Retrospective</td>
<td>After each milestone or sprint</td>
<td>Reflect on what went well, challenges faced, and how the team can improve.</td>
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
        <h2 class="charter-title">Working Agreements</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p><strong>Rules we agree to follow as a team</strong></p>
<ul>
<li>We show up prepared and on time.</li>
<li>We respect timeboxes and deadlines.</li>
<li>We give constructive feedback respectfully.</li>
<li>We raise challenges early to avoid delays.</li>
<li>We commit to continuous improvement.</li>
<li>We communicate regularly through group chat or meetings.</li>
<li>We complete assigned tasks before deadlines.</li>
<li>We support each other when challenges arise.</li>
<li>We keep the project files and documentation updated.</li>
<li>We check our work after completing tasks to make sure everything aligns.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Communication</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
<p><strong>How and when we communicate</strong></p>
<p><strong>Primary channels</strong></p>
<p><em>Microsoft Teams</em> - which is used for regular meetings, quick updates, daily standups and when the agenda of the meeting requires screen sharing.</p>
<p><em>WhatsApp</em> – which is to be used for urgent messages and frequent communication with one another.</p>
<p><em>Email</em> – which can be used for formal communication, reports, and document sharing.</p>
<p><strong>Response-time expectations</strong></p>
<p>During core hours (08:00 – 17:00, Monday - Friday), messages should be responded to within 1–2 hours.</p>
<p><strong>Urgent messages</strong> (those marked with an urgent label or sent via WhatsApp) must have responses given within 30 minutes after the message was sent.</p>
<p>Non-urgent communication may have responses supplied within 12 hours after receipt.</p>
<p><strong>Remote / hybrid norms</strong></p>
<ul>
<li>Team members should be available online during core hours.</li>
<li>Cameras on during important meetings but optional for casual check-ins.</li>
<li>Clear status updates (e.g., available, busy, offline) must be maintained on Teams.</li>
<li>If not available, let the team know ahead of time</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Decision-Making</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
<p><strong>How decisions are made</strong></p>
<ul>
<li>Consensus</li>
<li>Team vote</li>
</ul>
<p>The team will aim for consensus where possible. If an agreement cannot be reached, a majority vote will be used to make the final decision.</p>
<p>Escalation path if we’re stuck:</p>
<ul>
<li>Discuss the issues as a team</li>
<li>Revisit our project goals</li>
<li>Seek guidance from our lecturer if needed</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Definition of Done (DoD)</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
<p><strong>When is work really “done”?</strong></p>
<ul>
<li>When the application is fully developed and working as intended.</li>
<li>When the application clearly addresses the problem it was designed to solve.</li>
<li>When the application is usable, practical, and meets user needs.</li>
<li>When all tests have been completed successfully and the system runs without errors.</li>
<li>When the project documentation is updated.</li>
<li>When the Product Owner has approved the work.</li>
<li>When the system/application is deployed to the agreed environment.</li>
<li>When there are no critical bugs or issues found.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Core Values &amp; Behaviours</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
<p><strong>How we treat each other</strong></p>
<ul>
<li><em>Respect</em> - Every team member is treated with dignity, we will listen to others’ opinions and value contributions made by everyone regardless of their role.</li>
<li><em>Transparency</em> - We communicate in an open and honest manner and we are transparent in the sharing of information. This allows us to keep all team members informed regarding decisions made and progress made.</li>
<li><em>Accountability</em> - We are accountable for completing our tasks, meeting deadlines, and accepting/owning all our successes and failures.</li>
<li><em>Trust</em> - We trust each other to perform our work, to help one another, and to provide a safe work environment for all team members so that all can confidently share ideas.</li>
<li><em>Learning mindset</em> - We remain open-minded regarding feedback from others, we will constantly strive to Improve upon the skills that we possess, and we will always look at the challenges and mistakes that we make as opportunities to learn and grow.</li>
<li><em>Collaboration</em> – We work together as a team, sharing ideas and supporting one another to achieve our project goals. We believe that combining our strengths leads to better results.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Risks &amp; Constraints</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
<p><strong>What could impact our success?</strong></p>
<p><strong>Known risks</strong></p>
<ul>
<li>Team members may miss deadlines due to academic workload.</li>
<li>Miscommunication between team members may cause confusion.</li>
<li>Technical issues or bugs may delay development.</li>
<li>Team members may have conflicting schedules for meetings or collaboration.</li>
<li>Delayed tasks may affect the overall project timeline and progress.</li>
<li>Lack of user feedback could affect the quality of the final product.</li>
</ul>
<p><strong>Dependencies</strong></p>
<ul>
<li>Availability and commitment of all team members to complete assigned tasks.</li>
<li>Access to reliable internet and development tools (e.g. IDEs, GitHub, database tools).</li>
<li>Access to a working database and hosting platform for the system.</li>
<li>Timely feedback from users or test participants to improve the system.</li>
<li>Lecturer guidance and approval at different stages of the project</li>
</ul>
<p><strong>Constraints (time, budget, tools, skills)</strong></p>
<ul>
<li>Limited time due to academic schedule and other module deadlines.</li>
<li>No budget, meaning reliance on free tools and platforms.</li>
<li>Limited access to advanced development tools.</li>
<li>Varying skill levels within the team (some members are still learning certain technologies).</li>
<li>Dependence on free hosting or university resources which may have restrictions.</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Review &amp; Improvement</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
<p><strong>Keeping the charter alive</strong></p>
<p><strong>- Charter reviewed every</strong></p>
<ul>
<li>Retrospective</li>
</ul>
<p>Our team will review and update the charter during retrospectives to ensure it remains relevant and aligned with our project progress.</p>
<ul>
<li>Last updated: 04 July 2026</li>
</ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Goals and Milestones</h2>
      </div>
      <div class="charter-index">11</div>
    </div>
    <div class="charter-body">
<p><strong>SMART Goals</strong></p>
<ul>
<li>Develop a user-friendly laundry pick-up and drop-off service platform that allows customers to book services, schedule pickups, and track orders before the end of the project timeline.</li>
<li>Ensure that our app is affordable and practical for residents by focusing on convenience and accessibility.</li>
<li>Test the app properly before deployment to make sure all features work correctly and users can navigate the system easily.</li>
<li>Complete all planned project tasks within the given project timeline and contribute effectively as a team throughout the development process.</li>
</ul>
<p><strong>Project Milestones</strong></p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Milestone</th>
<th>Description</th>
<th>Target Date</th>
</tr>
</thead>
<tbody>
<tr>
<td>Project Planning</td>
<td>Define project scope, goals, requirements, and team responsibilities</td>
<td>Week 1</td>
</tr>
<tr>
<td>Requirements Gathering</td>
<td>Conduct research and gather user and business requirements</td>
<td>Week 2</td>
</tr>
<tr>
<td>UI/UX Design</td>
<td>Create wireframes, interface designs, and user navigation flow</td>
<td>Week 3</td>
</tr>
<tr>
<td>Coding/Implementation</td>
<td>Begin developing the core system structure, screens, and basic functionality</td>
<td>Week 4</td>
</tr>
<tr>
<td>Database Design &amp; Setup</td>
<td>Design and create the database structure for customers, bookings, and deliveries</td>
<td>Week 5</td>
</tr>
<tr>
<td>System Integration</td>
<td>Perform functionality testing and resolve identified issues</td>
<td>Week 7</td>
</tr>
<tr>
<td>Testing &amp; Bug Fixing</td>
<td>Design and create the database structure for customers, bookings, and deliveries</td>
<td>Week 5</td>
</tr>
<tr>
<td>Final Review &amp; Deployment</td>
<td>Prepare final system, documentation, and presentation</td>
<td>Week 8</td>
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
        <h2 class="charter-title">Team Commitment</h2>
      </div>
      <div class="charter-index">12</div>
    </div>
    <div class="charter-body">
<p><strong>Our agreement to this charter</strong></p>
<p><strong>By working on this team, we commit to the principles and agreements outlined above</strong></p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Name</th>
<th>Signature</th>
</tr>
</thead>
<tbody>
<tr>
<td>Imaan Achmat</td>
<td>I.Achmat</td>
</tr>
<tr>
<td>Sabelo Ceza</td>
<td>S.Ceza</td>
</tr>
<tr>
<td>Charmaine Dlamini</td>
<td>C.Dlamini</td>
</tr>
<tr>
<td>Zacharia Dipudi</td>
<td>Z.Dipudi</td>
</tr>
</tbody>
</table>
</div>
    </div>
  </div>
</div>

<div class="charter-doc-card">
  <div class="charter-doc-info">
    <span class="charter-doc-label">PDF Document</span>
    <p class="charter-doc-text">You can view the Agile Team Charter in the PDF.</p>
  </div>
  <a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Team%20Charter%20Laundry%20Pickup%20Pro.pdf" target="_blank" rel="noopener">
    <span>Agile Team Charter – Laundry Pickup Pro</span>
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
        <h2 class="reflection-title">Agile Team Charter – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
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
          <td>My team and I had to create an Agile Team Charter for our Laundry Pickup Pro project. The charter helped us understand what we wanted to achieve. It also set out how we would manage our tasks, run our meetings, and work together to reach our goals as a team.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>As the Agile Lead, it was my job to help get the team organised and make sure everyone knew what they were responsible for. I also had to keep the project moving in the right direction. On top of that, we needed to agree on how we would communicate with each other and how we would handle problems when they came up.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>As the Agile Lead, I sat down with the team and we worked out who would do what. We also agreed on when we would meet and the rules we would follow when working together. For communication, we decided to use Microsoft Teams for our meetings, WhatsApp for urgent messages, and email for anything formal. We also set up a product backlog, which gave us one place to list all our tasks and decide which ones to do first.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>In the end, we had a clear plan that showed everyone what their role was. The biggest challenge was getting everyone to understand how we would tackle the work and how the application would look. We fixed this by talking it through as a team until everyone was on the same page. This made it easier to work together and stopped a lot of confusion. From this task, I learned that good communication, teamwork, and planning really matter for a project to succeed. I also learned what it means to take responsibility as an Agile Lead and how to keep the team focused on our goals.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
 
 

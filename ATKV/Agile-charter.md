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
  color: #0f172a;
}

h1.charter-title-lg {
  font-size: 30px;
}

.markdown-body .charter-table {
  display: table;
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

.charter-body p {
  margin: 0 0 0.9rem;
}

.charter-body p:last-child {
  margin-bottom: 0;
}

.charter-body ul {
  margin: 0 0 0.9rem;
  padding-left: 1.2rem;
}

.charter-body li {
  margin-bottom: 0.4rem;
}

.charter-body strong {
  color: #1e293b;
}

.charter-body h3 {
  margin: 1.2rem 0 0.6rem;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.charter-table {
  width: 100%;
  margin: 0.6rem 0 1rem;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  font-size: 14px;
}

.charter-table thead th {
  text-align: left;
  padding: 12px 18px;
  background: linear-gradient(90deg, rgba(66, 185, 131, 0.12) 0%, rgba(248, 250, 252, 1) 100%);
  color: #0f766e;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 10px;
}

.charter-table tbody td {
  padding: 14px 18px;
  color: #475569;
  line-height: 1.75;
  vertical-align: top;
  border-top: 1px solid #f1f5f9;
}

.charter-table tbody td:first-child {
  font-weight: 700;
  color: #1e293b;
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

.charter-doc-link {
  display: inline-flex;
  align-items: center;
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
        <h1 class="charter-title charter-title-lg">Team Agile Charter ATKV</h1>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">1. Team Purpose &amp; Vision</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
      <p><strong>Team mission:</strong></p>
      <p>ATKV members use many separate systems for their details, payments, bookings, news and support. We are building one mobile app, in Afrikaans and English, that puts all of this in one place for ATKV members.</p>
      <p><strong>Success definition:</strong></p>
      <p>We will be successful when our final product is:</p>
      <ul>
        <li>Members can use one app to manage their profile, wallets, bookings and support requests.</li>
        <li>We deliver each phase on time and the Product Owner accepts it.</li>
        <li>The app is live in the app stores.</li>
      </ul>
      <p><strong>Product / Service:</strong></p>
      <p>A mobile app (web app that works like a phone app) for ATKV members, with:</p>
      <ul>
        <li>Member profile</li>
        <li>Two wallets: a normal wallet and a Tjieng Rewards wallet</li>
        <li>NFC armband payments at resorts</li>
        <li>News feeds for resorts, branches and culture projects</li>
        <li>Bookings and indemnity forms</li>
        <li>Support through Freshdesk</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">2. Team Members &amp; Roles</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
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
            <td>Luke Jackson</td>
            <td>Product Owner</td>
            <td>Decides what we build first; speaks for ATKV; accepts finished work.</td>
          </tr>
          <tr>
            <td>Scott Kitsoff</td>
            <td>Agile Lead</td>
            <td>Runs the team meetings; helps remove blockers; keeps work moving.</td>
          </tr>
          <tr>
            <td>Sabelo Ceza</td>
            <td>Intern Developer</td>
            <td>The main responsibility is to build the application and connect it to the other ATKV systems and also make sure the code works perfectly.</td>
          </tr>
          <tr>
            <td>Kate Henry</td>
            <td>Developer</td>
            <td>The main responsibility is to build the application and connect it to the other ATKV systems and also make sure the code works perfectly.</td>
          </tr>
          <tr>
            <td>Andile Faku</td>
            <td>Tester</td>
            <td>Checks that the app works and finds problems early.</td>
          </tr>
          <tr>
            <td>Dephne Moloi</td>
            <td>Business Analyst</td>
            <td>Writes down what ATKV needs and what each feature must do.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">3. Ways of Working</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
      <p><strong>How we work together day to day</strong></p>
      <h3>3.1 Agile Framework</h3>
      <ul>
        <li>Our team follows the Kanban methodology. We use a product backlog to list and prioritise tasks, and a logbook to track task progress, updates, and team contributions.</li>
      </ul>
      <h3>3.2 Ceremonies</h3>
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
            <td>Every working day, 15 Minutes</td>
            <td>All team members share what we did, what is next, and what is blocking us.</td>
          </tr>
          <tr>
            <td>Planning</td>
            <td>Once a week</td>
            <td>Prioritise and pull work from thebacklog; confirm acceptance criteriaand dependencies.</td>
          </tr>
          <tr>
            <td>Review / Demo</td>
            <td>Every 2 weeks</td>
            <td>Show working software to the Product Owner and stakeholders and collect feedback.</td>
          </tr>
          <tr>
            <td>Retrospective</td>
            <td>Every 2 weeks</td>
            <td>Reflect on what went well, challenges faced, and how the team can improve.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">4. Working Agreements</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
      <p><strong>Rules we agree to follow as a team:</strong></p>
      <ul>
        <li>We show up prepared and on time.</li>
        <li>We respect timeboxes and deadlines.</li>
        <li>We give constructive feedback respectfully.</li>
        <li>We raise blockers early.</li>
        <li>We commit to continuous improvement.</li>
        <li>We communicate regularly through group chat or meetings.</li>
        <li>Another team member checks all work before it is added to the app.</li>
        <li>We make sure everything works in both Afrikaans and English.</li>
        <li>We check our work after completing tasks to make sure everything aligns.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">5. Communication</h2>
      </div>
      <div class="charter-index">05</div>
    </div>
    <div class="charter-body">
      <p><strong>How and when we communicate:</strong></p>
      <p><strong>Primary channels:</strong></p>
      <ul>
        <li><em>Microsoft Teams</em> - which is used for regular meetings, quick updates, daily standups and when the agenda of the meeting requires screen sharing.</li>
        <li><em>WhatsApp</em> &ndash; which is to be used for urgent messages and frequent communication with one another.</li>
        <li><em>Email</em> &ndash; which can be used for formal communication, reports, and document sharing.</li>
      </ul>
      <p><strong>Response-time expectations:</strong></p>
      <p>During core hours (08:00 &ndash; 17:00, Monday - Friday), messages should be responded to within 1&ndash;2 hours.</p>
      <p><strong>Urgent messages</strong> Since we are an in-office based, if a message is urgent, you attend to it face-to-face.</p>
      <p>Non-urgent communication may have responses supplied within 12 hours after receipt.</p>
      <p><strong>Remote / hybrid norms:</strong></p>
      <ul>
        <li>Team members should be available online during core hours.</li>
        <li>Cameras on during important meetings but optional for casual check-ins.</li>
        <li>Clear status updates (e.g., available, busy, offline) must be maintained on Teams.</li>
        <li>We tell the team in advance when we are away.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">6. Decision-Making</h2>
      </div>
      <div class="charter-index">06</div>
    </div>
    <div class="charter-body">
      <p><strong>How decisions are made:</strong></p>
      <ul>
        <li>Consensus</li>
        <li>Product Owner final decision</li>
      </ul>
      <p>We try to agree as a team first. If we cannot agree, the Product Owner decides.</p>
      <p>Escalation path if we&rsquo;re stuck:</p>
      <ul>
        <li>Raise it in the stand-up or with the Agile Lead.</li>
        <li>If unresolved, the Product Owner decides after hearing the team's input.</li>
        <li>If it affects time, money or the contract, the Product Owner takes it to ATKV management.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">7. Definition of Done (DoD)</h2>
      </div>
      <div class="charter-index">07</div>
    </div>
    <div class="charter-body">
      <p><strong>When is work really &ldquo;done&rdquo;?</strong></p>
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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">8. Core Values &amp; Behaviours</h2>
      </div>
      <div class="charter-index">08</div>
    </div>
    <div class="charter-body">
      <p><strong>How we treat each other</strong></p>
      <ul>
        <li><em>Respect</em> - We value every team member's input and treat ATKV stakeholders and members with courtesy.</li>
        <li><em>Transparency</em> - We communicate in an open and honest manner and we are transparent in the sharing of information. This allows us to keep all team members informed regarding decisions made and progress made.</li>
        <li><em>Accountability</em> - We are accountable for completing our tasks, meeting deadlines, and accepting/owning all our successes and failures.</li>
        <li><em>Trust</em> - We trust each other to do the work and ask for help early.</li>
        <li><em>Learning mindset</em> - We treat mistakes as learning opportunities and keep improving ourpractices.</li>
        <li><em>Collaboration</em> &ndash; We work together as a team, sharing ideas and supporting one another to achieve our project goals. We believe that combining our strengths leads to better results.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">9. Risks &amp; Constraints</h2>
      </div>
      <div class="charter-index">09</div>
    </div>
    <div class="charter-body">
      <p><strong>What could impact our success?</strong></p>
      <p><strong>Known risks:</strong></p>
      <ul>
        <li>Connecting to other ATKV systems may be harder than expected.</li>
        <li>Payments and member information must be kept safe.</li>
        <li>The NFC armband may not work the same on every phone.</li>
        <li>The app stores may be slow to approve the app.</li>
        <li>Extra features from the later phase may creep into the first phase.</li>
      </ul>
      <p><strong>Dependencies:</strong></p>
      <ul>
        <li>Access to the other ATKV systems (iMIS, Freshdesk, 1Tick, payment provider).</li>
        <li>Quick feedback and decisions from ATKV.</li>
        <li>Designs ready before the developers need them.</li>
        <li>NFC armbands available for testing.</li>
      </ul>
      <p><strong>Constraints (time, budget, tools, skills):</strong></p>
      <ul>
        <li>First phase must be done in 6 to 8 months, as agreed in the contract.</li>
        <li>Budget as set in the contract.</li>
        <li>We need people with skills in app building, payments and NFC.</li>
      </ul>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">10. Review &amp; Improvement</h2>
      </div>
      <div class="charter-index">10</div>
    </div>
    <div class="charter-body">
      <p><strong>Keeping the charter alive:</strong></p>
      <p><strong>- Charter reviewed every:</strong></p>
      <ul>
        <li>Release</li>
        <li>Retrospective</li>
      </ul>
      <p>Our team will review and update the charter during retrospectives to ensure it remains relevant and aligned with our project progress.</p>
      <p>Last updated: 04 October 2026</p>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">11. Goals and Milestones</h2>
      </div>
      <div class="charter-index">11</div>
    </div>
    <div class="charter-body">
      <p><strong>SMART Goals</strong></p>
      <ul>
        <li>Build one easy-to-use mobile app that lets ATKV members manage their profile, use their wallets, view bookings and contact support, before the end of the 8-month V1 timeline.</li>
        <li>Make sure the app is practical and easy for members to use by keeping it simple, bilingual (Afrikaans and English), and available on phones and the web.</li>
        <li>Test the app properly before it goes live, so all features work correctly and members can find their way around easily.</li>
        <li>Complete all planned project tasks within the agreed timeline and work effectively as a team throughout the project.</li>
      </ul>
      <p><strong>Project Milestones - Features</strong></p>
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
            <td>Foundation &amp; Member Profile</td>
            <td>Set up the app, member login and profile, and connect to the ATKV member system</td>
            <td>Months 1&ndash;2</td>
          </tr>
          <tr>
            <td>Dual Wallet System</td>
            <td>Build the normal wallet and the Tjieng Rewards wallet, with invoice payments and transaction history</td>
            <td>Months 3-4</td>
          </tr>
          <tr>
            <td>NFC Armband</td>
            <td>Link armbands to wallets and allow members to load money and pay at resorts</td>
            <td>Months 4&ndash;5</td>
          </tr>
          <tr>
            <td>Communication Platform</td>
            <td>Build news feeds for resorts, branches and culture projects, with subscriptions and notifications</td>
            <td>Months 5&ndash;6</td>
          </tr>
          <tr>
            <td>Bookings &amp; Resort Services</td>
            <td>Show current and past bookings, resort information and indemnity forms</td>
            <td>Months 6&ndash;7</td>
          </tr>
          <tr>
            <td>Support, Testing &amp; Launch</td>
            <td>Connect support requests to Freshdesk, finish testing and fix problems, then launch in the app stores</td>
            <td>Months 7&ndash;8</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="charter-doc-card">
  <div class="charter-doc-info">
    <span class="charter-doc-label">PDF Document</span>
    <p class="charter-doc-text">You can view the Agile Team Charter in the PDF.</p>
  </div>
  <a class="charter-doc-link" href="../PROJECT%20DOCUMENTS/Agile%20Team%20Charter%20ATKV.pdf" target="_blank" rel="noopener">
    <span>Agile Team Charter – ATKV</span>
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
        <span class="reflection-subtitle">ATKV</span>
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
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the Agile Team Charter was already done. This is a real project for a real client, with a fixed timeline of 6 to 8 months, so the environment is fast. I did not have time to ease in slowly. I had to learn what the project was about and catch up with the team as quickly as I could.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to read and understand the charter and the project so that I could keep up with the team. As the Intern Developer, I am responsible for building the application, connecting it to the other ATKV systems, and making sure the code works properly. I had to learn what the app does, who it is for, and how the team works, so I could start contributing without slowing anyone down.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I started by reading the charter carefully, because it was the quickest way to understand the project and the team. It explained the purpose of the app, what ATKV members need from it, and what has to be delivered in each phase. I then went through the milestones and risks to see where the project was heading and what could go wrong.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>Reading the charter helped me settle into the team much faster. I understood what was expected of me, and the rest of the team knew what to expect from me. I did not have to guess how things were done, which saved time for me and for the team. It also helped me stay professional, which matters on an industry placement where I am representing myself to a real client.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

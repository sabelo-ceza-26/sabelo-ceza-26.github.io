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
        <span class="charter-subtitle">ATKV</span>
        <h1 class="charter-title charter-title-lg">Product Backlog</h1>
      </div>
      <div class="charter-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
      </div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Backlog Items</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note">33 backlog items, ordered by delivery priority.</p>
<div class="charter-table-wrap">
<table class="charter-table">
<thead>
<tr>
<th>Backlog ID</th>
<th>Product Backlog Item</th>
<th>Description / Tasks</th>
<th>Priority</th>
</tr>
</thead>
<tbody>
<tr>
<td>PB01 (PBI 99334)</td>
<td>A member starts a booking from their bookings screen</td>
<td>Add a Book a New Stay option, open accommodation search, allow searches without a selected resort, and support members who have no previous bookings.</td>
<td>High</td>
</tr>
<tr>
<td>PB02 (PBI 99335)</td>
<td>A member starts a booking from a resort page</td>
<td>Add a Book Now option, open accommodation search, select the resort automatically, display its accommodation, and allow members to change resorts.</td>
<td>High</td>
</tr>
<tr>
<td>PB03 (PBI 99336)</td>
<td>A member filters accommodation by resort and dates</td>
<td>Allow members to select a resort and check-in/check-out dates. Keep the selected resort when dates change, keep filters visible while scrolling, and validate the dates.</td>
<td>High</td>
</tr>
<tr>
<td>PB04 (PBI 99337)</td>
<td>A member sorts the accommodation list</td>
<td>Allow members to sort accommodation by cost, guest capacity, and availability. Keep all accommodation in the list and reset the default order when filters change.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB05 (PBI 99338)</td>
<td>Accommodation shows whether it is free for the chosen dates</td>
<td>Display all accommodation types at the selected resort, check availability for the chosen dates, show Available or Booked statuses, and update statuses when dates change.</td>
<td>High</td>
</tr>
<tr>
<td>PB06 (PBI 99339)</td>
<td>A unit type in the list shows enough to compare it</td>
<td>Display accommodation names, pictures, starting prices, and maximum guest capacity. Add a View Details option to open the full accommodation information.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB07 (PBI 99341)</td>
<td>A member sees the current offers while searching</td>
<td>Display current ATKV offers, match offers shown on other ATKV booking channels, hide expired offers, and allow members to filter, sort, and scroll while offers are displayed.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB08 (PBI 99343)</td>
<td>A member confirms the unit type and their own details</td>
<td>Display the selected accommodation and automatically load the member's name, identity number, email address, and phone number. Link the booking to the member's account and prevent incomplete bookings from being created.</td>
<td>High</td>
</tr>
<tr>
<td>PB09 (PBI 99344)</td>
<td>A member chooses the dates for their booking</td>
<td>Allow members to select check-in and check-out dates, check accommodation availability, prevent bookings for unavailable nights, and reject dates in the past.</td>
<td>High</td>
</tr>
<tr>
<td>PB10 (PBI 99407)</td>
<td>The mobile app offers no administration</td>
<td>Keep administration functions in the Admin Portal and out of the member app.</td>
<td>High</td>
</tr>
<tr>
<td>PB11 (PBI 103125)</td>
<td>As an Adjudicator, I log into ATKV Admin Portal and See What Applies to Me</td>
<td>Allow adjudicators to sign in to the Admin Portal and access only the Digi Projects and information relevant to their role.</td>
<td>High</td>
</tr>
<tr>
<td>PB12 (PBI 99413)</td>
<td>An administrator writes content in English and in Afrikaans</td>
<td>Allow administrators to write, edit, save, and publish content in English and Afrikaans. Support switching between languages and checking that required translations are provided before publishing.</td>
<td>High</td>
</tr>
<tr>
<td>PB13 (PBI 99417)</td>
<td>An administrator targets content at a province</td>
<td>Allow administrators to select one or more provinces, save province selections, support nationwide content, apply content tags, and send tags to supported publishing channels.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB14 (PBI 103111)</td>
<td>An administrator chooses the channels a piece of content is published to</td>
<td>Allow administrators to select the publishing channels for each piece of content and send the content to the selected supported channels.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB15 (PBI 103113)</td>
<td>Published news reaches the news section of the main ATKV website</td>
<td>Publish news content to the main ATKV website's news section through the selected publishing channel.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB16 (PBI 103114)</td>
<td>Resort promotions and blog posts reach the resort websites in each language</td>
<td>Publish resort promotions and blog posts to the relevant resort websites and language versions.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB17 (PBI 99423)</td>
<td>An administrator edits a resort's accommodation</td>
<td>Allow administrators to add accommodation types, names, and descriptions; set guest capacity and indicative prices; upload and order pictures; select featured accommodation; and manage amenities.</td>
<td>High</td>
</tr>
<tr>
<td>PB18 (PBI 99424)</td>
<td>An administrator edits a resort's facilities and entertainment</td>
<td>Allow administrators to add and remove facilities, manage entertainment information and nearby attractions, upload pictures, and upload or replace PDF programmes.</td>
<td>High</td>
</tr>
<tr>
<td>PB19 (PBI 101086)</td>
<td>An administrator loads the content a game runs on, against the day it is played</td>
<td>Allow administrators to load content for specific days, manage content for multiple days, check existing content, confirm replacements, prevent changes to completed game days, and view days with or without content.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB20 (PBI 101087)</td>
<td>An administrator opens a season on a project</td>
<td>Allow administrators to set season dates and open a season for entries. Support multiple seasons in the same year, prevent two seasons from being open on the same project at once, and require the necessary dates.</td>
<td>High</td>
</tr>
<tr>
<td>PB21 (PBI 101088)</td>
<td>An administrator sets what a season asks for</td>
<td>Allow administrators to set entry categories, fees, entry requirements, category limits, closing dates, and file size limits. Display requirements and limits before members record or upload entries.</td>
<td>High</td>
</tr>
<tr>
<td>PB22 (PBI 101089)</td>
<td>An administrator closes a season</td>
<td>Allow administrators to close an open season, prevent new entries and changes after closing, keep unfinished entries visible, and apply the season's closing-date rules.</td>
<td>High</td>
</tr>
<tr>
<td>PB23 (PBI 101090)</td>
<td>An administrator allocates entries to an adjudicator</td>
<td>Allow administrators to view submitted entries, select adjudicators, assign entries for marking, save allocations, and control access to allocated entries.</td>
<td>High</td>
</tr>
<tr>
<td>PB24 (PBI 101091)</td>
<td>An administrator sees what has been entered</td>
<td>Allow administrators to view submitted entries, check entry information and status, identify unfinished entries, and monitor marking progress.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB25 (PBI 101092)</td>
<td>An administrator writes what a game offers</td>
<td>Allow administrators to enter, save, display, and update game descriptions and pictures so members can understand what a daily game offers.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB26 (PBI 101093)</td>
<td>An administrator sets the length of a run that counts</td>
<td>Allow administrators to set and save the required number of consecutive days for a run and apply the configured length when measuring members' runs.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB27 (PBI 101094)</td>
<td>An administrator removes the material held against entries</td>
<td>Allow administrators to view material linked to entries, select material for removal, remove the selected files, and check that the changes are saved.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB28 (PBI 101095)</td>
<td>An administrator cancels a season and returns what was paid</td>
<td>Allow administrators to cancel a season, prevent further entries, identify affected payments, arrange refunds according to the cancellation process, and update the season status.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB29 (PBI 101098)</td>
<td>An adjudicator sees only the entries allocated to them</td>
<td>Allow adjudicators to sign in, view their allocated entries, and prevent them from accessing entries assigned to other adjudicators.</td>
<td>High</td>
</tr>
<tr>
<td>PB30 (PBI 101099)</td>
<td>An adjudicator watches or reads an entry</td>
<td>Allow adjudicators to open allocated entries, view their details, and review submitted material while preventing access to entries outside their allocation.</td>
<td>High</td>
</tr>
<tr>
<td>PB31 (PBI 101100)</td>
<td>An adjudicator takes an entry away to watch it</td>
<td>Allow adjudicators to access and download recordings for offline review while keeping each recording linked to the correct entry and restricting access to allocated entries.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB32 (PBI 101101)</td>
<td>An adjudicator records the outcome of an entry</td>
<td>Allow adjudicators to review an entry, enter and save its outcome, and make the saved result available for later viewing.</td>
<td>High</td>
</tr>
<tr>
<td>PB33 (PBI 101102)</td>
<td>An adjudicator records an outcome for each speaker in a team entry</td>
<td>Allow adjudicators to identify each speaker in a team entry, record a separate outcome for each speaker, save the outcomes against the correct people, and review the saved results.</td>
<td>High</td>
</tr>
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
        <h2 class="reflection-title">Product Backlog – Reflection</h2>
      </div>
      <div class="reflection-index">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/></svg>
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
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the product backlog was already written. The environment was fast, so I did not have time to drag my feet, I had to read the backlog and learn what the project was about as quickly as I could. I had to understand what was being implemented and what was the timeframe for the project.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to fully understand the product backlog so I could keep up with the team. As the Developer, I need to know what each item asks for before I can build it. I had to learn what the app does, who uses it, and which items come first. I also had to use the backlog to see the tasks that needed to be done and in which order.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I started by reading the whole backlog from top to bottom, to get the big picture of the project. Then I went back and read each item more slowly. The descriptions were useful because they told me exactly what each item should do, so I did not have to guess or keep asking the team basic questions.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The product backlog made it much easier for me to catch up and stay organised. I always knew what the project needed, what mattered most, and what I should work on next. It also helped me join the team's conversations with more confidence, because I knew what everyone was talking about.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


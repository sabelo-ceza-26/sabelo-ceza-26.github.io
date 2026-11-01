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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Bilingual Content Management</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to create content in English and Afrikaans so that members can read content in their chosen language.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Create English and Afrikaans content fields</span></li>
<li><span>Add a language switch for administrators</span></li>
<li><span>Save content in both languages</span></li>
<li><span>Validate that both languages are completed before publishing</span></li>
<li><span>Display content in the member's selected language</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Province-Based Content</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to assign content to specific provinces so that members only see information relevant to their area.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a province selection option</span></li>
<li><span>Allow content to target one or more provinces</span></li>
<li><span>Set content to national by default</span></li>
<li><span>Save province selections with the content</span></li>
<li><span>Display content to members in the selected provinces</span></li>
<li><span>Add content tags and save them with the content</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Resort Facilities and Entertainment</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to manage resort facilities and entertainment so that members can easily see what each resort offers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add and edit resort facilities</span></li>
<li><span>Add entertainment activities and nearby attractions</span></li>
<li><span>Add English and Afrikaans descriptions</span></li>
<li><span>Upload pictures of entertainment activities</span></li>
<li><span>Allow administrators to upload and replace PDF programmes</span></li>
<li><span>Display facilities and entertainment on the resort page</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Resort Accommodation Management</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to manage accommodation types and their details so that members can compare options and choose suitable accommodation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add and edit accommodation types</span></li>
<li><span>Add accommodation names and descriptions in both languages</span></li>
<li><span>Set the guest capacity and starting price</span></li>
<li><span>Upload and arrange accommodation pictures</span></li>
<li><span>Mark one accommodation type as featured</span></li>
<li><span>Add amenities for each accommodation type</span></li>
<li><span>Display accommodation information in the app</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Start a Booking from the Bookings Screen</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to start a new booking from my bookings screen so that I can easily search for accommodation.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a <code>Book a New Stay</code> button</span></li>
<li><span>Open the accommodation search screen when the button is selected</span></li>
<li><span>Allow members to start a booking without existing bookings</span></li>
<li><span>Ask members to select a resort</span></li>
<li><span>Return members to their bookings screen when they leave the search</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Sort Accommodation</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to sort accommodation by price, guest capacity, and availability so that I can find options that suit my needs.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add sorting by price</span></li>
<li><span>Add sorting by number of guests</span></li>
<li><span>Add sorting by availability</span></li>
<li><span>Keep all accommodation types visible when sorting</span></li>
<li><span>Reset the default sorting when the resort or dates change</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Display Accommodation Details</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see the main details of each accommodation type so that I can compare options without opening every listing.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the accommodation name</span></li>
<li><span>Show accommodation pictures</span></li>
<li><span>Display the starting price</span></li>
<li><span>Show the number of guests the accommodation can accommodate</span></li>
<li><span>Allow members to browse pictures without leaving the search results</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Show Accommodation Availability</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see which accommodation types are available for my selected dates so that I can choose a suitable place to stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display all accommodation types at the selected resort</span></li>
<li><span>Check availability for the selected dates</span></li>
<li><span>Show available accommodation types</span></li>
<li><span>Mark accommodation as booked when it is unavailable for part of the stay</span></li>
<li><span>Update availability when members change their dates</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Display Current Offers</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to see current accommodation offers while searching so that I can take advantage of available deals.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Retrieve current resort offers</span></li>
<li><span>Display offers in the accommodation search</span></li>
<li><span>Keep offers consistent with ATKV's other booking channels</span></li>
<li><span>Hide offers that have expired</span></li>
<li><span>Allow members to sort, filter, and browse accommodation while offers are displayed</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Start a Booking from a Resort Page</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to start a booking from a resort page so that I can search the accommodation offered by that resort directly.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a <code>Book Now</code> button to resort pages</span></li>
<li><span>Open the accommodation search screen</span></li>
<li><span>Select the resort automatically</span></li>
<li><span>Display accommodation belonging to that resort</span></li>
<li><span>Allow members to change the selected resort</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Filter Accommodation by Resort and Dates</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to filter accommodation by resort and travel dates so that I can find suitable options for my stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a resort selection field</span></li>
<li><span>Add check-in and check-out date fields</span></li>
<li><span>Set the default dates to the coming week</span></li>
<li><span>Display accommodation for the selected resort</span></li>
<li><span>Keep the search filters visible while scrolling</span></li>
<li><span>Prevent check-out dates from being on or before check-in dates</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Confirm Accommodation and Member Details</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want my selected accommodation and personal details to appear automatically during booking so that I can confirm my information without entering it again.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the selected resort and accommodation type</span></li>
<li><span>Retrieve the member's name and identity number</span></li>
<li><span>Retrieve the member's email address and phone number</span></li>
<li><span>Link the booking to the member's account</span></li>
<li><span>Match the booking to the correct member</span></li>
<li><span>Prevent incomplete bookings from being created</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Choose Booking Dates</h3>
<p><strong>User Story</strong></p>
<p>As a member, I want to select my check-in and check-out dates so that I can book accommodation for my intended stay.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add check-in and check-out date selection</span></li>
<li><span>Check accommodation availability for the chosen dates</span></li>
<li><span>Prevent bookings for unavailable dates</span></li>
<li><span>Prevent check-out dates from being on or before check-in dates</span></li>
<li><span>Prevent members from selecting dates in the past</span></li>
<li><span>Display clear messages when dates cannot be accepted</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Restaurant Menus and Promotions</h3>
<p><strong>User Story</strong></p>
<p>As a guest, I want to view restaurant menus and special-event promotions on a resort page so that I know what food and events are available.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a restaurant section to the resort page</span></li>
<li><span>Upload standard restaurant menus</span></li>
<li><span>Upload special-occasion menus</span></li>
<li><span>Add promotional images for restaurant events</span></li>
<li><span>Support English and Afrikaans content</span></li>
<li><span>Display the restaurant section when restaurant content is available</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Manage Daily Game Content</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to add game content for specific days so that daily games can continue without requiring a new software release.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add game content for a selected day</span></li>
<li><span>Allow content to be added for multiple days</span></li>
<li><span>Check whether content already exists for a day</span></li>
<li><span>Ask for confirmation before replacing existing content</span></li>
<li><span>Prevent changes to content for rounds that have already been played</span></li>
<li><span>Display which days have content available</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: Open a Project Season</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to open a season for a project so that members can enter the project during the specified period.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to open a project season</span></li>
<li><span>Set the season's start and end dates</span></li>
<li><span>Allow members to enter while the season is open</span></li>
<li><span>Prevent entries when no season is open</span></li>
<li><span>Prevent two seasons from being open at the same time for one project</span></li>
<li><span>Allow a new season to be opened after the previous season closes</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 7: Set Season Requirements</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to set the requirements for a season so that members know what to submit and what fees and limits apply.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add the categories available for entry</span></li>
<li><span>Set the entry fee</span></li>
<li><span>Define what members must submit</span></li>
<li><span>Set submission length and file size limits</span></li>
<li><span>Set the season closing date</span></li>
<li><span>Display submission limits before recording or uploading</span></li>
<li><span>Prevent files that exceed the allowed size</span></li>
<li><span>Send reminders before the closing date</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 8: Close a Project Season</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to close a season so that entries can no longer be changed and are ready for judging.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to close a season</span></li>
<li><span>Prevent new entries after closure</span></li>
<li><span>Prevent changes or new submissions to closed entries</span></li>
<li><span>Keep unfinished entries visible to members</span></li>
<li><span>Exclude unfinished entries from judging</span></li>
<li><span>Prevent closed seasons from being reopened</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 9: Allocate Entries to Adjudicators</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to assign entries to adjudicators so that each adjudicator can judge only the entries assigned to them.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display entries from closed seasons</span></li>
<li><span>Assign entries to adjudicators</span></li>
<li><span>Allow entry assignments to be changed when permitted</span></li>
<li><span>Remove access for adjudicators who no longer have an assignment</span></li>
<li><span>Display entries that have not yet been assigned</span></li>
<li><span>Prevent reassignment after an outcome has been recorded</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 10: View Project Entries and Progress</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to view project entries and judging progress so that I can monitor the progress of each season.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the total number of entries</span></li>
<li><span>Group entries by category</span></li>
<li><span>Show which entries have been judged</span></li>
<li><span>Show which entries still need judging</span></li>
<li><span>Separate unfinished entries from completed entries</span></li>
<li><span>Display scores and answers for completed auto-scored games</span></li>
<li><span>Rank entrants by score where applicable</span></li>
</ul>

</div>
    </div>
  </div>
</div>

<div class="charter-card">
  <div class="charter-card-content">
    <div class="charter-header">
      <div class="charter-title-group">
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<div class="charter-day">
<h3>Day 1: Manage Daily Game Offers</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to update the information and pictures describing a daily game's offers so that members know what the game offers.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add wording describing the game</span></li>
<li><span>Upload a picture for the game</span></li>
<li><span>Save and display game information</span></li>
<li><span>Allow administrators to update the information without a software release</span></li>
<li><span>Hide the offer description when no content has been added</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 2: Set the Required Playing Streak</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to set the number of consecutive days required for a playing streak so that ATKV can change the requirement without a software release.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add a setting for the required number of days</span></li>
<li><span>Save the selected streak length</span></li>
<li><span>Measure members' playing streaks against the setting</span></li>
<li><span>Allow the setting to be changed</span></li>
<li><span>Validate that the streak length is a positive whole number</span></li>
<li><span>Keep existing play records unchanged when the setting changes</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 3: Remove Submitted Entry Material</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to remove submitted entry files after judging so that ATKV does not keep recordings and other private material longer than necessary.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Allow material to be removed for a whole season</span></li>
<li><span>Allow material to be removed from an individual entry</span></li>
<li><span>Confirm the removal before deleting files</span></li>
<li><span>Prevent removal while entries still need judging</span></li>
<li><span>Keep entry details, outcomes, and certificates</span></li>
<li><span>Inform members when their submitted material has been removed</span></li>
<li><span>Prevent deleted material from being restored</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 4: Cancel a Project Season and Refund Payments</h3>
<p><strong>User Story</strong></p>
<p>As an administrator, I want to cancel a season and refund payments so that members receive their money back when ATKV cannot run the project.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to cancel a season</span></li>
<li><span>Confirm the cancellation before proceeding</span></li>
<li><span>Request the reversal of invoices through iMIS</span></li>
<li><span>Refund fees already paid by members</span></li>
<li><span>Prevent cancelled entries from being judged</span></li>
<li><span>Inform members that the season was cancelled</span></li>
<li><span>Display refund information to affected members</span></li>
<li><span>Prevent cancellation after an outcome has been recorded</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 5: Control Adjudicator Access</h3>
<p><strong>User Story</strong></p>
<p>As ATKV, I want adjudicators to access only their assigned entries so that members' private submissions are protected.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Restrict adjudicators to their assigned entries</span></li>
<li><span>Prevent direct access to entries assigned to others</span></li>
<li><span>Display a message when no entries have been assigned</span></li>
<li><span>Restrict adjudicators to the adjudication section</span></li>
<li><span>Remove access when an entry is reassigned</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 6: View and Open Submitted Entries</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to open and view an assigned entry so that I can judge it and record the outcome.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the entry's details and category</span></li>
<li><span>Open submitted recordings in the portal</span></li>
<li><span>Allow documents and artwork to be viewed</span></li>
<li><span>Display scores and answers for auto-scored entries</span></li>
<li><span>Display the entrant's name</span></li>
<li><span>Show only the latest submitted material</span></li>
<li><span>Display the member's confirmation of category eligibility</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 7: Download Recordings for Judging</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to download an assigned recording so that I can judge it without depending on a continuous internet connection.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Add an option to download assigned recordings</span></li>
<li><span>Allow adjudicators to access downloaded recordings on their devices</span></li>
<li><span>Ensure only assigned recordings can be downloaded</span></li>
<li><span>Provide the latest submitted version of a recording</span></li>
<li><span>Require adjudicators to record outcomes through the portal</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 8: Record an Entry's Outcome</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to record the outcome of an entry so that the entrant can view their result and receive their certificate.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display the outcome options for the season</span></li>
<li><span>Allow adjudicators to record an entry's result</span></li>
<li><span>Validate that all required outcome fields are completed</span></li>
<li><span>Prevent outcomes from being recorded for entries assigned to other adjudicators</span></li>
<li><span>Prevent judging while a season is still open</span></li>
<li><span>Allow corrections before judging is finalised</span></li>
<li><span>Make results and certificates available after the outcome is saved</span></li>
</ul>

</div>
<div class="charter-day">
<h3>Day 9: Record Outcomes for Team Entries</h3>
<p><strong>User Story</strong></p>
<p>As an adjudicator, I want to record a separate outcome for each speaker in a team entry so that every speaker receives an individual result and certificate.</p>
<p><strong>Tasks</strong></p>
<ul class="charter-tasks">
<li><span>Display all speakers listed in a team entry</span></li>
<li><span>Record an outcome for each speaker</span></li>
<li><span>Prevent a single outcome from being recorded for the whole team</span></li>
<li><span>Identify speakers who still need to be judged</span></li>
<li><span>Generate a separate result for each speaker</span></li>
<li><span>Provide each speaker with a certificate in their own name</span></li>
<li><span>Notify each speaker when their result and certificate are available</span></li>
</ul>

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
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the user stories and tasks were already defined. I needed to understand exactly what needed to be built for each feature.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to go through the user stories and break down the tasks assigned to me so I knew exactly what to implement. As the Developer, I needed to understand the user's needs to build features that meet those requirements.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I read each user story carefully to understand the goal from the user's perspective. I then looked at the tasks listed for each story and made sure I understood them. I also asked for clarification from the Product Owner when anything was unclear before I started implementing.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The user stories and tasks made the work much clearer. Instead of guessing what to build, I knew exactly what was expected. This helped me implement features correctly the first time and kept my work aligned with what the team and client needed.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

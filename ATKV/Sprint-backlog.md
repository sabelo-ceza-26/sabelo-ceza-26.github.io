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
        <span class="charter-subtitle">ATKV</span>
        <h2 class="charter-title">Sprint 1</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Content and Resort Management</p>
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
<td>Activity 1: Writing Content in Two Languages</td>
<td>As an administrator, I want to write content in English and Afrikaans so that members can read content in their chosen language.</td>
<td><ul class="charter-cell-list"><li>Write content in English</li><li>Write content in Afrikaans</li><li>Switch between languages</li><li>Save and publish content</li><li>Validate required translations</li></ul></td>
<td><ul class="charter-cell-list"><li>Content is saved in both languages.</li><li>The administrator can identify the language being edited.</li><li>Content cannot be published if a required translation is missing.</li><li>Members see content in their selected language.</li></ul></td>
</tr>
<tr>
<td>SB02</td>
<td>Activity 2: Targeting Content by Province</td>
<td>As an administrator, I want to target content at specific provinces so that members receive relevant information.</td>
<td><ul class="charter-cell-list"><li>Select provinces for content</li><li>Save province selections</li><li>Support nationwide content</li><li>Apply content tags</li><li>Send tags to supported publishing channels</li></ul></td>
<td><ul class="charter-cell-list"><li>Content reaches members in the selected provinces.</li><li>Content without a selected province reaches the whole country.</li><li>Multiple provinces can be selected.</li><li>Tags are saved and sent to supported channels.</li></ul></td>
</tr>
<tr>
<td>SB03</td>
<td>Activity 3: Managing Resort Facilities and Entertainment</td>
<td>As an administrator, I want to manage resort facilities and entertainment so that members can see what a resort offers.</td>
<td><ul class="charter-cell-list"><li>Add and remove facilities</li><li>Add entertainment information</li><li>Add nearby attractions</li><li>Upload entertainment pictures</li><li>Upload and replace PDF programmes</li></ul></td>
<td><ul class="charter-cell-list"><li>Facilities and entertainment are displayed on the resort page.</li><li>Information is available in English and Afrikaans.</li><li>Nearby attractions show their names and descriptions.</li><li>Accepted PDF programmes can be opened or downloaded.</li></ul></td>
</tr>
<tr>
<td>SB04</td>
<td>Activity 4: Managing Resort Accommodation</td>
<td>As an administrator, I want to manage resort accommodation so that members can compare and choose suitable places to stay.</td>
<td><ul class="charter-cell-list"><li>Add accommodation types</li><li>Add names and descriptions</li><li>Set guest capacity and indicative prices</li><li>Upload and order pictures</li><li>Select featured accommodation</li><li>Manage amenities for each accommodation type</li></ul></td>
<td><ul class="charter-cell-list"><li>Accommodation details are saved and displayed correctly.</li><li>Content is available in both languages.</li><li>Pictures appear in the selected order.</li><li>Only one accommodation type is featured at a time.</li><li>Amenities are linked to the correct accommodation type.</li></ul></td>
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
        <h2 class="charter-title">Sprint 2</h2>
      </div>
      <div class="charter-index">02</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Accommodation Search and Booking</p>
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
<td>SB05</td>
<td>Activity 5: Starting a Booking from the Bookings Screen</td>
<td>As a member, I want to start a booking from my bookings screen so that I can search for accommodation easily.</td>
<td><ul class="charter-cell-list"><li>Add a Book a New Stay option</li><li>Open the accommodation search screen</li><li>Allow searches without a selected resort</li><li>Support members with no previous bookings</li></ul></td>
<td><ul class="charter-cell-list"><li>The accommodation search screen opens when selected.</li><li>No resort is selected by default.</li><li>Accommodation is not listed until a resort is selected.</li><li>Starting or leaving a search does not create a booking.</li></ul></td>
</tr>
<tr>
<td>SB06</td>
<td>Activity 6: Sorting Accommodation</td>
<td>As a member, I want to sort accommodation so that I can compare options that meet my needs.</td>
<td><ul class="charter-cell-list"><li>Sort by cost</li><li>Sort by guest capacity</li><li>Sort by availability</li><li>Reset sorting when search filters change</li></ul></td>
<td><ul class="charter-cell-list"><li>Accommodation is initially sorted from most expensive to least expensive.</li><li>Members can sort by guest capacity and availability.</li><li>Sorting does not remove accommodation from the list.</li><li>Changing the resort or dates resets the default order.</li></ul></td>
</tr>
<tr>
<td>SB07</td>
<td>Activity 7: Displaying Accommodation Details in Search Results</td>
<td>As a member, I want to see important accommodation details in the search results so that I can compare options easily.</td>
<td><ul class="charter-cell-list"><li>Display accommodation names</li><li>Show accommodation pictures</li><li>Display starting prices</li><li>Show maximum guest capacity</li><li>Add a View Details option</li></ul></td>
<td><ul class="charter-cell-list"><li>Each accommodation type displays its name and pictures.</li><li>Prices are shown as starting prices.</li><li>Maximum guest capacity is displayed.</li><li>Members can open the full accommodation details.</li></ul></td>
</tr>
<tr>
<td>SB08</td>
<td>Activity 8: Showing Accommodation Availability</td>
<td>As a member, I want to see which accommodation is available for my dates so that I can choose a suitable stay.</td>
<td><ul class="charter-cell-list"><li>Display all accommodation types at a resort</li><li>Check availability for selected dates</li><li>Show Available or Booked statuses</li><li>Update statuses when dates change</li></ul></td>
<td><ul class="charter-cell-list"><li>All accommodation types are displayed, including unavailable ones.</li><li>Accommodation is marked Available if a suitable unit is free for the full stay.</li><li>Accommodation is marked Booked if it is unavailable for part of the stay.</li><li>Changing dates updates availability.</li></ul></td>
</tr>
<tr>
<td>SB09</td>
<td>Activity 9: Displaying Current Offers</td>
<td>As a member, I want to see current offers while searching for accommodation so that I can find available deals.</td>
<td><ul class="charter-cell-list"><li>Display current resort offers</li><li>Match offers shown on other ATKV booking channels</li><li>Hide expired offers</li><li>Allow sorting, filtering, and scrolling while offers are displayed</li></ul></td>
<td><ul class="charter-cell-list"><li>Current offers are displayed during searches.</li><li>Offers match those available on other ATKV channels.</li><li>Expired offers are not displayed.</li><li>Offers do not prevent members from using the search features.</li></ul></td>
</tr>
<tr>
<td>SB10</td>
<td>Activity 10: Starting a Booking from a Resort Page</td>
<td>As a member, I want to book directly from a resort page so that I can search that resort's accommodation quickly.</td>
<td><ul class="charter-cell-list"><li>Add a Book Now option</li><li>Open accommodation search</li><li>Select the resort automatically</li><li>Display accommodation for that resort</li><li>Allow the member to change resorts</li></ul></td>
<td><ul class="charter-cell-list"><li>The accommodation search screen opens from the resort page.</li><li>The resort the member came from is already selected.</li><li>Only accommodation from that resort is initially displayed.</li><li>Members can select another resort.</li></ul></td>
</tr>
<tr>
<td>SB11</td>
<td>Activity 11: Filtering Accommodation by Resort and Dates</td>
<td>As a member, I want to filter accommodation by resort and dates so that I can find suitable places to stay.</td>
<td><ul class="charter-cell-list"><li>Select a resort</li><li>Set check-in and check-out dates</li><li>Keep the selected resort when dates change</li><li>Keep filters visible while scrolling</li><li>Validate the selected dates</li></ul></td>
<td><ul class="charter-cell-list"><li>Only accommodation from the selected resort is displayed.</li><li>Default dates are set according to the defined booking rules.</li><li>Changing dates keeps the selected resort.</li><li>Filters remain visible while scrolling.</li><li>Check-out must be after check-in.</li></ul></td>
</tr>
<tr>
<td>SB12</td>
<td>Activity 12: Confirming Accommodation and Member Details</td>
<td>As a member, I want my selected accommodation and personal details to appear automatically so that I can review them before booking.</td>
<td><ul class="charter-cell-list"><li>Display the selected accommodation</li><li>Load the member's personal details</li><li>Show name, identity number, email, and phone number</li><li>Link the booking to the member's account</li><li>Prevent incomplete searches from creating bookings</li></ul></td>
<td><ul class="charter-cell-list"><li>The selected accommodation and its details are displayed.</li><li>The member's saved details are filled in automatically.</li><li>The booking is linked to the correct member.</li><li>Leaving before completion does not create a booking or hold a unit.</li></ul></td>
</tr>
<tr>
<td>SB13</td>
<td>Activity 13: Choosing Booking Dates</td>
<td>As a member, I want to select check-in and check-out dates so that my booking matches my planned stay.</td>
<td><ul class="charter-cell-list"><li>Select check-in date</li><li>Select check-out date</li><li>Check accommodation availability</li><li>Prevent bookings for unavailable nights</li><li>Prevent dates in the past</li></ul></td>
<td><ul class="charter-cell-list"><li>The selected dates are saved for the booking.</li><li>Unavailable nights cannot be booked.</li><li>Check-out must be after check-in.</li><li>Check-in cannot be before the current date.</li></ul></td>
</tr>
<tr>
<td>SB14</td>
<td>Activity 14: Displaying Restaurant Menus and Promotions</td>
<td>As a guest, I want to view restaurant menus and special-occasion promotions so that I know what food and events are available at a resort.</td>
<td><ul class="charter-cell-list"><li>Add a restaurant section to the resort page</li><li>Upload standard menus</li><li>Upload special-occasion menus</li><li>Add promotional images</li><li>Display available restaurant content</li></ul></td>
<td><ul class="charter-cell-list"><li>Saved menus are displayed in the restaurant section.</li><li>Promotional images are shown to members.</li><li>A restaurant section is hidden when no restaurant content exists.</li><li>Booking restaurant tables or dinners is not included in this task.</li></ul></td>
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
        <h2 class="charter-title">Sprint 3</h2>
      </div>
      <div class="charter-index">03</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Game Content and Season Management</p>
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
<td>SB15</td>
<td>Activity 15: Managing Daily Game Content</td>
<td>As an administrator, I want to load game content for specific days so that players receive the correct content without requiring a new software release.</td>
<td><ul class="charter-cell-list"><li>Add content for a specific day</li><li>Load content for several days</li><li>Check for existing content</li><li>Confirm content replacement</li><li>Prevent changes to completed game days</li><li>Display days with and without content</li></ul></td>
<td><ul class="charter-cell-list"><li>Content is saved against the correct day.</li><li>Each day has its own content.</li><li>Existing content is replaced only after confirmation.</li><li>Content for days already played cannot be changed.</li><li>Daily content runs without a new release.</li></ul></td>
</tr>
<tr>
<td>SB16</td>
<td>Activity 16: Opening a Season</td>
<td>As an administrator, I want to open a season for a project so that members can enter it.</td>
<td><ul class="charter-cell-list"><li>Set season dates</li><li>Open a season</li><li>Allow members to enter an open season</li><li>Prevent entry when no season is open</li><li>Support multiple seasons in the same year</li></ul></td>
<td><ul class="charter-cell-list"><li>Members can enter an open season.</li><li>Members cannot enter when no season is open.</li><li>A new season can be opened after the previous season closes.</li><li>Two seasons cannot be open on the same project at the same time.</li><li>Required dates must be provided.</li></ul></td>
</tr>
<tr>
<td>SB17</td>
<td>Activity 17: Setting Season Requirements</td>
<td>As an administrator, I want to set the requirements for a season so that members know what is needed for their entries.</td>
<td><ul class="charter-cell-list"><li>Set entry categories</li><li>Set entry fees</li><li>Define entry requirements and limits</li><li>Set the closing date</li><li>Set file size limits</li><li>Display requirements before recording or uploading</li></ul></td>
<td><ul class="charter-cell-list"><li>Season requirements are saved against the correct season.</li><li>A season cannot open without required categories and a closing date.</li><li>Members see applicable limits before recording or uploading.</li><li>Files exceeding the allowed size are rejected before upload.</li></ul></td>
</tr>
<tr>
<td>SB18</td>
<td>Activity 18: Closing a Season</td>
<td>As an administrator, I want to close a season so that entries are finalised and ready for marking.</td>
<td><ul class="charter-cell-list"><li>Close an open season</li><li>Prevent new entries after closing</li><li>Prevent changes to submitted entries</li><li>Keep unfinished entries visible</li><li>Apply the closing date rules</li></ul></td>
<td><ul class="charter-cell-list"><li>A closed season does not accept new entries.</li><li>Members cannot pay for, edit, or replace entry material after closing.</li><li>Unpaid entries remain visible as unfinished.</li><li>Entries are not submitted for marking if they were not completed.</li></ul></td>
</tr>
<tr>
<td>SB19</td>
<td>Activity 19: Allocating Entries to Adjudicators</td>
<td>As an administrator, I want to allocate entries to adjudicators so that each entry can be reviewed by the correct person.</td>
<td><ul class="charter-cell-list"><li>View submitted entries</li><li>Select an adjudicator</li><li>Allocate entries for marking</li><li>Save allocation details</li><li>Prevent unauthorised access to entries</li></ul></td>
<td><ul class="charter-cell-list"><li>Entries can be allocated to an adjudicator.</li><li>Allocation details are saved.</li><li>Adjudicators can access entries allocated to them.</li><li>Entries are not made available to unrelated adjudicators.</li></ul></td>
</tr>
<tr>
<td>SB20</td>
<td>Activity 20: Viewing Submitted Entries</td>
<td>As an administrator, I want to view submitted entries so that I can monitor entries received for a season.</td>
<td><ul class="charter-cell-list"><li>Open the submitted entries list</li><li>View entry information</li><li>Identify submitted entries</li><li>Review entry status</li></ul></td>
<td><ul class="charter-cell-list"><li>Submitted entries are visible to the administrator.</li><li>Entry information and status are displayed correctly.</li><li>Entries can be reviewed for further processing.</li></ul></td>
</tr>
<tr>
<td>SB21</td>
<td>Activity 21: Managing Game Information</td>
<td>As an administrator, I want to describe what a game offers so that members understand the game before taking part.</td>
<td><ul class="charter-cell-list"><li>Enter game information</li><li>Save the game description</li><li>Display the information to members</li><li>Update the information when required</li></ul></td>
<td><ul class="charter-cell-list"><li>Game information is saved correctly.</li><li>Members can view the information about the game.</li><li>Updated information is displayed after saving.</li></ul></td>
</tr>
<tr>
<td>SB22</td>
<td>Activity 22: Setting the Counted Run Length</td>
<td>As an administrator, I want to set the run length that counts so that entries are assessed according to the correct limit.</td>
<td><ul class="charter-cell-list"><li>Set the required run length</li><li>Save the run length against the season or entry rules</li><li>Apply the limit when entries are reviewed</li></ul></td>
<td><ul class="charter-cell-list"><li>The run-length requirement is saved.</li><li>The correct limit is available when entries are assessed.</li><li>Entries can be checked against the configured requirement.</li></ul></td>
</tr>
<tr>
<td>SB23</td>
<td>Activity 23: Removing Material Held Against Entries</td>
<td>As an administrator, I want to remove material held against entries so that incorrect or unwanted material can be managed.</td>
<td><ul class="charter-cell-list"><li>View material linked to entries</li><li>Select material for removal</li><li>Remove the selected material</li><li>Check that the change is saved</li></ul></td>
<td><ul class="charter-cell-list"><li>Selected material is removed from the entry.</li><li>Unselected material remains unchanged.</li><li>The updated entry reflects the removal.</li></ul></td>
</tr>
<tr>
<td>SB24</td>
<td>Activity 24: Cancelling a Season and Returning Payments</td>
<td>As an administrator, I want to cancel a season and return payments so that members are handled correctly when a season cannot continue.</td>
<td><ul class="charter-cell-list"><li>Cancel a season</li><li>Prevent further entries</li><li>Identify affected payments</li><li>Return payments according to the cancellation process</li><li>Update the season status</li></ul></td>
<td><ul class="charter-cell-list"><li>The season is marked as cancelled.</li><li>Members cannot continue entering the cancelled season.</li><li>Affected payments are returned according to the defined rules.</li><li>The cancellation status is recorded.</li></ul></td>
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
        <h2 class="charter-title">Sprint 4</h2>
      </div>
      <div class="charter-index">04</div>
    </div>
    <div class="charter-body">
<p class="charter-note"><strong>Focus:</strong> Entry Review and Adjudication</p>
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
<td>Activity 25: Viewing Allocated Entries</td>
<td>As an adjudicator, I want to see only entries allocated to me so that I can focus on my assigned work.</td>
<td><ul class="charter-cell-list"><li>Sign in as an adjudicator</li><li>Retrieve allocated entries</li><li>Hide entries assigned to other adjudicators</li><li>Display the relevant entry information</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator sees entries allocated to them.</li><li>Entries allocated to other adjudicators are not accessible through their list.</li><li>Entry information is displayed correctly.</li></ul></td>
</tr>
<tr>
<td>SB26</td>
<td>Activity 26: Reviewing an Entry</td>
<td>As an adjudicator, I want to review an allocated entry so that I can assess the submitted work.</td>
<td><ul class="charter-cell-list"><li>Open an allocated entry</li><li>View its submitted details</li><li>Review the submitted material</li><li>Check that the entry belongs to the adjudicator's allocation</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator can open an allocated entry.</li><li>The entry's relevant details and material are available for review.</li><li>Entries outside the adjudicator's allocation cannot be reviewed.</li></ul></td>
</tr>
<tr>
<td>SB27</td>
<td>Activity 27: Taking a Recording Away to Watch</td>
<td>As an adjudicator, I want to take an entry recording away to watch so that I can review it when needed.</td>
<td><ul class="charter-cell-list"><li>Open the allocated recording</li><li>Access the recording for review</li><li>Support watching the recording away from the original screen</li><li>Keep the recording linked to the correct entry</li></ul></td>
<td><ul class="charter-cell-list"><li>The adjudicator can access the recording for review.</li><li>The recording remains linked to the correct entry.</li><li>Access is limited to the relevant allocated entry.</li></ul></td>
</tr>
<tr>
<td>SB28</td>
<td>Activity 28: Recording an Entry Outcome</td>
<td>As an adjudicator, I want to record the outcome of an entry so that the result of the review is saved.</td>
<td><ul class="charter-cell-list"><li>Review the entry</li><li>Enter the outcome</li><li>Save the outcome</li><li>Display the saved result</li><li>Prevent unauthorised changes</li></ul></td>
<td><ul class="charter-cell-list"><li>The outcome is saved against the correct entry.</li><li>The saved outcome can be viewed later.</li><li>The outcome is linked to the entry being reviewed.</li></ul></td>
</tr>
<tr>
<td>SB29</td>
<td>Activity 29: Recording Outcomes for Team Members</td>
<td>As an adjudicator, I want to record an outcome for each speaker in a team entry so that every speaker receives the correct result.</td>
<td><ul class="charter-cell-list"><li>Open a team entry</li><li>Identify each speaker</li><li>Record an outcome for each speaker</li><li>Save the outcomes against the correct speakers</li><li>Review saved outcomes</li></ul></td>
<td><ul class="charter-cell-list"><li>Each speaker can have an individual outcome recorded.</li><li>Outcomes are linked to the correct speakers and team entry.</li><li>Saved outcomes can be reviewed.</li></ul></td>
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
          <td>I joined a team that is building a mobile app for ATKV members. When I got there, the work was already moving and the sprint backlog was already written. In a fast-paced environment, I needed to understand the sprints and the tasks under them. At the end of each week, we had to make sure that all the tasks are done and they meet the acceptance criteria.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to use the sprint backlog to check the tasks that needed to be implemented and also check if there are any blockers that might prevent those tasks from being implemented. I also had to keep up with the team's pace, so that my work was ready when others needed it.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I did my own research whenever we moved to a new sprint so I could fully understand what is required. I asked the Product Owner every time I had to implement a feature so that I could implement it exactly how they wanted it. I looked only at the activities in the current sprint and worked out how much time each one would need.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The sprint backlog helped me keep pace in a fast environment. I always knew what my current focus was, so I wasted less time deciding what to do next. Checking my work against the acceptance criteria made me more careful, and it meant fewer problems were found later. It also made my progress easy to see, for me and for the team.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

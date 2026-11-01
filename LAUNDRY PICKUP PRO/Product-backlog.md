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
        <span class="charter-subtitle">Laundry Pickup Pro</span>
        <h2 class="charter-title">Backlog Items</h2>
      </div>
      <div class="charter-index">01</div>
    </div>
    <div class="charter-body">
<p class="charter-note">59 backlog items, ordered by delivery priority.</p>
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
<td>PB01</td>
<td>Problem Definition</td>
<td>Identify the problem, objectives, project scope, key problem areas, and target audience.</td>
<td>High</td>
</tr>
<tr>
<td>PB02</td>
<td>Agile Team Charter</td>
<td>Define the project vision, team values, roles, responsibilities, team commitments, and Definition of Done.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB03</td>
<td>Communication Plan</td>
<td>Select communication tools, document responsibilities, set communication schedules, and plan feedback.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB04</td>
<td>User Research</td>
<td>Prepare research questions, conduct research, distribute surveys, and identify user requirements.</td>
<td>High</td>
</tr>
<tr>
<td>PB05</td>
<td>Customer Survey</td>
<td>Create and distribute a survey to understand customer needs and expectations.</td>
<td>High</td>
</tr>
<tr>
<td>PB06</td>
<td>Summary of Research Findings</td>
<td>Analyse survey responses, identify customer needs, organise the data, and document findings.</td>
<td>High</td>
</tr>
<tr>
<td>PB07</td>
<td>Competitor Analysis</td>
<td>Identify competitors, compare services, analyse strengths and weaknesses, and identify market gaps.</td>
<td>High</td>
</tr>
<tr>
<td>PB08</td>
<td>Feasibility Study</td>
<td>Identify required resources and costs, assess project viability, and document the findings.</td>
<td>High</td>
</tr>
<tr>
<td>PB09</td>
<td>Risk Analysis</td>
<td>Identify market, financial, operational, and technical risks and plan mitigation strategies.</td>
<td>High</td>
</tr>
<tr>
<td>PB10</td>
<td>Marketing Strategy</td>
<td>Research marketing methods, select marketing channels, plan promotional campaigns, and estimate the budget.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB11</td>
<td>Value Proposition</td>
<td>Identify the unique value of Laundry PickUp Pro and its functional, emotional, financial, and time-saving benefits.</td>
<td>High</td>
</tr>
<tr>
<td>PB12</td>
<td>Requirements Document</td>
<td>Identify, validate, prioritise, and document functional and non-functional requirements.</td>
<td>High</td>
</tr>
<tr>
<td>PB13</td>
<td>Work Breakdown Structure (WBS)</td>
<td>Identify deliverables, milestones, tasks, dependencies, responsibilities, and task durations.</td>
<td>High</td>
</tr>
<tr>
<td>PB14</td>
<td>Sprint Planning</td>
<td>Define sprint goals, prioritise sprint backlog items, consider team capacity, and finalise sprint plans.</td>
<td>High</td>
</tr>
<tr>
<td>PB15</td>
<td>User Stories</td>
<td>Identify system users, write user stories, define acceptance criteria, and review the stories.</td>
<td>High</td>
</tr>
<tr>
<td>PB16</td>
<td>UML Diagrams</td>
<td>Create use case, activity, sequence, and class diagrams and review them.</td>
<td>High</td>
</tr>
<tr>
<td>PB17</td>
<td>Progress Report</td>
<td>Document achievements, completed tasks, challenges, solutions, and overall project progress.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB18</td>
<td>Business Presentation</td>
<td>Prepare PowerPoint slides covering the business overview, problem statement, target audience, and application features.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB19</td>
<td>Presentation Delivery and Feedback</td>
<td>Assign presenters, rehearse, present to the lecturer, collect feedback, and update the slides.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB20</td>
<td>Trello Board Setup and Management</td>
<td>Organise tasks and subtasks, add deadlines and priorities, track task status, and review progress.</td>
<td>High</td>
</tr>
<tr>
<td>PB21</td>
<td>Application Feature Planning</td>
<td>Brainstorm core application features, identify requirements, prioritise features, and document the final feature list.</td>
<td>High</td>
</tr>
<tr>
<td>PB22</td>
<td>Low-Fidelity Wireframes</td>
<td>Identify application screens, sketch layouts, review the designs, and make updates based on feedback.</td>
<td>High</td>
</tr>
<tr>
<td>PB23</td>
<td>High-Fidelity UI/UX Design</td>
<td>Design detailed screens, select colours, fonts and icons, maintain consistency, and improve usability.</td>
<td>High</td>
</tr>
<tr>
<td>PB24</td>
<td>Interactive Figma Prototype</td>
<td>Create a clickable prototype, add interactions, test navigation, and demonstrate the application flow.</td>
<td>High</td>
</tr>
<tr>
<td>PB25</td>
<td>Prototype Usability Testing</td>
<td>Test navigation and interactions, identify usability problems, collect feedback, and document results.</td>
<td>High</td>
</tr>
<tr>
<td>PB26</td>
<td>Prototype Demonstration</td>
<td>Demonstrate the prototype, explain the application flow, and collect lecturer feedback.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB27</td>
<td>Prototype Improvements</td>
<td>Apply feedback, improve navigation, fix usability issues, and finalise the prototype.</td>
<td>High</td>
</tr>
<tr>
<td>PB28</td>
<td>Database Planning</td>
<td>Identify entities, tables, attributes, relationships, primary keys, and foreign keys; create the database design.</td>
<td>High</td>
</tr>
<tr>
<td>PB29</td>
<td>Authentication Planning</td>
<td>Define authentication requirements, account rules, password requirements, user roles, and access levels.</td>
<td>High</td>
</tr>
<tr>
<td>PB30</td>
<td>Security Planning</td>
<td>Identify security requirements, plan personal data protection, backups, recovery, and secure payment handling.</td>
<td>High</td>
</tr>
<tr>
<td>PB31</td>
<td>Database Review and Finalisation</td>
<td>Review the database schema, ERD, relationships, and constraints; apply feedback and finalise the design.</td>
<td>High</td>
</tr>
<tr>
<td>PB32</td>
<td>Project and GitHub Setup</td>
<td>Create the GitHub repository, organise the project structure, configure dependencies, and plan Supabase integration.</td>
<td>High</td>
</tr>
<tr>
<td>PB33</td>
<td>Registration and Login Screens</td>
<td>Design screens that allow users to register and log in.</td>
<td>High</td>
</tr>
<tr>
<td>PB34</td>
<td>Landing Screen</td>
<td>Design the landing screen that introduces the application to users.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB35</td>
<td>Customer Home Screen</td>
<td>Design the customer home screen and its main navigation options.</td>
<td>High</td>
</tr>
<tr>
<td>PB36</td>
<td>Pickup and Delivery Address Screen</td>
<td>Design the screen for entering pickup and delivery addresses.</td>
<td>High</td>
</tr>
<tr>
<td>PB37</td>
<td>Customer Profile Management</td>
<td>Design the customer profile screen and allow profile information to be managed.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB38</td>
<td>Password Reset</td>
<td>Design the forgot-password and password-reset screens.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB39</td>
<td>Laundry Booking</td>
<td>Design the booking functionality for customers to arrange laundry pickup and delivery.</td>
<td>High</td>
</tr>
<tr>
<td>PB40</td>
<td>Order Details and Confirmation</td>
<td>Display order information and provide an order confirmation screen.</td>
<td>High</td>
</tr>
<tr>
<td>PB41</td>
<td>Order History</td>
<td>Design a screen where customers can view previous orders.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB42</td>
<td>Payment Functionality</td>
<td>Design the payment functionality and consider secure payment handling.</td>
<td>High</td>
</tr>
<tr>
<td>PB43</td>
<td>Live Order Tracking</td>
<td>Design the functionality for tracking an order's progress.</td>
<td>High</td>
</tr>
<tr>
<td>PB44</td>
<td>Notifications</td>
<td>Design notifications to communicate order updates to users.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB45</td>
<td>Help and Support</td>
<td>Design a help and support screen for users who need assistance.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB46</td>
<td>Driver Dashboard</td>
<td>Design the driver dashboard for viewing and managing assigned deliveries.</td>
<td>High</td>
</tr>
<tr>
<td>PB47</td>
<td>Admin Dashboard</td>
<td>Design the administration dashboard for managing the application.</td>
<td>High</td>
</tr>
<tr>
<td>PB48</td>
<td>Customer Management</td>
<td>Design the functionality for administrators to manage customer records.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB49</td>
<td>Driver Management</td>
<td>Design the functionality for administrators to manage driver records.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB50</td>
<td>Order Management</td>
<td>Design the functionality for administrators to manage laundry orders.</td>
<td>High</td>
</tr>
<tr>
<td>PB51</td>
<td>Navigation and Route Screen</td>
<td>Design the navigation and route screen for delivery activities.</td>
<td>High</td>
</tr>
<tr>
<td>PB52</td>
<td>Unit Testing</td>
<td>Test authentication, payment functionality, database operations, and navigation; record results and fix bugs.</td>
<td>High</td>
</tr>
<tr>
<td>PB53</td>
<td>System and Integration Testing</td>
<td>Test system functionality, authentication, authorisation, and frontend integration with Supabase.</td>
<td>High</td>
</tr>
<tr>
<td>PB54</td>
<td>Database Testing</td>
<td>Test real-time features, data validation, security policies, and API endpoints; document results.</td>
<td>High</td>
</tr>
<tr>
<td>PB55</td>
<td>Debugging</td>
<td>Identify and fix bugs, code issues, database errors, and API integration problems; maintain a bug log.</td>
<td>High</td>
</tr>
<tr>
<td>PB56</td>
<td>Final Testing</td>
<td>Conduct end-to-end testing, test all features and database operations, perform user acceptance testing, and assess deployment readiness.</td>
<td>High</td>
</tr>
<tr>
<td>PB57</td>
<td>Project Documentation</td>
<td>Document the system overview, objectives, architecture, database structure, and API endpoints; review and finalise the documentation.</td>
<td>Medium</td>
</tr>
<tr>
<td>PB58</td>
<td>Deployment</td>
<td>Prepare the production database, configure security and environment variables, deploy the application, and verify that it works.</td>
<td>High</td>
</tr>
<tr>
<td>PB59</td>
<td>Review and Improvements</td>
<td>Collect user feedback, identify bugs and performance issues, make improvements, and update documentation.</td>
<td>Medium</td>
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
    <p class="charter-doc-text">You can view the Product Backlog on the Trello board.</p>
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
          <td>For the Laundry Pickup Pro project, my team and I used a product backlog. It is a single list of everything the project needs. We need a product backlog because a big project is easy to get lost in. Without a product backlog, tasks get forgotten, people are unsure what to do next, and the team can waste time on the wrong things. The backlog puts the whole project in one place, so everyone can see what must be done and what matters most.</td>
        </tr>
        <tr>
          <td>Task</td>
          <td>My task was to understand how the product backlog works and use it to stay organised. I had to know what each item covered, follow the priorities, and check the backlog regularly so I always know what to work on next. I also had to make sure that important work was not left behind while I was busy with smaller things.</td>
        </tr>
        <tr>
          <td>Action</td>
          <td>I treated the backlog as my main planning tool. Before starting a task, I read its description to see exactly what it covered. This showed me what was expected, so I did not have to guess or do extra work that was not needed or required. The priorities helped me be aware of the tasks that must be done first.</td>
        </tr>
        <tr>
          <td>Result</td>
          <td>The backlog made it much easier for me to stay organised. I always knew what was done, what was next, and what mattered most. It stopped me from forgetting tasks, and it kept me from spending too much time on small things while important work was waiting. It also helped the team stay on the same page, because everyone was working from the same list. Setting priorities helped me know which tasks to do first.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<h1 style="color:#ffffff;">Sprint 1</h1>

<!-- PRODUCT BACKLOG -->
<h2 style="color:#ffffff;">Product Backlog</h2>
<table style="width:100%; border-collapse:collapse; background:#0d1117; color:#c9d1d9;">
<tr style="background:#161b22;">
<th>ID</th><th>User Story</th><th>Priority</th>
</tr>

<tr><td>US-01</td><td>User can create a new account (registration)</td><td>High</td></tr>
<tr><td>US-02</td><td>User can log into the system securely</td><td>High</td></tr>
<tr><td>US-03</td><td>System authenticates users using JWT tokens</td><td>High</td></tr>
<tr><td>US-04</td><td>User can access a personalized dashboard</td><td>High</td></tr>
<tr><td>US-05</td><td>System stores user data securely in MongoDB</td><td>High</td></tr>
<tr><td>US-06</td><td>Backend provides REST APIs</td><td>Medium</td></tr>
<tr><td>US-07</td><td>APIs tested using Postman</td><td>Medium</td></tr>
<tr><td>US-08</td><td>Dashboard displays user data dynamically</td><td>Medium</td></tr>
<tr><td>US-09</td><td>Protected routes prevent unauthorized access</td><td>High</td></tr>
<tr><td>US-10</td><td>Application UI is responsive</td><td>Medium</td></tr>
</table>

---

<!-- ACCEPTANCE CRITERIA -->
<h2 style="color:#ffffff;">Acceptance Criteria</h2>

<h3>User Registration</h3>
<ul>
<li>User enters name, email, password</li>
<li>All required fields validated</li>
<li>Password encrypted before storing</li>
<li>Data stored in MongoDB</li>
<li>Confirmation message displayed</li>
</ul>

<h3>User Login</h3>
<ul>
<li>User enters valid credentials</li>
<li>JWT token generated</li>
<li>Invalid login shows error</li>
<li>User redirected to dashboard</li>
</ul>

<h3>User Dashboard</h3>
<ul>
<li>Only authenticated users can access</li>
<li>Data fetched from database</li>
<li>Dashboard loads successfully</li>
<li>Unauthorized access blocked</li>
</ul>

---

<!-- TEST CASES -->
<h2 style="color:#ffffff;">Test Cases</h2>

<table style="width:100%; border-collapse:collapse; background:#0d1117; color:#c9d1d9;">
<tr style="background:#161b22;">
<th>Test ID</th><th>Scenario</th><th>Action</th><th>Expected Result</th>
</tr>

<tr><td>TC-01</td><td>Registration (Valid)</td><td>Enter valid data</td><td>Account created</td></tr>
<tr><td>TC-02</td><td>Registration (Invalid)</td><td>Submit empty fields</td><td>Error message shown</td></tr>
<tr><td>TC-03</td><td>Login (Valid)</td><td>Enter correct credentials</td><td>Login successful</td></tr>
<tr><td>TC-04</td><td>Login (Invalid)</td><td>Wrong password</td><td>Error displayed</td></tr>
<tr><td>TC-05</td><td>Unauthorized access</td><td>Access dashboard without login</td><td>Redirect to login</td></tr>
<tr><td>TC-06</td><td>Registration API</td><td>POST request</td><td>Data stored</td></tr>
<tr><td>TC-07</td><td>Login API</td><td>POST request</td><td>JWT token returned</td></tr>
</table>

---

<!-- COMPLETED -->
<h2 style="color:#ffffff;">Stories Completed</h2>
<ul>
<li>User registration implemented</li>
<li>JWT login system completed</li>
<li>MongoDB connected</li>
<li>User data stored</li>
<li>Dashboard created</li>
<li>Frontend connected to APIs</li>
<li>API testing done</li>
</ul>

---

<!-- NOT COMPLETED -->
<h2 style="color:#ffffff;">Stories Not Completed</h2>
<ul>
<li>Cloud deployment</li>
<li>Mobile responsiveness improvements</li>
<li>UI/UX enhancements</li>
<li>Advanced dashboard analytics</li>
</ul>

<!-- SPRINT RETROSPECTIVE -->
<h2 style="color:#ffffff;">Sprint 1 Retrospective</h2>

<table style="width:100%; border-collapse:collapse; background:#0d1117; color:#c9d1d9;">
<tr style="background:#161b22;">
<th>What Went Well</th>
<th>What Didn’t Go Well</th>
</tr>

<tr>
<td>
<ul>
<li>Authentication system implemented successfully</li>
<li>Frontend and backend integration worked correctly</li>
<li>MongoDB database connection established</li>
<li>API testing with Postman verified functionality</li>
<li>Team collaboration was effective</li>
</ul>
</td>

<td>
<ul>
<li>Some tasks took longer than expected</li>
<li>Minor bugs during API integration</li>
<li>UI improvements were delayed</li>
<li>One user story was not completed</li>
</ul>
</td>
</tr>
</table>

---

<h3 style="color:#ffffff;">Improvements for Next Sprint</h3>

<ul style="color:#c9d1d9;">
<li>Improve sprint planning and task estimation</li>
<li>Allocate more time for testing and debugging</li>
<li>Complete remaining user story</li>
<li>Improve dashboard UI and user experience</li>
<li>Maintain better communication and tracking</li>
</ul>
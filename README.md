<h1>THAI Scheme Analysis Dashboard</h1>
<p><strong>Location Focus:</strong> Nerur Village, Karur District, Tamil Nadu<br>
<strong>Context:</strong> B.Com CA Frontend Project</p>

<p>A web-based interactive dashboard designed to visualize survey data collected from <strong>120 respondents</strong> regarding the <strong>Tamil Nadu Village Habitation Improvement (THAI) Scheme</strong>. It also includes a built-in portal for citizens to submit local infrastructure complaints and feedback.</p>

<hr>

<h2>Key Metrics Highlighted</h2>
<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Total Respondents</strong></td>
      <td>120</td>
      <td>Surveyed citizens</td>
    </tr>
    <tr>
      <td><strong>Scheme Awareness</strong></td>
      <td>83%</td>
      <td>Respondents aware of the THAI scheme</td>
    </tr>
    <tr>
      <td><strong>Satisfaction Rate</strong></td>
      <td>77%</td>
      <td>Overall citizen satisfaction</td>
    </tr>
    <tr>
      <td><strong>Water Improvement</strong></td>
      <td>49%</td>
      <td>Reported improvements in water facilities</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Features &amp; Modules</h2>
<ul>
  <li><strong>Dynamic Report Selector:</strong> Interactive dropdown menu that switches visual charts for:
    <ul>
      <li>Gender Distribution (pie chart)</li>
      <li>Scheme Awareness</li>
      <li>Facilities Improved</li>
      <li>Satisfaction Analysis</li>
    </ul>
  </li>
  <li><strong>Project Overview Panel:</strong> Quick-reference summary outlining core analytical areas—Infrastructure Analysis, Citizen Satisfaction, Scheme Awareness, Demographic Insights, and Citizen Query Portal.</li>
  <li><strong>Citizen Query Portal:</strong> A functional frontend form enabling villagers to report issues directly, with fields for:
    <ul>
      <li>Name &amp; Email (required)</li>
      <li>Mobile Number</li>
      <li>Issue Type dropdown (Road Issue, Drainage Issue, Water Supply Issue, Street Light Issue, General Feedback)</li>
      <li>Detailed Message (required)</li>
    </ul>
  </li>
  <li><strong>Submitted Queries Management:</strong>
    <ul>
      <li>Displays submitted entries in a structured table (<em>Name, Type, Mobile, Message, Action</em>).</li>
      <li>Includes an <strong>Export CSV</strong> button to download submitted citizen queries for offline review or reporting.</li>
    </ul>
  </li>
</ul>

<hr>

<h2>Manual Testing &amp; Quality Assurance</h2>
<p>The dashboard was manually tested across core functional and UI areas to ensure reliable user interaction:</p>

<table>
  <thead>
    <tr>
      <th>Test ID</th>
      <th>Test Scenario</th>
      <th>Expected Result</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>TC-01</strong></td>
      <td>Select different options in the <em>Select Report</em> dropdown</td>
      <td>Chart dynamically updates to match the chosen metric (Gender Distribution, Scheme Awareness, Facilities Improved, Satisfaction Analysis)</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>TC-02</strong></td>
      <td>Submit Citizen Query form with required fields empty (<em>Name, Email, Message</em>)</td>
      <td>Form validation prevents submission and prompts the user to fill required fields</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>TC-03</strong></td>
      <td>Submit Citizen Query form with valid data</td>
      <td>New entry is immediately appended to the <em>Submitted Queries</em> table under the correct columns</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>TC-04</strong></td>
      <td>Click the <strong>Export CSV</strong> button</td>
      <td>Browser triggers a CSV file download containing all submitted query records</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>TC-05</strong></td>
      <td>Verify KPI summary cards against dataset</td>
      <td>Displays accurate figures (120 Respondents, 83% Awareness, 77% Satisfaction, 49% Water Improvement)</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>TC-06</strong></td>
      <td>Delete/Action button in <em>Submitted Queries</em> table</td>
      <td>Removes the corresponding query row cleanly from the table</td>
      <td>Pass</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Functional Testing</h2>
<p>Verifies that each individual module of the dashboard performs its intended function accurately:</p>

<table>
  <thead>
    <tr>
      <th>Test ID</th>
      <th>Module</th>
      <th>Functional Check</th>
      <th>Expected Result</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>FT-01</strong></td>
      <td>KPI Summary Cards</td>
      <td>Initial page load calculation &amp; rendering</td>
      <td>All four KPI metrics (120, 83%, 77%, 49%) render accurately</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>FT-02</strong></td>
      <td>Report Selector</td>
      <td>Switching between all 4 dropdown options</td>
      <td>Correct dataset and chart visualization render without overlap or lag</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>FT-03</strong></td>
      <td>Citizen Query Portal</td>
      <td>Email &amp; required field validation</td>
      <td>Invalid email formats or blank mandatory fields trigger validation alerts</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>FT-04</strong></td>
      <td>Citizen Query Portal</td>
      <td>Issue Type dropdown selection</td>
      <td>All 5 options (Road, Drainage, Water Supply, Street Light, General Feedback) are selectable and captured accurately</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>FT-05</strong></td>
      <td>Submitted Queries Table</td>
      <td>Record insertion and column mapping</td>
      <td>Submitted form values map accurately to <em>Name, Type, Mobile, Message</em> columns</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>FT-06</strong></td>
      <td>Export CSV</td>
      <td>CSV file generation &amp; download</td>
      <td>Exported CSV matches the exact rows currently listed in the table</td>
      <td>Pass</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Regression Testing</h2>
<p>Ensures that new changes, bug fixes, or interactions in one module do not break existing functionality across other modules:</p>

<table>
  <thead>
    <tr>
      <th>Test ID</th>
      <th>Regression Scenario</th>
      <th>Expected Result</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RT-01</strong></td>
      <td>Submitting a new citizen query while viewing different reports</td>
      <td>Query is added to the table without resetting or breaking the currently selected chart</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>RT-02</strong></td>
      <td>Deleting a row from <em>Submitted Queries</em> and then clicking <strong>Export CSV</strong></td>
      <td>Deleted row is excluded from the exported CSV and remaining rows stay intact</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>RT-03</strong></td>
      <td>Repeatedly toggling between <em>Select Report</em> options</td>
      <td>Charts re-render cleanly with no overlapping canvas elements or visual glitches</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>RT-04</strong></td>
      <td>Submitting multiple queries consecutively</td>
      <td>Each new entry appends properly without overwriting previous entries or altering KPI cards</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td><strong>RT-05</strong></td>
      <td>Checking responsive layout after adding table rows or switching charts</td>
      <td>Project Overview panel, form fields, and KPI cards remain properly aligned</td>
      <td>Pass</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Tech Stack</h2>
<ul>
  <li><strong>Frontend:</strong> HTML5, CSS3, JavaScript</li>
  <li><strong>Data Visualization:</strong> Chart.js</li>
  <li><strong>Data Export:</strong> Client-side CSV generation</li>
</ul>

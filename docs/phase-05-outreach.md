<h1>Phase 05 – Outreach Automation</h1>

<h2>1. Phase Objective</h2>
<p>
Phase 05 is responsible for executing controlled, policy-aware outbound engagement with
qualified leads. This phase operationalizes the system’s intelligence by converting
high-scoring leads into LinkedIn connection requests and follow-up messages, while
enforcing safety, compliance, and rate-limit constraints.
</p>

<p>
The objective of this phase is to maximize outreach effectiveness while minimizing
platform risk, spam behavior, and operational inconsistency.
</p>

<hr />

<h2>2. Architectural Role Within the System</h2>

<p>
Within the overall system, Phase 05 functions as:
</p>

<ul>
  <li>The <strong>execution layer</strong> of the automation pipeline</li>
  <li>The <strong>final controlled boundary</strong> between intelligence and action</li>
  <li>The <strong>state-management authority</strong> for lead engagement lifecycle</li>
</ul>

<p>
All automation prior to this phase is read-only. This is the only phase that performs
outbound actions on external platforms.
</p>

<hr />

<h2>3. Inputs and Preconditions</h2>

<h3>3.1 Required Inputs</h3>
<ul>
  <li>Lead records with completed scoring (Phase 04)</li>
  <li>Normalized lead score</li>
  <li>LinkedIn profile identifiers</li>
  <li>Outreach eligibility flags</li>
</ul>

<h3>3.2 Preconditions</h3>
<ul>
  <li>Lead must have a valid lead score</li>
  <li>Lead must not be previously contacted</li>
  <li>Outreach limits must not be exceeded</li>
  <li>Scheduler must be active</li>
</ul>

<hr />

<h2>4. High-Level Logical Flow</h2>

<ol>
  <li>Scheduled trigger initiates outreach cycle</li>
  <li>Eligible leads are retrieved from datastore</li>
  <li>Leads are sorted by priority</li>
  <li>Safety and rate-limit checks are applied</li>
  <li>Connection requests are sent</li>
  <li>Connection status is monitored</li>
  <li>Follow-up messages are sent post-connection</li>
  <li>Engagement state is persisted</li>
</ol>

<hr />

<h2>5. Outreach Sub-Phases</h2>

<p>
Phase 05 is internally divided into three execution sub-phases.
</p>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Sub-Phase</th>
      <th>Purpose</th>
      <th>Trigger Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Connection Request Execution</td>
      <td>Initiate first-touch engagement</td>
      <td>Scheduled</td>
    </tr>
    <tr>
      <td>Connection Status Monitoring</td>
      <td>Track acceptance or rejection</td>
      <td>Scheduled</td>
    </tr>
    <tr>
      <td>Post-Connection Messaging</td>
      <td>Deliver contextual follow-up message</td>
      <td>Scheduled</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>6. Node Composition and Responsibilities</h2>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Node</th>
      <th>Responsibility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Schedule Trigger</td>
      <td>Initiates outreach execution at defined intervals</td>
    </tr>
    <tr>
      <td>Read Leads</td>
      <td>Retrieves eligible leads from datastore</td>
    </tr>
    <tr>
      <td>Sort</td>
      <td>Prioritizes leads based on lead score</td>
    </tr>
    <tr>
      <td>IF (Eligibility Check)</td>
      <td>Ensures lead has not been contacted</td>
    </tr>
    <tr>
      <td>Limit</td>
      <td>Enforces daily or weekly outreach caps</td>
    </tr>
    <tr>
      <td>Loop Over Items</td>
      <td>Processes leads individually</td>
    </tr>
    <tr>
      <td>HDW Send LinkedIn Connection</td>
      <td>Sends LinkedIn connection request</td>
    </tr>
    <tr>
      <td>HDW Get LinkedIn Connections</td>
      <td>Checks connection acceptance status</td>
    </tr>
    <tr>
      <td>HDW Send LinkedIn Message</td>
      <td>Sends follow-up message after connection</td>
    </tr>
    <tr>
      <td>Wait</td>
      <td>Introduces human-like delays between actions</td>
    </tr>
    <tr>
      <td>Google Sheets (Update)</td>
      <td>Persists outreach state and timestamps</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>7. Detailed Step-by-Step Execution Flow</h2>

<h3>Step 1 – Scheduled Trigger Activation</h3>
<ul>
  <li>Scheduler initiates outreach cycle</li>
  <li>Frequency is configurable (e.g., daily or weekly)</li>
  <li>Ensures outreach occurs during controlled windows</li>
</ul>

<hr />

<h3>Step 2 – Lead Retrieval and Prioritization</h3>
<ul>
  <li>Eligible leads are read from datastore</li>
  <li>Leads are sorted in descending order of lead score</li>
  <li>Highest-value leads are processed first</li>
</ul>

<hr />

<h3>Step 3 – Eligibility and Safety Checks</h3>
<ul>
  <li>Leads already contacted are excluded</li>
  <li>Leads exceeding retry thresholds are excluded</li>
  <li>Outreach limits are enforced via limit node</li>
</ul>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Check</th>
      <th>Result</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Already Contacted</td>
      <td>Lead skipped</td>
    </tr>
    <tr>
      <td>Limit Exceeded</td>
      <td>Execution halted</td>
    </tr>
    <tr>
      <td>Eligible</td>
      <td>Proceed to outreach</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Step 4 – Connection Request Execution</h3>
<ul>
  <li>Connection request is sent to LinkedIn profile</li>
  <li>Optional personalization may be included</li>
  <li>Request timestamp is recorded</li>
</ul>

<hr />

<h3>Step 5 – Connection Status Monitoring</h3>
<ul>
  <li>Periodic scheduler checks connection status</li>
  <li>Status outcomes include:
    <ul>
      <li>Accepted</li>
      <li>Pending</li>
      <li>Rejected or expired</li>
    </ul>
  </li>
  <li>Status is persisted for each lead</li>
</ul>

<hr />

<h3>Step 6 – Post-Connection Messaging</h3>
<ul>
  <li>Only accepted connections proceed</li>
  <li>Wait node introduces delay before messaging</li>
  <li>Message is sent via LinkedIn messaging API</li>
  <li>Message timestamp is recorded</li>
</ul>

<hr />

<h2>8. Outreach State Model</h2>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>State</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Not Contacted</td>
      <td>No outreach initiated</td>
    </tr>
    <tr>
      <td>Connection Sent</td>
      <td>Connection request delivered</td>
    </tr>
    <tr>
      <td>Connected</td>
      <td>Connection accepted</td>
    </tr>
    <tr>
      <td>Message Sent</td>
      <td>Follow-up message delivered</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>9. Error Handling and Resilience</h2>

<ul>
  <li>Failures are isolated per lead</li>
  <li>Temporary LinkedIn errors trigger retries</li>
  <li>Rate-limit breaches halt execution safely</li>
  <li>State persistence prevents duplicate outreach</li>
</ul>

<hr />

<h2>10. Security, Compliance, and Platform Safety</h2>

<ul>
  <li>Strict rate-limit enforcement</li>
  <li>Human-like pacing via delays</li>
  <li>No unsolicited bulk messaging</li>
  <li>Full audit trail via datastore</li>
</ul>

<hr />

<h2>11. Architectural Importance</h2>

<p>
Phase 05 is the system’s highest-risk and highest-impact phase. Its controlled design
ensures that all intelligence gathered upstream is applied responsibly, safely, and
effectively.
</p>

<p>
This phase transforms intelligence into measurable engagement outcomes.
</p>

<hr />

<h2>12. Phase Summary</h2>

<p>
The Outreach Automation phase executes prioritized, policy-aware engagement with
qualified leads. By enforcing strict safety controls and maintaining a clear engagement
state model, it enables scalable outreach without compromising platform trust or
operational integrity.
</p>

</body>
</html>

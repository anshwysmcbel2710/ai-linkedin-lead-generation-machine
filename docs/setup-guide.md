<h1>Setup Guide</h1>

<h2>1. Purpose of This Document</h2>
<p>
This document provides a complete, step-by-step guide to installing, configuring, and
operationalizing the AI-powered LinkedIn Lead Generation and Outreach Automation system.
It is intended for engineers, operators, and solution architects responsible for deploying
the system in a development, staging, or production environment.
</p>

<p>
The guide assumes no prior knowledge of the internal workflow logic and focuses on
environment preparation, dependency configuration, workflow import, and validation.
</p>

<hr />

<h2>2. System Prerequisites</h2>

<h3>2.1 Infrastructure Requirements</h3>
<ul>
  <li>Persistent server or cloud instance capable of running n8n</li>
  <li>Stable outbound internet connectivity</li>
  <li>Ability to schedule background jobs</li>
</ul>

<h3>2.2 Software Requirements</h3>
<ul>
  <li>n8n (self-hosted or cloud-hosted)</li>
  <li>Modern web browser for workflow configuration</li>
  <li>Google Workspace account for Google Sheets</li>
</ul>

<h3>2.3 External Service Accounts</h3>
<ul>
  <li>LinkedIn account with Sales Navigator–level access (recommended)</li>
  <li>LLM provider account for AI inference</li>
  <li>Google account with permission to create and edit spreadsheets</li>
</ul>

<hr />

<h2>3. Environment Preparation</h2>

<h3>3.1 n8n Instance Setup</h3>
<ol>
  <li>Deploy n8n in the target environment (local, VM, or cloud)</li>
  <li>Ensure workflow execution and credential storage are enabled</li>
  <li>Confirm scheduler and cron functionality is active</li>
</ol>

<h3>3.2 Security Baseline</h3>
<ul>
  <li>Restrict access to the n8n editor interface</li>
  <li>Enable authentication for the n8n dashboard</li>
  <li>Ensure credential encryption is enabled</li>
</ul>

<hr />

<h2>4. Credential Configuration</h2>

<p>
All credentials must be configured directly within n8n and must never be committed
to version control.
</p>

<h3>4.1 LinkedIn Credentials</h3>
<ul>
  <li>Create LinkedIn credential entry in n8n</li>
  <li>Associate credentials with all LinkedIn-related nodes</li>
  <li>Verify read and write permissions</li>
</ul>

<h3>4.2 AI / LLM Credentials</h3>
<ul>
  <li>Create LLM provider credential in n8n</li>
  <li>Assign the credential to all AI Agent and Chat Model nodes</li>
  <li>Confirm model availability and rate limits</li>
</ul>

<h3>4.3 Google Sheets Credentials</h3>
<ul>
  <li>Create Google Sheets credential in n8n</li>
  <li>Authorize spreadsheet read/write access</li>
  <li>Associate credential with all datastore nodes</li>
</ul>

<hr />

<h2>5. Datastore (Google Sheets) Preparation</h2>

<h3>5.1 Spreadsheet Creation</h3>
<ol>
  <li>Create a new Google Spreadsheet</li>
  <li>Define a single primary worksheet for lead records</li>
  <li>Ensure consistent column naming</li>
</ol>

<h3>5.2 Required Data Fields</h3>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Category</th>
      <th>Representative Fields</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identity</td>
      <td>Lead ID, Name, LinkedIn URL, Company</td>
    </tr>
    <tr>
      <td>Enrichment</td>
      <td>Company Website, Product Summary</td>
    </tr>
    <tr>
      <td>Content Intelligence</td>
      <td>User Posts Summary, Company Posts Summary, News Summary</td>
    </tr>
    <tr>
      <td>Scoring</td>
      <td>Lead Score</td>
    </tr>
    <tr>
      <td>Outreach State</td>
      <td>Contact Requested, Connected, Message Sent</td>
    </tr>
  </tbody>
</table>

<p>
Field names must remain stable to ensure workflow compatibility.
</p>

<hr />

<h2>6. Workflow Import Procedure</h2>

<h3>6.1 Import Order</h3>
<p>
Workflows must be imported in ascending phase order to preserve dependency clarity.
</p>

<ol>
  <li>Phase 00 – Conversation Agent</li>
  <li>Phase 01 – Lead Discovery</li>
  <li>Phase 02 – Company Enrichment</li>
  <li>Phase 03 – AI Content Analysis</li>
  <li>Phase 04 – Lead Scoring</li>
  <li>Phase 05 – Outreach Automation</li>
</ol>

<h3>6.2 Post-Import Validation</h3>
<ul>
  <li>Confirm all nodes load without errors</li>
  <li>Rebind credentials where required</li>
  <li>Verify spreadsheet IDs and worksheet names</li>
</ul>

<hr />

<h2>7. Phase-by-Phase Configuration Checklist</h2>

<h3>Phase 00 – Conversation Agent</h3>
<ul>
  <li>Confirm AI model assignment</li>
  <li>Validate memory node configuration</li>
  <li>Test ICP clarification loop</li>
</ul>

<h3>Phase 01 – Lead Discovery</h3>
<ul>
  <li>Verify LinkedIn search permissions</li>
  <li>Confirm structured output validation</li>
  <li>Validate lead write operations to datastore</li>
</ul>

<h3>Phase 02 – Company Enrichment</h3>
<ul>
  <li>Confirm website extraction accuracy</li>
  <li>Validate sitemap discovery</li>
  <li>Review AI-generated summaries</li>
</ul>

<h3>Phase 03 – AI Content Analysis</h3>
<ul>
  <li>Confirm post and news retrieval</li>
  <li>Validate independent summarization streams</li>
  <li>Ensure summaries persist correctly</li>
</ul>

<h3>Phase 04 – Lead Scoring</h3>
<ul>
  <li>Confirm merge logic integrity</li>
  <li>Review scoring output format</li>
  <li>Validate idempotent scoring behavior</li>
</ul>

<h3>Phase 05 – Outreach Automation</h3>
<ul>
  <li>Review scheduler frequency</li>
  <li>Validate outreach limits</li>
  <li>Confirm state updates after actions</li>
</ul>

<hr />

<h2>8. Initial Dry Run and Validation</h2>

<h3>8.1 Dry Run Strategy</h3>
<ul>
  <li>Disable outreach actions initially</li>
  <li>Run Phases 00–04 end-to-end</li>
  <li>Inspect datastore outputs manually</li>
</ul>

<h3>8.2 Validation Criteria</h3>
<ul>
  <li>Leads discovered correctly</li>
  <li>Company summaries are accurate</li>
  <li>Content intelligence is meaningful</li>
  <li>Lead scores are consistent</li>
</ul>

<hr />

<h2>9. Production Enablement</h2>

<ol>
  <li>Enable Phase 05 schedulers</li>
  <li>Set conservative outreach limits</li>
  <li>Monitor first execution cycle</li>
  <li>Gradually scale throughput</li>
</ol>

<hr />

<h2>10. Monitoring and Maintenance</h2>

<ul>
  <li>Monitor n8n execution logs</li>
  <li>Audit Google Sheets regularly</li>
  <li>Review LinkedIn account health</li>
  <li>Adjust scoring criteria as needed</li>
</ul>

<hr />

<h2>11. Common Setup Risks and Mitigations</h2>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Risk</th>
      <th>Mitigation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Credential misconfiguration</td>
      <td>Rebind credentials post-import</td>
    </tr>
    <tr>
      <td>Sheet schema mismatch</td>
      <td>Lock column names early</td>
    </tr>
    <tr>
      <td>Over-aggressive outreach</td>
      <td>Start with strict limits</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>12. Setup Completion Criteria</h2>

<p>
The system is considered successfully set up when:
</p>

<ul>
  <li>All phases execute without errors</li>
  <li>Lead records flow end-to-end</li>
  <li>Scores are generated deterministically</li>
  <li>Outreach actions execute safely</li>
</ul>

<hr />

<h2>13. Setup Summary</h2>

<p>
This setup guide ensures the system is deployed in a controlled, secure, and reproducible
manner. By following the phased configuration and validation process, operators can
confidently run the automation in production while maintaining governance and platform
safety.
</p>

</body>
</html>

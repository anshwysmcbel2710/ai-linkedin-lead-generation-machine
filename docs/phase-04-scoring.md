<h1>Phase 04 – Lead Scoring</h1>

<h2>1. Phase Objective</h2>
<p>
Phase 04 is responsible for evaluating the overall commercial relevance and engagement
potential of each lead. This phase consolidates all previously generated intelligence and
applies AI-driven reasoning to assign a normalized lead score.
</p>

<p>
The primary objective of this phase is to convert qualitative intelligence into a
quantitative or ordinal signal that enables deterministic prioritization for outreach.
</p>

<hr />

<h2>2. Architectural Role Within the System</h2>

<p>
Within the system architecture, Phase 04 functions as:
</p>

<ul>
  <li>The <strong>decision intelligence layer</strong></li>
  <li>The <strong>bridge between analysis and execution</strong></li>
  <li>The <strong>final qualification gate</strong> before outreach automation</li>
</ul>

<p>
No outbound actions are permitted unless a lead has been evaluated and scored
in this phase.
</p>

<hr />

<h2>3. Inputs and Preconditions</h2>

<h3>3.1 Required Inputs</h3>
<ul>
  <li>Company product and business summary (Phase 02)</li>
  <li>User posts summary (Phase 03)</li>
  <li>Company posts summary (Phase 03)</li>
  <li>Company news summary (Phase 03)</li>
  <li>Unique lead identifier</li>
</ul>

<h3>3.2 Preconditions</h3>
<ul>
  <li>All enrichment and content intelligence phases completed</li>
  <li>Lead record exists in the datastore</li>
  <li>Lead score field is empty or marked for recalculation</li>
</ul>

<hr />

<h2>4. High-Level Logical Flow</h2>

<ol>
  <li>Select enriched leads requiring scoring</li>
  <li>Merge all intelligence signals into a unified context</li>
  <li>Apply AI-based evaluative reasoning</li>
  <li>Generate a normalized lead score</li>
  <li>Persist the score to the datastore</li>
</ol>

<hr />

<h2>5. Scoring Dimensions</h2>

<p>
The lead score is derived from multiple qualitative dimensions evaluated holistically
by the AI model.
</p>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Dimension</th>
      <th>Description</th>
      <th>Signal Source</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Business Fit</td>
      <td>Alignment between company offerings and target ICP</td>
      <td>Company website summary</td>
    </tr>
    <tr>
      <td>Personal Relevance</td>
      <td>Individual’s role and expressed interests</td>
      <td>User posts summary</td>
    </tr>
    <tr>
      <td>Strategic Momentum</td>
      <td>Company growth, activity, or change signals</td>
      <td>Company news summary</td>
    </tr>
    <tr>
      <td>Messaging Alignment</td>
      <td>Overlap between company messaging and solution value</td>
      <td>Company posts summary</td>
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
      <td>Merge</td>
      <td>Combines all intelligence outputs into a single evaluation context</td>
    </tr>
    <tr>
      <td>Read Leads</td>
      <td>Retrieves enriched lead records from datastore</td>
    </tr>
    <tr>
      <td>Lead Score Is Empty</td>
      <td>Ensures idempotent scoring execution</td>
    </tr>
    <tr>
      <td>Loop Over Items</td>
      <td>Processes leads individually to isolate evaluation</td>
    </tr>
    <tr>
      <td>Company Score Analysis (AI)</td>
      <td>Applies AI-driven evaluative reasoning and scoring</td>
    </tr>
    <tr>
      <td>Google Sheets (Update)</td>
      <td>Persists lead score back to datastore</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>7. Detailed Step-by-Step Execution Flow</h2>

<h3>Step 1 – Lead Selection</h3>
<ul>
  <li>Leads are read from the datastore</li>
  <li>Only leads without an existing score are selected</li>
  <li>This ensures repeatable and non-destructive execution</li>
</ul>

<hr />

<h3>Step 2 – Intelligence Merge</h3>
<ul>
  <li>All enrichment and analysis outputs are merged</li>
  <li>The merged context includes:
    <ul>
      <li>Company business summary</li>
      <li>User behavioral signals</li>
      <li>Company communication signals</li>
      <li>External momentum indicators</li>
    </ul>
  </li>
  <li>The merged dataset represents a complete lead profile</li>
</ul>

<hr />

<h3>Step 3 – AI-Based Evaluation</h3>
<ul>
  <li>The AI model receives the merged lead context</li>
  <li>Reasoning is applied across all scoring dimensions</li>
  <li>The model evaluates:
    <ul>
      <li>Likelihood of need</li>
      <li>Decision-making authority</li>
      <li>Timing and relevance</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Step 4 – Score Generation</h3>
<ul>
  <li>The AI produces a normalized lead score</li>
  <li>The score may be:
    <ul>
      <li>Numerical (e.g., 1–100)</li>
      <li>Ordinal (e.g., High / Medium / Low)</li>
    </ul>
  </li>
  <li>Scoring output is deterministic for a given input context</li>
</ul>

<hr />

<h3>Step 5 – Score Persistence</h3>
<ul>
  <li>The generated score is written to the datastore</li>
  <li>Records are updated atomically</li>
  <li>Each lead now carries a single authoritative score</li>
</ul>

<hr />

<h2>8. Output Contract</h2>

<p>
Upon completion, Phase 04 produces:
</p>

<ul>
  <li>A lead score associated with each evaluated lead</li>
  <li>A deterministic prioritization signal</li>
  <li>A gating attribute for outreach automation</li>
</ul>

<p>
This output is the sole input for Phase 05 (Outreach Automation).
</p>

<hr />

<h2>9. Error Handling and Resilience</h2>

<ul>
  <li>Failures are isolated to individual leads</li>
  <li>AI inference errors do not block other evaluations</li>
  <li>Leads without sufficient data receive conservative scores</li>
  <li>No partial updates are committed</li>
</ul>

<hr />

<h2>10. Security and Governance Considerations</h2>

<ul>
  <li>No outbound communication occurs in this phase</li>
  <li>Scoring logic is read-only with respect to external platforms</li>
  <li>All decisions are auditable via stored summaries</li>
</ul>

<hr />

<h2>11. Architectural Importance</h2>

<p>
Phase 04 transforms intelligence into actionability. It ensures that outreach resources
are allocated only to leads with verified relevance and potential impact.
</p>

<p>
This phase is the system’s primary defense against low-quality outreach and
misaligned engagement.
</p>

<hr />

<h2>12. Phase Summary</h2>

<p>
The Lead Scoring phase applies structured AI reasoning to consolidated intelligence,
producing a single, authoritative prioritization signal. It enables scalable,
data-driven outreach while preserving governance, auditability, and control.
</p>

</body>
</html>

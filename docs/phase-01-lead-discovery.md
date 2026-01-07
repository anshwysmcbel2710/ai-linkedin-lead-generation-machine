<h1>Phase 01 – Lead Discovery</h1>

<h2>1. Phase Objective</h2>
<p>
Phase 01 is responsible for transforming a validated Ideal Customer Profile (ICP) into a
concrete universe of potential leads. This phase performs automated discovery of individuals
and companies from LinkedIn by executing structured search queries derived from the ICP
defined in Phase 00.
</p>

<p>
The primary objective of this phase is to generate a clean, normalized, and deduplicated
set of raw leads that will serve as the foundation for all downstream enrichment, analysis,
scoring, and outreach operations.
</p>

<hr />

<h2>2. Architectural Role Within the System</h2>

<p>
Within the overall system architecture, Phase 01 acts as:
</p>

<ul>
  <li>The <strong>data acquisition gateway</strong> for lead discovery</li>
  <li>The <strong>boundary between intent and execution</strong></li>
  <li>The <strong>entry point for external platform interaction</strong></li>
</ul>

<p>
No enrichment, AI analysis, or outreach logic is permitted to execute unless Phase 01
successfully completes.
</p>

<hr />

<h2>3. Inputs and Preconditions</h2>

<h3>3.1 Required Inputs</h3>
<ul>
  <li>Validated ICP object from Phase 00</li>
  <li>Structured targeting dimensions, including:
    <ul>
      <li>Job titles or roles</li>
      <li>Target industries</li>
      <li>Company size ranges</li>
      <li>Geographic constraints</li>
    </ul>
  </li>
</ul>

<h3>3.2 Preconditions</h3>
<ul>
  <li>ICP completeness confirmed by Phase 00 validation gate</li>
  <li>Downstream Google Sheets datastore available</li>
  <li>LinkedIn data access configured at the workflow level</li>
</ul>

<hr />

<h2>4. High-Level Logical Flow</h2>

<ol>
  <li>Receive structured ICP definition</li>
  <li>Convert ICP into LinkedIn-compatible search filters</li>
  <li>Execute LinkedIn search query</li>
  <li>Normalize and split results</li>
  <li>Persist raw lead records</li>
  <li>Validate discovered lead entries</li>
</ol>

<hr />

<h2>5. Node Composition and Responsibilities</h2>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Node</th>
      <th>Responsibility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AI Agent: ICP → LinkedIn Search</td>
      <td>Transforms structured ICP into LinkedIn search parameters</td>
    </tr>
    <tr>
      <td>Structured Output Parser</td>
      <td>Enforces deterministic, machine-readable search filters</td>
    </tr>
    <tr>
      <td>Split Out</td>
      <td>Separates bulk search results into individual lead items</td>
    </tr>
    <tr>
      <td>HDW LinkedIn SN</td>
      <td>Executes LinkedIn Sales Navigator search queries</td>
    </tr>
    <tr>
      <td>Save New Companies</td>
      <td>Persists discovered lead records into Google Sheets</td>
    </tr>
    <tr>
      <td>Read Companies</td>
      <td>Reads existing datastore entries to prevent duplication</td>
    </tr>
    <tr>
      <td>Company Name Is Not Empty</td>
      <td>Validation gate for data integrity</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>6. Detailed Step-by-Step Execution Flow</h2>

<h3>Step 1 – ICP to Search Parameter Transformation</h3>
<ul>
  <li>The AI Agent receives the structured ICP from Phase 00</li>
  <li>Each ICP dimension is mapped to LinkedIn-supported filters</li>
  <li>Ambiguous criteria are excluded rather than inferred</li>
  <li>Search constraints are optimized to balance precision and coverage</li>
</ul>

<hr />

<h3>Step 2 – Structured Output Enforcement</h3>
<ul>
  <li>Structured Output Parser validates agent output</li>
  <li>Ensures:
    <ul>
      <li>Valid field names</li>
      <li>Expected data types</li>
      <li>Absence of free-text ambiguity</li>
    </ul>
  </li>
  <li>Prevents malformed queries from reaching LinkedIn</li>
</ul>

<hr />

<h3>Step 3 – LinkedIn Search Execution</h3>
<ul>
  <li>LinkedIn Sales Navigator query is executed</li>
  <li>Search results include:
    <ul>
      <li>Profile URN</li>
      <li>Full name</li>
      <li>Current role</li>
      <li>Company name</li>
      <li>LinkedIn profile URL</li>
    </ul>
  </li>
  <li>Results are returned as a batched response</li>
</ul>

<hr />

<h3>Step 4 – Result Normalization and Splitting</h3>
<ul>
  <li>Split Out node converts batch results into individual lead items</li>
  <li>Each lead becomes an independent execution unit</li>
  <li>This design enables:
    <ul>
      <li>Fine-grained retries</li>
      <li>Isolated error handling</li>
      <li>Scalable downstream processing</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Step 5 – Lead Persistence</h3>
<ul>
  <li>Each lead is written to Google Sheets</li>
  <li>Stored fields typically include:
    <ul>
      <li>Lead identifier (URN)</li>
      <li>Name</li>
      <li>Role</li>
      <li>Company</li>
      <li>Profile URL</li>
    </ul>
  </li>
  <li>Append-or-update logic ensures idempotency</li>
</ul>

<hr />

<h3>Step 6 – Deduplication and Validation</h3>
<ul>
  <li>Existing records are read from datastore</li>
  <li>Company name presence is validated</li>
  <li>Invalid or incomplete records are excluded</li>
</ul>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Validation Check</th>
      <th>Outcome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Company Name Present</td>
      <td>Lead accepted for enrichment</td>
    </tr>
    <tr>
      <td>Company Name Missing</td>
      <td>Lead discarded</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>7. Output Contract</h2>

<p>
Upon successful completion, Phase 01 produces:
</p>

<ul>
  <li>A normalized lead dataset stored in Google Sheets</li>
  <li>One row per discovered LinkedIn profile</li>
  <li>Guaranteed minimum metadata required for enrichment</li>
</ul>

<p>
This dataset becomes the authoritative input for Phase 02 (Company Enrichment).
</p>

<hr />

<h2>8. Error Handling and Safeguards</h2>

<ul>
  <li>Malformed ICP-derived filters are rejected before execution</li>
  <li>LinkedIn query failures do not propagate downstream</li>
  <li>Batch isolation prevents full-phase failure</li>
  <li>Invalid records are filtered early to reduce noise</li>
</ul>

<hr />

<h2>9. Compliance and Platform Safety</h2>

<ul>
  <li>No outreach actions occur in this phase</li>
  <li>No scraping beyond permitted search mechanisms</li>
  <li>Rate limits enforced implicitly by workflow design</li>
  <li>No personal data enrichment at this stage</li>
</ul>

<hr />

<h2>10. Architectural Importance</h2>

<p>
Phase 01 establishes the system’s factual foundation. Its correctness directly determines:
</p>

<ul>
  <li>Quality of enrichment</li>
  <li>Accuracy of AI analysis</li>
  <li>Effectiveness of outreach</li>
</ul>

<p>
By strictly separating discovery from intelligence and execution, the system maintains
clarity, scalability, and governance.
</p>

<hr />

<h2>11. Phase Summary</h2>

<p>
The Lead Discovery phase converts validated targeting intent into a concrete, structured
lead universe. It provides a controlled, auditable, and scalable entry point into LinkedIn
data while ensuring downstream phases operate on clean and relevant inputs.
</p>

</body>
</html>

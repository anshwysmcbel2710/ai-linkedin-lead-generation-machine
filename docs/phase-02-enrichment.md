<h1>Phase 02 – Company Enrichment</h1>

<h2>1. Phase Objective</h2>
<p>
Phase 02 is responsible for transforming raw lead records into business-aware entities by
enriching each lead with authoritative company-level intelligence. This phase focuses
exclusively on discovering, validating, and analyzing the official company website and
deriving a structured understanding of the company’s business model, offerings, and
positioning.
</p>

<p>
The output of this phase establishes foundational commercial context required for
content intelligence, lead scoring, and outreach personalization.
</p>

<hr />

<h2>2. Architectural Role Within the System</h2>

<p>
Within the overall system, Phase 02 acts as:
</p>

<ul>
  <li>The <strong>primary business intelligence layer</strong></li>
  <li>The <strong>bridge between raw discovery and semantic analysis</strong></li>
  <li>The <strong>source of truth for company offerings and value propositions</strong></li>
</ul>

<p>
No content-based analysis or scoring logic executes until company enrichment
has successfully completed.
</p>

<hr />

<h2>3. Inputs and Preconditions</h2>

<h3>3.1 Required Inputs</h3>
<ul>
  <li>Normalized lead records from Phase 01</li>
  <li>Unique lead identifiers (URN)</li>
  <li>Associated company metadata derived from LinkedIn</li>
</ul>

<h3>3.2 Preconditions</h3>
<ul>
  <li>Lead record must contain a valid company association</li>
  <li>Datastore connectivity (Google Sheets) must be available</li>
  <li>External website access must be permitted</li>
</ul>

<hr />

<h2>4. High-Level Logical Flow</h2>

<ol>
  <li>Read eligible leads from datastore</li>
  <li>Extract official company website from LinkedIn metadata</li>
  <li>Validate website availability</li>
  <li>Extract sitemap and relevant content pages</li>
  <li>Parse business-relevant website content</li>
  <li>Apply AI-driven summarization</li>
  <li>Persist structured product and business summary</li>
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
      <td>Read Companies</td>
      <td>Retrieves eligible lead records for enrichment</td>
    </tr>
    <tr>
      <td>HDW Get Company Website</td>
      <td>Extracts official website URL from LinkedIn company data</td>
    </tr>
    <tr>
      <td>Website Is Not Empty</td>
      <td>Validation gate for website presence</td>
    </tr>
    <tr>
      <td>Loop Over Items</td>
      <td>Processes companies in controlled batches</td>
    </tr>
    <tr>
      <td>Summarise Company Website (AI Agent)</td>
      <td>Coordinates sitemap discovery, parsing, and summarization</td>
    </tr>
    <tr>
      <td>HDW Site-map</td>
      <td>Discovers site structure and relevant URLs</td>
    </tr>
    <tr>
      <td>HDW Parser</td>
      <td>Extracts textual content from selected web pages</td>
    </tr>
    <tr>
      <td>Google Sheets (Update)</td>
      <td>Persists product and business summary</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>6. Detailed Step-by-Step Execution Flow</h2>

<h3>Step 1 – Lead Selection for Enrichment</h3>
<ul>
  <li>Leads are read from the datastore</li>
  <li>Only leads without existing product summaries are selected</li>
  <li>This ensures idempotent execution and prevents redundant enrichment</li>
</ul>

<hr />

<h3>Step 2 – Company Website Discovery</h3>
<ul>
  <li>Company identifiers are passed to the LinkedIn extraction node</li>
  <li>The official website URL is retrieved from company metadata</li>
  <li>The website URL is normalized and prepared for validation</li>
</ul>

<hr />

<h3>Step 3 – Website Validation Gate</h3>
<ul>
  <li>Presence of a non-empty website URL is verified</li>
  <li>Leads failing this check are excluded from enrichment</li>
  <li>This prevents unnecessary downstream processing</li>
</ul>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr>
      <th>Condition</th>
      <th>Outcome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Website Available</td>
      <td>Proceed to website analysis</td>
    </tr>
    <tr>
      <td>Website Missing</td>
      <td>Skip enrichment for this lead</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Step 4 – Batch-Oriented Processing</h3>
<ul>
  <li>Eligible companies are processed in batches</li>
  <li>Batching enables:
    <ul>
      <li>Rate control</li>
      <li>Failure isolation</li>
      <li>Scalable parallelism</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Step 5 – Sitemap Discovery</h3>
<ul>
  <li>The sitemap tool is invoked on the company website</li>
  <li>All discoverable URLs are enumerated</li>
  <li>Links are evaluated for relevance to:
    <ul>
      <li>Products</li>
      <li>Services</li>
      <li>Solutions</li>
      <li>Company overview</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Step 6 – Content Parsing</h3>
<ul>
  <li>Relevant URLs are passed to the web parser</li>
  <li>HTML content is converted into clean textual data</li>
  <li>Non-informational pages are ignored</li>
</ul>

<hr />

<h3>Step 7 – AI-Driven Website Summarization</h3>
<ul>
  <li>The AI agent coordinates the summarization workflow</li>
  <li>Extracted content is analyzed holistically</li>
  <li>The model derives:
    <ul>
      <li>Core business description</li>
      <li>Primary products or services</li>
      <li>Target market positioning</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Step 8 – Persistence of Enrichment Output</h3>
<ul>
  <li>The resulting product and business summary is written to the datastore</li>
  <li>Records are matched using unique lead identifiers</li>
  <li>Updates are performed atomically</li>
</ul>

<hr />

<h2>7. Output Contract</h2>

<p>
Upon completion, Phase 02 produces:
</p>

<ul>
  <li>A structured company product and business summary</li>
  <li>One summary per unique lead</li>
  <li>Normalized, human-readable business intelligence</li>
</ul>

<p>
This output serves as a mandatory input for Phase 03 (Content Intelligence).
</p>

<hr />

<h2>8. Error Handling and Resilience</h2>

<ul>
  <li>Website unavailability does not halt overall execution</li>
  <li>Parsing failures are isolated to individual leads</li>
  <li>Retry mechanisms are applied to transient failures</li>
  <li>Downstream phases only consume successfully enriched records</li>
</ul>

<hr />

<h2>9. Security and Governance Considerations</h2>

<ul>
  <li>Only publicly accessible website data is processed</li>
  <li>No authentication credentials are stored or exposed</li>
  <li>No personal user data is extracted during this phase</li>
  <li>Data usage is strictly informational and non-invasive</li>
</ul>

<hr />

<h2>10. Architectural Importance</h2>

<p>
Phase 02 converts anonymous company names into actionable business context.
Its correctness directly influences:
</p>

<ul>
  <li>Accuracy of AI content interpretation</li>
  <li>Quality of lead scoring decisions</li>
  <li>Relevance of outreach messaging</li>
</ul>

<p>
This phase ensures the system understands <strong>what a company does</strong>
before deciding <strong>why it matters</strong>.
</p>

<hr />

<h2>11. Phase Summary</h2>

<p>
The Company Enrichment phase establishes semantic clarity around each lead’s organization
by extracting and summarizing authoritative website data. It forms the intelligence backbone
upon which all downstream reasoning and engagement logic is built.
</p>

</body>
</html>

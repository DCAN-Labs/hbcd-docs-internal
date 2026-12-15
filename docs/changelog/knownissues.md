<style>
.wy-nav-content {
    width: 90% !important;
    max-width: 90% !important;
    flex-grow: 1 !important;
}
.compact-table-no-vertical-lines td:first-child,
.compact-table-no-vertical-lines th:first-child,
.compact-table-no-vertical-lines td:nth-child(2),
.compact-table-no-vertical-lines th:nth-child(2) {
    white-space: nowrap !important;
}
/* Known issues filter controls */
.archive-controls {
  margin: 1.5rem 0 1rem;
  padding: 1rem 1.1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: #f8f9fa;
}
.archive-controls-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: center;
}
.archive-search {
  flex: 1 1 280px;
  min-width: 220px;
}
.archive-controls input,
.archive-controls select,
.archive-controls button {
  box-sizing: border-box;
  height: 38px;
  border: 1px solid #cfd4da;
  border-radius: 5px;
  background: white;
  padding: 0 0.4rem;
  font: inherit;
  font-size: 0.9rem;
}
.archive-controls input:focus,
.archive-controls select:focus,
.archive-controls button:focus {
  outline: 2px solid rgba(25, 155, 214, 0.25);
  border-color: #199bd6;
}
.archive-controls button {
  cursor: pointer;
  font-weight: 600;
}
.archive-controls button:hover {
  background: #f1f3f5;
}
.archive-checks {
  display: flex;
  flex-wrap: wrap;
  gap: 0.9rem;
  align-items: center;
  min-height: 38px;
  padding: 0 0.25rem;
  font-size: 0.9rem;
}
.archive-checks label {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  cursor: pointer;
  user-select: none;
}
.archive-controls .archive-checks input[type="checkbox"] {
  width: 1rem;
  height: 1rem;
  padding: 0;
  margin: 0;
  cursor: pointer;
}
.archive-status {
  margin-top: 0.65rem;
  font-size: 0.85rem;
  color: #666;
}
.archive-empty {
  display: none;
  padding: 2rem 1rem;
  text-align: center;
  color: #777;
  font-size: 0.95rem;
}

@media (max-width: 700px) {
  .archive-controls-row {
    align-items: stretch;
  }
  .archive-controls input,
  .archive-controls select,
  .archive-controls button {
    width: 100%;
  }
  .archive-search {
    flex-basis: 100%;
  }
}

/* Sortable column headers */
.known-issues th[data-sort-col] {
  cursor: pointer;
  user-select: none;
  white-space: nowrap;
}
.known-issues th[data-sort-col]:hover {
  background: #f1f3f5;
}
.known-issues th[data-sort-col]::after {
  content: " \2195";
  color: #aaa;
  font-size: 0.85em;
}
.known-issues th[data-sort-dir="asc"]::after {
  content: " \25B2";
  color: #199bd6;
}
.known-issues th[data-sort-dir="desc"]::after {
  content: " \25BC";
  color: #199bd6;
}

[data-known-issue-row][hidden],
[data-known-issue-domain][hidden] {
  display: none !important;
}
</style>




# Known Issues & Updates

This page tracks issues and updates associated with the next public data release, including open known issues, pending updates, and resolved/completed items.

- **Resolution status**: Items are not marked as resolved until final review and sign-off by Workgroups/SMEs to confirm successful implementation. <span class='pill pending small'>Pending</span> indicates that an issue has been addressed by the HDCC, but still requires final sign-off.

- **Public documentation**: Issues affecting currently available releases are also documented in the public-facing [**HBCD Data Release Docs**](https://docs.hbcdstudy.org/latest/changelog/issues-updates/). Issues limited to non-public data (e.g., beta releases) are tracked internally on this page only and marked with <i class="fa-solid fa-eye-slash icon-rotate icon-small"></i> in the tables below.

- **Prior releases**: See the [Resolved Issues Archive](resolved-archive.html) for a running list of issues and updates associated with previous releases.

---

<div class="archive-controls">
  <div class="archive-controls-row">
    <input
      id="ki-search"
      class="archive-search"
      type="search"
      placeholder="Search table/topic or summary..."
    >
    <select id="ki-status-filter" aria-label="Filter by status">
      <option value="">Status</option>
      <option value="open">Open</option>
      <option value="pending">Pending</option>
      <option value="resolved">Resolved</option>
    </select>
    <select id="ki-domain">
      <option value="">Domain</option>
    </select>
    <select id="ki-target">
      <option value="">Target</option>
    </select>
    <button id="ki-reset" type="button">Clear filters</button>
  </div>
  <div id="ki-status" class="archive-status"></div>
</div>

<div id="ki-empty" class="archive-empty">No matching issues or updates found.</div>

<!-- BEGIN KNOWN_ISSUES_TABLE --><div class="known-issues" data-known-issues markdown="1">

<style>.known-issues [hidden] { display: none !important; }</style>

<p><label><input type="checkbox" autocomplete="off" onchange="const container = this.closest(&#x27;[data-known-issues]&#x27;);
container.querySelectorAll(&#x27;[data-known-issue-row][data-resolved=&quot;true&quot;]&#x27;).forEach(row =&gt; {
    row.hidden = !this.checked;
});
container.querySelectorAll(&#x27;[data-known-issue-domain]&#x27;).forEach(section =&gt; {
    section.hidden = !section.querySelector(&#x27;[data-known-issue-row]:not([hidden])&#x27;);
});
container.querySelector(&#x27;[data-known-issues-empty]&#x27;).hidden =
    !!container.querySelector(&#x27;[data-known-issue-row]:not([hidden])&#x27;);"> Show resolved issues</label></p>

<p data-known-issues-empty role="status">No issues or updates match the current filter.</p>

<div data-known-issue-domain markdown="1" hidden>

### Administrative

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Screening</td>
<td>Remove <code>adm_bm_screen</code> table. <a href='https://ucsd-actri.monday.com/item/ID-713' target='_blank'>ID-713</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Study Navigator</td>
<td>Make age-related variables more user-friendly (anchoring to EDD makes them difficult to interpret and potentially inaccurate). <a href='https://ucsd-actri.monday.com/item/ID-749' target='_blank'>ID-749</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Study Navigators</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-645' target='_blank'>ID-645</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### All Data

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Sequence Field</td>
<td>The currently included Sequence field is blank across all instruments and will be removed. <a href='https://ucsd-actri.monday.com/item/ID-110' target='_blank'>ID-110</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Sibling cohort</td>
<td>Family-level (i.e., non-child-specific) instrument fields are currently populated only for the Main Child, not sibling records (e.g., HBCD Multiple Birth – Sibling). Until resolved, users should obtain family-level values for sibling participants from the corresponding Main Child record. See the participant ID mapping in the <a href="https://hbcd-docs-private.lassoinformatics.com/#download">HBCD Private Release Notes</a>. <a href='https://ucsd-actri.monday.com/item/ID-115' target='_blank'>ID-115</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Instruction</td>
<td>The 'instruction' data dictionary element is currently blank. <a href='https://ucsd-actri.monday.com/item/ID-142' target='_blank'>ID-142</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Implausible GA</td>
<td>A small subset of participants have implausible <code>gestational_age</code> (V01 only) values for one or more instrument. Until corrected, review GA distribution to exclude outliers from analysis (should be positive and generally &lt; 45 weeks). <a href='https://ucsd-actri.monday.com/item/ID-32' target='_blank'>ID-32</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Language field</td>
<td>Back-populate <code>Language</code> field with default value of <code>English</code> for instances administered prior to 2026-10-31 (leadership approval required). <a href='https://ucsd-actri.monday.com/item/ID-757' target='_blank'>ID-757</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Identifier columns</td>
<td>Corrections to ensure consistent use of <code>participant_id</code> and <code>session_id</code> identifier fields across data. <a href='https://ucsd-actri.monday.com/item/ID-762' target='_blank'>ID-762</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Language</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-517' target='_blank'>ID-517</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Concatenation</td>
<td>MRI, EEG and Axtivity derivative concatenation run directly on the de-ID bucket instead of the re-ID bucket <a href='https://ucsd-actri.monday.com/item/ID-692' target='_blank'>ID-692</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Incorrect JSONs</td>
<td>Metadata field values were corrected for several instruments, but are not yet corrected in the JSON files. IN PARTICULAR, PLEASE CHECK <code>type_data</code> CAREFULLY as an incorrect data type may impact analyses. Impacted instruments include: <strong>APA 1/2</strong>, <strong>Bayley-4</strong>, and <strong>EEG Form-2</strong>. See details in <a href="https://hbcd-docs-internal.readthedocs.io/latest/changelog/versions/BR2X/BR21.3/#data-dictionary-updates">Release Notes</a>. <a href='https://ucsd-actri.monday.com/item/ID-83' target='_blank'>ID-83</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Behavior &amp; Child-Caregiver Interaction

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>ECHO</td>
<td>Addition of the Early Child Care and Education <a href='https://ucsd-actri.monday.com/item/ID-146' target='_blank'>ID-146</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>ecPROMIS CC</td>
<td>Set score of <code>0</code> to null for V03 participants with &lt;3 item responses (n=12) (<code>mh_cg_pms__cc__inf</code>). <a href='https://ucsd-actri.monday.com/item/ID-27' target='_blank'>ID-27</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>MAPS-TL (&lt;1yr)</td>
<td>Set score of <code>0</code> to null for participants with no item responses (n=4). <a href='https://ucsd-actri.monday.com/item/ID-30' target='_blank'>ID-30</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>MAPS-EASI</td>
<td>Merge <code>total_score</code> and <code>prorated_score</code> fields into a new <code>summary_score</code> field and remove. <a href='https://ucsd-actri.monday.com/item/ID-52' target='_blank'>ID-52</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>MCHAT</td>
<td>Move from V07a to V07 (n=4). Add dynamic filter to remove M-CHAT entries at V07a. <a href='https://ucsd-actri.monday.com/item/ID-706' target='_blank'>ID-706</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>ECBQ</td>
<td>ECBQ scores of 8 ("Does not apply") are not being labeled as missing. Summary scores are computed for sessions that have too many missing item responses (see <a href="https://docs.hbcdstudy.org/latest/instruments/bcgi/ibqr/#scoring">scoring procedures</a>). <a href='https://ucsd-actri.monday.com/item/ID-721' target='_blank'>ID-721</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>FAD</td>
<td>Set administration status to 'None' for N=14 cases with blank fields related to missing data only (incorrectly set to partial). <a href='https://ucsd-actri.monday.com/item/ID-732' target='_blank'>ID-732</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>MAPS-TL</td>
<td>Remove field <code>mh_cg_mapdb__inf_total_score_note</code>. <a href='https://ucsd-actri.monday.com/item/ID-741' target='_blank'>ID-741</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>ecPROMIS CG-Child Relationship &lt;1yr</td>
<td>Remove V03 participant with a total score of 0: score field should be blank. <a href='https://ucsd-actri.monday.com/item/ID-742' target='_blank'>ID-742</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>MAPS-EASI</td>
<td>Addition of "impaired irritability" indicator/scoring. <a href='https://ucsd-actri.monday.com/item/ID-743' target='_blank'>ID-743</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>ERICA</td>
<td>Update the ERICA Final-Derived (mh_cg_erica_3_9m_final), age and date values to derive from ERICA Administration form instead of ERICA Codes (3–9M) form. <a href='https://ucsd-actri.monday.com/item/ID-745' target='_blank'>ID-745</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>ERICA</td>
<td>Remove ERICA Codes (3-9m) and ERICA Codes (3-9m)-Reliability. <a href='https://ucsd-actri.monday.com/item/ID-752' target='_blank'>ID-752</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>MAPS-TL (Tod)</td>
<td>The data dictionary description for <code>mh_cg_mapstl__tod_036</code> is currently a duplicate of <code>037</code> and should instead read: "Have a “short fuse” (become angry quickly)”. <a href='https://ucsd-actri.monday.com/item/ID-759' target='_blank'>ID-759</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>ERICA</td>
<td>Restore data available in release 2.1, but now missing, for ERICA Codes (3-9M) (n=51) and ERICA Codes (3-9M)-Reliability (n=66). <a href='https://ucsd-actri.monday.com/item/ID-763' target='_blank'>ID-763</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>CHAOS</td>
<td>Shift item values to start with value of 1 instead of 0 for normalization. <a href='https://ucsd-actri.monday.com/item/ID-100' target='_blank'>ID-100</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>IBQ-R &amp; ECBQ</td>
<td>Shift item values to start with value of 1 instead of 0 for normalization. <a href='https://ucsd-actri.monday.com/item/ID-101' target='_blank'>ID-101</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td>Reliability codes integrated into the primary coding dataset and no longer requires manual user generation (see <a href="https://docs.hbcdstudy.org/r2.1/instruments/bcgi/erica/#data-warning">2.1 data warning</a> for details). <a href='https://ucsd-actri.monday.com/item/ID-21' target='_blank'>ID-21</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>FAD</td>
<td>N=4 V06 participants with &lt;3 item responses are incorrectly scored as <code>0</code>; set values to null prior to analysis. <a href='https://ucsd-actri.monday.com/item/ID-24' target='_blank'>ID-24</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MAPS-TL (Tod)</td>
<td>Pro-rated scoring for <code>mh_cg_mapdb__tod</code> not yet implemented; N=16 participants missing scores. <a href='https://ucsd-actri.monday.com/item/ID-26' target='_blank'>ID-26</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td>Add all age and <code>date_taken</code> fields (currently excluded due to use of coding rather than visit dates). <a href='https://ucsd-actri.monday.com/item/ID-45' target='_blank'>ID-45</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-508' target='_blank'>ID-508</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-635' target='_blank'>ID-635</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ECBQ</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-646' target='_blank'>ID-646</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MAPS-EASI</td>
<td>Addition of the MAPS-EASI- Toddler <a href='https://ucsd-actri.monday.com/item/ID-68' target='_blank'>ID-68</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MCHAT</td>
<td>Addition of the Modified Checklist for Autism in Toddlers <a href='https://ucsd-actri.monday.com/item/ID-69' target='_blank'>ID-69</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td>ERICA derived 3-9m - exclude list of fields provided by WG (<code>{con|dir|global_score|irb|irr|pos|res|soc}_*</code>). <a href='https://ucsd-actri.monday.com/item/ID-715' target='_blank'>ID-715</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ERICA</td>
<td>Update the logic to exclude REDCap surveys that are <em>in progress</em>, <em>partial</em>, or <em>none</em>. <a href='https://ucsd-actri.monday.com/item/ID-717' target='_blank'>ID-717</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MAPS-TL</td>
<td>Text entered in score fields when scores are missing moved to the corresponding <code></code>notes` fields. <a href='https://ucsd-actri.monday.com/item/ID-765' target='_blank'>ID-765</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>FAD</td>
<td>Shift item values to start with value of 1 instead of 0 for normalization. <a href='https://ucsd-actri.monday.com/item/ID-89' target='_blank'>ID-89</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MAPS-TL, ecPROMIS</td>
<td>Shift item values to start with value of 1 instead of 0 for normalization. <a href='https://ucsd-actri.monday.com/item/ID-92' target='_blank'>ID-92</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Biospecimens &amp; Omics

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Blood PEth</td>
<td>Convert values of 999 to null. Users must do this manually until resolved prior to analysis. <a href='https://ucsd-actri.monday.com/item/ID-693' target='_blank'>ID-693</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Nails</td>
<td>Update ethanol coding to discriminate 'Screen negative' from QNS <em>(Workgroup)</em>. <a href='https://ucsd-actri.monday.com/item/ID-700' target='_blank'>ID-700</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>All</td>
<td>Convert all cases where ethanol is QNS to -999 ETOH. <a href='https://ucsd-actri.monday.com/item/ID-719' target='_blank'>ID-719</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Blood/Nails</td>
<td>Change code 3 labels from "Cancelled" to "Invalid"; remove -999 from <code>c_peth_b_cat</code> levels table. <a href='https://ucsd-actri.monday.com/item/ID-739' target='_blank'>ID-739</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Blood</td>
<td>Remove <code>s_peth_b</code> (no screening test for PEth). <a href='https://ucsd-actri.monday.com/item/ID-740' target='_blank'>ID-740</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Nails</td>
<td>Nail type is <code>4</code> (Unknown) in the main results table (<code>*_nails_results</code>) and should be obtained from the specimen table (<code>*_nails_type</code>). <a href='https://ucsd-actri.monday.com/item/ID-42' target='_blank'>ID-42</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Blood PEth</td>
<td>Address site cleaning practices affecting PEth results: retain all NYU values and exclude all UMD and UFL values. <a href='https://ucsd-actri.monday.com/item/ID-44' target='_blank'>ID-44</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Nails &amp; Urine</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-506' target='_blank'>ID-506</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Nails</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-522' target='_blank'>ID-522</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Olink</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-633' target='_blank'>ID-633</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Urine</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-649' target='_blank'>ID-649</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>All</td>
<td>Push all blank codes as -999 (versus 999) to avoid confusion with actual values. <a href='https://ucsd-actri.monday.com/item/ID-718' target='_blank'>ID-718</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Demographics

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Basic Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-631' target='_blank'>ID-631</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>SU Flags</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-652' target='_blank'>ID-652</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Visit Info</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-653' target='_blank'>ID-653</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### EEG

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Age fields</td>
<td>Chronological and adjusted age fall outside of 3-9 months in N=74 V03 sessions (site entry errors); exclude age values prior to analysis. <a href='https://ucsd-actri.monday.com/item/ID-55' target='_blank'>ID-55</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>.set files</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-502' target='_blank'>ID-502</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MADE</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-527' target='_blank'>ID-527</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MADE v1.7.0</td>
<td>HBCD-MADE derivatives processed through updated version v1.7.0 <a href='https://ucsd-actri.monday.com/item/ID-655' target='_blank'>ID-655</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>HBCD ECG</td>
<td>Inaugural inclusion of ECG data processed through <a href="https://github.com/DCAN-Labs/HBCD_ECG_pipeline">HBCD ECG pipeline</a>. <a href='https://ucsd-actri.monday.com/item/ID-75' target='_blank'>ID-75</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### HBCD General

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>MAV01</td>
<td>N=14 participants have a Maternal Age at V01 of 0; exclude these values from analyses until corrected. <a href='https://ucsd-actri.monday.com/item/ID-34' target='_blank'>ID-34</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>TLFB</td>
<td>PNR data were incorrectly reported using TLFB versions 1/2 and will be updated to <a href="https://docs.hbcdstudy.org/latest/instruments/pregexp/su/tlfb/#v3">version 3 specific to PNR</a> <a href='https://ucsd-actri.monday.com/item/ID-37' target='_blank'>ID-37</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>ADI</td>
<td>ADI in Static table (<code>par_gd_stc_adi_national_prcn</code>) is present, but completely unpopulated. <a href='https://ucsd-actri.monday.com/item/ID-675' target='_blank'>ID-675</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>MAD</td>
<td>Values where DOB is not known for MAD have been blanked out to remove implausible age values. <a href='https://ucsd-actri.monday.com/item/ID-676' target='_blank'>ID-676</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>GAD</td>
<td>Values where DOB is not known for GAD have been blanked out to remove implausible age values. There are still 4 cases where GAD is below 21 weeks. These cases as well as the established range of biologically plausible values to be reviewed by SMEs <a href='https://ucsd-actri.monday.com/item/ID-677' target='_blank'>ID-677</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Dynamic Participant Info</td>
<td>Correct rolled up variables to be cumulative: ensure the rolled-over SU flags carry any V01 flag cumulatively if there is an entry at V02, regardless of where the SU flag is coming from (e.g. BioSpecimen, administered only at V01). <a href='https://ucsd-actri.monday.com/item/ID-733' target='_blank'>ID-733</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Static Participant Info</td>
<td>Correct AOU race categorization for AI/AN (currently NH-Asian). Field to be removed for Release 3.0 if not addressed. <a href='https://ucsd-actri.monday.com/item/ID-760' target='_blank'>ID-760</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Visit Info</td>
<td>Harmonize participant status and withdrawal fields <a href='https://ucsd-actri.monday.com/item/ID-79' target='_blank'>ID-79</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>All tables</td>
<td>Update Domain &amp; Source; Add visit missed and reason to Dynamic table (<code>par_gd_dyn</code>); Resolve inconsistent use of “Unknown” in derived ACS variables and exclude non-valid recruitment sites for Static table (<code>par_gd_stc</code>). <a href='https://ucsd-actri.monday.com/item/ID-106' target='_blank'>ID-106</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Cannabis flag</td>
<td>Fixed description of Rolled up cannabis flag. <a href='https://ucsd-actri.monday.com/item/ID-669' target='_blank'>ID-669</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>SU flags</td>
<td>Make substance use flags in dynamic table cumulative. <a href='https://ucsd-actri.monday.com/item/ID-671' target='_blank'>ID-671</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Static Participant Info</td>
<td>AOU race checkbox/constructed-variable inconsistency. <a href='https://ucsd-actri.monday.com/item/ID-679' target='_blank'>ID-679</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Static Participant Info</td>
<td>The <code>screen_race_multi__*</code> variables are almost entirely coded as '0' and should not be used for analysis. Users interested in race and ethnicity information should instead use the corresponding derived ACS race and ethnicity variable. Values will be corrected in a future release. <a href='https://ucsd-actri.monday.com/item/ID-81' target='_blank'>ID-81</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>FamilyPregnacyID</td>
<td><code>FamilyPregnacyID</code> added to Static table (<code>par_gd_stc_family_preg_id</code>) to denote the family pregnancy based on pregnancies tied to the biological mother. <a href='https://ucsd-actri.monday.com/item/ID-84' target='_blank'>ID-84</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### MRI

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Run ID</td>
<td>The <code>run-{X}</code> field may not reflect chronological acquisition order. While this affects both <strong>raw BIDS and derivatives</strong>, data remain internally consistent (i.e. run IDs match between raw and processed datasets). <a href='https://ucsd-actri.monday.com/item/ID-128' target='_blank'>ID-128</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>dMRI metadata</td>
<td><code>LargeDelta</code> and <code>SmallDelta</code> in the sidecars currently are set to vendor-specific values (which aren't always correct because the models have their own values) and will be updated to reflect accurate values. <a href='https://ucsd-actri.monday.com/item/ID-154' target='_blank'>ID-154</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Raw QC Metrics</td>
<td>Raw MR data QC metrics provided in the raw BIDS SCANS TSV files will be combined into a single table across participants/sessions. <a href='https://ucsd-actri.monday.com/item/ID-155' target='_blank'>ID-155</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Cook&#x27;s Distance</td>
<td>Addition Cook's distance values computed for fMRI. <a href='https://ucsd-actri.monday.com/item/ID-28' target='_blank'>ID-28</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>ReproTM</td>
<td>Addition of individual functional network maps generated with template matching via ReproTM pipeline. <a href='https://ucsd-actri.monday.com/item/ID-681' target='_blank'>ID-681</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>T1w/T2w</td>
<td>Provide information on whether a T1w, T2w, or both T1w and T2w were used for MRI processing in tabulated form. <a href='https://ucsd-actri.monday.com/item/ID-708' target='_blank'>ID-708</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Anat-only</td>
<td>Addition of processed derivatives for all MRI sessions missing functional data (with high quality anatomical data present). <a href='https://ucsd-actri.monday.com/item/ID-710' target='_blank'>ID-710</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>BME-X</td>
<td>Provide BME-X outputs for all available T1w/T2w images regardless of raw data QC (release currently only includes outputs for passing scans). <a href='https://ucsd-actri.monday.com/item/ID-738' target='_blank'>ID-738</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Scanner info</td>
<td>Add a table with scanner metadata extracted from raw BIDS JSON files for easier access. <a href='https://ucsd-actri.monday.com/item/ID-108' target='_blank'>ID-108</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>BrainSwipes</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-507' target='_blank'>ID-507</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>XCP-D</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-511' target='_blank'>ID-511</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Raw BIDS</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-512' target='_blank'>ID-512</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>fmap QC</td>
<td>Frames containing line artifacts are removed from functional raw BIDS fmap files (in cases where the fmap file passes QC and is therefore used for data processing). Removed frames are documented in the relevant field map sidecar JSONs for which frame removal occurred. Three additional raw data QC fields used to identify frames to remove are now documented in the scans TSV metadata files (see fields containing <code>line2_*</code>). Finally, impacted sessions have been reprocessed post-frame removal. <a href='https://ucsd-actri.monday.com/item/ID-59' target='_blank'>ID-59</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Source DICOMs</td>
<td>Add source DICOMs for all imaging modalities. <a href='https://ucsd-actri.monday.com/item/ID-657' target='_blank'>ID-657</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Tabulated XCP-D</td>
<td>Resolved tabulation error resulting in all 0s for tabulated XCP-D numeric fields. <a href='https://ucsd-actri.monday.com/item/ID-667' target='_blank'>ID-667</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ModelArrayIO</td>
<td>Addition of <a href="https://modelarrayio.readthedocs.io/en/latest/">ModelArray</a> outputs derived from XCP-D and QSIRecon. <a href='https://ucsd-actri.monday.com/item/ID-680' target='_blank'>ID-680</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>XCP-D</td>
<td>New XCP-D pipeline outputs (processed with version 26.2.0) and updated hashes as a result. <a href='https://ucsd-actri.monday.com/item/ID-685' target='_blank'>ID-685</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>V04/V06</td>
<td>Addition of processed V04 and V06 data with only T1w present (this is sufficient for this age range, T2w is not required). <a href='https://ucsd-actri.monday.com/item/ID-709' target='_blank'>ID-709</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ModelArrayIO</td>
<td>Final checks to confirm outputs are as expected. <a href='https://ucsd-actri.monday.com/item/ID-722' target='_blank'>ID-722</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Summary Forms</td>
<td>Fixed Sequence numbering in <code>mri_ra_chkl_data</code> to increment for <code>start_time</code> fields. <a href='https://ucsd-actri.monday.com/item/ID-73' target='_blank'>ID-73</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>QSIRecon</td>
<td>Provide tabulated QSIRecon derivatives. <a href='https://ucsd-actri.monday.com/item/ID-86' target='_blank'>ID-86</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Neurocognition &amp; Language

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>MLDS</td>
<td>Total non-parental hours/week (<code>ncl_ch_mlds_arr_hr_wk</code>) includes implausible values due to data entry errors. Exclude values &gt;168 hours from analysis. <a href='https://ucsd-actri.monday.com/item/ID-119' target='_blank'>ID-119</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Bayley</td>
<td>Remove invalid scores of <code>-9999</code>; until resolved, users should remove this participant data prior to analysis. <a href='https://ucsd-actri.monday.com/item/ID-54' target='_blank'>ID-54</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Deferred Imitation</td>
<td>Review Delay values of '0' for 'Minutes' and why Delay values are missing. <a href='https://ucsd-actri.monday.com/item/ID-712' target='_blank'>ID-712</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>VABS</td>
<td>Include item-level data/scores. <a href='https://ucsd-actri.monday.com/item/ID-731' target='_blank'>ID-731</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>SPM-2 Infant</td>
<td>Resolve bug where T-score and 'Interpretive range' are not produced for TSS raw scores of 99 or 100 (for cases where all item-level data is present and values are in range). <a href='https://ucsd-actri.monday.com/item/ID-736' target='_blank'>ID-736</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>VIA</td>
<td>Correct shadow matrix (all values currently null). <a href='https://ucsd-actri.monday.com/item/ID-737' target='_blank'>ID-737</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>SPM-2 Toddler</td>
<td>Replace values of 0 with null for items with non-responses and blank corresponding raw and t-score field values (including 'Notes' field). <a href='https://ucsd-actri.monday.com/item/ID-755' target='_blank'>ID-755</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Deferred Imitation</td>
<td>Some instances appear as ‘Complete/All’, but contain no data. Under review to address for 3.1. <a href='https://ucsd-actri.monday.com/item/ID-756' target='_blank'>ID-756</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Deferred Imitation</td>
<td>Fields <code>fev2_007</code> and <code>sev_007</code> were added on October 23, 2025, after data collection had begun. As a result, unchecked checkboxes were not captured in the data. The Shadow Matrix will be updated to include the note "Field not available at time of administration" when the form is marked "Complete/All," was administered before October 23, 2025, and the field is blank. <a href='https://ucsd-actri.monday.com/item/ID-758' target='_blank'>ID-758</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Vineland</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-503' target='_blank'>ID-503</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>MLDS</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-504' target='_blank'>ID-504</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Vineland</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-510' target='_blank'>ID-510</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Deferred Imitation</td>
<td>Addition of instrument: Deferred Imitation Task: Gong and Berry-Go-Round <a href='https://ucsd-actri.monday.com/item/ID-63' target='_blank'>ID-63</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>SPM-2</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-648' target='_blank'>ID-648</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>CDI-2</td>
<td>Addition of the MacArthur-Bates CDI-2 Language <a href='https://ucsd-actri.monday.com/item/ID-661' target='_blank'>ID-661</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Deferred Imitation</td>
<td>Exclude <code>ncl_ch_di__v06_003_length_delay</code>. <a href='https://ucsd-actri.monday.com/item/ID-728' target='_blank'>ID-728</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>SPM-2</td>
<td>Text entered in score fields when scores are missing moved to the corresponding <code></code>notes` fields. <a href='https://ucsd-actri.monday.com/item/ID-766' target='_blank'>ID-766</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>CDI</td>
<td>Percentiles incorrectly converted for N=36 cases, resulting in values &gt;100 ('Adjusted Percentile' incorrectly parsed from 'Total Produced' instead of 'Total Produced Percentile-sex (adjusted)') <a href='https://ucsd-actri.monday.com/item/ID-78' target='_blank'>ID-78</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Vineland</td>
<td>The Coping Skills, Domestic, and Written subscales are not administered at V05 because children are too young. However, for some participants, the missing reason is incorrectly coded as "Logic skipped" or "Unknown" in the shadow matrix. In addition, the age of one child is outside of the valid bounds for V05. <a href='https://ucsd-actri.monday.com/item/ID-80' target='_blank'>ID-80</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>CDI</td>
<td>Exclude open text fields. <a href='https://ucsd-actri.monday.com/item/ID-93' target='_blank'>ID-93</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>CDI</td>
<td>Include <code>total_produced_percentile_both</code> and <code>total_produced_percentile_both_adjusted</code>. <a href='https://ucsd-actri.monday.com/item/ID-95' target='_blank'>ID-95</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Novel Tech &amp; Wearable Sensors

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>GABI</td>
<td>Change <code>nt_pa_gabi_rcpt</code> to <code>nt_ch_gabi_rcpt</code> to accurately label source/respondent. <a href='https://ucsd-actri.monday.com/item/ID-704' target='_blank'>ID-704</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>GAD</td>
<td>Exclude gestational age from infant sensor questionnaires (no V01 included). <a href='https://ucsd-actri.monday.com/item/ID-705' target='_blank'>ID-705</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td></td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-102' target='_blank'>ID-102</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Axivity</td>
<td>Addition of concatenated Axivity table. <a href='https://ucsd-actri.monday.com/item/ID-58' target='_blank'>ID-58</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>GABI</td>
<td>Addition of raw BIDS data for GABI (infant heart rate). <a href='https://ucsd-actri.monday.com/item/ID-654' target='_blank'>ID-654</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>GABI</td>
<td>Exclusion of <code>setup_004_status</code> from <code>nt_pa_gabi</code> instrument (GABI setup) <a href='https://ucsd-actri.monday.com/item/ID-691' target='_blank'>ID-691</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Physical Health

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Vision Screener</td>
<td>Add more fields to <code>ph_ch_vs</code> (current release only includes completion status and overall screening results). <a href='https://ucsd-actri.monday.com/item/ID-109' target='_blank'>ID-109</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>BISQ-SF</td>
<td>Add Infant Sleep (IS) sub-scale score to <code>ph_cg_bisq</code>. <a href='https://ucsd-actri.monday.com/item/ID-134' target='_blank'>ID-134</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Medical History</td>
<td>Remove <code>ecls</code> string in the <code>ph_cg__medhist</code> instrument table name. <a href='https://ucsd-actri.monday.com/item/ID-19' target='_blank'>ID-19</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Anthropometrics</td>
<td>Add sex-specific birth weight to <code>ph_ch_anthro</code> (see <a href="https://docs.hbcdstudy.org/latest/instruments/physhealth/growth/#warning">Sex-Specific Birthweight for GA</a>). <a href='https://ucsd-actri.monday.com/item/ID-20' target='_blank'>ID-20</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Anthropometrics</td>
<td>Adjusted age contains N=303 "unknown missing" values that are also missing 'Date of Administration'. <a href='https://ucsd-actri.monday.com/item/ID-33' target='_blank'>ID-33</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Anthropometrics</td>
<td>Inclusion of <code>average_bmi</code>, <code>bmi_for_length_girls_z_score</code>, and <code>bmi_for_length_boys_z_score</code> fields. <a href='https://ucsd-actri.monday.com/item/ID-47' target='_blank'>ID-47</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Anthropometrics</td>
<td>Filter ranges will be updated to be visit-specific as current ranges allow biologically implausible values (see <a href="https://docs.hbcdstudy.org/latest/instruments/physhealth/growth/#warning">Range Checks</a>). <a href='https://ucsd-actri.monday.com/item/ID-48' target='_blank'>ID-48</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Anthropometrics</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-526' target='_blank'>ID-526</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Child Nutrition</td>
<td>Addition of the Child Nutrition Questionnaire. <a href='https://ucsd-actri.monday.com/item/ID-62' target='_blank'>ID-62</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ecPROMIS- Sleep</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-632' target='_blank'>ID-632</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ecPROMIS-PAGS</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-643' target='_blank'>ID-643</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Anthropometrics</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-650' target='_blank'>ID-650</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Med History V1</td>
<td>Addition of V06 <a href='https://ucsd-actri.monday.com/item/ID-662' target='_blank'>ID-662</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Anthropometrics</td>
<td>Convert implausible z scores outside of range +/-4 to null. <a href='https://ucsd-actri.monday.com/item/ID-673' target='_blank'>ID-673</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>PEDsQL</td>
<td>Addition of the PEDsQL <a href='https://ucsd-actri.monday.com/item/ID-70' target='_blank'>ID-70</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ecPROMIS-PAGS</td>
<td>Text entered in score fields when scores are missing moved to the corresponding notes fields. <a href='https://ucsd-actri.monday.com/item/ID-764' target='_blank'>ID-764</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Pregnancy &amp; Environmental Exposure

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Healthv2 Preg</td>
<td>The field for the date when PNV was stopped (<code>pex_bm_healthv2_preg__exp__pnv_007__01</code>) is blank, despite participants having reported stopping. <a href='https://ucsd-actri.monday.com/item/ID-137' target='_blank'>ID-137</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>Healthv2 Preg</td>
<td>Note that items about aspirin use (<code>pex_bm_healthv2_preg__exp__pnv_{011|012}</code>) are largely blank. <a href='https://ucsd-actri.monday.com/item/ID-138' target='_blank'>ID-138</a><i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>PEX Health</td>
<td>ICD codes for the <code>pex_bm_health*</code> tables are inconsistently provided, sometimes missing corresponding names/labels. For example, medication names are present for the <em>Health V1- Medications</em>, while the <em>Health V2- Pregnancy</em> instrument only has medication codes without corresponding labels. Until resolved, users can use external packages to merge ICD labels if needed: <a href="https://www.stata.com/features/overview/icd/">Stata</a>, <a href="https://hcup-us.ahrq.gov/toolssoftware/ccsr/dxccsr.jsp">SAS</a>, <a href="https://www.rdocumentation.org/packages/icd/versions/3.3">R</a> <a href='https://ucsd-actri.monday.com/item/ID-43' target='_blank'>ID-43</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>TLFB</td>
<td>Source for TLFB should be Biological Mother, not Child. <a href='https://ucsd-actri.monday.com/item/ID-683' target='_blank'>ID-683</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>ASSIST V1</td>
<td>Change data type for fields <code>pre_during__use__amount_{002 - 009}</code> from categorical to numeric. <a href='https://ucsd-actri.monday.com/item/ID-746' target='_blank'>ID-746</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>LMP Calculation</td>
<td>Review calculation of LMP and pregnancy recognition: using gestational weeks results in values that are too early. <a href='https://ucsd-actri.monday.com/item/ID-753' target='_blank'>ID-753</a><i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>EPDS</td>
<td>Inconsistent scoring: (1) item responses present, but score is null (N=1); (2) all items null, but score is <code>0</code> (N≥3). <a href='https://ucsd-actri.monday.com/item/ID-46' target='_blank'>ID-46</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>APA 1/2</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-647' target='_blank'>ID-647</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>TLFB</td>
<td>Remove emails present in <code>user_completion</code> field. <a href='https://ucsd-actri.monday.com/item/ID-684' target='_blank'>ID-684</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>ACG SU data</td>
<td>Remove ACG substance use survey data. <a href='https://ucsd-actri.monday.com/item/ID-689' target='_blank'>ID-689</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
</tbody></table>

</div>

<div data-known-issue-domain markdown="1" hidden>

### Social &amp; Environmental Determinants

<table class="compact-table-no-vertical-lines">
<thead>
<tr style="font-size: 1.1em;">
<th>Status</th><th>Table/Topic</th><th>Summary</th>
<th>BR</th></tr>
</thead>
<tbody>

<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Demographics</td>
<td>Add household roster fields capturing the sex of listed individuals (adult &amp; child tables). <a href='https://ucsd-actri.monday.com/item/ID-50' target='_blank'>ID-50</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>Demographics</td>
<td>Relationship status was inappropriately collected at V02/V03 for all cohorts and should have been restricted to cases where there was a change in caregiver (i.e. only Alternative Caregiver cohorts should have this field populated). Data for non-ACG cohorts to be excluded. <a href='https://ucsd-actri.monday.com/item/ID-53' target='_blank'>ID-53</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>TIC</td>
<td>Add Transition in Care flags. <a href='https://ucsd-actri.monday.com/item/ID-694' target='_blank'>ID-694</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>31.X</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill pending'>Pending</span></td>
<td>PROMIS</td>
<td>Update score field names to distinguish between PSS4 (0–4) and PES (1–5) scales. PSS4: <code>total_score</code> → <code>pss4_total_score</code>; PES raw score: <code>total_raw_score</code> → <code>pes_total_raw_score</code>; PES T-score: <code>scale_score</code> → <code>pes_scale_t_score</code>. <a href='https://ucsd-actri.monday.com/item/ID-735' target='_blank'>ID-735</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.4</span></td>
</tr>
<tr data-known-issue-row data-resolved="false">
<td><span class='pill open'>Open</span></td>
<td>HOME-21</td>
<td>Address skipped Data Dictionary level 2 for field <code>sed_cg_home_it_008</code>. REDCap team to review." <a href='https://ucsd-actri.monday.com/item/ID-761' target='_blank'>ID-761</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>TBD</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-159' target='_blank'>ID-159</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>eHITS</td>
<td>Participants missing all item responses are incorrectly scored as <code>0</code>; set values to null prior to analysis. <a href='https://ucsd-actri.monday.com/item/ID-38' target='_blank'>ID-38</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-505' target='_blank'>ID-505</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Child Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-509' target='_blank'>ID-509</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-523' target='_blank'>ID-523</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-524' target='_blank'>ID-524</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demo</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-525' target='_blank'>ID-525</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>C-PACEs</td>
<td> <a href='https://ucsd-actri.monday.com/item/ID-530' target='_blank'>ID-530</a><i></i></td>
<td style='text-align: center;'><span class=pill>21.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demographics</td>
<td>Roster was inappropriately collected at V02/V03 for all cohorts and should have been restricted to V02 PNRs and alternate caregiver cohorts; to be excluded. <a href='https://ucsd-actri.monday.com/item/ID-60' target='_blank'>ID-60</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Demographics</td>
<td>Addition of V6 Adult and V6 Child Demographics <a href='https://ucsd-actri.monday.com/item/ID-64' target='_blank'>ID-64</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>HOME-21</td>
<td>Emotional support subscale not calculated for V04 and V06. <a href='https://ucsd-actri.monday.com/item/ID-666' target='_blank'>ID-666</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Incarceration</td>
<td>Remove Incarceration Questionnaire (sample sizes currently too small, sensititive info included, etc.) <a href='https://ucsd-actri.monday.com/item/ID-668' target='_blank'>ID-668</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Incarceration</td>
<td>Addition of the Incarceration Questionnaire <a href='https://ucsd-actri.monday.com/item/ID-67' target='_blank'>ID-67</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.0</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>eHITS</td>
<td>Sum score of null instead of 25 in cases where all items have score of 5. <a href='https://ucsd-actri.monday.com/item/ID-670' target='_blank'>ID-670</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>Experiences w/ police</td>
<td>Remove the Experience with Police instrument. <a href='https://ucsd-actri.monday.com/item/ID-703' target='_blank'>ID-703</a><i>  <i class="fa-solid fa-eye-slash icon-rotate internal-tip" data-tooltip="Excluded from public documentation."></i></i></td>
<td style='text-align: center;'><span class=pill>30.3</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>TIC Questionnaire</td>
<td>Addition of TIC Questionnaire table <a href='https://ucsd-actri.monday.com/item/ID-71' target='_blank'>ID-71</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.1</span></td>
</tr>
<tr data-known-issue-row data-resolved="true" hidden>
<td><span class='pill resolved'>Resolved</span></td>
<td>HOME-21</td>
<td>Shift item values to start with value of 1 instead of 0 for normalization. <a href='https://ucsd-actri.monday.com/item/ID-99' target='_blank'>ID-99</a><i></i></td>
<td style='text-align: center;'><span class=pill>30.2</span></td>
</tr>
</tbody></table>

</div>

</div><!-- END KNOWN_ISSUES_TABLE -->


<script>
(function () {
  function initializeKnownIssuesFilters() {
    const search = document.getElementById("ki-search");
    const domain = document.getElementById("ki-domain");
    const target = document.getElementById("ki-target");
    const statusFilter = document.getElementById("ki-status-filter");
    const reset = document.getElementById("ki-reset");
    const countMessage = document.getElementById("ki-status");
    const empty = document.getElementById("ki-empty");
    const container = document.querySelector("[data-known-issues]");

    if (
      !search ||
      !domain ||
      !target ||
      !statusFilter ||
      !reset ||
      !container
    ) return;

    if (search.dataset.filtersInitialized === "true") return;
    search.dataset.filtersInitialized = "true";

    // Remove the separate checkbox generated by Python.
    container.querySelectorAll('input[type="checkbox"][onchange]')
      .forEach(function (checkbox) {
        const paragraph = checkbox.closest("p");

        if (
          paragraph &&
          /Show resolved (issues|items)/.test(paragraph.textContent)
        ) {
          paragraph.remove();
        }
      });

    // Use the filter box's empty message instead of Python's message.
    container.querySelectorAll("[data-known-issues-empty]")
      .forEach(function (message) {
        message.remove();
      });

    function normalize(value) {
      return String(value || "").trim().toLowerCase();
    }

    function getText(element) {
      return element
        ? element.textContent.replace(/\s+/g, " ").trim()
        : "";
    }

    function getDomainName(section) {
      const heading = section.querySelector("h3");

      if (!heading) return "";

      // Exclude permalink anchors added by MkDocs.
      const copy = heading.cloneNode(true);
      copy.querySelectorAll(".headerlink").forEach(function (anchor) {
        anchor.remove();
      });

      return getText(copy).replace(/\s*🔗$/, "");
    }

    // Natural number ordering: 30.2 sorts before 30.10.
    const collator = new Intl.Collator("en", {
      numeric: true,
      sensitivity: "base"
    });

    const sections = Array.from(
      container.querySelectorAll("[data-known-issue-domain]")
    );

    // Sort domain sections alphabetically.
    sections.sort(function (a, b) {
      return collator.compare(getDomainName(a), getDomainName(b));
    });

    sections.forEach(function (section) {
      container.appendChild(section);

      // Include hidden rows so resolved items are also sorted.
      section.querySelectorAll("table").forEach(function (table) {
        Array.from(table.tBodies).forEach(function (tbody) {
          const rows = Array.from(tbody.rows).filter(function (row) {
            return row.matches("[data-known-issue-row]");
          });

          rows.sort(function (a, b) {
            // Primary sort: Target (fourth column).
            const targetComparison = collator.compare(
              getText(a.cells[3]),
              getText(b.cells[3])
            );

            if (targetComparison !== 0) return targetComparison;

            // Secondary sort: Table/Topic (second column).
            return collator.compare(
              getText(a.cells[1]),
              getText(b.cells[1])
            );
          });

          rows.forEach(function (row) {
            tbody.appendChild(row);
          });
        });
      });
    });

    // Read Status from the first column, including its pill badge text.
    const records = Array.from(
      container.querySelectorAll("[data-known-issue-row]")
    ).map(function (row) {
      const section = row.closest("[data-known-issue-domain]");

      return {
        row: row,
        domain: section ? getDomainName(section) : "",
        target: getText(row.cells[3]),
        status: normalize(getText(row.cells[0])),
        searchText: normalize(
          getText(row.cells[1]) + " " + getText(row.cells[2])
        )
      };
    });

    // Click a column header (Status, Table/Topic, Target) to sort every
    // table by that column; click again to reverse.
    const statusRank = { open: 0, pending: 1, resolved: 2 };
    const sortColumns = { 0: "status", 1: "topic", 3: "target" };
    const allHeaders = [];

    function sortKey(row, col) {
      const text = getText(row.cells[col]);

      return col === 0
        ? (statusRank[normalize(text)] !== undefined
            ? statusRank[normalize(text)]
            : 99)
        : text;
    }

    function compareRows(a, b, col, direction) {
      const first = sortKey(a, col);
      const second = sortKey(b, col);

      let result = typeof first === "number"
        ? first - second
        : collator.compare(first, second);

      // Tie-breakers keep the order stable and sensible.
      if (result === 0 && col !== 3) {
        result = collator.compare(getText(a.cells[3]), getText(b.cells[3]));
      }
      if (result === 0 && col !== 1) {
        result = collator.compare(getText(a.cells[1]), getText(b.cells[1]));
      }

      return direction * result;
    }

    sections.forEach(function (section) {
      section.querySelectorAll("table").forEach(function (table) {
        const headerRow = table.tHead && table.tHead.rows[0];

        if (!headerRow) return;

        Object.keys(sortColumns).forEach(function (index) {
          const th = headerRow.cells[index];

          if (!th) return;

          th.setAttribute("data-sort-col", sortColumns[index]);
          th.setAttribute("role", "button");
          th.setAttribute("tabindex", "0");
          allHeaders.push(th);

          function sortBy() {
            const col = Number(index);
            const direction = th.getAttribute("data-sort-dir") === "asc"
              ? -1
              : 1;

            // Sort all tables together so the view stays consistent.
            sections.forEach(function (other) {
              other.querySelectorAll("table").forEach(function (t) {
                Array.from(t.tBodies).forEach(function (tbody) {
                  Array.from(tbody.rows)
                    .filter(function (row) {
                      return row.matches("[data-known-issue-row]");
                    })
                    .sort(function (a, b) {
                      return compareRows(a, b, col, direction);
                    })
                    .forEach(function (row) {
                      tbody.appendChild(row);
                    });
                });
              });
            });

            allHeaders.forEach(function (header) {
              header.removeAttribute("data-sort-dir");
            });

            // Mark the matching header in every table.
            allHeaders.forEach(function (header) {
              if (header.getAttribute("data-sort-col") === sortColumns[index]) {
                header.setAttribute(
                  "data-sort-dir",
                  direction === 1 ? "asc" : "desc"
                );
              }
            });
          }

          th.addEventListener("click", sortBy);
          th.addEventListener("keydown", function (event) {
            if (event.key === "Enter" || event.key === " ") {
              event.preventDefault();
              sortBy();
            }
          });
        });
      });
    });

    function populateOptions(select, values, firstLabel) {
      const selected = select.value;

      select.replaceChildren(new Option(firstLabel, ""));

      Array.from(new Set(values.filter(Boolean)))
        .sort(collator.compare)
        .forEach(function (value) {
          select.add(new Option(value, value));
        });

      if (
        Array.from(select.options).some(function (option) {
          return option.value === selected;
        })
      ) {
        select.value = selected;
      }
    }

    populateOptions(
      domain,
      records.map(function (record) {
        return record.domain;
      }),
      "Domain"
    );

    populateOptions(
      target,
      records.map(function (record) {
        return record.target;
      }),
      "Target"
    );

    function applyFilters() {
      const query = normalize(search.value);
      const selectedDomain = domain.value;
      const selectedTarget = target.value;
      const selectedStatus = normalize(statusFilter.value);

      let visibleCount = 0;

      records.forEach(function (record) {
        const matchesSearch =
          !query || record.searchText.includes(query);

        const matchesDomain =
          !selectedDomain || record.domain === selectedDomain;

        const matchesTarget =
          !selectedTarget || record.target === selectedTarget;

        const matchesStatus =
          !selectedStatus || record.status === selectedStatus;

        const visible =
          matchesSearch &&
          matchesDomain &&
          matchesTarget &&
          matchesStatus;

        record.row.hidden = !visible;

        if (visible) visibleCount++;
      });

      // Hide domain sections with no matching rows.
      sections.forEach(function (section) {
        section.hidden = !section.querySelector(
          "[data-known-issue-row]:not([hidden])"
        );
      });

      if (countMessage) {
        countMessage.textContent =
          "Showing " + visibleCount + " matching item" +
          (visibleCount === 1 ? "" : "s") + ".";
      }

      if (empty) {
        empty.style.display = visibleCount === 0 ? "block" : "none";
      }
    }

    search.addEventListener("input", applyFilters);

    [domain, target, statusFilter].forEach(function (control) {
      control.addEventListener("change", applyFilters);
    });

    reset.addEventListener("click", function () {
      search.value = "";
      domain.value = "";
      target.value = "";
      statusFilter.value = "";

      applyFilters();
    });

    applyFilters();
  }

  if (document.readyState === "loading") {
    document.addEventListener(
      "DOMContentLoaded",
      initializeKnownIssuesFilters,
      { once: true }
    );
  } else {
    initializeKnownIssuesFilters();
  }

  // Reinitialize after MkDocs Material instant navigation.
  if (typeof document$ !== "undefined") {
    document$.subscribe(initializeKnownIssuesFilters);
  }
})();
</script>



# Release 3.0 Exclusion Criteria & Filters

## General
The following are general criteria used across all beta releases associated with Release 3.0 used to determine which participants, visits, instrument records, variables, and values are included.

#### Participants
- Only CH profiles are included. Profiles with PSCID prefixes `PI`, `QI`, `XI`, or `YI` are excluded.
- Only participants with an `Active` status are included. A list of participants who withdrew consent to share data is available in the [HBCD Private Release Notes](https://hbcd-docs-private.lassoinformatics.com/#download).
- Multiple Birth and Postnatal Recruitment profiles are included selectively, based on profile cleanup procedures.
- Participants with a `Brain Rating` of `Abnormal` are excluded.
- No sites are excluded as of Release 2.0.

#### Visits
Visit completion is indicated by the status of `LaunchPad Complete`, recording that the visit has closed (LaunchPad is the interface used for completing visit assessments and entering visit data directly into the Lasso platform). Only visits marked as `LaunchPad Complete` by the applicable release cutoff date are included. Cutoff dates per release are as follows:

<table class="table-no-vertical-lines">
<thead>
<tr><th>Release</th><th>LaunchPad Complete Cutoff Date</th></tr>
</thead>
<tbody>
<tr>
<td>Releases 1.0 & 1.1</td>
<td>2024-07-01 (exceptions granted to allow manual participant inclusion or exclusion for Release 1.0 only)</td>
</tr>
<tr>
<td>Releases 2.0 & 2.1</td>
<td>2025-07-01</td>
</tr>
<tr>
<td>Release 3.0</td>
<td>2026-07-01</td>
</tr>
</tbody>
</table>

#### Instruments
The following instruments are excluded:

- Participant & RA Feedback: `adm_cg_fb`, `adm_ra_fb`
- Urgent Events & Participant Alerts: `adm_fd_urgent`, `admin_alert`

#### Variables & Values
The following variables and values are excluded:

- Informant (`informant`), Validity (`validity`), Duration (`duration`), and Window Difference (`window_difference`) fields.
- Open-text, descriptive, and line variables.
- Impossible values and extreme or outlier values identified based on defined ranges of acceptable values.
- Select item- and score-level fields, as specified for each instrument.

## BR-Specific Exclusion Criteria
The following are exclusion criteria specific to the indicated beta release:

#### BR 30.0 - 30.2
**Participants**:       
Participants are excluded when the `Examiner` field for any REDCap survey is not set to `REDCap` (indicates possible modification of data between REDCap and LORIS, or data entered directly into LORIS).

#### BR 30.3 Forward
**Instruments**:        
Individual instrument records are excluded when the `Examiner` field for a REDCap survey is not set to `REDCap` (indicates that data were either modified between REDCap and LORIS or entered directly into LORIS).

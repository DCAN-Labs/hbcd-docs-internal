# Biostatistics Workgroup Review

The following instruments potentially have inaccurate scoring for a small number of participant sessions based on final review by the Biostatistics Workgroup. All of the following issues are intended to be resolved prior to Release 3.0 and will otherwise be documented as known issues.

1. **Blank forms with a released score (usually 0). These should be NA:**
    - PSS-4: 37
    - eHITS: 19
    - ScreenQ co-viewing: 128 (content 9, frequency 4)
    - APA Level 1: 2 per domain
    - ECBQ: 2 in each of three subscales
    - ecPROMIS Caregiver-Child <1: 1 (Jen's case)

2. **Incomplete forms scored where the documentation says not to:**
    - PSS-4: 133 (README: total only when all 4 items are answered; the release sums the answered items)
    - ScreenQ (README: no summary score if data are missing): access 44, frequency 213, content 294, co-viewing 487, total 728
    - IBQ-R surgency 16, ECBQ behavioral 5 and surgency 3 (README: not computed when more than 40% of items are missing)

3. **Add scoring rules to the documentation for the following and confirm that the current calculation (in this case, sum of the answered items) is accurate:**
    - HOME-21 total: 11 *(update documentation with this or alternative intended rule)*
    - eHITS: 11 *(update documentation with this or alternative intended rule)*


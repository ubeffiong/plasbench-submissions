# Submission rules

**Status: confirmed** by the curator (@ubeffiong) on 2026-12-01, amended 2026-12-04 (consent to display; sections 6 and 7). A change to these rules is a new commit that updates this line.

## 1. What may be submitted

- Predictions of one tool, one version, on one PlasBench panel release listed in PlasBench's `cohorts/panels/`.
- Only public regression panels. Never data from a restricted or blind panel.
- One submission per pull request, as one new folder: `submissions/<panel_id>/<release>/<submission_id>/`.
- A contributor without a GitHub account sends the zip, or its Zenodo version DOI, to the curator with written permission to publish. The curator adds it,
  with an `origins/<submission_id>.json` record of where it came from. Contributors cannot add origin records.

## 2. License and right to publish

- `license` is required, and is one of `CC0-1.0` or `CC-BY-4.0`.
- By opening the pull request you state that you may publish these files under that license, including anything derived from a database or tool whose
  terms apply to them.
- `contact` or `citation` is required so others can attribute the result.

## 3. What must not be submitted

- Patient or other personal data, clinical metadata, or sequences from samples that are not part of the panel.
- Local file paths, passwords, tokens, or e-mail addresses other than your declared contact.
- Programs, scripts or containers. Nothing submitted is ever run.

Git history is permanent. Withdrawing a submission removes it from the listing; it cannot guarantee erasure of copies. If you published something you
must not have, contact the curator at once.

## 4. Limits

- At most 50 MiB per file.
- A file listed in the manifest only; empty outputs must be declared as empty predictions.
- Panels with many samples: keep to the required outputs.

## 5. Provenance

- An immutable tool source (commit, version tag or container digest), parameters, and the identity of every reference database used.
- Every panel sample has a result: completed, failed, skipped or not applicable, with a reason for the last three.

## 6. Review

The curator merges a pull request only when the `validate` check passes **and** the changes are confined to one new submission folder. The curator also
checks the license, that nothing private is included, and that the tool and parameters are described. A pull request that changes any other file is
closed: a pull request can edit the check itself, so a passing check alone is never enough.

Merged means **accepted**: complete and traceable. It does not mean the results were reproduced, that the named tool produced them, or that they are
correct. An accepted submission is listed, and is not charted or ranked. The one exception: if its submitter separately gives **display consent** (an OPBI
consent issue, see the README), OPBI may show it on dashboards and, once every published gate is met, on a leaderboard. **Publication contact** is a
separate choice and authorises contact only.

## 7. Withdrawal and correction

- Consent is withdrawn on its own, without withdrawing the submission: edit or close the OPBI consent issue.
- A merged folder is never edited. A correction is a new submission with a new ID.
- To withdraw, open an issue. The curator adds the ID to `WITHDRAWN.tsv`; the submission leaves PlasBench's listing at the next update.
- The curator may withdraw a submission that breaks these rules, or that was made against a panel release later retired.

---
title: File with the state and record the submission
audience: external
goals:
  - Download the filing package ZIP and file it in SERFF
  - Record the SERFF tracking number and dates in Adaptify
video: ""
---

# File with the state and record the submission

Do this when the filing is ready to go to the state. You file in SERFF, outside Adaptify, then record the submission in Adaptify.

## Steps

1. In **Filing Manager**, open the state's filing. Under **Filing information**, check **Filing package**.
2. When the package is **Not generated**, the helper reads "Generate once documents are complete." Generate the package when your documents are complete.

<figure markdown="span">
  ![A filing page with Filing package Not generated and the helper Generate once documents are complete](../assets/filing-manager/filing-detail.webp)
  <figcaption>When the package is <strong>Not generated</strong>, the helper reads "Generate once documents are complete."</figcaption>
</figure>

3. When the package is **Generated**, the helper reads "Package generated." Choose **View filing package**. The dialog lists the **Forms**, **Rules** and **Rates** in the filing. Files use the names `{asset}_clean.pdf`, `{asset}_redline.pdf` and `{asset}_sidebyside.pdf`, and the **Rates** group can also include a spreadsheet. Choose **Download ZIP**, or **Cancel** to close the dialog.


<figure markdown="span">
  ![The View filing package dialog, with Forms, Rules and Rates groups, Cancel and Download ZIP](../assets/filing-manager/view-filing-package.webp)
  <figcaption><strong>View filing package</strong> lists the <strong>Forms</strong>, <strong>Rules</strong> and <strong>Rates</strong> in the filing. Choose <strong>Download ZIP</strong>, or <strong>Cancel</strong> to close the dialog.</figcaption>
</figure>

4. On the **Filing** tab, in-scope forms and rules can have **Clean**, **Redline** and **Side by side**. Some in-scope forms may show only **Clean**.

<figure markdown="span">
  ![The Side by side viewer, with Before and After columns](../assets/filing-manager/side-by-side.webp)
  <figcaption>On the <strong>Filing</strong> tab, in-scope forms and rules can have <strong>Clean</strong>, <strong>Redline</strong> and <strong>Side by side</strong>.</figcaption>
</figure>
5. Outside Adaptify, upload the ZIP to SERFF and submit it. Note the SERFF tracking number.
6. Back on the filing, record the submission. When **Submission** is **Not started**, the helper reads "Manual submission." Enter the details in the table below. **Approval type** carries over from the Workbench project, and **Disposition status** stays **Pending**. See [Filing statuses and dispositions](../filing-manager/statuses.md).
7. Save. The submission shows **Pending**, with your SERFF tracking number and the date you submitted. After the submission is recorded, choose **View details** to see the saved values.

## Fields

Enter these fields when you record the submission:

| Field | Example |
|---|---|
| **Approval type** | Prior approval (carried over) |
| **Date submitted** | Pick from the calendar |
| **SERFF tracking #** | ACME-1234-2026 |
| **Req. new business date** | 12/01/2026 |
| **Req. renewal date** | 12/01/2026 |
| **State tracking #** (optional) | AL-2026-0457 |

**View details** opens the saved **Submission** page. In addition to the fields above, it shows **SERFF status**, **State status**, **Change date**, **New business date** and **Renewal date**. On that page, **Approval type** can appear as **Prior Approval**.


## Next

If the state sends an objection, see [Track objections and responses](handle-objections.md). If the state approves, go to [Record approval and archive to a new release](approve-and-archive.md).

---
title: Filing Manager overview
audience: external
goals:
  - Find every filing and see where each one stands
  - Know what's on a filing page and where each task starts
video: ""
---

# Filing Manager overview

**Filing Manager** holds your filings being prepared for submission to regulators, from the first package to approval. Each filing covers one state. Filings are created when you complete a Workbench project as Admitted. See [Complete as Admitted](../workbench/complete-project/admitted.md).

**Filing Manager** opens with the subtitle "Filings being prepared for submission to regulators."

## Find a filing

1. Select **Filing Manager** in the left navigation. The **Filings** count shows how many filings you have.
2. Use **Search filings**, **Filters**, **Sort** and **Group** to narrow the list. The default view is the list; you can switch to a grid.
3. Open a filing. You can also open one from **Active projects** on the Dashboard.

The list columns are **Filing**, **Source project**, **Owner** and **Last updated**. A filing's name comes from its project and state, for example "Filing - Personal Auto fall update (Form, Rate) (AL)". Under the name, a line shows the state and type. **Source project** values are links.

**Filters** are grouped as **Status**, **Filing type** and **Jurisdiction**. **Status** offers **Active** (selected by default) and **Archived**. **Filing type** offers **Forms**, **Rates** and **Rules**. **Group** offers **None** (selected by default) and **Jurisdiction**.

In the grid, each card shows the filing name, an **Active** chip, and a line with the state, type, owner and updated date.

<figure markdown="span">
  ![Filing Manager, with the Filings list and its search, filter, sort and group tools](../assets/filing-manager/filing-manager-list.webp)
  <figcaption>Select <strong>Filing Manager</strong> to see your filings, then use <strong>Search filings</strong>, <strong>Filters</strong>, <strong>Sort</strong> and <strong>Group</strong> to find one. The Global Admin banner is admin-only.</figcaption>
</figure>

<figure markdown="span">
  ![The Filing Manager Filters menu, with Status, Filing type and Jurisdiction groups](../assets/filing-manager/filing-manager-filters.webp)
  <figcaption>Select <strong>Filters</strong> to narrow filings by <strong>Status</strong>, <strong>Filing type</strong> and <strong>Jurisdiction</strong>. <strong>Status</strong> offers <strong>Active</strong> (selected by default) and <strong>Archived</strong>.</figcaption>
</figure>

<figure markdown="span">
  ![The Filing Manager Group menu, with None and Jurisdiction](../assets/filing-manager/filing-manager-group.webp)
  <figcaption><strong>Group</strong> offers <strong>None</strong> (selected by default) and <strong>Jurisdiction</strong>.</figcaption>
</figure>

<figure markdown="span">
  ![Filing Manager in grid view, with each filing as a card and an Active chip](../assets/filing-manager/filing-manager-grid.webp)
  <figcaption>Switch to the grid to see each filing as a card, with an <strong>Active</strong> chip and a line for the state, type and updated date.</figcaption>
</figure>

## What's on a filing page

The header shows how many path steps are ready, for example "0 of 9 ready" or "6 of 7 ready", and **Show details**. The number of steps can vary. The tabs are **Filing**, **Objections**, **Notes**, **Team** and **Activity**.

Select **Show details** to see **Jurisdiction**, **Filing type**, **Product**, **Target submission**, **Owner** and **Projects**. **Filing type** can list more than one type, for example "Form, Rule". When details are open, a ring and **Path to submission ›** open the **Path to submission** panel.

<figure markdown="span">
  ![A filing page, with Filing information, 0 of 9 ready, and Clean, Redline and Side by side on in-scope forms and rules](../assets/filing-manager/filing-detail.webp)
  <figcaption>A filing page has <strong>Filing</strong>, <strong>Objections</strong>, <strong>Notes</strong>, <strong>Team</strong> and <strong>Activity</strong> tabs. The header can show <strong>0 of 9 ready</strong> and <strong>Show details</strong>. Under <strong>Filing information</strong>, <strong>Filing package</strong> can be <strong>Not generated</strong> and <strong>Submission</strong> <strong>Not started</strong>. In-scope forms and rules can have <strong>Clean</strong>, <strong>Redline</strong> and <strong>Side by side</strong>.</figcaption>
</figure>

<figure markdown="span">
  ![A filing page with Show details open, showing Jurisdiction, Filing type, Product, Target submission, Owner, Projects and Path to submission](../assets/filing-manager/filing-detail-show-details.webp)
  <figcaption>Select <strong>Show details</strong> to see <strong>Jurisdiction</strong>, <strong>Filing type</strong>, <strong>Product</strong>, <strong>Target submission</strong>, <strong>Owner</strong> and <strong>Projects</strong>. A ring and <strong>Path to submission ›</strong> open the <strong>Path to submission</strong> panel.</figcaption>
</figure>

### Path to submission

The **Path to submission** panel lists nine steps and a **Current:** line. A **Prior Approval** chip can appear at the top. Steps can be marked **Optional** or **Offline**, and each step shows a status: **Not started**, **In progress**, **Done** or **Skipped**.

1. **Prepare Supporting Documents** — **Optional**
2. **Generate Filing Package**
3. **Upload Package** — **Offline** until it's done
4. **Record Initial Submission**
5. **Waiting for State Approval** — **Offline** until it's done
6. **Objection Handling** — **Optional**
7. **Awaiting State Review** — **Optional** and **Offline**
8. **Update Disposition**
9. **Archive Filing**

Optional steps you skip may not count in the "N of M ready" total. For what each status means, see [Filing statuses and dispositions](statuses.md).

<figure markdown="span">
  ![The Path to submission panel, with nine steps, a Current line, Prior Approval, and Optional and Offline marks](../assets/filing-manager/path-to-submission.webp)
  <figcaption>The <strong>Path to submission</strong> panel lists nine steps and a <strong>Current:</strong> line. A <strong>Prior Approval</strong> chip can appear at the top. Steps can be marked <strong>Optional</strong> or <strong>Offline</strong>.</figcaption>
</figure>

### Filing information

| Area | When it shows | What you can do |
|---|---|---|
| **Filing package** | **Not generated**, with the helper "Generate once documents are complete." | Generate the package when your documents are complete. |
| **Filing package** | **Generated**, with the helper "Package generated." | Choose **View filing package**. |
| **Submission** | **Not started**, with the helper "Manual submission." | Record the submission when you're ready. |
| **Submission** | A disposition such as **Approved**, with the SERFF tracking number and submitted date. | Choose **View details**. |

**View filing package** previews the package contents and lets you **Download ZIP**. The dialog groups **Forms**, **Rules** and **Rates**. Files use the names `{asset}_clean.pdf`, `{asset}_redline.pdf` and `{asset}_sidebyside.pdf`. The **Rates** group can also include a spreadsheet. You can also **Cancel**.

<figure markdown="span">
  ![The View filing package dialog, with Forms, Rules and Rates groups, Cancel and Download ZIP](../assets/filing-manager/view-filing-package.webp)
  <figcaption><strong>View filing package</strong> previews the package contents, grouped as <strong>Forms</strong>, <strong>Rules</strong> and <strong>Rates</strong>, and lets you <strong>Download ZIP</strong>.</figcaption>
</figure>

**View details** opens the saved **Submission** page. It shows **Approval type** (for example **Prior Approval**), **Disposition status**, **Change date**, **SERFF status**, **State status**, **Date submitted**, **SERFF tracking #**, **State tracking #**, **Req. renewal date**, **Req. new business date**, **New business date** and **Renewal date**.

<figure markdown="span">
  ![The Submission page, with Approval type Prior Approval, Disposition status Approved and the other saved submission fields](../assets/filing-manager/submission-details.webp)
  <figcaption><strong>View details</strong> opens the saved <strong>Submission</strong> page, including <strong>Approval type</strong>, <strong>Disposition status</strong> and <strong>Date submitted</strong>.</figcaption>
</figure>

On the **Filing** tab, **Forms** and **Rules** list in-scope assets from the related project, with a count such as **1 in scope**. Many rows have **Clean**, **Redline** and **Side by side**. Some in-scope forms may show only **Clean**. **Side by side** opens a viewer with **Before** and **After** columns. Forms can also show an **Update** chip. **Supporting documents** lists supporting documents on the filing.

<figure markdown="span">
  ![A filing page with Filing package Generated, View filing package, Submission Approved, View details, and some forms showing only Clean](../assets/filing-manager/filing-detail-generated.webp)
  <figcaption>When the filing package is <strong>Generated</strong>, choose <strong>View filing package</strong>. After a submission is recorded, choose <strong>View details</strong>. Some in-scope forms may show only <strong>Clean</strong>.</figcaption>
</figure>

<figure markdown="span">
  ![The Side by side viewer, with Before and After columns](../assets/filing-manager/side-by-side.webp)
  <figcaption><strong>Side by side</strong> opens a viewer with <strong>Before</strong> and <strong>After</strong> columns.</figcaption>
</figure>

<figure markdown="span">
  ![The Supporting documents section on a filing page](../assets/filing-manager/filing-supporting-documents.webp)
  <figcaption><strong>Supporting documents</strong> lists supporting documents on the filing.</figcaption>
</figure>

### The other tabs

- **Objections** lists the state's objections and your responses. When there are none, the tab reads "No objections received."
- **Notes** has a note field with the placeholder "Add a note... Type @ to mention someone", plus **Attach file** and **Post note**.
- **Team** lists **Member** and **Role**. Use **+ Add member** to add someone.
- **Activity** is a feed of events on the filing, such as creating the filing or removing a supporting document.

<figure markdown="span">
  ![The Objections tab on a filing, reading No objections received](../assets/filing-manager/filing-objections.webp)
  <figcaption>On the <strong>Objections</strong> tab, an empty filing reads "No objections received."</figcaption>
</figure>

<figure markdown="span">
  ![The Notes tab on a filing, with the Add a note field, Attach file and Post note](../assets/filing-manager/filing-notes.webp)
  <figcaption><strong>Notes</strong> has a note field with the placeholder "Add a note... Type @ to mention someone", plus <strong>Attach file</strong> and <strong>Post note</strong>.</figcaption>
</figure>

<figure markdown="span">
  ![The Team tab on a filing, with Member, Role and Add member](../assets/filing-manager/filing-team.webp)
  <figcaption><strong>Team</strong> lists <strong>Member</strong> and <strong>Role</strong>. Use <strong>+ Add member</strong> to add someone.</figcaption>
</figure>

<figure markdown="span">
  ![The Activity tab on a filing, with a feed of events such as creating the filing](../assets/filing-manager/filing-activity.webp)
  <figcaption><strong>Activity</strong> is a feed of events on the filing, such as creating the filing or removing a supporting document.</figcaption>
</figure>

### When a filing can't be archived

A filing can show the banner **This filing can't be archived**. That happens when the state got a later release from another project after this filing was created, and archiving would overwrite it. The banner tells you to contact support to reconcile this filing. The **Archive** action is then unavailable, even if **Path to submission** is on **Archive Filing**.

<figure markdown="span">
  ![The Path to submission panel with Archive Filing as the current step, and the This filing can't be archived banner](../assets/filing-manager/path-to-submission-approved.webp)
  <figcaption>When the current step is <strong>Archive Filing</strong>, you can finish the filing if archive is available. If the banner <strong>This filing can't be archived</strong> appears, contact support to reconcile this filing.</figcaption>
</figure>

## Where each task starts

| Task | Start with |
|---|---|
| Preview or download the filing package (ZIP) for the state | **View filing package**, when the package is **Generated** |
| Review the recorded submission | **View details**, when a submission has been recorded |
| See the state's objections | **Objections** tab |
| Record the state's decision | The **Submission** status, then **View details** |
| Close the filing and create the new release | **Archive Filing** in **Path to submission**, when archive is available |

The [Release to New Release](../release-to-new-release/index.md) guide covers each task step by step. For what each status means, see [Filing statuses and dispositions](statuses.md).

!!! note "Each state moves on its own"
    Each filing is submitted, approved and archived separately. One state can reach its new release while another is still answering an objection.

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

## What's on a filing page

The header shows how many path steps are ready, for example "0 of 9 ready" or "6 of 7 ready", and **Show details**. The number of steps can vary. The tabs are **Filing**, **Objections**, **Notes**, **Team** and **Activity**.

Select **Show details** to see **Jurisdiction**, **Filing type**, **Product**, **Target submission**, **Owner** and **Projects**. **Filing type** can list more than one type, for example "Form, Rule". When details are open, a ring and **Path to submission ›** open the **Path to submission** panel.

<figure markdown="span">
  ![A filing page, with Filing information, Rules and Clean, Redline and Side by side](../assets/filing-manager/filing-detail.webp)
  <figcaption>A filing page has <strong>Filing</strong>, <strong>Objections</strong>, <strong>Notes</strong>, <strong>Team</strong> and <strong>Activity</strong> tabs. Under <strong>Filing information</strong> you can view the filing package and submission. In-scope forms and rules can have <strong>Clean</strong>, <strong>Redline</strong> and <strong>Side by side</strong>; some forms show only <strong>Clean</strong>.</figcaption>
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

### Filing information

| Area | When it shows | What you can do |
|---|---|---|
| **Filing package** | **Not generated**, with the helper "Generate once documents are complete." | Generate the package when your documents are complete. |
| **Filing package** | **Generated**, with the helper "Package generated." | Choose **View filing package**. |
| **Submission** | **Not started**, with the helper "Manual submission." | Record the submission when you're ready. |
| **Submission** | A disposition such as **Approved**, with the SERFF tracking number and submitted date. | Choose **View details**. |

**View filing package** previews the package contents and lets you **Download ZIP**. The dialog groups **Forms**, **Rules** and **Rates**. Files use the names `{asset}_clean.pdf`, `{asset}_redline.pdf` and `{asset}_sidebyside.pdf`. The **Rates** group can also include a spreadsheet. You can also **Cancel**.

**View details** opens the saved **Submission** page. It shows **Approval type** (for example **Prior Approval**), **Disposition status**, **Change date**, **SERFF status**, **State status**, **Date submitted**, **SERFF tracking #**, **State tracking #**, **Req. renewal date**, **Req. new business date**, **New business date** and **Renewal date**.

On the **Filing** tab, **Forms** and **Rules** list in-scope assets from the related project, with a count such as **1 in scope**. Many rows have **Clean**, **Redline** and **Side by side**. Some in-scope forms may show only **Clean**. **Side by side** opens a viewer with **Before** and **After** columns. Forms can also show an **Update** chip. **Supporting documents** lists supporting documents on the filing.

### The other tabs

- **Objections** lists the state's objections and your responses. When there are none, the tab reads "No objections received."
- **Notes** has a note field with the placeholder "Add a note... Type @ to mention someone", plus **Attach file** and **Post note**.
- **Team** lists **Member** and **Role**. Use **+ Add member** to add someone.
- **Activity** is a feed of events on the filing, such as creating the filing or removing a supporting document.

### When a filing can't be archived

A filing can show the banner **This filing can't be archived**. That happens when the state got a later release from another project after this filing was created, and archiving would overwrite it. The banner tells you to contact support to reconcile this filing. The **Archive** action is then unavailable, even if **Path to submission** is on **Archive Filing**.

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

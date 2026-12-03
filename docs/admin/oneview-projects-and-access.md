---
title: OneView projects and access
audience: internal
goals:
  - Create a OneView project and set its conditions and members
  - Find User access and assignment and Role management
  - Know which OneView actions are for administrators
video: ""
---

# OneView projects and access

!!! note "For administrators"
    These screens are in **System Administration**. They appear for administrators. On OneView itself, **Add filing**, **Upload SERFF PDFs**, **Edit** and **Delete** also appear for administrators.

OneView projects decide which filings each group of users sees, and who is in each project. People in no project see all of the company's filings; people in projects see only those projects, one at a time.

## Open OneView projects

1. In the left navigation, under **Administration**, open **System Administration**.
2. Choose **OneView projects**.

The list has a **New project** button and these columns: **Project**, **Conditions**, **Members**, **Updated**.

## New project

Select **New project**. The page heading is **New project**. A filing is in the project when it meets every condition. People in the project see only its filings.

- **Name**, under **Project**
- **Conditions.** The empty state reads "No conditions: the project covers all of the company's filings." Select **Add condition** to add a row: **Field**, **Operator** (**Is** or **Is not**) and **Values (any of)**.
- **Members**, labelled "People in this project." Helper text reads: "Anyone in no project of this company sees all of its filings."

Then **Cancel** or **Save**.

Condition fields you can choose: **Analyst**, **Close date**, **Comments**, **Company**, **Company tracking #**, **Description**, **Line of business**, **NB eff date**, **Project name**, **Project number**, **RB eff date**, **Reviewer**, **SERFF #**, **State**, **State filing #**, **Status**, **Submit date**, **Type**.

## User access and assignment

In **System Administration**, open **User access and assignment**. Roles and record filters are granted to user groups. Direct grants on a user are exceptions.

- **User groups** tab, with **New group**. Columns: **Group**, **Description**, **Record filter**, **Members**, **Assignment**.
- **Users** tab, with **Add user**. Columns: **User**, **Status**, **Title**, **Groups**, **Direct grants**, **Products**.

## Role management

In **System Administration**, open **Role management**. Two OneView roles are listed there:

- **OneView Customer User:** filings, all filing detail tabs, attachments, libraries, export.
- **OneView Company Admin:** everything a customer user has, plus editing and deleting filings of cut-over groups.

## Next

- [OneView](../oneview/index.md)
- [Sign in and Org Setup](../get-started/sign-in.md)

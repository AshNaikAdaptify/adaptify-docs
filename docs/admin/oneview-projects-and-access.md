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

<figure markdown="span">
  ![The System Administration hub, with cards including OneView projects, User access and assignment and Role management](../assets/admin/system-administration.webp)
  <figcaption><strong>System Administration</strong> is under Administration in the left navigation. It is admin-only. Open <strong>OneView projects</strong>, <strong>User access and assignment</strong> or <strong>Role management</strong> from here.</figcaption>
</figure>

2. Choose **OneView projects**.

<figure markdown="span">
  ![The OneView projects list, with Project, Conditions, Members and Updated columns and a New project button](../assets/admin/oneview-projects.webp)
  <figcaption>The <strong>OneView projects</strong> list shows each project's conditions and members. Select <strong>New project</strong> to add one. This page is admin-only.</figcaption>
</figure>

The list has a **New project** button and these columns: **Project**, **Conditions**, **Members**, **Updated**.

## New project

Select **New project**. The page heading is **New project**. A filing is in the project when it meets every condition. People in the project see only its filings.

- **Name**, under **Project**
- **Conditions.** The empty state reads "No conditions: the project covers all of the company's filings." Select **Add condition** to add a row: **Field**, **Operator** (**Is** or **Is not**) and **Values (any of)**.
- **Members**, labelled "People in this project." Helper text reads: "Anyone in no project of this company sees all of its filings."

Then **Cancel** or **Save**.

<figure markdown="span">
  ![The New project page, with Name, Conditions, Members, Cancel and Save](../assets/admin/oneview-project-new.webp)
  <figcaption>On <strong>New project</strong>, enter a <strong>Name</strong>, add conditions if you want to limit which filings are in the project, then add <strong>Members</strong> and <strong>Save</strong>.</figcaption>
</figure>
<figure markdown="span">
  ![The condition Field list on New project, including State, Line of business and SERFF #](../assets/admin/oneview-project-conditions.webp)
  <figcaption>Select <strong>Add condition</strong>, then choose a <strong>Field</strong> such as <strong>State</strong> or <strong>Line of business</strong>, an <strong>Operator</strong> and <strong>Values (any of)</strong>.</figcaption>
</figure>
Condition fields you can choose: **Analyst**, **Close date**, **Comments**, **Company**, **Company tracking #**, **Description**, **Line of business**, **NB eff date**, **Project name**, **Project number**, **RB eff date**, **Reviewer**, **SERFF #**, **State**, **State filing #**, **Status**, **Submit date**, **Type**.

## User access and assignment

In **System Administration**, open **User access and assignment**. Roles and record filters are granted to user groups. Direct grants on a user are exceptions.

- **User groups** tab, with **New group**. Columns: **Group**, **Description**, **Record filter**, **Members**, **Assignment**.
- **Users** tab, with **Add user**. Columns: **User**, **Status**, **Title**, **Groups**, **Direct grants**, **Products**.

<figure markdown="span">
  ![The User groups tab of User access and assignment, with Group, Description, Record filter, Members and Assignment](../assets/admin/user-access-groups.webp)
  <figcaption>The <strong>User groups</strong> tab lists each group, its record filter and whether assignment is on. <strong>New group</strong> is at the top right. This page is admin-only.</figcaption>
</figure>

<figure markdown="span">
  ![The Users tab of User access and assignment, with Status, Title, Groups, Direct grants and Products](../assets/admin/user-access-users.webp)
  <figcaption>The <strong>Users</strong> tab lists each person's status, title, groups and product access. <strong>Add user</strong> is at the top right.</figcaption>
</figure>

## Role management

In **System Administration**, open **Role management**. Two OneView roles are listed there:

- **OneView Customer User:** filings, all filing detail tabs, attachments, libraries, export.
- **OneView Company Admin:** everything a customer user has, plus editing and deleting filings of cut-over groups.

<figure markdown="span">
  ![Role management, listing OneView Customer User, OneView Company Admin and other roles](../assets/admin/role-management.webp)
  <figcaption><strong>Role management</strong> is where <strong>OneView Customer User</strong> and <strong>OneView Company Admin</strong> are defined, along with other custom roles. This page is admin-only.</figcaption>
</figure>

## Next

- [OneView](../oneview/index.md)
- [Sign in and Org Setup](../get-started/sign-in.md)

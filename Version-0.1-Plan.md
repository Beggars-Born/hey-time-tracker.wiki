For a v0.1 release/milestone of this app, users should be able to:

- View a table with the following columns:
  - Start
  - End
  - Duration
  - Duration (float)
  - Billable
  - Billed (dependent on status of Billable)
  - Category
  - Sprint
  - Client
  - Notes
- Filter that table according to Date, Client, Category or Sprint.
- Import Hey!'s time tracking CSV file without adding duplicate entries.
- Delete the entire database.
- Edit and/or update fields in the table inline as appropriate. ("As appropriate": times and dates should not be editable, I don't think.) 
- View _one_ report, **Total Hours**, filterable by (AND):
  - Date
  - Client

Basic unit tests should be included before release.

What's **not** included in this release:
- Charts (charts are not the same thing as reports)
- Tags
- The ability to add, delete or split individual rows of the main table

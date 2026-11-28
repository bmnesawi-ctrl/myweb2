# Smart Student Attendance Management System
Static app (HTML/CSS/ES modules) for GitHub Pages. Two modes:
- **Local demo** (default): IndexedDB in this browser only. Use Settings > Export backup.
- **Cloud**: Supabase with login + row-level security.

## Attendance statuses
Each student can be marked **Present (P)**, **Absent (A)** or **Leave (L)** (excused).
- Students left unmarked are saved as Absent.
- Leave is **not** counted in the attendance %: `% = Present / (Present + Absent)`.
- Old saved data and old backup files (present/absent only) load automatically.

## Files
```
index.html  style.css  app.js  config.js
sql/schema.sql            fresh Supabase install
sql/migration_leave.sql   upgrade an existing Supabase database to support Leave
```

## Supabase setup
1. Create a project; run `sql/schema.sql` in the SQL editor.
   - **Already have a database from the previous version?** Run `sql/migration_leave.sql` once instead (keeps your records).
2. Auth > Users: add each instructor; then `insert into instructors values('<user uuid>');`. Disable public sign-ups.
3. Put the project URL and **anon** key in `config.js`. Never use the service_role key.

## GitHub Pages
Push to a repo > Settings > Pages > deploy from `main` / root. Do not commit real student data.

## Excel import
Columns: `Student ID` (optional), `Name`/`الاسم`. Sheets named like a department are auto-assigned; others use the selected department.

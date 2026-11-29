# SimBizz NoteNest

**A local-first workspace for notes, documents, databases, tasks and ideas.**

SimBizz NoteNest brings writing, planning and information management into one calm workspace. Create nested pages, work with structured content blocks, organise records in multiple database views, and keep your information portable. Work locally in your browser or connect your own Supabase project for cloud sync and collaboration.

**GitHub Pages URL (after publishing is enabled):** https://simbizz-services.github.io/simbizz-notenest/  
**Repository:** https://github.com/SimBizz-Services/simbizz-notenest  
**Cloud setup:** [docs/CLOUD_SETUP.md](docs/CLOUD_SETUP.md)  
**Owner:** [SimBizz](https://github.com/SimBizz-Services)

## What you can do

### Write and organise
- Create pages and nested subpages with icons, tags, favourites and trash.
- Write with paragraphs, headings, bullets, numbered lists, checklists, quotes, code, callouts and dividers.
- Use inline Markdown formatting helpers and drag-and-drop block reordering.
- Start from meeting notes, project planner and journal templates.
- Search page titles, tags and block content.
- Link related pages and browse backlinks.
- Review page version history and restore earlier snapshots.

### Manage databases
- Create structured databases for projects, tasks, content calendars and more.
- Switch between Table, Kanban board, Calendar and Gallery views.
- Manage record titles, status, due dates, descriptions and optional cover image URLs.

### Work across devices (optional cloud)
- Connect a Supabase project for email/password accounts and cloud workspaces.
- Invite Editors and Viewers with workspace roles.
- Use Postgres persistence and Realtime updates.
- Store attachments in private Supabase Storage.
- Keep page version snapshots in Postgres.
- Apply Row Level Security (RLS) policies to workspace data and files.

### Keep your data portable
- Automatically save locally with IndexedDB and a local-storage fallback.
- Import Markdown/text files and JSON workspace backups.
- Export a workspace as JSON or pages as Markdown.
- Choose light or dark appearance.
- Install the app as a PWA and use the cached app shell offline after the first successful visit.
- No analytics or tracking. No application build step.

## Get started

After GitHub Pages is enabled for this repository, open the [SimBizz NoteNest web app](https://simbizz-services.github.io/simbizz-notenest/) and start with a blank page or a template. Without a cloud connection, your workspace is stored in the current browser profile on this device.

To run it locally, serve the repository over HTTP:

~~~bash
python3 -m http.server 8080
~~~

Then open http://localhost:8080. Serving over HTTP enables service-worker support and local Supabase redirect testing.

## Optional: enable cloud sync

Cloud sync requires your own Supabase project.

1. Create a Supabase project.
2. Run the three SQL migrations in order from `supabase/migrations/`:
   - `202611220001_notenest_cloud.sql`
   - `202611220002_notenest_security_performance.sql`
   - `202611220003_notenest_relationship_integrity.sql`
3. Configure the Supabase Auth Site URL and Redirect URLs for your published app and local test origin.
4. Open **Settings & backup → Cloud workspace** in the app. Save your project URL and publishable key, then create an account or sign in.
5. For a separately hosted copy, use that instance's exact URL in the Supabase Auth settings.

Read the [complete cloud setup guide](docs/CLOUD_SETUP.md) for invitations, storage, security and troubleshooting.

**Never place a Supabase secret or `service_role` key in browser code.** The migrations enable RLS and install policies that enforce workspace permissions. Keep RLS enabled.

## GitHub Pages

The expected GitHub Pages project URL is https://simbizz-services.github.io/simbizz-notenest/. To publish or verify it:

1. Open repository **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose branch `main` and folder `/(root)`.
4. Save and confirm the Pages deployment completes.

GitHub Pages hosts the static application files. Supabase provides the optional database, authentication, realtime service and file storage.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl / ⌘ + N | Create a page |
| Ctrl / ⌘ + K | Search the workspace |
| Ctrl / ⌘ + S | Save now |
| Enter at the end of a block | Create the next block |
| Shift + Enter | Add a line inside the current block |

## Data and privacy

- Without Supabase configured, pages and database data are stored in this browser profile on this device.
- When signed in, workspace data syncs to the Supabase project configured by the workspace administrator.
- Attachments are stored in a private Supabase Storage bucket; signed download links expire.
- SimBizz NoteNest does not send page content to SimBizz or GitHub. Cloud data is sent to the Supabase URL configured by the user.
- Export JSON backups regularly. Clearing browser site data can delete local-only data.
- When connecting a new, empty cloud workspace, the app uploads the current browser workspace. When cloud pages already exist, the cloud workspace is loaded into the browser. Export a backup before connecting devices that contain important unsynced work.

## Current limitations

SimBizz NoteNest is an evolving workspace and is not a feature-for-feature replacement for larger workspace platforms.

- Realtime updates refresh pages and database records; simultaneous character-level editing, live cursors and conflict-aware merging are not included. The last saved version can win when two people edit the same page at once.
- Database views use an initial fixed field set. Custom field types, filters, formulas, rollups, advanced sorting and configurable relations are not yet implemented.
- Calendar view currently displays the current month.
- File previews depend on browser support. Unsupported file types can still be downloaded.
- Version snapshots are throttled to at most one snapshot per page per minute during repeated edits.
- Workspace selection, member removal and detailed role administration are planned enhancements.

## Security notes

The client uses only a Supabase publishable key. Publishable keys are intended for browser use; they do not grant privileged database access when RLS is correctly configured. Never put database passwords, service-role keys, secret keys or SMTP credentials in this repository or browser configuration. Review the RLS and Storage policies before using the app with sensitive production data.

## About and ownership

SimBizz NoteNest is owned and maintained by **SimBizz**. The application includes an About section with links to the repository and license.

Use, copying and redistribution are governed by the **SimBizz Restricted Use License (SRUL) 1.0**. Users may use the unmodified software, but may not modify it, remove SimBizz ownership notices, or claim ownership. This is a custom source-available license; it is not an OSI-approved open-source license. See [LICENSE](LICENSE) for the complete terms.

---

© 2026 SimBizz. All rights reserved.

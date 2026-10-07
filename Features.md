# Features

A tour of what Kith Contacts can do. All people in the screenshots are made-up sample data.

- [Search by context](#search-by-context)
- [Search by meaning](#search-by-meaning-optional)
- [The contact card](#the-contact-card)
- [Org chart](#org-chart)
- [Lists and email](#lists-and-email)
- [Keep in touch](#keep-in-touch)
- [Places and the map](#places-and-the-map)
- [Keeping it tidy](#keeping-it-tidy)
- [Privacy and presenting](#privacy-and-presenting)
- [Settings](#settings)
- [Appearance](#appearance)
- [Separate instances](#separate-instances)

## Search by context

The search box on the home page looks across names, teams, managers, projects, tags, companies and your notes. Press `/` anywhere to jump to it.

![Searching by team](images/search-team.png)

Try things like:

| Type this | To find |
|---|---|
| `Data Platform` | everyone on that team |
| `patient portal` | people whose projects or notes mention it |
| `who did I meet last week` | people you logged a meeting, call or email with in that period |

Narrow results with the filters under the box: **Type**, **Company**, **Team**, **Tag**, **List**, **Favorites**, **Due to reconnect**, and **More filters** (including *near me*). Company, Team, Tag and List take several values at once: tick as many as you like, and for Tag and List choose whether a person needs *any* or *all* of them. Sort by best match, name, company, team, type, last contact or recently updated. Each row shows the person's local time and whether it is working hours there.

![Filters and sorting](images/filters.png)

**Saved searches** appear as chips above the results so a search you repeat is one click.

## Search by meaning (optional)

With the small search model installed (`make model`, a one-time ~90 MB download), you can describe a person instead of remembering a keyword: "the person who helped with the FDA submission". The model runs on your computer and nothing leaves it. Turn it on or check its status under **Settings → Search by meaning**.

## The contact card

Everything you know about a person on one page: contact details, company, department, team and manager, direct reports, tags, lists, related people (for example others with the same manager), a photo, custom fields, and what they work on.

![Contact card](images/contact-card.png)

- **Quick actions:** email, call, Slack, Teams, LinkedIn and directions, shown when the details exist.
- **Bigger photo:** click a photo, in the results, the preview pane or the card, to see it larger with the person's name, title and company. People without a photo show their initials.
- **Editing without typos:** on the add and edit forms, Team, Department, Location and the type of each email, phone and address (work, home, mobile…) suggest the values you already use. Pick one or type something new; if what you type matches an existing value apart from capital letters or spacing, the existing spelling is used, so "data platform" and "Data Platform" don't become two teams.
- **Activity log:** record meetings, calls, emails, messages and notes so you remember when you last spoke. Undo is available for edits.
- **Favorite, Private and Archive** from the buttons at the top. Archived people can be restored.
- **Export one person** as a vCard or JSON, or copy them to another instance.
- **Nearby:** see people within 50 miles on the map.

## Org chart

Reporting lines, one person at a time or all at once. Open **Org** in the header, then switch between two views.

**Focus** (the default) shows a person with the managers above them, the colleagues who share their manager, and their direct reports as cards with photo, title and team. Each card shows how many people report to that person, directly and in total ("3 direct · 11 in total"). Choose the count to go down a level, or choose the person to see their details beside the chart. People with no photo show their initials.

![Org chart, Focus view](images/org-chart.png)

**Outline** is the whole organization as rows. Open or close a branch with its arrow, show 1, 2, 3 or all levels, or use **Collapse all** and **Expand all**. Type a name or title in the search box to see just the matches and the managers above them. The target icon on a row opens that person in Focus view.

![Org chart, Outline view](images/org-outline.png)

People who have neither a manager nor reports are left out of both views, and a note says how many.

## Lists and email

Make a list per project or occasion, add people from search results (select them, then **Add to list**), give members roles, and tag lists. From a list, open a draft in your own mail client with every recipient filled in. Selected people can also have their **Slack handles copied** (for example `@Maria Lopez, @Dev Patel`) to paste into a Slack message or group chat; anyone without a handle is skipped and named.

![Lists](images/lists.png)

![A list with member roles](images/list-detail.png)

## Keep in touch

Choose how often you want to talk to someone (every 2 weeks up to every year) on their card. **Reconnect** shows upcoming birthdays first, then people who are due, most overdue first. Logging a meeting, call, email or message starts the next reminder; notes don't count. You can snooze a reminder.

![Reconnect](images/reconnect.png)

## Places and the map

Switch from **List** to **Map** to see your contacts geographically, with local time per person and a **near me** filter. Map and place data are bundled with the app, so nothing is requested from the internet. Directions open in the maps app you choose in Settings (Google Maps or Apple Maps) and only when you click.

![Map](images/map.png)

## Keeping it tidy

- **Duplicates:** finds people who share an email or have very similar names at the same company, and merges them into one record.
- **Import:** CSV, vCard or JSON, with a paged preview before anything is saved. Tick exactly the rows you want, and see how each possible duplicate differs from the contact it matches. JSON exports carry photos.
- **Export:** CSV, vCard (.vcf) or complete JSON including lists, roles and tags.
- **Backups and restore:** back up on demand, with automatic daily backups on by default in production instances.
- **Tags and contact types:** rename and remove tags on the **Tags** page; rename, reorder and remove contact types under **Settings → Contact types**.

![Tags](images/tags.png)

![Duplicates](images/duplicates.png)

## Privacy and presenting

Press **Present** in the header (or `⇧P`) before sharing your screen. Details you marked private are never sent to the browser while presenting, so they can't be copied or found with the browser's find. Choose what's hidden under **Settings → Privacy and presenting**.

## Settings

One page for the instance name and environment, appearance, map and directions, privacy and presenting, search by meaning, backups, export and import.

![Settings](images/settings.png)

## Appearance

Light, dark or follow your computer, with three palettes (Harbor, Sage, Clay) all checked for WCAG 2.2 AA contrast, and comfortable or compact density.

![Dark mode](images/contacts-dark.png)

## Separate instances

Run business, personal and test contacts side by side. Each instance has its own database, port, header colour and contact types, and the name is always shown in the header so you know which one you're in. See the [README](https://github.com/b-mad/kith-contacts#run-from-source) for `make instance`.

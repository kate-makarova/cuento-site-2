---
title: Chronologies
nav_order: 15
---

<p class="docs-lead">A chronology is a timeline of in-game events, dated in one of your game's calendars. Use it for the history of a world, a faction or a story arc. An event can be typed in by hand or linked to a scene, and events can be grouped into collapsible blocks, such as an age, a war or a single campaign.</p>

## Finding chronologies

- **Faction pages.** A faction's page lists the chronologies that belong to that faction. On the character list, faction headings link to their faction page.
- **The chronology list.** All chronologies are listed at `/chronologies` on your forum. That page has no menu link of its own, so ask your admins whether they link it from somewhere, such as the rules or a lore topic.

Anyone who can open the forum can read a chronology, including guests.

## Reading a timeline

Events are listed by date, **newest first** by default. The **Newest first** / **Oldest first** button switches the order. The page loads 20 events at a time; **Load more** shows the next ones.

Each event shows:

- **Date**, written in the chronology's calendar.
- **Title.** For an event linked to a scene, this is the scene's name, linking to the scene.
- **Characters** taking part, each linked to their profile.
- **Description.**

### Event groups

An **event group** collects related events under one heading, for example "The Third Age" or "Siege of Kirkwall". A group shows its title and start date, collapsed like a spoiler. Click the title to open it and see its description and the events inside, and click again to close it.

Groups can hold other groups, up to three levels deep in total: a group, a group inside it, and events inside that.

### Scenes you can't see

If an event is linked to a scene in a subforum you have no access to, that event doesn't appear on the timeline for you. Other readers may see it.

## Creating a chronology

Members can create chronologies by default. Click **Create chronology** on the chronology list or on a faction page, then fill in:

- **Title.**
- **Faction** (optional). The chronology is listed on that faction's page. Choose **No faction** for a world-wide timeline.
- **Calendar.** All event dates are entered and shown in this calendar. See [Free-Format Date Fields](free-format-dates.html) for how game calendars work. The calendar can't be changed once the chronology has events.
- **Event date from scene field** and **Event description from scene field** (optional). If your game's scene header has a date field or a short-summary field, choose them here. Events linked to scenes then take their date and description from the scene automatically. Choose **None — enter by hand** to fill them in yourself.

## Edit mode

When you open a chronology you can edit, it shows the timeline without any edit buttons. Click **Edit mode** to show them:

- **Add event**, **Edit chronology** and **Delete chronology** at the top.
- **Edit** and **Delete** on every event.
- **Add nested event** on every event group.

Click **Done editing** to hide them again.

## Adding an event

Click **Add event** (or **Add nested event** on a group). An event is one of three kinds:

**Enter by hand.** Give it a title, a date, a description and, optionally, the characters taking part. The description supports BBCode.

**Link a scene.** Search for the scene by name and pick it. The event takes its title and characters from the scene, and its date and description from the scene fields the chronology uses. If the scene doesn't have them (for example, the scene's date is in a different calendar, or its summary is empty), the form asks you to enter them yourself. You can only link scenes you can read, and each scene can be in a chronology only once.

**Event group.** Tick **Event group (holds other events)**. A group is always typed in by hand: it needs a title and a **Start date**, and the description is optional. The group is placed on the timeline by its start date.

### Writing your own description for a scene

If the linked scene already provides a description but you want the timeline to say something else, tick **Use my own description instead of the scene's** and write it. The date and characters still come from the scene. Untick the box to go back to the scene's description.

### Putting an event in a group

The **Parent group** dropdown chooses where the event goes. **None (top level)** puts it on the main timeline. **Add nested event** opens the form with its group already chosen.

To move an event into another group or back to the top level, edit it and pick a different parent group. When you move a group, everything inside it moves with it. The dropdown only offers groups with room for the event, so an event can never end up more than three levels deep.

### Deleting

Deleting an event removes it from the chronology only; a linked scene isn't affected. Deleting a **group** also deletes every event inside it, and the confirmation says so. A group that still has events inside can't be turned back into an ordinary event; move or delete its events first.

## Who can edit

By default:

| Action | Who |
|---|---|
| Read a chronology | Everyone, including guests |
| Create a chronology | Members and admins |
| Edit your own chronology and its events | Members and admins |
| Edit someone else's chronology | Admins |

Editing a chronology's events counts as editing the chronology. Admins can change who has each of these permissions on the permissions page.

To let other people work on your chronology, open it and click **🔒 Access**. You can give a right such as **Edit** to a user, a character (whoever plays it), a faction (the players of its active characters) or a role.

---
title: Permissions
nav_order: 3
---

<p class="docs-lead">Permissions decide what each role can do in each subforum, and who can create, edit and manage characters, scenes, chronologies and other items. You set them on one page, <strong>Admin → Permissions</strong>. Access to a single item is given on that item's own page.</p>

## Roles

Every permission on the page is given to a **role**. Cuento has three:

- **Guest**: anyone who is not logged in.
- **User**: a registered member.
- **Admin**: forum administrators.

You assign roles to accounts on **Admin → Users**. The server checks permissions on every request, so hiding a button is never the only protection.

## The permissions page

**Admin → Permissions** has these sections:

| Section | What it controls |
|---|---|
| **Subforums** | Reading, posting and topic rights in each subforum |
| **Characters, scenes and other items** | Creating, editing and managing characters, scenes, chronologies, playlists, maps, factions, profiles and masks |
| **Interface** | Which buttons and links a role sees |
| **General** | Rights that are not tied to a subforum or an item |
| **Advanced: endpoint permissions** | Which roles may call each server endpoint at all (collapsed by default) |

Changes take effect when you click **Save**; no restart is needed. If you try to leave the page with unsaved changes, you are asked to confirm.

## Subforums

For each subforum, tick what each role may do:

| Permission | Meaning |
|---|---|
| View subforum | See the subforum and read its topics |
| Post in subforum | Reply in its topics |
| Create general topic / scene topic / lore topic / wanted character topic | Open a topic of that type |
| Create character topic | Submit a character sheet in this subforum |
| Edit own post / Edit others' post | Edit posts |
| Delete own post / Delete others' post | Delete posts |
| Edit own topic / Edit others' topic | Edit a topic's title and settings |
| Delete own topic / Delete others' topic | Delete topics |

A **new subforum** is visible only to admins. Give the user and guest roles the rights they need before announcing it.

**Private subforums** are the game master subforums of story arcs. Only the arc's game masters can see them, whatever their role. They get the standard member rights there: read, post, create topics, and edit or delete their own posts and topics. Editing or deleting other people's content still follows the role's permissions.

## Characters, scenes and other items

This section is a grid of item types and actions. For each role and action you choose a scope:

- **All**: every item of that type.
- **Own**: only items that belong to the role's member, such as their own characters, the scenes they created or the playlists they made.

Grants add up: a person has a right if any grant that reaches them gives it, through their role or on the item itself (see below).

| Item | Actions |
|---|---|
| Chronologies | Create, Edit, Delete, Manage access |
| Playlists | Create, Edit, Delete, Manage access |
| Maps | Edit, Delete, Manage access |
| Factions | Create, Edit, Delete, Approve pending, Manage access |
| Characters | Edit character sheet, Accept or decline, Activate or deactivate, Manage access |
| Character profiles | Edit, Manage access |
| Masks | Create, Edit, Manage access |
| Wanted characters | Edit, Activate or deactivate, Manage access |
| Scenes | Edit scene header, Activate or deactivate, Manage access |

Factions have no owner, so only **All** applies to them. **Create** is always for all items of the type.

**Characters, wanted characters and scenes live in subforums.** To act on one, a person also needs **View subforum** for the subforum it is in. A right to edit every scene does not reveal scenes in a subforum the person cannot read.

### Defaults

A new forum starts with these grants:

| Item | Users | Admins |
|---|---|---|
| Chronologies, playlists | Create; edit, delete and manage access on their own | Everything on all |
| Maps | Edit, delete and manage access on their own | Everything on all |
| Factions | Nothing | Everything on all |
| Characters | Edit sheet, activate or deactivate, manage access on their own | Everything on all, including accept or decline |
| Character profiles | Edit and manage access on their own | Everything on all |
| Masks | Create; edit and manage access on their own | Everything on all |
| Wanted characters, scenes | Everything on their own | Everything on all |

## Access to a single item

To let specific people work on one item, open that item's page and click **🔒 Access**. The button appears for anyone with **Manage access** on the item: by default its owner and admins. It is on chronologies, playlists, maps, factions, characters, wanted characters, scenes, and the profile and mask edit pages.

In the window that opens, choose:

- **Who** gets the right:
  - a **user**;
  - a **character**: the right goes to whoever plays it, and follows the character if it changes hands;
  - a **faction**: the right goes to the players of its active characters, sub-factions included;
  - a **role**.
- **Right**: one of the actions the item type has.

Each grant is saved as soon as you click **Add**, and removed as soon as you click **Remove**. For example, you can let the player of the character Mira edit the chronology "The Long Winter" without giving anyone else that right.

Rights given here only add to what the role grants. For items in subforums, the person still needs **View subforum** there.

## Interface and General

**Interface** controls what a role sees:
- the admin page link;
- the add-immunity button;
- the admin block on character sheets;
- the AI chat link;
- whether the role can create story arcs.

**General** holds two rights:
- **Edit others' avatar, signature and username**: edit other people's account data.
- **See associations (attached playlists)**: see playlists attached to characters, wanted characters and scenes.

## Advanced: endpoint permissions

Every server endpoint has its own permission: which roles may call it at all. The sections above then decide who may act on which subforum or item. You rarely need to open this section, because the page keeps it in step for you:

- **Automatic ticks.** When you give a role a permission that needs an endpoint the role lacks, the endpoint is ticked for you, marked with a dot, and a notice lists what was added. While the section is collapsed, its header counts the changes, for example **(2 changes)**.
- **Untick warning.** If you untick an endpoint that a ticked permission still needs, a warning names the permissions that will stop working.
- **⚠ signs.** A permission that cannot work because the role lacks an endpoint shows a ⚠. Hover over it, or focus it with the keyboard, to see which endpoints are missing. Click **Fix** to tick them.

Nothing is stored until you click **Save**.

## Upgrading from an older version

Before item permissions existed, some of these rights were set elsewhere. On the first start after updating, Cuento converts them once:

- **Edit others' masks**, **Edit others' character profiles** and similar role settings become **All** grants for the same roles.
- **Edit own topic** and **Edit others' topic** on subforums with characters, wanted characters or scenes become **Own** and **All** grants on those items. The subforum permissions themselves stay, with their topic meaning.

Review **Characters, scenes and other items** after the update to check the result.

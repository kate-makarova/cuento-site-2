---
title: About the Platform
nav_order: 1
---

<p class="docs-lead">Besides hosting Cuento on your own server, you can run your forum on the Cuento platform. There you create a forum by filling in a simple form, and you never have to update or maintain it yourself.</p>

## Creating a forum

To create a forum on the platform, fill in a short form: your invitation code, the forum's name, its address and the username and password of its first administrator. The platform sets up the database, the files and the web address, and your forum is ready a few minutes later. There is no server to rent, nothing to install and nothing to configure.

## Managed for you

A self-hosted forum needs someone to install updates, apply database migrations and look after the server. On the platform the developer of Cuento does all of this. New features and fixes reach your forum without any work on your part.

## Shared infrastructure, shared cost

All forums on the platform run on the same infrastructure. Its hosting cost is split equally: the admin of each forum on the platform pays the same share. All maintenance is done by the developer of Cuento.

## Invitation only

Registration on the platform is not open yet: new forums are added by invitation only. To ask for an invitation, click the button below: it opens your email app with a new message to the developer of Cuento.

<p><a class="btn btn-primary" href="mailto:viper.frpg@outlook.com">Request an invitation</a></p>

## Backups

The platform makes regular backups of every forum. The forum owner can download their forum's database from any of these backups on the **Platform Backups** page of the admin panel.

## Moving between self-hosted and the platform

You are not locked in either way:

- **From your own server to the platform.** Start self-hosted, and move later if you want to. When you create your forum on the platform you can import your existing forum: upload a database dump and an archive of your forum's files (download it from **Admin → Backup → Forum Files**), and your forum, members and posts arrive as they were. Update your own forum to the latest Cuento version before you make the dump.
- **From the platform to your own server.** Download a backup from the **Platform Backups** page and your forum's files (avatars, styles, reactions and other uploads) from **Admin → Backup → Forum Files**; see [Forum files](../admins/backup-restore.html#forum-files). Then load both into your own Cuento server with the CLI's **Restore from backup**; see [Backup & Restore](../admins/backup-restore.html#restore-cli).

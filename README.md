# SAMS Nexus

**A private Discord bot for Summit Roleplay's SAMS community.**

> **Availability:** SAMS Nexus is currently operational for [Summit Roleplay](https://summitrp.gg/), but it is **not available to the public at this time**. There is no public invite or self-service setup, and no public release date has been announced. The bot and its staff dashboard are for authorized community use only.

SAMS Nexus brings field training, personnel administration, scheduling, and support into Discord. Members can use interactive panels and slash commands, while authorized staff can manage requests, review activity, and configure workflows. The dashboard gives authorized staff a browser-based view of operations and logs.

## Features

### Field Training Officer (FTO) requests

Trainees can request a Field Training Officer for training, evaluations, certifications, ride-alongs, or general field training questions. The bot sends a live-updating DM status card, alerts available FTOs, and creates a private coordination thread when a request is accepted. Trainees can cancel pending requests; staff can assign or reassign an FTO, return an accepted request to pending, or remove requests when needed. Analytics tracks requests, outcomes, and activity by FTO or trainee.

![Discord FTO request received card with accept and delete request buttons](assets/screenshots/fto-requests.png)

### Events and RSVPs

Authorized event managers can create, edit, or cancel events with a title, date, time, timezone, and location. The bot maintains an event calendar and posts RSVP cards. Eligible EMS members explicitly confirm attendance, can cancel their RSVP, and receive DM reminders before the event. Cancellations and schedule changes are reflected in event posts.

![Discord event management panel with create, edit, and cancel event buttons](assets/screenshots/events-rsvps.png)

### Appointments

Authorized appointment takers can create, edit, view, or cancel one appointment per Discord channel. The bot posts an appointment card and sends a channel reminder 30 minutes beforehand, mentioning both the person who scheduled it and the patient. Appointment times use Eastern Time and account for daylight saving.

![Discord appointment scheduled card showing the patient, scheduler, and appointment time](assets/screenshots/appointments.png)

### Leave of Absence (LOA) and ROA

Members can submit absences for command review and receive an updating DM status card. They can cancel pending or upcoming requests, end an active absence early, or request an extension. Command staff can approve, deny, revoke, or modify requests; High Command approval is required for extensions. The system includes an absence calendar, timezone-aware dates and reminders, and optional Discord absence roles. Approved absence status can also be reflected in the connected roster.

![Discord absence request center with submit LOA, submit ROA, and my requests buttons](assets/screenshots/loa-roa.png)

### Promotions and personnel management

Authorized staff can use a guided promotion workflow to select eligible EMS members, choose ranks, and enter new callsigns. The workflow opens a private thread, supports multiple promotions in one session, and posts an announcement when complete. Authorized staff can also hire applicants or fire employees, with role and nickname changes and an action log. The hiring workflow can add the member's name to the connected Google Sheets roster.

![Discord promotion panel with perform promotions and edit template buttons](assets/screenshots/promotions-personnel.png)

### Certification and roster verification

The bot can synchronize configured Discord certification roles with a Google Sheets roster, including Solo, Taser, Dog Handler, FTO, Angel 1, Moto, Scuba, and Search and Rescue certifications. Administrators can force a sync and privately verify a Discord member against the roster or check that the configured spreadsheet and worksheet are accessible. The bot can report skipped or mismatched roster entries for review.

### ### Support tickets

The ticket system is in staged rollout. Enabled ticket types appear as buttons on a shared Discord panel, and each can have its own private channel, staff permissions, and transcript destination. Requesters and authorized staff can close tickets; authorized staff can add or remove members and rename ticket channels. Closing creates a private transcript link for the requester and the configured transcript channel. The dashboard lets administrators configure ticket types and permissions.

### Changelogs and announcements

Authorized changelog managers can draft and preview releases privately, then explicitly post them to the configured Discord channel. Drafts can be resumed or discarded and can include new features, improvements, fixes, pre-update notes, modified files, and an optional link to a full guide.

![Discord changelog update log showing new features and modified files](assets/screenshots/changelogs.png)

### Staff dashboard and administration

The browser-based dashboard uses Discord sign-in and role-based access. Authorized users can browse logs and activity; administrators can manage bot settings, ticket types, time-tracking corrections, and dashboard preferences. It includes live operations for events, absences, appointments, and bot status, plus searchable categorized logs and optional Discord action/error logging. A Discord admin panel also provides tools for FTO requests, analytics, refreshing event and appointment posts, and health checks.

## Access and privacy

SAMS Nexus is private, not a public bot service. There is no public invite, and no public release is currently announced. Availability in the community does not mean every member has access to every feature: staff tools and dashboard access are restricted by Discord roles or administrator status. Features that need external services, such as Google Sheets or a database, depend on those services being configured and available.

If you are part of Summit Roleplay and need access or help, contact the appropriate community staff through the server's usual channels. Please do not post private ticket transcripts or sensitive member information in public screenshots.
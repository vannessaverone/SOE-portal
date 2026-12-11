# SOE Portal: Student Organization Event Management System

A web portal where student organisations publish events and students register, attend and give feedback. Built as a **group project** at Universiti Malaysia Sabah, then used as the test subject for a software quality audit in **KK35603 Software Quality and Testing**.

**Tech:** PHP · MySQL · HTML · CSS · XAMPP

## Features

**Students**
- Sign up, log in and manage their profile
- Browse events, view details and register or withdraw
- See their registrations, notifications and event announcements
- Give feedback after an event

**Organisers**
- Manage participants and mark attendance

**Admins**
- Create, edit and delete events
- Post announcements and read event feedback
- Export participant lists and generate reports
- Manage users and activate or deactivate accounts

## Database

8 MySQL tables: `users`, `events`, `event_category`, `registrations`, `feedback`, `announcements`, `notifications` and `user_event_recommend`. The schema is in [`soe.sql`](soe.sql).

## Software quality audit (KK35603)

Our team ran static analysis on this codebase with **SonarQube**:
- Found **354 open issues** and ranked them in a defect severity matrix
- Estimated the fix effort for each in man-days
- Mapped each issue to **ISO/IEC 25010** quality characteristics, such as security and reliability
- Wrote fix proposals for the critical defects

## Run it locally

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Copy this folder into `htdocs/SOE/group_task`.
3. In phpMyAdmin, create a database and import `soe.sql`.
4. Check the database settings in `config.php`.
5. Open `http://localhost/SOE/group_task` in your browser.

## Team

Group project at the Faculty of Computing and Informatics, UMS. Maintained by [Vannessa Verone Laurentius](https://www.linkedin.com/in/vannessa-verone-laurentius-385aa4294/).

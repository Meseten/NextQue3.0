# NextQue

A queue system for a government service office, written as a Java desktop app. Customers take a number, agents call the next person, and every ticket keeps the time it was issued, called, started and finished.

It runs on one computer or on several computers that share one database file. There is no server.

**Status:** student project, version 3. Not hardened for public use. Read [Known limits](#known-limits) before you deploy it anywhere.

## What it does

**Customer.** Pick a service, type a name, get a ticket number on the screen. You can mark priority for a senior citizen, a person with disability, or a pregnant customer.

**Agent.** See the queue for your service, call the next ticket, start the service, then complete it. One agent holds one ticket at a time, so two windows cannot call the same person.

**Admin.** Add, rename or remove service types, read every ticket, and read customer feedback. A service type cannot be deleted while tickets still point at it.

**Display.** A "Now Serving" screen for a monitor in the waiting area.

**Dashboard.** Live counts of who is waiting and who is being served.

**Feedback.** After a ticket closes, the customer can leave a 1 to 5 rating and a comment.

## How the queue works

Each service type has its own queue. The queue is a `PriorityQueue<Ticket>` sorted by two keys:

1. Higher priority first. A priority reason (senior citizen, PWD, pregnant) is worth 10, a regular ticket is 0.
2. Then first come, first served by issue time.

Tickets are numbered with the first three letters of the service plus a four digit counter, for example `BUS-0001`. The counter is restored on start from the highest suffix already in the database, so numbers do not repeat after a restart.

Every 5 seconds the app re-reads the waiting tickets from the database. A ticket created in another window joins the queue without a restart, and a ticket removed elsewhere leaves it.

## Where the data lives

One SQLite file named `nextque.db`. The path in `DatabaseManager` is relative, so the file is created in the folder you start the app from.

```
DB_URL = "jdbc:sqlite:nextque.db"
```

Four tables, created on first run:

| Table | Holds |
| --- | --- |
| `users` | `username`, `password`, `role`, `fullName` |
| `service_types` | `id`, `name` (internal), `displayName` |
| `tickets` | ticket number, service, customer, issue/call/service start/service end times, status, priority, priority reason, agent |
| `feedback` | ticket number, rating, comments, submission time |

To reset everything, close the app and delete `nextque.db`. The next start rebuilds the tables and the seed rows.

Times are stored as ISO local date-time text, for example `2026-12-10T14:32:07`.

## How to run it

You need JDK 11 or newer. The Maven wrapper downloads the rest.

```bash
sh ./mvnw package
java -jar target/NextQue-1.0-SNAPSHOT-jar-with-dependencies.jar
```

Use the jar with dependencies. The plain jar has no libraries inside it.

On Windows use `mvnw.cmd` instead of `sh ./mvnw`.

The repo also opens in Apache NetBeans, through `nbactions.xml`. Set `com.nextque.NextQue` as the main class and run.

### First sign in

The first run creates two accounts:

| Username | Password | Role |
| --- | --- | --- |
| `admin` | `admin123` | Admin |
| `agent1` | `agent123` | Agent |

Change both before real use. A customer account can be made from the sign-up dialog, or by the admin.

## Project layout

```
src/main/java/com/nextque/
├── NextQue.java              entry point: theme, login, main window
├── auth/AuthService.java     login, sign up, current user
├── db/DatabaseManager.java   schema, seed data, all SQL
├── service/QueueManager.java priority queues, ticket lifecycle, 5s sync
├── model/                    Ticket, ServiceType, User, UserRole, Feedback, Agent
└── ui/                       LoginDialog, MainWindow, CustomerPanel, AgentPanel,
                              AdminPanel, DisplayPanel, DashboardPanel, FeedbackPanel
```

Stack: Java 11, Swing with FlatLaf 3.4, SQLite JDBC 3.45, SLF4J 2.0. Built with Maven.

## Known limits

- Passwords are stored as plain text and compared as plain text. Do not put real names or real accounts in it. Adding a hash is the first thing to fix.
- The app trusts the database file. Anyone with write access to `nextque.db` can change tickets.
- The 5 second polling is enough for a few counters, not for a busy office with many windows.
- There are no automated tests.
- MIT licensed. The default passwords and the plain-text storage are still a real risk; fix those before any real use.

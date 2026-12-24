# Decision 1: how to protect the clinic's data

**Problem:** The clinic's only server died and all the data was lost. There was no backup, and nobody knows how the server was installed.

**Options that I compared:** synchronous replication, asynchronous replication, hourly snapshots, WAL shipping every 10 minutes, continuous backup.

**My choice:** One server with Docker Compose. One full copy each night, plus the PostgreSQL log files (WAL) every 10 minutes, stored in another place.

**Why:** The clinic saves about 60 visits a day and has a small budget and no IT person. A second server that is always on costs too much. An hourly snapshot can lose about 6 visits. WAL shipping loses about 1, and it can go back to the minute before a mistake.

**What I accept to lose:** At most 10 minutes of data (RPO). At most 10 minutes without the system (RTO), because the staff can write on paper.

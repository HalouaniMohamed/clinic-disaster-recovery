# Clinic disaster recovery

Bring a vet clinic's application and data back in less than 10 minutes, with one command, after a total loss of the server.

**Status: in progress.** Only the decision note is done. This README will change after each step.

## The problem

A clinic of 6 people saves about 60 visits a day. Its only server died. There was no backup, and nobody knows how the server was installed. The clinic is a fictional client, and the project uses fake data only.

## The targets

| Target | Limit |
|---|---|
| Data loss (RPO) | 10 minutes |
| Repair time (RTO) | 10 minutes |

## The choice

One server with Docker Compose. PostgreSQL gets one full copy each night, and its log files (WAL) go to another place every 10 minutes. The options and the reasons are in [DECISIONS.md](DECISIONS.md).

The application is [Spring PetClinic REST](https://github.com/spring-petclinic/spring-petclinic-rest). I did not write it. My work is the system around it.

## Progress

- [ ] Start everything with one command
- [ ] Lose the data on purpose, and explain what happened
- [ ] Make a full copy and restore it
- [ ] Lose 10 minutes of data at most
- [ ] Rebuild with one command, and measure the time
- [ ] Get an alert when the backup stops
- [ ] Let another person follow this README without help

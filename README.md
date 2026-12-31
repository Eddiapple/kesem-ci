# Automation only

This repository holds no code and no data — only the instructions for automatic build, upload and check jobs of a
private project. Each run fetches the private code with a read-only key, and nothing it prints is shown here.

Every site uses one shared job (store.yml) with a neutral slot name; fleet.yml checks all of them and rolls new
versions out in waves (a small first group, then about 10 %, then the rest; the first failure stops the rest);
uptime.yml checks that every site answers, every 15 minutes.

Only the owner can start a run. Pull requests and forks never run anything here.

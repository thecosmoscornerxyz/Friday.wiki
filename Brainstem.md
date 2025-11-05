# Overview

**Tuesday, November 4th, 2025: 3:25 PM**: 

This is an An early attempt at figuring out a self-learning mechanism for my Local AI Assistant "Friday" - Ollama models when run locally do not retain chat memory outside of a single chat instance. The general idea is to create a foundation i can easily expand on without much hassle for my future self as i learn and grow this out. 

<img width="812" height="654" alt="V2 - Friday Brainstem" src="https://github.com/user-attachments/assets/83dd481b-b1b1-4b2d-a9ab-d0fd19ef9b1c" />

This is an initial "draft" of what the foundation:

- File's or processes made later on can write to a .fifo ("first in, first out")(named "brainstem.fifo) file
- a "**brainstem_daemon.py**" file consistently watches the "brainstem.fifo" file constantly > takes anything written to it and copies it over to a symlinked sqlite3db "**brainstem_log_slot**"

- To prevent the "**brainstem_log_slot** sqlite3db from overfilling, i have created 3 additional python files to:
 - Check if the current **brainstem_log_slot** has anything written in it
 - If there is indeed 1 line written in *brainstem_log_slot** (courtesy of check_empty_db.py, the **rotate.brainstem.sh** file will swap out the timestamped symlinked sqlite3 database, remove the "**brainstem_log_slot** symlink from it, create a new timestamped sqlite3db and apply the **brainstem_log_slot** symlink to the sqlite3 database with the current day's time stamp. This will run once every day
 - If there are no lines written in *brainstem_log_slot**, it delete's the database

- Rotated sqlite3 databases get passed from rotate.brainstem.sh to store_brainstem.sh
 - store_brainstem.sh has a simple job: to receive a timestamped sqlite3 database from rotate.brainstem.sh and file it accordingly into the db_history directory which organizes the time stamped databases by year > month > day

- When a file writes to **brainstem.fifo**, it will use the following schema so the watcher daemon can write and organize accordingly:
 - id
 - frid
 - date
 - time
 - source
 - content
 - inserted_at

- an "FRID" is a special kind of identifier i will use for any other future files i write so they can disginguish / have something to lock on to when reading the **brainstem_log_slot** sqlite3 database

--------------------------------------------------------------------------------------------------------------------------------------------
## Brainstem Watcher Daemon

<img width="644" height="609" alt="Screenshot 2025-11-04 at 4 30 29 PM" src="https://github.com/user-attachments/assets/6a8e5f9c-1488-417d-9706-119286e67e13" />

Something needs to make sure that the **brainstem.fifo** file doesn't get too cluttered, in fact, the .fifo file _should_ be as empty as possible for any future data that get's written to it - that means something is going to need to read from the .fifo file and write to the symlinked **brainstem_slot_log** sqlite3 database. That's where the "Brainstem Watcher Daemon" comes into play - it reads from the _brainstem.fifo_ and writes to **brainstem_slot_log** in a specific format so that the database get's filled out properly. That's it.
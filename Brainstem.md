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

--------------------------------------------------------------------------------------------------------------------------------------------
## slot_brainstem.sh

<img width="857" height="657" alt="Rotating Daily  Slot  Brainstem Out Visual" src="https://github.com/user-attachments/assets/451bf835-1e48-4692-acf7-97fcdf31335f" />

This script is the heart of Brainstem’s daily reset cycle - every midnight, it ensures there’s a fresh active database for the current date, updates the symlink that all daemons and loggers reference, and verifies that the FIFO and directory structure are healthy. 

1. Confirms Friday/Brainstem/slot_brainstem/ exists
2. Generates today's filename: brainstem_log_YYYY-MM-DD.db and creates the database if missing with a fresh log table
3. Replaces the old brainstem_log_slot symlink with a new one that points to the day’s DB (This symlink is what other Friday modules (like watcher_daemon.py) write to — it always points to the current active log)
 a. if for some reason it doesn't exist, slot_brainstem.sh uses SQLite3 to create the brainstem_log table if not already present:

CREATE TABLE IF NOT EXISTS brainstem_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  frid TEXT NOT NULL,
  date TEXT NOT NULL,
  time TEXT NOT NULL,
  source TEXT NOT NULL,
  content TEXT NOT NULL,
  inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

4. Verifies if **brainstem.fifo** exists; creates if for some unlikely reason is missing
 a. Applies correct permissions (660) and ownership (user:user)
5. Detects if multiple daily DB's exist in the slot directory. If more than one is found, it triggers rotate.brainstem.sh again to clean up

<img width="849" height="493" alt="Making sure  slot  always has a db in it visual (Friday Brainstem)" src="https://github.com/user-attachments/assets/bb33aa6f-74d1-4005-99b2-07fe1f51c4b9" />

cron executes the rotation shortly after midnight - a new daily .db file is created
1 0 * * * /Friday/Brainstem/rotate.brainstem.sh >> /var/log/brainstem/rotate.log 2>&1

--------------------------------------------------------------------------------------------------------------------------------------------
## rotate.brainstem.sh

<img width="857" height="657" alt="Rotating Daily  Slot  Brainstem Out Visual" src="https://github.com/user-attachments/assets/71061075-6450-4ad5-850e-cb696f8d5b1e" />

After a new daily database is created by slot_brainstem.sh, rotate.brainstem.sh combs through the slot directory, finds yesterday's databases, and either archives or deletes them based on the response from check_empty_db.py

Without rotating our the sqlite3 databases nightly, the Brainstem would pile up daily sqlite files in slot_brainstem, slowing down performance over time

1. Identifies Databases eligible for rotation by reading all .db files in slot_brainstem, automatically skipping the active symlink target and / or any database named with today's date (example: brainstem_log_2025-11-04.db)
2. Count's entries in databases by running SELECT COUNT(*) FROM brainstem_log; on each db. If rows > 0 it archives directly to the logs_brainstem database. If rows = 0 or any SQLite error is found, it sends the file to check_empty_db.py for further judgement
3. Consults check_empty_db.py for "empty-ish" cases. It's a simple _case_ returned with the only 2 options being case:delete or case:keep_with_note
4. Moves archives into /Friday/Brainstem/logs_brainstem, keeping the slot directory clean and ready for the next day's cycle

cron executes rotate.brainstem.sh shortly after slot_brainstem.sh, ensuring any leftover files from the previous day are safely handled before store_brainstem.sh begins archving to the db-history directory
2 0 * * * /Friday/Brainstem/rotate.brainstem.sh >> /var/log/brainstem/rotate.log 2>&1

--------------------------------------------------------------------------------------------------------------------------------------------
## check_empty_db.py

This script acts as Friday's Internal Judge whenever a database looks "empty-ish". Instead of blindly deleting or archiving, it consults a local ollama model to decide what do to - keeping the system aware and adaptive

1. Verifies if the database file actually exists before continuing
2. Inspects the database, ignoring sqlite_* internals, row counts for each table, and totals all rows to determine whether the DB is truly empty or contains some data
3. Builds an AI-readable prompt, compiling a textured text summary including: file path, table schemas, and total row count, adding clear instructions for the model to respond with one of the two **case** options:
 a. case: keep_with_note
 b. case: delete
4. Calls the local Ollama model (very likely "llama3.2") sends the prompt to http://localhost:11434/api/generate, expecting a JSON with a single key "response" containing the model's verdict
5. prints it's decision to stdout

**Why it exists?**
Some daily databases are created but never actually written to - maybe Friday was idle, or maybe logs got redirected elsewhere. Instead of just hard-coding this, it let's Friday "think" about it:
- Maybe the schema changed and the DB is still useful
- Maybe the system crashed mid-write
- Maybe you just want to preserve the day's context

--------------------------------------------------------------------------------------------------------------------------------------------
## store_brainstem.sh

<img width="904" height="687" alt="storing databases into archive (brainstem friday)" src="https://github.com/user-attachments/assets/9e469842-69f8-4b38-8187-a45f71e6913a" />

Archives to db_history after sweeping completed daily databases from the logs_brainstem directory and files them into a calendar based archive (YYY/MM/DD). This is the final step in Brainstem's daily Memory cycle: once rotation is done, storage makes the history permanent and tidy

1. Prevent's overlapping runes by using a simple lockfile (/tmp/store_brainstem.lock) + flock to ensure only one instance runs at a time
2. Scan's logs_brainstem for globbed db files (brainstem_log_*.db), exiting quietly if there's nothing to store
3. Determines the destination date, parsing YYY-MM-DD from the filename "brainstem_log_YYY-MM-DD.db"
4. Creates the db_history/<YYYY>/<MM>/<DD>/ if missing, moving the DB into the day's folder

Typically runs after rotate.brainstem.sh finishes:
5 0 * * * /Friday/Brainstem/store_brainstem.sh >> /var/log/brainstem/store.log 2>&1

--------------------------------------------------------------------------------------------------------------------------------------------


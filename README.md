# Assignment 2 — Port Scanner

A multithreaded port scanner built in Python that scans localhost for open TCP ports, stores results in a SQLite database, and supports viewing scan history.

---

## Files

| File | Purpose |
|------|---------|
| `assignment2_studentID.py` | Main program |
| `test_assignment2_studentID.py` | Unit tests |
| `diagram_studentID.png` | Feature proposal diagram (to be added) |
| `scan_history.db` | SQLite database created at runtime |

---

## How It Works

### Startup

When the program runs, it immediately prints the Python version and OS name using the `platform` and `os` modules:

```
Python Version: 3.14.3
Operating System: posix
```

### User Input

The program prompts for three values:

1. **Target IP** — defaults to `127.0.0.1` if the user presses Enter without typing
2. **Start port** — integer between 1 and 1024
3. **End port** — integer between 1 and 1024, must be >= start port

Invalid integers are caught with `ValueError` and the program exits with a message. Out-of-range values print `"Port must be between 1 and 1024."` and exit.

### Scanning

A `PortScanner` object is created with the target IP. `scan_range(start, end)` creates one `threading.Thread` per port targeting `scan_port()`, starts all threads in one loop, then joins them in a second separate loop. This means all ports are checked in parallel rather than sequentially.

Each `scan_port()` call:
- Creates a TCP socket (`AF_INET`, `SOCK_STREAM`)
- Sets a 1-second timeout
- Calls `connect_ex()` — returns `0` if the port is open
- Looks up the port in `common_ports` to get the service name, or `"Unknown"` if not found
- Acquires a thread lock, appends `(port, status, service_name)` to `scan_results`, releases the lock
- Closes the socket in a `finally` block regardless of outcome
- Catches `socket.error` and prints the error without crashing

### Results

After scanning, `get_open_ports()` uses a list comprehension to filter `scan_results` for entries where status is `"Open"`. The program prints:

```
--- Scan Results for 127.0.0.1 ---
Port 22: Open (SSH)
Port 80: Open (HTTP)
------
Total open ports found: 2
```

### Database

`save_results()` connects to `scan_history.db` and creates a `scans` table if it does not exist:

```
id | target | port | status | service | scan_date
```

Every result from the scan (open and closed) is inserted with a timestamp from `datetime.datetime.now()`. The entire function is wrapped in a `try-except sqlite3.Error` block.

`load_past_scans()` reads all rows and prints them in the format:

```
[2026-03-27 22:06:50] 127.0.0.1 : Port 22 (SSH) - Open
```

If the database file or table does not exist, it prints `"No past scans found."` instead of crashing.

The user is asked at the end of each run whether they want to view history:

```
Would you like to see past scan history? (yes/no):
```

---

## Class Structure

### NetworkTool (parent)

- Stores the target IP as a private attribute `__target`
- Exposes it via a `@property` getter and `@target.setter`
- The setter rejects empty strings and prints an error without updating the value
- Destructor prints `"NetworkTool instance destroyed"`

### PortScanner (child, inherits NetworkTool)

- Calls `super().__init__(target)` to reuse the parent's target handling
- Adds `scan_results` list and a `threading.Lock`
- Destructor prints `"PortScanner instance destroyed"` then calls `super().__del__()`
- Methods: `scan_port`, `get_open_ports`, `scan_range`

---

## Common Ports Reference

| Port | Service |
|------|---------|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3306 | MySQL |
| 3389 | RDP |
| 8080 | HTTP-Alt |

---

## Running the Program

```bash
python assignment2_studentID.py
```

Replace `studentID` with your actual student ID in the filename.

---

## Running the Tests

```bash
python test_assignment2_studentID.py
```

Expected output:

```
....
----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Test Coverage

| Test | What it checks |
|------|---------------|
| `test_scanner_initialization` | `scanner.target == "127.0.0.1"` and `scan_results == []` after creation |
| `test_get_open_ports_filters_correctly` | With 2 open and 1 closed result manually added, `get_open_ports()` returns exactly 2 items |
| `test_common_ports_dict` | `common_ports[80] == "HTTP"` and `common_ports[22] == "SSH"` |
| `test_invalid_target` | Setting `scanner.target = ""` does not change the value; it stays `"127.0.0.1"` |

---

## Before Submitting

1. Replace `YOUR REAL FIRST AND LAST NAME` in the file header with your actual name
2. Rename both Python files replacing `studentID` with your actual student ID
3. Update the import in the test file to match the renamed main file
4. Create `diagram_studentID.png` using draw.io or similar and add it to the repo root
5. Fork the assignment repo, work on branch `feature_port_scanner`, then merge to master
6. Submit your GitHub repo link and the AI Usage Declaration form

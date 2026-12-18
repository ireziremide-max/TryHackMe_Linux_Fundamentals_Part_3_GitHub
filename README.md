# TryHackMe | Linux Fundamentals Part 3

**Practical Cybersecurity Learning Journal**  
Terminal text editors · File transfers · HTTP servers · Process management · Task scheduling

## Overview

As part of my cybersecurity learning journey, I worked through practical Linux fundamentals in a TryHackMe training environment. This session helped me develop the command-line skills required to manage files, transfer data between machines, inspect running processes and understand task automation.

This journal documents my approach, the commands I used, my observations and key lessons. Example commands not demonstrated in my screenshots are clearly labelled.

## 1. Terminal text editors

### Editing files using Nano

Nano is a lightweight, terminal-based text editor. It is particularly approachable for beginners because its keyboard shortcuts are displayed at the bottom of the screen. I used it to open and edit a file directly from the terminal.

```bash
nano myfile
```

The general syntax is `nano filename`: if the file exists, Nano opens it for editing; otherwise it opens a new buffer using that name. I can begin typing immediately.

![Nano with example text in myfile](./images/01-nano-editing.png)

*Evidence 01 — Editing example text in GNU Nano 7.2. The asterisk in the title indicates unsaved changes.*

To save changes, press **Ctrl+O** (Write Out), confirm the filename with Enter, then use **Ctrl+X** to exit. The caret (`^`) on Nano's shortcuts represents the Ctrl key.

### Creating a new file

I entered the following command to open a new file named `mycreatedfile`:

```bash
nano mycreatedfile
```

![Command used to open a new file](./images/02-nano-create-command.png)

![Nano new-file buffer](./images/03-nano-new-file.png)

*Evidence 02–03 — The command opens a new buffer; the screen displays [New File]. Saving writes it to disk. The screenshot does not show a subsequent save.*

### What I learned about Vim

Vim is another terminal-based editor with a modal editing workflow, extensive customisation options and syntax highlighting when enabled. Vim is widely available on Unix-like systems but it must be installed; it is not guaranteed to work on every terminal or system. Nano can also support syntax highlighting, so highlighting is not exclusive to Vim.

| Feature | Nano | Vim |
|---|---|---|
| Learning curve | Beginner-friendly | Steeper; modal editing |
| Editing | Type directly | Normal mode for commands, Insert mode for typing |
| Syntax highlighting | Available for supported file types | Available and highly configurable |
| Customisation | Configurable | Extensive settings, plugins and mappings |

Basic Vim workflow (reference only, not demonstrated in the uploaded screenshots):

```text
vim filename
i        Enter Insert mode
Esc      Return to Normal mode
:wq      Save and quit (press Enter)
:q!      Quit without saving (press Enter)
```

## 2. Downloading and transferring files

### Wget

`wget` is a command-line utility used to retrieve files from web servers, including HTTP and HTTPS URLs. It normally saves the requested resource into the current directory.

```bash
wget https://example.com/file.txt
```

This is an illustrative URL. My actual Wget exercise is documented in Section 3.

### SCP (Secure Copy)

SCP allows files to be copied between computers over an encrypted SSH connection. Unlike downloading over ordinary HTTP, SCP protects the transfer in transit and requires authorised access to the destination.

**Task:** Construct a command that copies a local file to the remote machine under a different filename.

![TryHackMe exercise parameters for SCP](./images/04-scp-task.png)

*Evidence 04 — Exercise-provided values.*

| Parameter | Value |
|---|---|
| Remote IP address | `192.168.1.30` |
| Remote username | `ubuntu` |
| Local filename | `important.txt` |
| Destination filename | `transferred.txt` |

General syntax:

```bash
scp local_file username@remote_ip:/path/to/destination_file
```

My constructed solution (using the Ubuntu user's typical home directory as an assumed writable destination):

```bash
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt
```

- `important.txt`: source file on my local machine.
- `ubuntu@`: account used to authenticate to the remote machine.
- `192.168.1.30:`: remote host; the colon separates the host from the destination path.
- `/home/ubuntu/transferred.txt`: example absolute destination path and new filename.

SCP requires an SSH server accessible on the destination, valid authentication, a readable source file and a writable destination directory. The screenshot provides the task parameters but does not show the transfer being executed, so this is a constructed solution, not a verified copy.

## 3. Hosting and retrieving a file using Python and Wget

**Task:** Start a temporary HTTP server from the TryHackMe user's home directory on the deployed machine, download the hidden flag file from the AttackBox, and inspect its contents.

### Step 1 — Start the temporary HTTP server

On the deployed instance, the prompt `tryhackme@linux3:~$` shows that I am in the TryHackMe user's home directory.

```bash
python3 -m http.server
```

![Python HTTP server listening on port 8000](./images/05-http-server.png)

*Evidence 05 — Python reports that the server is serving HTTP on 0.0.0.0 port 8000.*

- `python3` invokes the Python 3 interpreter.
- `-m` runs a Python module as a script.
- `http.server` is the standard-library module that serves files from the current directory.
- `0.0.0.0` means the server binds to all IPv4 interfaces; clients connect using the server's reachable IP address.
- `8000` is the default port used by this command.

The server serves the current directory and is intended for controlled testing, not production or sensitive files. Ordinary HTTP is not encrypted.

### Step 2 — Download the hidden file from the AttackBox

In a separate terminal on the AttackBox, I ran:

```bash
wget http://10.128.145.159:8000/.flag.txt
```

![Successful Wget download](./images/06-wget-download.png)

*Evidence 06 — Wget connects to the deployed lab host, receives HTTP 200 OK and saves 20 of 20 bytes as .flag.txt.*

The IP address is the private lab server address, `8000` is the listening port and `/.flag.txt` is the requested resource path. In another session, the deployed machine may have a different address.

### Step 3 — Verify the downloaded file

```bash
ls -a
```

![Listing all entries including the downloaded hidden flag file](./images/07-hidden-file-list.png)

*Evidence 07 — .flag.txt appears in the AttackBox directory listing.*

Files whose names begin with a dot are hidden from ordinary `ls` output. The `-a` option includes hidden entries, allowing me to confirm that the downloaded file exists.

### Step 4 — Read the flag and stop the server

```bash
cat .flag.txt
```

![Reading the downloaded flag, with value redacted](./images/08-flag-output-redacted.png)

*Evidence 08 — Cat displays the retrieved flag. The value is intentionally redacted for public sharing.*

`cat` prints the contents of the file to the terminal. After retrieving the flag, I returned to the server's terminal and pressed **Ctrl+C**. This sends an interrupt signal to the foreground process, normally stopping the temporary HTTP server. The stopping action is described in my notes but not shown in the screenshots.

**Result:** Successful HTTP download and inspection of the lab flag.

## 4. Linux processes and job control

A process is an instance of a running program. Linux assigns each process a process ID (PID), which can be used to inspect it or send it signals.

| Command or shortcut | Purpose |
|---|---|
| `ps` | Shows a snapshot of selected processes; plain `ps` usually lists processes associated with the current terminal/session. |
| `ps aux` | Displays a broad process list for all users, including processes without a terminal. |
| `top` | Provides a continuously updated view of processes and system resource usage. |
| `kill PID` | Sends SIGTERM by default to request termination of the given process; permissions apply. |
| `command &` | Starts a command as a background job. |
| Ctrl+Z | Suspends the foreground job; it is not continuing to run while stopped. |
| `bg` | Resumes a suspended job in the background. |
| `fg` | Brings a background or suspended job to the foreground (resumes it if stopped). |
| `jobs` | Lists jobs managed by the current shell. |

In an interactive shell these tools let me manage running programs without opening unnecessary terminal sessions. For example, I could start a harmless command with `sleep 60 &`, inspect it with `jobs`, then bring it to the foreground using `fg`. This is an illustrative example, not a recorded lab action.

### Practical task — Locate the process containing the flag

On the deployed TryHackMe machine, I ran:

```bash
ps aux | less
```

![Process search command](./images/09-process-command.png)

*Evidence 09 — Running ps aux and piping the output into less.*

- `ps`: displays process information.
- `a`: includes processes associated with terminals beyond my own.
- `u`: chooses a user-oriented output format with information such as CPU and memory usage.
- `x`: includes processes that have no controlling terminal.
- `|`: pipes the output from the left command into the right command.
- `less`: lets me scroll through long output without flooding the terminal.

I browsed the process list and located an entry containing the lab flag.

![Process list displaying the target process, with flag redacted](./images/10-process-list-redacted.png)

![Isolated target process row, with flag redacted](./images/11-process-row-redacted.png)

*Evidence 10–11 — The target root-owned process had PID 548 in this session. The command field contained the challenge flag (redacted). PIDs may change between sessions.*

The displayed columns include USER, PID, %CPU, %MEM, VSZ (virtual memory), RSS (resident memory), TTY (terminal), STAT (status), START, TIME and COMMAND. I used the command field to identify the target rather than terminating any process.

An optional technique in `less` is to press `/`, enter a search term, and press Enter; use `q` to leave the pager. My screenshots demonstrate browsing the output, not a specific search keystroke.

**Result:** I successfully located the process containing the requested lab flag.

## 5. Automated task scheduling with Cron

Cron is a background service (daemon) that runs scheduled commands. On many Linux systems it starts automatically during boot when enabled. A crontab is the schedule of tasks used by cron; it is not itself the background process.

I opened the current user's crontab with:

```bash
crontab -e
```

![Opening the crontab](./images/12-crontab-command.png)

![Crontab opened in Nano with field definitions](./images/13-crontab-editor.png)

*Evidence 12–13 — The command opens the current user's crontab in Nano; the comments explain the available schedule fields. No new scheduled job is shown as saved.*

Each standard cron job is written as:

```text
minute hour day-of-month month day-of-week command
```

| Field | Common values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 (0 and 7 represent Sunday) |

An asterisk (`*`) means any allowed value in that field. For example:

```cron
0 9 * * * /bin/date >> /home/tryhackme/cron-demo.log
```

This illustrative job records the date into a log at 09:00 daily, using the system's cron time settings. It is not a job that I saved in the lab. Saving valid entries in `crontab -e` installs the updated schedule; `crontab -l` lists the current user's jobs. The cron daemon must be running for scheduled tasks to execute.

## Key skills developed

- Editing files directly from the terminal using Nano and understanding Vim's modal workflow.
- Distinguishing encrypted SSH-based copying from HTTP/HTTPS downloads.
- Starting and stopping a temporary Python HTTP server and validating a file transfer.
- Identifying hidden files and safely reading their contents.
- Inspecting process metadata and understanding foreground/background job control.
- Understanding how cron schedules recurring commands.

## Reflection

This session showed me how Linux fundamentals connect to practical cybersecurity work. File transfers taught me to check how data moves between systems and verify the result. Process inspection taught me to look at what is running and interpret evidence before acting. Understanding cron also introduced me to automation and the importance of monitoring scheduled tasks.

I am continuing to build a strong foundation in Linux administration and command-line problem-solving, documenting each practical exercise as I progress toward a career in cybersecurity.

---

*This journal documents an authorised TryHackMe training session and accompanying learning notes. Lab flags are redacted from the public screenshots to avoid spoiling the exercises. Private lab IP addresses are shown as recorded; they are specific to the training environment.*

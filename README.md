# Authlog-Lastb-Emulator - Shell Script emulating last and lastb Commands
## 📌 Project Overview

This project implements a shell script that emulates the behavior of the Linux commands last and lastb by parsing authentication logs (/var/log/auth.log[1-4]).
Unlike the original tools that rely on the binary files /var/log/wtmp and /var/log/btmp, our script works directly with text-based log files and supports both successful (last) and failed (lastb) login sessions.

## 🛠️ Features

Emulation of last and lastb:
- last → successful login sessions.
- lastb → failed authentication attempts.

Filtering options :

-n NUM → limit the number of displayed entries.

-s START_TIME → filter by start date/time.

-t END_TIME → filter by end date/time.

-p PERIOD → relative time periods 

- Support for compressed logs using zcat.
- Cross-distribution compatibility with Linux systems using systemd or syslog.

## 🔧 Implementation Details

- Language/Environment: Shell script (Bash), tested on Ubuntu 24.04.
- Core utilities: grep, awk, cut, head, cat, zcat, date.
- Argument parsing: implemented using getopts.
- Temporary file handling: ensures original logs remain unaltered.

## ⚡ Performance & Limitations

Performance:
* Time complexity: O(n), where n = number of log lines.
* Memory usage: minimal (line-by-line processing).

Limitations:

* Slight differences from original last/lastb outputs due to log format.
* Reboots are not displayed (unlike native last).
* Processing very large or multiple compressed logs may impact speed.

## ▶️ How to Run

1. Ensure your system has access to /var/log/auth.log (and optional .gz archives).
2. Clone or download the script.
3. Give execution permission:

```
chmod +x myscript.sh
```

4. Run with desired options:

```
./myscript.sh last -n 10
./myscript.sh lastb -s "2024-09-01" -t "2024-09-05"
```
## ✅ Conclusion

The developed script is a lightweight, portable, and flexible alternative to the native last and lastb commands. 

It demonstrates the ability to analyze authentication logs directly, supports filtering and compressed archives, and can be easily adapted for system administration and security monitoring tasks.

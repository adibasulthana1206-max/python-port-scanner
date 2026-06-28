# Python Port Scanner

A simple command-line tool built in Python that scans a website for open network ports. Built as part of my cybersecurity learning journey.

## What it does

- Takes any website as input from the user
- Checks if the website actually exists before scanning
- Checks a list of common ports (FTP, SSH, DNS, HTTP, HTTPS, etc.)
- Reports which ports are open
- Measures and displays how long the scan took
- Handles errors gracefully if the website doesn't exist

## How it works

The script uses Python's built-in `socket` library to attempt a connection to each port on the target website. If the connection succeeds, the port is reported as open. It also uses `try`/`except` error handling to catch invalid website names without crashing.

## How to run it

1. Make sure you have Python installed
2. Run the script: `python python-port-scan.py`
3. Enter a website when prompted (example: `google.com`)
4. View the results

## What I learned

This was my first networking project. I learned how sockets work, how TCP connections succeed or fail, how to use Python functions for reusable code, and how to handle errors properly instead of letting a program crash.

## Disclaimer

This tool should only be used on websites and servers you own or have explicit permission to scan.

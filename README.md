# Port Scanner

A simple Python-based port scanner that supports scanning single or multiple targets.

## Requirements

- Python 3.x
- termcolor library

## Installation

1. Clone or download the script.
2. Install the required dependency:

pip install termcolor

## Usage

Run the script:

python port_scanner.py

You will be prompted to:
1. **Enter target(s)** — a single IP or multiple IPs separated by commas.
2. **Enter number of ports** — scans from port 1 up to the entered number.

## Examples

**Single target:**
[*] Enter Targets To Scan(split them by ,): 192.168.1.1
[*] Enter How Many Ports You Want To Scan: 1024

**Multiple targets:**
[*] Enter Targets To Scan(split them by ,): 192.168.1.1, 192.168.1.2
[*] Enter How Many Ports You Want To Scan: 500

## Output

[+] Port Opened 80
[+] Port Opened 443

## Notes

- Closed or filtered ports are silently skipped.
- Ensure you have proper authorization before scanning any network or system.
- Scanning without permission may be illegal.

## Disclaimer

This tool is intended for **educational purposes** and **authorized testing only**.
The author is not responsible for any misuse.

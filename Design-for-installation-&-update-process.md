## Goals
- install with a single shell command
- install by downloading & running a single binary file
- entire config stored in a single file, easy to export from web UI
- APT-resistant update mechanism
- automatic updates by default
- opt-out of automatic updates (needs auth)
- authentication mechanism

## Assumptions
- install directory is always /opt/gatekeeper/
- OS services are always managed through systemd

## Installation
1. (if not root) Gain root privileges
2. (if not installed and `PORTABLE` not in env) Install
    - explain the process on STDOUT
    - show 10-second countdown
    - unpack embedded files to /opt/gatekeeper/
    - link the systemd service
    - start the service
    - execve journalctl -fu gatekeeper
3. Show greeting on STDOUT
4. Check each network interface and classify into (WAN, LAN, IGNORE)
    - also find a free private IP subnet (preferably 10.0.0.1/16)
5. (if not configured) Configure the WAN interface with DHCP
6. (if not configured) Configure the LAN interface with 10.0.0.1/16

## TODO: Update
## Goals

- install with a single shell command
- install by downloading & running a single binary file
- entire config stored in a single file, easy to export from web UI
- APT-resistant update mechanism
- automatic updates by default
- opt-out of automatic updates (needs auth)

## Assumptions

- install directory is always /opt/gatekeeper/
- OS services are always managed through systemd

## Installation

Single command version:
```shell
curl https://github.com/mafik/gatekeeper/releases/gatekeeper-latest -o gatekeeper && chmod +x gatekeeper && sudo ./gatekeeper
```

1. (if not root) Gain root privileges (execve sudo argv[0])
2. (if not installed and `PORTABLE` not in env) Install
    - explain the process on STDOUT
    - show 10-second countdown
    - unpack embedded files to /opt/gatekeeper/
    - link the systemd service
    - start the service
    - execve journalctl -fu gatekeeper
3. Otherwise (root & `PORTABLE` or running from /opt/gatekeeper/) - proceed to [Startup](#startup)

## Startup

1. Show greeting on STDOUT
2. Update /opt/gatekeeper/ based on embedded files
3. Check each network interface and classify into (WAN, LAN, IGNORE)
    - also find a free private IP subnet (preferably 10.0.0.1/16)
4. (if not configured) Configure the WAN interface with DHCP
5. (if not configured) Configure the LAN interface with 10.0.0.1/16
6. Start DNS, DHCP & HTTP servers
7. Notify systemd about completed startup, respond to watchdog pings
8. Pick a random time uniformly between 0 and 24h, after specified time, and then after every 24h, perform [Update](#update)

## Update

1. Gatekeeper receives an update package (through regular polling or push message)
    1. HTTPS polling
        - no-go due to reliance on additional actors that might exploit the network
    2. TCP Polling
        - Periodically connect to a central server (TCP port 1338)
        - Encrypt connection (hardcoded ECC key, then switch to AES-256)
        - Client advertises its version
        - Server may provide update package in the response
        - [+] gradual rollouts with stability monitoring on the central server
        - [-] centralized (single point of failure, ongoing maintenance costs) (at 1e6 clients, ~12 connections / second)
    3. Push message
        - Gatekeeper instances form an overlay network
        - All connections encrypted (DH + AES-256)
        - Peers advertise their versions
        - When a peer has a more recent version and more than 24 hours of uptime (maybe less for urgent updates), it pushes its update to other peers
        - [+] distributed, arbitrary number of peers
        - [-] self-supervised rollout (no monitoring, potential catastrophic failure on bad update)
        - note: interesting library for overlay networks https://github.com/hmatuschek/libovlnet/tree/master/src
2. Update is verified against hardcoded ECC key
3. Server replaces its own binary with the updated one and requests systemd restart

## Configuration

All configuration is done through environment variables. Default (read-only) values are stored at [`/opt/gatekeeper/gatekeeper.service`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#Environment=) but may be overridden using [`systemctl edit`](https://www.freedesktop.org/software/systemd/man/systemctl.html#edit%20UNIT%E2%80%A6).

Gatekeeper persists its own configuration by altering `/etc/systemd/system/gatekeeper.service.d/override.conf` (the same as `systemctl edit`).

## TODOs

- [x] Installation
  - [ ] (optional) Function that restarts the current process as root (`execve sudo argv[0]`, also graphically - with something like `gksu`)
  - [x] Installation check (not running under `systemd` and no `PORTABLE` in env)
  - [x] Installation explainer & countdown
  - [x] Embed necessary files in the binary
  - [x] Extract embedded files during installation
  - [x] `systemctl enable --now /opt/gatekeeper/gatekeeper.service` during installation
  - [x] `execve journalctl -fu gatekeeper` after installation completes
- [ ] Startup
  - [x] Classify network interfaces into LAN / WAN / IGNORE
  - [x] Find a free private IP subnet
  - [ ] (if not configured) Configure WAN interface with DHCP
  - [x] (if not configured) Configure LAN interface
    - [x] Assign IP & network mask
    - [x] Bring interface up
    - [x] Enable IP forwarding
    - [x] Enable NAT masquerade
  - [x] Start DHCP, DNS & HTTP servers
  - [x] Notify systemd about completed startup
  - [x] Respond to watchdog pings
- [ ] (Proper, mesh-based) Update
  - [ ] Functions for ECC crypto
  - [ ] Functions for AES crypto
  - [ ] Functions for signing ELF files with ECC keys & verifying signatures
  - [ ] Functions for secure communication
  - [ ] Update server & code for the client
  - [ ] Schedule & periodically run updates
  - [ ] Replace own binary & restart after update
- [ ] (Hacky, HTTPS-based) Update
  - [ ] Functions for ECC crypto
  - [ ] Functions for signing ELF files with ECC keys & verifying signatures
  - [ ] Well-known URL for distributing updates
  - [ ] Schedule & periodically run updates
  - [ ] Replace own binary & restart after update

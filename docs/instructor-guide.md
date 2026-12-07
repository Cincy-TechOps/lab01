# Lab 01 - Setup Guide

## Equipment Checklist
<!-- markdownlint-disable MD026 -->
### Each Bag (2) should have...

- [ ] Switch
- [ ] Power source / strip - 1
- [ ] AC power
- [ ] Raspberry Pi
- [ ] Raspberry Pi Power
- [ ] Ethernet cables - 11 (1 for the Pi, 10 for endpoints)
- [ ] Endpoints - 10

### The Cart should have...

- [ ] Cold-spare Raspberry Pi
- [ ] Spare Pi power
- [ ] Spare AC power - 2
- [ ] Spare Ethernet cables
- [ ] Console cables - 2

## Setup

First verify that all equipment is turned on, from the management Pi SSH into the student facing servers `(192.168.0.1xx)` and start the lan-games server:

```bash
cd lan-games

docker compose up -d
```

## After the lab

- [ ] Static IP and arp cache has been removed on the laptops
- [ ] TURN OFF Pi's by running `sudo poweroff` before unplugging

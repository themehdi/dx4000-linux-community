# DX4000 Linux Community

Community Linux support for the WD Sentinel DX4000.

This project aims to extend the useful life of the DX4000 with a modern Debian-based environment and practical hardware support.

## Development status

Pre-release documentation only. No installable package or supported release is available yet.

## Community edition goals

- Debian 13 support and automated setup.
- Automatic hostname and IP address display on the LCD.
- Resilient Boot & RAID Recovery: boot with a supported degraded array, avoid unnecessary boot dependencies on data arrays, and provide safe recovery access.
- Basic hardware support, subject to compatibility and upstream license review.

## Resilient Boot & RAID Recovery

A core Community feature, not a Pro-only option.

On a DX4000 development system running Debian 13, boot was verified with a healthy RAID1 system array and a degraded RAID5 data array (three of four members). Boot completed in 35.592 seconds, with the data volume mounted read-write and SSH and Samba available.

The tested configuration used a 30-second systemd fallback timer for the standard mdadm last-resort service and a 60-second device timeout. The Community installer will generalize this configuration without hard-coded array UUIDs or device names.

The installer implementation and broader missing-disk, rebuild and unavailable-array scenarios still require validation. No forced assembly or destructive recovery is permitted.

## Documentation

- [Installation](docs/INSTALLATION.md)
- [RAID recovery](docs/RAID-RECOVERY.md)
- [Compatibility](docs/COMPATIBILITY.md)
- [Roadmap](ROADMAP.md)
- [Security](SECURITY.md)

## DX4000 Linux Pro — Coming Soon

A separate professional edition is planned, with advanced drive LED and LCD controls, intelligent fan management, advanced monitoring and notifications, and backup automation.

These features are planned, not released. Pricing and availability will be announced after validation.

## Safety

Back up your data before modifying storage or boot configuration. Never assume a degraded array is recoverable. This project is independent and is not affiliated with Western Digital.

## Licensing

Source distribution and licensing will be established after reviewing upstream dependencies and their obligations.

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

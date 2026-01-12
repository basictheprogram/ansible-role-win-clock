# realtime.win_clock

An Ansible role to configure Windows time synchronization settings, including
timezone configuration, Windows Time service management, and NTP peer setup.

This role ensures Windows systems maintain accurate time by configuring the
W32Time service with reliable NTP sources.

---

## Requirements

### Control Node
- Ansible >= 2.12
- ansible.windows collection

### Managed Nodes
- Windows 10 or later
- Windows Server 2016 or later
- Administrator privileges required for time service configuration

---

## Role Variables

### Defaults (from defaults/main.yml)

    ntp_peers:
      - us.pool.ntp.org

### Variable Reference

| Variable | Default | Description |
|----------|---------|-------------|
| timezone | None (required) | Windows timezone string (e.g., "Central Standard Time", "Eastern Standard Time") |
| ntp_peers | ["us.pool.ntp.org"] | List of NTP server addresses to configure as time sources |

### Common Timezone Values

- `Central Standard Time` - US Central Time
- `Eastern Standard Time` - US Eastern Time
- `Pacific Standard Time` - US Pacific Time
- `Mountain Standard Time` - US Mountain Time
- `UTC` - Coordinated Universal Time

For a complete list of Windows timezone strings, run on Windows:
```powershell
Get-TimeZone -ListAvailable
```

---

## Dependencies

None.

---

## Platform Support

| Platform | Supported |
|----------|-----------|
| Windows 10 | Yes |
| Windows 11 | Yes |
| Windows Server 2016+ | Yes |

---

## Example Playbook

### Basic Usage

    - hosts: windows
      gather_facts: true
      roles:
        - role: realtime.win_clock
          vars:
            timezone: "Central Standard Time"

### Custom NTP Servers

    - hosts: windows_servers
      gather_facts: true
      roles:
        - role: realtime.win_clock
          vars:
            timezone: "Eastern Standard Time"
            ntp_peers:
              - time.nist.gov
              - time.google.com
              - time.cloudflare.com

### Multiple Time Sources

    - hosts: all_windows
      gather_facts: true
      roles:
        - role: realtime.win_clock
          vars:
            timezone: "UTC"
            ntp_peers:
              - 0.pool.ntp.org
              - 1.pool.ntp.org
              - 2.pool.ntp.org
              - 3.pool.ntp.org

---

## What This Role Does

1. **Sets Windows Timezone** - Configures the system timezone using `win_timezone`
2. **Enables Windows Time Service** - Ensures W32Time service is running and set to auto-start
3. **Configures NTP Peers** - Sets up manual NTP peer list for time synchronization
4. **Forces Time Resync** - Triggers immediate time synchronization after configuration changes

---

## Handlers

The role includes a handler to force time resynchronization:

- **Resync Windows Time** - Executes `w32tm /resync /force` when NTP configuration changes

---

## Tags

All tasks are tagged with `win_clock` for selective execution:

```bash
# Run only time configuration tasks
ansible-playbook site.yml --tags win_clock

# Skip time configuration
ansible-playbook site.yml --skip-tags win_clock
```

---

## Notes

- The `timezone` variable is **required** and must be a valid Windows timezone string
- NTP configuration requires administrator privileges
- Changes to NTP peers will trigger an immediate time resynchronization
- The W32Time service must be running for time synchronization to work
- Multiple NTP peers provide redundancy for time sources

---

## License

MIT

---

## Author Information

[Bob Tanner](https://github.com/basictheprogram),
[Real Time Enterprises, Inc.](http://www.real-time.com)

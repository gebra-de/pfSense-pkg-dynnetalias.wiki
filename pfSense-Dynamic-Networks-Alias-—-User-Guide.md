# Dynamic Networks Alias — User Guide

Dynamic Networks Alias (Auto Alias) combines networks from multiple pfSense interfaces into a single, automatically maintained firewall alias.

This guide covers three basic operations: **finding, creating, and managing dynamic network aliases**.

## 1. Finding Dynamic Network Aliases

Navigate to **Firewall → Auto Alias**.

<img width="206" height="273" alt="Auto_alias_menue" src="https://github.com/user-attachments/assets/ef7adfec-0542-4de5-ac87-6f5ee44c6601" />

The overview displays all configured dynamic network aliases.

<img width="1024" height="256" alt="alias_listing" src="https://github.com/user-attachments/assets/7001acf4-8894-4a51-b181-aaec16025451" />

Each entry shows:

| Column | Description |
|---|---|
| Alias Name | Name of the native pfSense alias |
| Address Family | Selected IPv4 and/or IPv6 address classes |
| Interfaces | Interfaces contributing networks |
| Edit | Modify an existing alias |
| Delete | Remove an existing alias |

Click **Add** to create a new alias.

## 2. Creating a Dynamic Network Alias

Click **Add** on the overview page.

<img width="1264" height="477" alt="select_alias_interface" src="https://github.com/user-attachments/assets/41288921-1322-4a45-9783-b256296a04c4" />

### Alias Name

Enter a unique native pfSense alias name using letters, numbers, and underscores.

Example: `internal_networks`

### Address Family

Select the address classes to include:

- IPv4 networks
- IPv6 Global Unicast Address (GUA) networks
- IPv6 Unique Local Address (ULA) networks

The available selections allow supported combinations of these address families.

### Interfaces

Select at least two interfaces whose networks should be combined.

Hold **Ctrl** (Linux/Windows) or **Command** (macOS) to select multiple interfaces.

For example, selecting `LAN`, `OPT2`, and `OPT3` combines their matching networks into one alias.

### Save

Click **Save** to store the alias configuration.

The resulting native pfSense alias can be used in standard firewall rules.

## 3. Managing Existing Aliases

Navigate to **Firewall → Auto Alias**.

### Editing an Alias

Click the edit icon next to an existing alias.

Modify the address-family selection or included interfaces, then click **Save**.

### Deleting an Alias

Click the delete icon next to the alias you want to remove.

Before deleting an alias, verify that it is not referenced by existing firewall rules.

### Applying Changes

Use the overview page's **Save** button where required to persist changes.

## Automatic Updates

Auto Alias automatically maintains network definitions when relevant interface addresses or prefixes change.

This is particularly useful for dynamic IPv6 Prefix Delegation, where static network aliases would otherwise require manual maintenance.

**Important:** Auto Alias manages network aliases, not firewall rules. Existing firewall policies remain under administrator control.

## Related Information

For installation, compatibility, release information, and technical details, visit the [project repository](https://github.com/gebra-de/pfSense-pkg-dynnetalias).
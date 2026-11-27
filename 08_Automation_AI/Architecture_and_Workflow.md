# Architecture and workflow notes

**Input:** CSV employee requests with RequestID, Action, identity, department, title, office and semicolon-separated TargetGroups.

**Directory layout:** `OU=JMLLab` contains a `Groups` OU and a `Users` OU. `Users` contains IT, HR, Finance, Operations and Disabled Users. Eight global security groups represent department, role, approval and VPN access.

**Processing:** The workflow routes each row by Action. JOINER provisions; MOVER updates attributes, changes OU and reconciles project-managed groups; LEAVER disables, removes project-managed groups and moves the account to Disabled Users. A CSV report records request, action, account, target OU, groups, status and timestamp.

**Controls:** Preview is the default for the consolidated script. Applying changes requires `-Execute`. The script validates OU and group prerequisites and restricts group reconciliation to an allowlist.

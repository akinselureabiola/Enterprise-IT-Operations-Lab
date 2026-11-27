# Snipe-IT Asset Lifecycle

This is one of the practical exercises in my Enterprise Foods GmbH IT
Operations Lab.

I used Snipe-IT to work through a simple asset lifecycle scenario: a
fictional employee receives a company laptop, then the laptop is
returned to IT as part of an offboarding process. The records in this
exercise are fictional.

## Environment

-   Asset management: Snipe-IT
-   Hosting: Contabo Ubuntu VPS
-   Deployment: Docker
-   Database: MariaDB
-   Access: Browser through an SSH tunnel from my Mac
-   Employee: Fatima Yusuf
-   Asset tag: `EFG-LAP-001`
-   Serial number used in the lab: `EFGSN001`
-   Category: Laptop
-   Model/manufacturer shown in Snipe-IT: Dell

## What I did

### Added the employee

I created a Snipe-IT user record for Fatima Yusuf and added her job
title as Finance Assistant.

### Registered the laptop

I created an asset record for a Dell laptop and used `EFG-LAP-001` as
its asset tag.

### Checked out the laptop

I used the Snipe-IT checkout process to assign the laptop to Fatima
Yusuf. Snipe-IT confirmed that the asset was checked out successfully.

### Checked the laptop back in

I used the check-in process to simulate the laptop being returned during
employee offboarding. I added an offboarding note and completed the
check-in.

Snipe-IT confirmed the check-in. The asset was no longer assigned to
Fatima and its status showed as **Ready to Deploy**.

## Evidence

Place the screenshots from this exercise in the `screenshots` folder:

-   `01-asset-checked-out.png` --- the laptop assigned to Fatima Yusuf.
-   `02-asset-checked-in.png` --- the successful check-in, with the
    asset available as Ready to Deploy.

## What this exercise shows

This exercise gave me a chance to work through the asset side of
employee offboarding in Snipe-IT.

Disabling a user account and recovering a company device are separate
tasks. Disabling an account does not tell the IT team where a laptop is,
who has it, or whether it has been returned. Keeping the asset record up
to date gives the team a record of assignment and return.

## Current scope and next steps

This was a manual asset tracking exercise using fictional data. Snipe-IT
is not currently connected to my Active Directory lab, and no LDAP or
LDAPS integration was configured.

Possible next steps:

-   Review and standardize asset naming and model details.
-   Configure useful departments and locations in Snipe-IT.
-   Explore LDAP/LDAPS integration after secure network connectivity
    between the VPS and the local AD lab is in place.
-   Document how asset recovery fits into the wider joiner-mover-leaver
    process.

This is a lab environment, not a production deployment.

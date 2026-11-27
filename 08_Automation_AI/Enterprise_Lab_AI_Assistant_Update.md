# Enterprise Lab AI Assistant – Knowledge Update

Project: Active Directory Joiner-Mover-Leaver (JML) Lifecycle Automation
Status: Initial interactive lab implementation completed and verified on 2026-11-21.
Location in Enterprise IT Operations Lab: `08_Automation_AI/AD_JML_Lifecycle_Automation`
Environment: Windows Server 2016 VM in VirtualBox; AD DS; domain `bpurple.com`; DC `DC01`; PowerShell ActiveDirectory module.

Completed: JMLLab OU structure (Groups and Users; IT, HR, Finance, Operations, Disabled Users); eight global security groups; CSV-based processing of eight fictional employee records; four JOINER accounts created; two MOVER accounts updated and moved; two LEAVER accounts disabled and moved to Disabled Users; group memberships inspected; final account verification showed six enabled and two disabled accounts.

The original interactive session is the verified execution evidence. The packaged `Invoke-JMLAutomation.ps1` is a consolidated reusable script prepared from the demonstrated workflow and is preview-only by default; its end-to-end execution still needs a separate validation run before describing the script itself as tested.

Future sessions: do not recreate the lab or repeat initial account creation. Continue with script validation in the isolated lab, add robust logging/error handling/approval and rollback controls, document screenshots, then publish to GitHub. Treat all sample identities as fictional. Never run this against production AD.

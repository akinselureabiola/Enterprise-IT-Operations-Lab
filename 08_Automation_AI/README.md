# Active Directory Joiner-Mover-Leaver (JML) Lab

I worked on this lab to get more practical experience with managing employee accounts in Active Directory using PowerShell.

The idea was to simulate what happens in a company's IT department when someone joins the organization, changes roles, or leaves.

I used a Windows Server 2016 virtual machine running in VirtualBox, with Active Directory configured under the `bpurple.com` domain.

## Lab environment

- Windows Server 2016
- Oracle VirtualBox
- Active Directory Domain Services
- PowerShell
- ActiveDirectory PowerShell module
- Domain: `bpurple.com`
- Domain Controller: `DC01`

## What I worked on

I created an organizational structure called `JMLLab`, with separate OUs for IT, HR, Finance, Operations, and Disabled Users. I also created security groups to manage access based on departments and job roles.

The main part of the exercise involved three scenarios.

**Joiner:** I created four new user accounts, placed them in the correct department OUs, and assigned their security groups.

**Mover:** I worked with two existing accounts, updated their department and job title, changed their group memberships, and moved them to the appropriate OUs.

**Leaver:** I disabled two accounts, removed their lab-managed access groups, and moved them into the Disabled Users OU.

## Results

I processed eight fictional employee records in total.

| Action | Accounts processed |
|---|---:|
| Joiners | 4 |
| Movers | 2 |
| Leavers | 2 |

After completing the exercise, I checked the accounts in Active Directory using PowerShell. The final result was six enabled accounts and two disabled accounts. Both leaver accounts were in the Disabled Users OU.

## What I learned

One thing this exercise reinforced for me is that managing user accounts involves more than just creating or disabling them. You also need to pay attention to group membership, department changes, organizational placement, and access removal.

It also gave me a better understanding of how PowerShell can help with repetitive account administration tasks.

## Files in this folder

- `AD_JML_Test_Users.csv` – sample employee records used for the exercise.
- `Architecture_and_Workflow.md` – notes on the directory structure and workflow.
- `Enterprise_Lab_AI_Assistant_Update.md` – project notes for continuing the lab.

## Next steps

I want to revisit this exercise and turn the commands into a reusable PowerShell script. I also plan to add better error handling, logging, and execution reports so that the process can be tested more consistently.

This was a practical exercise using fictional employee records in my own lab environment. It was not a production Active Directory deployment.
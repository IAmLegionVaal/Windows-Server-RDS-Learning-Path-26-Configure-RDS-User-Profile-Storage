# Windows Server RDS Learning Path 26 — Configure RDS User Profile Storage

**Level:** Intermediate · **Module:** 26/70

## Goal
Implement a profile-storage strategy and test first logon, repeat logon, growth and recovery.

## Setup
1. Choose User Profile Disks, FSLogix or another supported profile method.
2. Create a dedicated secured share on a file server or lab data volume.
3. Configure the collection profile path and size.
4. Log on as two users and create profile data.
5. Test repeat logon and a temporary storage outage.
6. Measure profile size and logon time.
7. Document exclusions, backup and recovery.

```powershell
Get-RDSessionCollectionConfiguration -CollectionName 'RDS-Lab-Desktop' `
  -ConnectionBroker 'RDS01.corp.lab' | Format-List *
Get-SmbShare
Get-ChildItem 'D:\RDSProfiles' -Force -ErrorAction SilentlyContinue
Get-WinEvent -LogName Application -MaxEvents 100 | Where-Object ProviderName -match 'User Profile'
```

## Evidence
Store share/NTFS permissions, collection profile settings, first/repeat logon timing, profile size, outage test and recovery result under `evidence/`.

## Troubleshooting
Temporary profiles usually require checking share reachability, permissions, disk attachment, free space and User Profile Service events.

## Security
Profile stores contain sensitive user data. Restrict access, back them up and protect them from ransomware.

## Rollback
Back up user data before disabling or changing the profile method.

## Next
`Windows-Server-RDS-Learning-Path-27-Test-Multiple-Concurrent-User-Sessions`

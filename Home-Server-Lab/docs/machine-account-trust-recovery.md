# Incident: restored Windows client fails domain trust check

**Environment:** VM 107 and VM 106, isolated recovery bridge, December 5, 2026.

## Symptom and diagnosis

`Test-ComputerSecureChannel` returned False despite successful DC discovery. `nltest /sc_query` reported success even before repair, so I did not use that result alone to declare the trust healthy.

![09-secure-channel-failure](../images/recovery-2026-12-05/09-secure-channel-failure.png)

I checked DNS, domain membership, Netlogon service, time offset, the AD computer object and relevant event logs. The computer account existed and was enabled. Time samples were within a millisecond; different displayed time zones did not indicate clock skew. Client event 5719 reported failure to establish a secure session. TCP ports 88, 135, 389 and 445 were reachable. These tests narrowed the issue but did not prove a password mismatch or rule out every RPC/network issue.

![11-ad-computer-account](../images/recovery-2026-12-05/11-ad-computer-account.png)

![13-tcp-port-tests](../images/recovery-2026-12-05/13-tcp-port-tests.png)

## Repair

On the restored Windows client, in elevated PowerShell, after verifying that the target DC was the isolated recovery copy:

```powershell
$cred = Get-Credential
Test-ComputerSecureChannel -Repair -Server DC-01.ad.seasonandsavour.com -Credential $cred -Verbose
Test-ComputerSecureChannel -Server DC-01.ad.seasonandsavour.com -Verbose
nltest /sc_query:ad.seasonandsavour.com
```

The repair returned True. The follow-up test returned True, and the result persisted after reboot. This changes machine-account trust credentials; never perform it against the live DC from a duplicate recovery client.

![14-secure-channel-repair](../images/recovery-2026-12-05/14-secure-channel-repair.png)

## Functional verification

Initial post-reboot share tests returned False. In a subsequent domain administrator session, `whoami` returned `ad\administrator`, the logon server was DC-01, Kerberos tickets were present and both share checks returned True. The earlier share-test identity was not shown, so the exact reason for that initial failure remains unconfirmed.

```powershell
whoami
$env:LOGONSERVER
klist
Test-Path '\\DC-01.ad.seasonandsavour.com\SYSVOL'
Test-Path '\\DC-01.ad.seasonandsavour.com\NETLOGON'
gpupdate /force
gpresult /r
gpresult /h C:\Users\Public\recovery-gpresult.html /f
```

![18-sysvol-netlogon-success](../images/recovery-2026-12-05/18-sysvol-netlogon-success.png)

Computer and user policy refresh completed successfully. The Default Domain Policy appeared under computer settings; no user GPO was applied. Local Group Policy was filtered as empty, not evidence of a failed refresh. No custom policy or standard-user sign-in was tested.

## Conclusion

Machine trust was restored without a domain leave/rejoin. A restored machine-account password mismatch is a reasonable hypothesis, not a confirmed root cause. The functional checks establish recovery within the tested scope.

# Phase 3: Windows Domain Lab

## Setup

**Step 1:** Built two VMs in VirtualBox

DC01 runs Windows Server 2022 with a NAT adapter and an internal network (`labnet`). CLIENT01 runs Windows Pro on `labnet` only.

**Step 2:** Set a static IP on DC01

Set `10.0.0.10/24` on the `labnet` adapter with DNS `10.0.0.10` and no gateway. Left the NAT adapter on automatic.

```
ipconfig /all
ping 10.0.2.2
ping 8.8.8.8
```

**Step 3:** Created the domain

Renamed the server to DC01, added the AD DS and DNS roles and promoted it to `lab.local`.

**Step 4:** Tidied up DNS

Added `8.8.8.8` as a forwarder and stopped the NAT adapter registering its address.

```
nslookup google.com 127.0.0.1
```

**Step 5:** Set up DHCP

Created a scope from `10.0.0.100` to `10.0.0.200` with DNS `10.0.0.10`.

**Step 6:** Joined CLIENT01 to the domain

```
ipconfig /renew
ipconfig /all
```

**Step 7:** Created a user and group

Made the `Staff` OU, the user `jdoe` and the security group `Sales`.

**Step 8:** Shared a folder and mapped it

Shared `C:\Shares\Sales`, gave `Sales` Modify permission and mapped it as drive S: with Group Policy.

**Step 9:** Reset a password

Reset `jdoe`'s password in Active Directory Users and Computers and forced a change at next sign-in.

**Step 10:** Locked and unlocked an account

Set the lockout threshold to 3 in the Default Domain Policy, locked `jdoe` out with wrong passwords, then unlocked it.

```
gpupdate /force
```

**Step 11:** Disabled a leaver

Disabled `jdoe` and removed it from `Sales`. Re-enabled it afterwards for testing.

**Step 12:** Broke and fixed DHCP

Deactivated the scope, saw CLIENT01 get a `169.254` address, then activated it and renewed.

```
ipconfig /release
ipconfig /renew
```

**Step 13:** Broke and fixed DNS

Stopped the DNS service. Ping by IP still worked but name lookup failed. Started the service again.

```
ipconfig /flushdns
ping 10.0.0.10
nslookup dc01.lab.local
```

## What went wrong

**Problem:** `ping 8.8.8.8` gave "destination host unreachable".

**Cause:** Two extra `0.0.0.0` On-link routes, seen with `route print -4`.

**Fix:**

```
route delete 0.0.0.0
ipconfig /renew
```

**Problem:** The Domain option on CLIENT01 was not clickable.

**Cause:** Windows Home can't join a domain.

**Fix:** Installed Windows Pro.

**Problem:** `jdoe` couldn't change the password at first sign-in.

**Cause:** Likely the password didn't meet the domain's rules.

**Fix:** Chose a longer, more complex password.

## What I learned

Built a small domain from scratch and saw how DNS, DHCP, groups and Group Policy work together, and how to trace a network fault through the route table. Practised common help desk tasks, and learned that a `169.254` address points to DHCP, while a working ping with a failed lookup points to DNS.

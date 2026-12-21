# C2 Agent: client.exe fails to connect back to Kali

**Symptom:**

`client.exe` ran but never connected, Kali listener (`listener.py` / `nc -lvnp 5555`) stayed silent / client printed "could not connect to attacker machine!" even though the listener was definitely up and running and i havnt touched the code since last valid test push.

**What I checked:**

listener was running, port was correct (5555), same lab network. Ran `ip a` on Kali - **IP had changed (new NAT/DHCP lease)**.

**Cause:**

`client.cpp` had the old Kali IP hardcoded in `inet_addr("old kali IP")`. When Kali's IP changed, the client was trying to connect to an address that no longer belonged to Kali.

**Fix:**

Updated `inet_addr` to the new IP from `ip a`, recompiled, reran the client: connected immediately.

**Lesson:**

Hardcoded IPs are fragile in a DHCP/NAT lab. Before blaming the code, verify the current IP. Long term: pass the IP as an argument or use a hostname that resolves dynamically.

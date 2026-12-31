# Kali IP rotation on reboot (eth2 / 192.168.7.x)

**Symptom:** After rebooting Kali, the C2 agent/listener IP no longer matches, eth2 got a different 192.168.7.x address, so callbacks to the old hardcoded IP fail.

**What I checked:**
- `ip a` : eth2 on 192.168.7.x (e.g. 192.168.7.24); eth0/eth1 on other networks.
- `ip route | grep eth2` : `default via 192.168.7.1 dev eth2 proto dhcp src 192.168.7.24`.
  The `proto dhcp` confirms the address is leased, not static.
- `nmcli -t -f NAME,DEVICE con show --active` : `Wired connection 3:eth2`.
  So the NetworkManager profile for eth2 is "Wired connection 3".

**Cause:** eth2 is the VirtualBox NAT/NAT Network adapter. On every boot Kali requests a DHCP lease from VirtualBox's built-in DHCP server. It often returns the same address, but not always, the lease may expire or be reassigned, another VM may hold it first, the VM MAC may change, or a snapshot restore changes state. Nothing wrong with Kali; the adapter is simply dynamic.

**Fix:** switch the eth2 profile to a static address (outside the DHCP pool if possible):

```bash
sudo nmcli con mod "Wired connection 3" ipv4.method manual ipv4.addresses 192.168.7.104/24 ipv4.gateway 192.168.7.1 ipv4.dns "8.8.8.8,1.1.1.1" connection.autoconnect yes
sudo nmcli con down "Wired connection 3" && sudo nmcli con up "Wired connection 3"
ip a show eth2
ip route | grep eth2
ping -c 2 8.8.8.8

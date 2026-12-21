# fiber-networking-troubleshooting
Personal troubleshooting runbooks and documentation notes for PPPoE, VLAN tagging, and custom router setups.
# Fiber & Router Troubleshooting Notes

Practical troubleshooting runbooks and documentation drafts covering common ISP connectivity issues when configuring third-party routers (such as OpenWrt) on GPON/EPON fiber networks.

> **Note:** These are generalized personal notes written for educational and documentation practice. No proprietary ISP configurations or customer data are included.

---

## 1. PPPoE Connection Timeout / PADI Packet Loop

### Symptom
A customer replaces their default ISP router with a custom router (e.g., OpenWrt), enters valid PPPoE credentials, and sees the WAN interface stuck in a continuous `Timeout waiting for PADO packets` loop.

### Root Cause
Many fiber ISPs encapsulate PPPoE traffic inside a specific **802.1Q VLAN ID** on the WAN port. If the router sends untagged PPPoE discovery (`PADI`) frames, the upstream Optical Line Terminal (OLT) drops the packets silently.

### Diagnostic Steps
1. Check system logs (`logread | grep pppd`) to confirm repeated `PADI` transmissions with zero `PADO` responses.
2. Verify whether the Optical Network Terminal (ONT) is operating in bridge mode or routing mode.
3. Confirm the required WAN VLAN ID with the service provider.

### Resolution (OpenWrt WAN Interface)
1. Navigate to **Network -> Interfaces -> Devices**.
2. Create or edit a **802.1q VLAN** device bound to the physical WAN port (e.g., `eth0.100` for VLAN 100).
3. Assign the `wan` interface to use the newly tagged VLAN device rather than the raw physical port.
4. Re-enter PPPoE username/password and click **Save & Apply**.

---

## 2. Standard Log Collection Checklist for Escalations
Before escalating a persistent fiber drop or authentication failure:
- [ ] Physical optical signal levels verified (RX power within acceptable dBm range)
- [ ] ONT PON/LOS LED states recorded
- [ ] WAN interface mode confirmed (DHCP vs. PPPoE vs. Static)
- [ ] VLAN tagging verified on custom hardware
- [ ] Sanitized `pppd` / system handshake logs attached

---
## Additional Runbooks
- [Wi-Fi & DNS Connectivity Troubleshooting Guide](./wifi-dns-troubleshooting.md)

# Wi-Fi & DNS Connectivity Troubleshooting Guide

A quick-reference runbook for isolating local wireless issues versus upstream DNS or ISP routing failures.

---

## 1. "Connected, No Internet" (DNS Resolution Failure)

### Symptom
Devices connect to Wi-Fi and obtain a valid local IP address, yet websites fail to load with `DNS_PROBE_FINISHED_NXDOMAIN` or timeout errors.

### Diagnostic Steps
1. **Test raw IP reachability:** Run `ping 8.8.8.8` or `ping 1.1.1.1` from a connected client.
   - If the ping **succeeds**, the physical fiber link and ISP routing are working; the fault is DNS resolution.
   - If the ping **fails**, the issue is upstream of the local network (WAN/ONT/OLT).
2. **Test domain lookup:** Run `nslookup example.com` to see which DNS server is responding or timing out.

### Resolution
1. Log into the router's DHCP/LAN settings.
2. Override broken ISP-assigned DNS forwarders with reliable public resolvers (e.g., `1.1.1.1` and `8.8.8.8`).
3. Renew the client's DHCP lease (`ipconfig /renew` on Windows or toggle Wi-Fi off/on) to distribute the updated DNS settings.

---

## 2. Intermittent Wi-Fi Drops & Slow Throughput on Fiber Links

### Symptom
Wired Ethernet tests achieve full subscribed fiber speeds, while wireless devices suffer packet loss, high latency, or frequent disconnects.

### Root Cause
2.4 GHz co-channel interference in dense apartment buildings, suboptimal channel width, or aggressive band-steering thresholds.

### Diagnostic & Optimization Steps
1. **Separate SSIDs for testing:** Temporarily split 2.4 GHz and 5 GHz bands to verify if clients are stuck on congested 2.4 GHz channels.
2. **Scan wireless environment:** Check neighboring AP overlap and set 2.4 GHz strictly to non-overlapping channels (**1, 6, or 11**) at **20 MHz** channel width.
3. **Optimize 5 GHz:** Set channel width to **40 MHz** or **80 MHz** on a clear non-DFS channel for higher throughput.
4. **Verify placement:** Ensure the router is elevated and clear of thick concrete walls or metal enclosures.

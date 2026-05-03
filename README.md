# Wireshark & Network Analysis

### Why I did this lab:

Networking is the underlying backbone of all IT infrastructure. While I have solid experience managing systems and Active Directory at a high level, I wanted to dive deeper into packet-level analysis. The ability to view, inspect, and reconstruct TCP streams is an absolute necessity for cybersecurity and incident response. This lab allowed me to simulate real-world troubleshooting and threat-hunting scenarios, moving beyond just knowing *that* a connection happened, to seeing exactly *how* and *why* it happened at the protocol level.

### Environment & Prerequisites

- **Hypervisor:** Oracle VirtualBox
- **Server OS:** Windows Server 2025 Datacenter (Evaluation)
- **Analysis Tool:** Wireshark
- **Virtual Network:** Internal Network (`192.168.10.x` Subnet) + NAT Adapter

---

### Initial Setup & Virtual Routing

Because my Active Directory lab environment was intentionally isolated on an Internal Network, my server didn't have an internet connection to download Wireshark to start this lab.

- To fix this without breaking my local domain, I shut down the VM, went into **Settings > Network**, and enabled **Adapter 2**, attaching it to **NAT**.
- This provided the server with an external route to download and install Wireshark while preserving the internal AD network.

![VirtualBox Network Adapter Settings](assets/4377A9D1-8951-47D9-9265-28D3B23E2C27.png)

Then I was able to download & install Wireshark.

---

## Capturing and filtering live traffic

After installation, I captured traffic on ethernet 2 for around 20 seconds then stopped.

![Wireshark Interface Selection](assets/88CE06DB-7A67-459F-8DCB-FAB8D29FFBD9.png)

Did an `nslookup` on google.com. 

However, I had some issues due to not having a DNS forwarder setup on my DC. It was asking itself for the IP address of google.com instead of using public DNS. The command below set up Google’s and Cloudflare’s public DNS as the forwarders. After that, the `nslookup` finally worked.

<details>
<summary>View DNS Forwarder Script</summary>

```powershell
Add-DnsServerForwarder -IPAddress 8.8.8.8, 1.1.1.1 -PassThru
```

</details>

![DNS Forwarder Setup](assets/8288D422-17B1-4FF7-819E-1799384A3362.png)

I then performed a simple DNS query in Wireshark to look at the A record that Google replied with. It matches our `nslookup`.

![DNS Query in Wireshark](assets/image.png)

---

## Reading a TCP three-way handshake & Tracing DNS lookups

To practice tracing connections, I started a new Wireshark capture and navigated to a purposely vulnerable test site: `zero.webappsecurity.com/login.html`.

After about 10 seconds, I stopped the capture. I ran an `nslookup` on the URL to grab its IP address (`54.82.22.214`), and then used the following filter in Wireshark to isolate the traffic:

<details>
<summary>View Wireshark Filter</summary>

```powershell
nslookup [zero.webappsecurity.com/login.html](https://zero.webappsecurity.com/login.html)
tcp and ip.addr == 54.82.22.214
```

</details>

![TCP Handshake Wireshark Capture](assets/image%201.png)

---

## Spotting cleartext credentials in HTTP

To demonstrate the inherent security risks of unencrypted HTTP traffic, I started a new packet capture, went back to the `zero.webappsecurity.com` login page, and entered some dummy credentials (`testuser` / `administrator`).

<details>
<summary>View HTTP POST Filter</summary>

```powershell
http.request.method == POST
```

</details>

I was able to look at the packet and see exactly what I typed in.

![Cleartext Credentials in Wireshark](assets/image%202.png)

---

## Following and reconstructing TCP streams

Started a new capture and went back to the same website. Filtered with a simple `http` query in Wireshark.

![Following TCP Stream](assets/A16E142E-98E0-4823-BE97-7105FFF944AD.png)

This view reconstructs the complete conversation:

- **Red text** represents the browser's (client) request.
- **Blue text** represents the server's response.

This is exactly how incident responders reconstruct what happens during a network event. The stream view shows the complete payload data, what commands were sent, the exact headers, and how the server responded.

---

## Saving .pcap files & exporting only specified packets

Finally, I practiced exporting network artifacts. In a real-world help desk or SOC environment, engineers frequently request `.pcap` files attached to tickets.

If you enter in a filter, you can then choose to export only that filter by going to **File > Export Specified Packets**.

![Export Specified Packets](assets/2A712AC6-D3D0-4A82-8012-DD147D1D549E.png)

---

## What I Learned (The Troubleshooting Phase)

- **DNS Forwarding is Crucial:** When I first tried to generate traffic for my capture, it failed. Because my Domain Controller was on an isolated internal network, it was asking *itself* for external IP addresses. I had to drop into PowerShell and configure `8.8.8.8` and `1.1.1.1` as forwarders just to get the `nslookup` to route properly.
- **Hypervisor Routing:** Giving the server internet access to download Wireshark without breaking the Active Directory environment taught me a lot about dual-homing VMs (combining an Internal Network adapter with a NAT adapter).
- **Seeing is Believing:** We all know HTTP is insecure, but physically capturing my own typed credentials (`testuser` / `administrator`) in plain text inside a POST request really drove home how trivial it is for an attacker to steal data on unencrypted networks.
- **Filtering the Noise:** A 20-second packet capture generates a massive amount of background noise. I learned that knowing the exact syntax to filter down to specific IPs and protocols (like `tcp and ip.addr == X.X.X.X` or `http.request.method == POST`) is the only way to actually find the needle in the haystack.
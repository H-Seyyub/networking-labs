# Connectivity troubleshooting

The initial bridged/network mismatch produced 100% packet loss. After correcting the VM network configuration, ping showed 0% loss. The lab uses two owned virtual machines.

## Commands

```bash
ip a
ip route
ping -c 4 <peer-ip>
ss -tulnp
```

Inspect each VM's adapter mode, addresses and subnet before changing firewall settings. A VM usually sees its virtual Ethernet interface rather than the host's physical Wi-Fi interface. Wireshark captures depend on the selected interface and network mode.

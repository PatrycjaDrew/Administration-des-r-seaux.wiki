### Configuration des interfaces réseau de l'hyperviseur

| Appareil         | Adresse MAC           | Dénomination sous Linux  | Bridge associé (Proxmox) |  Adresse IP  | VLAN ID (ou Linux Bridge)|
|------------------|-----------------------|--------------------------|--------------------------|--------------|--------------------------|
| Proxmox 4341     | `BC:24:11:92:BF:D9`   | `vmbr0`                  | `net0`                   | 172.16.0.34  | /                        |
| VM100 (Routeur)  | `BC:24:11:0B:5E:73`   | `ens18`                  | `net0`                   | 172.16.0.134 | vmbr0                    |
|                  | `BC:24:11:0B:5E:73`   | `ens19`                  | `net0`                   | 10.34.1.1    | 341                      |
|                  | `BC:24:11:0B:5E:73`   | `ens20`                  | `net0`                   | 10.34.2.1    | 342                      |
| | |   |  | |
| VM111 (WinServ-01)| `BC:24:11:5C:A9:D8`   | `ens10`                  | `net0`                   | 10.34.1.10  | 341                      |
| VM112 (WinServ-02)| `BC:24:11:20:D1:16`   | `ens18'                  | `net0`                   | 10.34.2.10  | 342                      |
| VM113 (WinClient)| `BC:24:11:20:D1:16`   | `ens18'                  | `net0`                   | 10.34.2.20  | 341                      |
| VM117 (LibreNMS) | `BC:24:11:62:47:61`   | `ens19`                  | `net1`                   | 10.34.2.20   | 342                      |
| Proxmox 4342     | `BC:24:11:58:AE:3E`   | `enp6s8`                 | `net0`                   | 172.16.0.234 | /                        |




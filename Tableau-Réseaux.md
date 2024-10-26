### Configuration des interfaces réseau de l'hyperviseur

| Appareil         | Interface réseau | Adresse MAC           | Dénomination sous Linux  | Bridge associé (Proxmox) |
|------------------|------------------|-----------------------|--------------------------|--------------------------|
| Proxmox 4341     | `vmbr0`          | `BC:24:11:92:BF:D9`   | `vmbr0`                  | `net0`                   |
| VM100            | `ens10`          | `BC:24:11:0B:5E:73`   | `ens10`                  | `net0`                   |
| VM101            | `ens10`          | `BC:24:11:5C:A9:D8`   | `ens10`                  | `net0`                   |
| VM102            | `ens18`          | `BC:24:11:20:D1:16`   | `ens18'                  | `net0`                   |
|                  | `ens19`          | `BC:24:11:62:47:61`   | `ens19`                  | `net1`                   |
|                  | `ens20`          | `BC:24:11:EF:2F:7A`   | `ens20`                  | `net2`                   |
| Proxmox 4342     | `enp6s18`        | `BC:24:11:EF:2F:7A`   | `ens20`                  | `net2`                   |




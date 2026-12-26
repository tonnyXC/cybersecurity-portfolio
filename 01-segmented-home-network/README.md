# Segmented Home Network: Isolating Untrusted Devices by Design

## The problem

My landlord asked if he could plug his security camera system into my router. I wanted to say yes — but a camera system I don't own or control, sitting on the same network as my desktop and homelab, is exactly the kind of untrusted device that turns a flat home network into a liability. Cameras and IoT devices are frequent targets: weak credentials, infrequent firmware updates, and always-on connections to vendor clouds.

So instead of plugging it into my existing network, I redesigned the network around one principle: **devices with different trust levels should not share a segment.**

## Design

Three routers, three zones, each on its own subnet. Routers 2 and 3 connect upstream to Router 1.

```mermaid
flowchart TD
    ISP[Internet] --> R1[Router 1 — Trusted core<br/>Wi-Fi OFF]
    R1 --> SW[Switch]
    SW --> LAB[Homelab: Proxmox, NAS, Raspberry Pi services]
    SW --> DESK[Desktop]
    R1 --> R2[Router 2 — Untrusted / camera segment<br/>static IP, own subnet]
    R2 --> CAM[Landlord's security camera system]
    R2 -. planned .-> WFC[Wi-Fi cameras for security testing practice]
    R1 --> R3[Router 3 — Home & guest wireless<br/>own subnet]
    R3 --> HOME[Phones, laptops, smart TVs, Alexa]
    R3 --> GUEST[Guest mode for visitors]
    R3 --> PI[Pi-hole DNS filtering & monitoring]
```

### Zone 1 — Trusted core (Router 1)
- Wi-Fi disabled; wired only through a switch
- Homelab (Proxmox, NAS, Raspberry Pi services) and my desktop
- Nothing joins this segment casually — physical access required

### Zone 2 — Untrusted devices (Router 2)
- Dedicated to the landlord's camera system, assigned a static IP
- Its own subnet, separate from everything I own
- Wi-Fi left available on this router on purpose: I plan to add Wi-Fi cameras here and practice testing them (default credentials, exposed services, firmware issues) in a segment where a compromised camera can't reach my lab

### Zone 3 — Home & guest (Router 3)
- Everyday browsing: phones, laptops, smart TVs, Alexa
- Guest mode enabled for visitors, so guests never get the main home credentials or reach home devices
- Pi-hole runs on this segment, providing DNS filtering and query logging for home devices

## Why this design

- **Blast radius:** if a camera or a guest's phone is compromised, it lands in its own segment — not next to my NAS, backups, or desktop.
- **Least privilege:** each device class gets only the network access it needs. The camera system needs internet; it does not need my homelab.
- **Visibility:** Pi-hole DNS logs on the home segment show what devices are resolving, which is a simple, effective monitoring layer.
- **Room to practice:** the camera segment doubles as a safe place to learn how IoT devices fail, without experimenting on my real network.

## What I learned

- Segmentation is a decision, not a product. Spare routers and subnet planning achieved what VLANs do in enterprise networks: separate trust zones with controlled paths between them.
- Saying "yes, safely" to a stakeholder request is a real security skill. The goal wasn't to block the cameras — it was to make the risk acceptable.
- Guest access, IoT, and trusted systems have different risk profiles and should be treated that way from the start, not after an incident.

## Skills demonstrated

Network segmentation · subnetting · static IP assignment · DNS filtering/monitoring (Pi-hole) · wireless security (guest isolation, disabling unused radios) · threat modeling · stakeholder communication

## Future improvements

- Centralized logging/SIEM (Wazuh) collecting from lab hosts
- Firewall rules between segments instead of relying on NAT boundaries alone
- Documented asset inventory and a mini risk assessment for the whole setup

# eGPU Enclosure

Ever wanted to fire up Fortnite on your shoddy laptop? Well now you can!

Most of our laptops are GPU bottlenecked by integrated graphics that pair with a strong CPU. That's why big companies have started to make external desktop GPU enclosures. But they are expensive! That's why I'm designing my own.

I'm designing a PCB that lets a USB4 laptop connect to a desktop GPU. The MAIWO K1717 bridge tunnels PCIe over USB-C. My Altium board takes the bridge's M.2 PCIe link, routes it to a full-size GPU slot, and supplies slot power from an ATX power supply.

**Status.** Routing is complete and the latest Altium DRC reported zero violations. Fabrication, reset measurements, and hardware validation are pending.

```mermaid
flowchart LR
    Host["Laptop"] <-->|USB4 over USB-C| Bridge["MAIWO K1717"]
    Bridge <-->|PCIe x4| Edge
    subgraph Board["Custom adapter PCB"]
        Edge["M.2 M-key edge"] <-->|Lanes 0-3| Slot["PCIe x16 slot"]
        ATX["24-pin ATX input"] -->|12 V + 3.3 V| Slot
    end
    Slot <--> GPU["Desktop GPU"]
    PSU["ATX PSU"] --> ATX
    PSU -.->|Auxiliary power if needed| GPU
```

- **Data.** The slot accepts a physical x16 card and is wired for x4. Each lane has a transmit and a receive differential pair, so traffic can travel in both directions at once. Gen4 is a design target.
- **Control.** The board carries the differential reference clock (`REFCLK`), clock request (`CLKREQ#`), and wake signal (`WAKE#`). The reset circuit combines the bridge's `PERST#` with the PSU's `PWR_OK` so the GPU is held in reset until both signals allow release.
- **PCB.** I routed all eight PCIe data pairs and REFCLK on a four-layer board with two inner ground references. The main data runs use 0.158 mm traces and a 0.127 mm gap for a modeled 85 Ω differential impedance. I pulled the ground pours back from the M.2 notch and cleaned up the slot's solder mask.
- **Power.** I rebalanced the 12 V feed between the slot's two rows. At 5.5 A with equal contact resistances, the modeled peak dropped from 1.22 A to 1.12 A. The contact rating is 1.10 A, so full slot load remains unverified.

## PCB layout

![3D Altium render showing the PCIe x16 slot, M.2 edge fingers, and 24-pin ATX footprint](docs/pcb-layout-3d.png)

![2D PCB routing with top and bottom copper color-coded and the three connectors labeled](docs/pcb-layout-2d.png)

[Altium project](altium/eGPU_Enclosure.PrjPcb) · [PCB layout](altium/eGPU_Riser.PcbDoc) · [Schematic preview](docs/schematic.png) · [M.2 footprint library](altium/eGPU_Footprints.PcbLib)

*The PCB includes the placed footprints. The vendor source libraries for the PCIe slot and ATX connector are separate.*

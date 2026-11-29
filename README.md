# eGPU Enclosure

Ever wanted to fire up Fortnite on your shoddy laptop? Well now you can!

Most of our laptops are GPU bottlenecked by integrated graphics that pair with a strong CPU. That's why big companies have started to make external desktop GPU enclosures. But they are expensive! That's why I'm designing my own.

I'm designing a PCB that lets a USB4 laptop connect to a desktop GPU. The MAIWO K1717 bridge tunnels PCIe over USB-C. My Altium board takes the bridge's M.2 PCIe link, routes it to a full-size GPU slot, and supplies slot power from an ATX power supply.

**Status:** Schematic complete. The custom M.2 edge footprint is drafted. Board placement, routing, fabrication, and hardware testing are pending.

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
- **Control.** The board carries the differential reference clock (`REFCLK`) and clock request (`CLKREQ#`). The reset circuit combines the bridge's `PERST#` with the PSU's `PWR_OK` so the GPU is held in reset until both signals allow release.
- **PCB.** I built a 67-contact M.2 M-key footprint with pads on both faces and a reference for the keyed notch. Next I’ll verify pin mapping and fit, then lay out the controlled-impedance PCIe pairs. Power sequencing still needs checking before hardware bring-up.

[Altium project](altium/eGPU_Enclosure.PrjPcb) · [Schematic preview](docs/schematic.png) · [M.2 footprint library](altium/eGPU_Footprints.PcbLib)

*Vendor footprints for the PCIe slot and ATX connector are external dependencies.*

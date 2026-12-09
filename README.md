# eGPU Enclosure

Ever wanted to fire up Fortnite on your shoddy laptop? Well now you can!

Most of our laptops are GPU bottlenecked by integrated graphics that pair with a strong CPU. That's why big companies have started to make external desktop GPU enclosures. But they are expensive! That's why I'm designing my own.

I'm designing a PCB that lets a USB4 laptop connect to a desktop GPU. The MAIWO K1717 bridge tunnels PCIe over USB-C. My Altium board takes the bridge's M.2 PCIe link, routes it to a full-size GPU slot, and supplies slot power from an ATX power supply.

**Status:** Power and remaining control routing are in progress. Solder-mask cleanup, fabrication, and testing are pending.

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
- **PCB.** I routed all eight PCIe data pairs and REFCLK on a four-layer board with two inner ground references. On bridge-to-GPU lane 0, I matched the two traces to within 0.001 mm and verified 0.158 mm trace width and a 0.127 mm gap on the main run for a modeled 85 Ω differential impedance.

[Altium project](altium/eGPU_Enclosure.PrjPcb) · [PCB layout](altium/eGPU_Riser.PcbDoc) · [Schematic preview](docs/schematic.png) · [M.2 footprint library](altium/eGPU_Footprints.PcbLib)

*The PCB includes the placed footprints. The vendor source libraries for the PCIe slot and ATX connector are separate.*

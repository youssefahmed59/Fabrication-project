# From a twin-well CMOS process to a working inverter model

[Project report](./FinalReport_IEEE.pdf) · [Silvaco input deck](./Team2_CMOS_1um_Full.in.txt)

We built a 1 µm CMOS process in Silvaco ATHENA and used ATLAS to check how the resulting devices behave as an inverter. My part of the team project focused on **lithography, etching, the mask plan and the PMOS process flow**.

## Following the PMOS through the process

The challenge was to form the PMOS source and drain inside the n-well while protecting the NMOS region. The mask controls which parts of the wafer receive each implant. Once the gate is in place, the gate edge and sidewall spacers help set the lateral positions of the lightly and heavily doped regions.

A useful check is to follow the n-well contact through the cross-sections. It needs to reach the well independently of the p-type source and drain so that the body can be biased correctly.

## From geometry to electrical behavior

Start with the final cross-section in the report and locate both gates, the source and drain regions, and the body contacts. Then compare the inverter transfer curve with the supply current. The transition is where the output changes most rapidly and both devices can conduct at once.

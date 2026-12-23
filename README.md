# A two-candidate voting circuit

This Digital Logic Design project uses a four-bit input to enable voting. Each candidate has a four-bit counter. A comparator indicates which count is higher or whether the counts are equal.

![Voting circuit block diagram](block_diagram.png)

The Logisim diagram shows the full circuit. XNOR gates compare the input bits with the stored bits, and an AND gate checks that all four match. Each counter can represent 0 through 15. The Verilog files cover the counters and comparator as separate exercises.

## Simulate the two components

With Icarus Verilog installed, run these commands from the repository folder. The filenames have two `.v` extensions.

```bash
iverilog -s comparator_tst -o compare_sim comparator.v.v comparator_tb.v.v
vvp compare_sim
iverilog -s upcounter_testbench -o count_sim up_counter.v.v up_counter_tb.v.v
vvp count_sim
```

Open `comparator.vcd` and `up_counter.vcd` in a waveform viewer. The comparator test applies 12 and 12, 4 and 12, 15 and 12, then 0 and 0. Look for equal, less, greater and equal in that order. In the counter trace, check the reset signal over the first 20 time units before following the count.

| Component | Testbench |
|---|---|
| [Four-bit comparator](comparator.v.v) | [Four input pairs](comparator_tb.v.v) |
| [Up counter](up_counter.v.v) | [Clock and reset](up_counter_tb.v.v) |

[Project report](EVM_Project_Report.pdf.pdf) · [Simulation results](EVM_Simulation_Results.pdf.pdf)

## Circuit Design and Simulation
### Logisim Circuit

![Logisim Circuit](logisim_circuit.png)

### Comparator Simulation

![Comparator Waveform](comparator_waveform.png)

### Counter Simulation

![Counter Waveform](counter_waveform.png)

## Hardware Implementation

The circuit was also implemented and tested using physical hardware.

![Electronic Voting Machine Hardware](hardware_implementation.png)

## Institution


**Namal University, Mianwali, Pakistan**  
Department of Electrical Engineering

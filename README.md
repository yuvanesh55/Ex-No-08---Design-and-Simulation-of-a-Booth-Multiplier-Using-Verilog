# Ex No: 08 - Design and Simulation of a Booth Multiplier Using Verilog

## Aim
To design and simulate a **Booth Multiplier** using **Verilog HDL** and verify its functionality in **Synopsys VCS**.

## Tools Required
### Synopsys EDA Tools
- **Synopsys VCS (for Verilog HDL compilation and simulation)**

### Computer System
- Minimum **4GB RAM** and a **multi-core processor**

## Theory
Booth’s multiplication algorithm is an efficient way to perform **signed integer multiplication**. It reduces the number of **add/subtract operations** and handles negative numbers efficiently.

### Booth's Algorithm Steps:
1. **Initialize** the multiplier and multiplicand.
2. **Examine the least significant bit (LSB)** and previous bit:
   - If **01**, **add** the multiplicand.
   - If **10**, **subtract** the multiplicand.
   - If **00** or **11**, do nothing.
3. **Shift the result** right after each step.
4. Repeat for **n** bits.

## Simulation Procedure
1. Launch the Linux terminal and navigate to the working project directory.
2. Create a Verilog HDL design file and write the required module code.
3. Create a Verilog testbench to provide input stimuli and verify the functionality of the design.
4. ompile the Verilog design and testbench using the Synopsys VCS simulator.
5. Check for compilation errors and rectify them, if any.
6. Execute the generated simulation executable to perform the simulation.
7. Observe the simulation results in the terminal using appropriate system tasks such as $display and $monitor.
8. Generate waveform data using $dumpfile and $dumpvars, if required and supported by the simulation setup.
9. Verify the simulated outputs against the expected results.

## Flow Chart

![image](https://github.com/user-attachments/assets/a34dd25e-3043-4243-81a5-567165d3f4b2)


## Verilog Code for Booth Multiplier
```verilog
module booth_multiplier(
// control signals
input clk,
input load,
input reset,
//inputs
input [3:0] M,
input [3:0] Q,
//outputs
output [7:0] P);

reg [3:0] A          = 4'b0;
reg Q_minus_one = 0;
reg [7:0] P           = 8'b0;
reg [3:0] Q_temp      = 4'b0;
reg [3:0] M_temp      = 4'b0;
reg [2:0] Count       = 3'd4;

always @ (posedge clk)
begin
    if (reset == 1)
    begin
        A          = 4'b0;           // reset values
        Q_minus_one = 0;
        P          = 8'b0;
        Q_temp     = 4'b0;
        M_temp     = 4'b0;
        Count      = 3'd4;
    end

    else if (load == 1)
    begin
        Q_temp     = Q;
        M_temp     = M;
    end

    else if ((Q_temp[0] == Q_minus_one) && (Count > 3'd0))
    begin
        Q_minus_one = Q_temp[0];
        Q_temp      = {A[0], Q_temp[3:1]};  // right shift Q
        A           = {A[3], A[3:1]};       // right shift A
        Count       = Count - 1'b1;
    end

    else if ((Q_temp[0] == 0) && (Q_minus_one == 1) && (Count > 3'd0))
    begin
        A           = A + M_temp;
        Q_minus_one = Q_temp[0];
        Q_temp      = {A[0], Q_temp[3:1]};  // right shift Q
        A           = {A[3], A[3:1]};       // right shift A
        Count       = Count - 1'b1;
    end

    else if ((Q_temp[0] == 1) && (Q_minus_one == 0) && (Count > 3'd0))
    begin
        A           = A - M_temp;
        Q_minus_one = Q_temp[0];
        Q_temp      = {A[0], Q_temp[3:1]};  // right shift Q
        A           = {A[3], A[3:1]};       // right shift A
        Count       = Count - 1'b1;
    end

    else
    begin
        Count = 3'b0;
    end

    P = {A, Q_temp};
end

endmodule

```
## Verilog Test bench Code for Booth Multiplier
```verilog
module booth_multiplier_tb;

// Inputs
reg clk;
reg load;
reg reset;
reg [3:0] M;
reg [3:0] Q;

// Output
wire [7:0] P;

// Instantiate the Design Under Test (DUT)
booth_multiplier dut (
    .clk(clk),
    .load(load),
    .reset(reset),
    .M(M),
    .Q(Q),
    .P(P)
);

// Clock Generation
always #10 clk = ~clk;

initial begin
    // Initialize Inputs
    clk = 0;
    load = 0;
    reset = 1'b1;         // Assert reset
    M = 4'b0111;          // M = 7
    Q = 4'b1011;          // Q = -5

    #20;
    load = 1;             // Load M and Q
    reset = 1'b0;         // Deassert reset

    #20;
    load = 0;             // Start processing

    #150;
    $finish;
end
initial begin
  $dumpfile("wave.vcd");
  $dumpvars(0, booth_multiplier_tb);
end

endmodule


```
## Truth Table for Booth Multiplier (Example)

![image](https://github.com/user-attachments/assets/742744b0-15e9-4c7c-8e0e-13a77f25673e)


## Simulation Results


<img width="1913" height="1143" alt="724504368-6972a106-8177-40af-91bb-5dc70c22a69f" src="https://github.com/user-attachments/assets/e255720b-41c7-4875-adb8-040038a97857" />



## Results
Successfully designed and simulated a Booth Multiplier in Verilog.
Performed signed multiplication efficiently.


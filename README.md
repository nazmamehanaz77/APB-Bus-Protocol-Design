# AMBA APB Protocol Implementation in Verilog 

## Overview

This project implements the **AMBA Advanced Peripheral Bus (APB)** protocol using **Verilog HDL**. It consists of an APB Master, two APB Slaves, a top module connecting them, and a comprehensive testbench that verifies different APB transactions.

The design follows the APB protocol state machine with **IDLE**, **SETUP**, and **ENABLE** phases and supports both read and write operations.

---

## Project Features

- APB Master implemented using a Finite State Machine (FSM)
- Two APB Slave modules
- Address decoding for slave selection
- Read and Write transactions
- PREADY handshake support
- PSLVERR error signaling
- Wait state handling
- Back-to-back transfers
- Randomized transaction testing
- Modular Verilog implementation

---

## Project Structure

```
APB-Protocol-Verilog/
│
├── APB_master.sv      // APB Master
├── APB_slave.sv       // APB Slave
├── APB_top.sv         // Top module connecting master and slaves
├── design.sv          // Testbench
└── README.md
```

---

## APB Architecture

```
                  +-------------------+
                  |    APB Master     |
                  +---------+---------+
                            |
     -------------------------------------------------
     |            |            |           |          |
   PADDR       PWRITE      PWDATA     PENABLE      PSEL
                            |
             -------------------------------
             |                             |
      +-------------+               +-------------+
      | APB Slave 1 |               | APB Slave 2 |
      +-------------+               +-------------+
             |                             |
          PRDATA                       PRDATA
             \                           /
              -----------MUX------------
                     |
                  Read Data
```

---

## APB Master FSM

```
           transfer
     +-------------------+
     |                   |
     v                   |
+---------+        +-------------+
|  IDLE   | -----> |   SETUP     |
+---------+        +-------------+
                        |
                        |
                        v
                  +-------------+
                  |   ENABLE    |
                  +-------------+
                   |         |
             pready=0   pready=1
                   |         |
                   |         |
                   +---------+
```

---

## Address Mapping

| Address Range | Selected Slave |
|---------------|----------------|
| 0x000 - 0x0FF | Slave 1 |
| 0x100 - 0x1FF | Slave 2 |

The MSB of the 9-bit address determines which slave is selected.

---

## Signals

### Inputs

- PCLK
- PRESETn
- PADDR
- PWRITE
- PWDATA
- TRANSFER

### Outputs

- PRDATA
- PREADY
- PSLVERR

---

## Test Cases Implemented

| Test Case | Description |
|------------|-------------|
| TC1 | Basic Write Operation |
| TC2 | Basic Read Operation |
| TC3 | Address Decoding |
| TC4 | Write with Wait States |
| TC5 | Read with Wait States |
| TC6 | Error Handling (PSLVERR) |
| TC7 | Back-to-Back Transfers |
| TC8 | Out-of-Range Address |
| TC9 | Reset Verification |
| TC10 | Randomized Read/Write Transactions |

These test scenarios are implemented in the testbench. :contentReference[oaicite:0]{index=0}

---

## APB Transaction Flow

### Write Operation

1. Master enters SETUP state.
2. Master drives PADDR, PWDATA and PWRITE.
3. Master asserts PSEL.
4. Master enters ENABLE state.
5. PENABLE is asserted.
6. Slave asserts PREADY.
7. Data is written into slave memory.

---

### Read Operation

1. Master enters SETUP state.
2. Master drives PADDR.
3. PWRITE remains LOW.
4. PENABLE is asserted.
5. Slave places data on PRDATA.
6. Master captures PRDATA after PREADY is asserted.

---

## Functional Highlights

- FSM-based APB Master
- Memory-based APB Slaves
- Slave selection through address decoding
- Supports wait states using PREADY
- Error reporting through PSLVERR
- Supports consecutive transactions
- Easy to extend for additional slaves

---

## Tools Used

- Verilog HDL
- ModelSim / QuestaSim / Vivado Simulator (or any Verilog simulator)
- Git
- GitHub

---

## Future Improvements

- APB4 support
- Parameterizable number of slaves
- Configurable slave memory size
- SystemVerilog implementation
- UVM-based verification environment
- Functional coverage
- Assertions (SVA)

---

## Author

**Shaik Nazma Mehanaz**

B.Tech, Electronics and Communication Engineering

Indian Institute of Technology (IIT) Bhubaneswar


---

## License

This project is intended for learning and educational purposes.

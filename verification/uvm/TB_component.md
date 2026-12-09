# UVM Testbench Components

This guide explains the standard components in a UVM testbench and how they work together.

## 1. Testbench hierarchy

A typical UVM testbench is organized as follows:

```text
uvm_test
└── uvm_env
    └── uvm_agent
        ├── uvm_sequencer
        ├── uvm_driver
        └── uvm_monitor
└── uvm_scoreboard
```

## 2. Component roles

| Component | Purpose |
|---|---|
| `uvm_test` | Defines the scenario, configures the environment, and starts sequences. |
| `uvm_env` | Contains and connects reusable verification components. |
| `uvm_agent` | Groups the sequencer, driver, and monitor for a specific interface or protocol. |
| `uvm_sequencer` | Controls and arbitrates the sequence of transactions sent to the driver. |
| `uvm_driver` | Converts transactions into pin-level activity on the DUT interface. |
| `uvm_monitor` | Passes no activity to the DUT; observes bus or interface activity and publishes transactions. |
| `uvm_scoreboard` | Compares expected and actual behavior and reports mismatches. |
| `uvm_sequence_item` | Represents one transaction, such as a read or write request. |
| `uvm_sequence` | Produces a stream of sequence items for the sequencer. |

## 3. Data flow

```text
sequence -> sequencer -> driver -> DUT -> monitor -> scoreboard
```

A sequence generates transactions. The sequencer forwards them to the driver in an ordered stream. The driver drives the transaction on the interface. Independently, the monitor observes the same interface and sends observed transactions to the scoreboard.


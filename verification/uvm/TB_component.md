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

## 4. Active and passive agents

An agent can operate in either active or passive mode:

- **Active mode:** Contains a sequencer, driver, and monitor. Used when the agent generates stimulus.
- **Passive mode:** Contains only a monitor. Used only to observe existing activity.

The mode is commonly stored in a configuration object:

```systemverilog
is_active = UVM_ACTIVE;
```

## 5. Example: simple UVM agent

```systemverilog
class my_agent extends uvm_agent;
  `uvm_component_utils(my_agent)

  my_sequencer  sequencer_h;
  my_driver     driver_h;
  my_monitor    monitor_h;

  function new(string name = "my_agent", uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    monitor_h = my_monitor::type_id::create("monitor_h", this);

    if (get_is_active() == UVM_ACTIVE) begin
      sequencer_h = my_sequencer::type_id::create("sequencer_h", this);
      driver_h    = my_driver::type_id::create("driver_h", this);
    end
  endfunction

  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);

    if (get_is_active() == UVM_ACTIVE)
      driver_h.seq_item_port.connect(sequencer_h.seq_item_export);
  endfunction
endclass
```

## 6. Example: driver

```systemverilog
class my_driver extends uvm_driver #(my_sequence_item);
  `uvm_component_utils(my_driver)

  virtual bus_if vif;

  function new(string name = "my_driver", uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(virtual bus_if)::get(this, "", "vif", vif))
      `uvm_fatal("NOVIF", "Virtual interface was not configured")
  endfunction

  task run_phase(uvm_phase phase);
    my_sequence_item item;

    forever begin
      seq_item_port.get_next_item(item);
      drive_item(item);
      seq_item_port.item_done();
    end
  endtask

  task drive_item(my_sequence_item item);
    // Convert the sequence item fields into bus signals.
  endtask
endclass
```

## 7. Example: monitor

```systemverilog
class my_monitor extends uvm_monitor;
  `uvm_component_utils(my_monitor)

  uvm_analysis_port #(my_sequence_item) ap;
  virtual bus_if vif;

  function new(string name = "my_monitor", uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    ap = new("ap", this);

    if (!uvm_config_db#(virtual bus_if)::get(this, "", "vif", vif))
      `uvm_fatal("NOVIF", "Virtual interface was not configured")
  endfunction

  task run_phase(uvm_phase phase);
    my_sequence_item item;

    forever begin
      @(posedge vif.clk);
      item = my_sequence_item::type_id::create("item");
      // Capture the DUT interface signals into item.
      ap.write(item);
    end
  endtask
endclass
```

## 8. Example: scoreboard

```systemverilog
class my_scoreboard extends uvm_scoreboard;
  `uvm_component_utils(my_scoreboard)

  uvm_analysis_imp #(my_sequence_item, my_scoreboard) analysis_export;

  function new(string name = "my_scoreboard", uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    analysis_export = new("analysis_export", this);
  endfunction

  function void write(my_sequence_item item);
    // Compare the observed item against an expected model or queue.
  endfunction
endclass
```

## 9. TLM connections

UVM components communicate using TLM ports and exports:

- The monitor's `uvm_analysis_port` broadcasts transactions.
- A scoreboard's `uvm_analysis_imp` receives transactions.
- The driver's `seq_item_port` obtains items from a sequencer.
- The sequencer's `seq_item_export` sends items to the driver.

Example connection:

```systemverilog
monitor_h.ap.connect(scoreboard_h.analysis_export);
```

## 10. Test and environment

```systemverilog
class my_test extends uvm_test;
  `uvm_component_utils(my_test)

  my_env env_h;

  function new(string name = "my_test", uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    env_h = my_env::type_id::create("env_h", this);
  endfunction

  task run_phase(uvm_phase phase);
    my_sequence seq;

    phase.raise_objection(this, "Running test sequence");
    seq = my_sequence::type_id::create("seq");
    seq.start(env_h.agent_h.sequencer_h);
    phase.drop_objection(this, "Sequence completed");
  endtask
endclass
```

## 11. Common interview questions

### What is the difference between a monitor and a driver?

A driver drives stimulus into the DUT. A monitor only observes signals and creates transaction objects for subscribers such as scoreboards and coverage collectors.

### What is the difference between an agent and an environment?

An agent represents one interface or protocol and groups its sequencer, driver, and monitor. An environment can contain multiple agents and verification components, such as scoreboards and virtual sequencers.

### What is the role of a sequencer?

A sequencer receives sequence items from sequences and sends them to a driver. It also provides arbitration when multiple sequences compete for the same driver.

### What is the purpose of a scoreboard?

It checks DUT behavior by comparing expected results with actual observed transactions.

### When should an agent be passive?

Use passive mode when the testbench only needs to observe interface traffic, such as during regression tests or in verification environments that receive stimulus from an external source.

## 12. Quick revision

- `sequence`: creates transaction streams.
- `sequencer`: arbitrates and forwards transactions to the driver.
- `driver`: converts transactions into DUT pin activity.
- `monitor`: captures actual interface activity.
- `agent`: combines interface-specific verification components.
- `environment`: connects agents and reusable checkers.
- `test`: defines the scenario and starts stimulus.
- `scoreboard`: checks expected versus actual behavior.

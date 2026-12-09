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
| `uvm_monitor` | Does not drive the DUT; it observes bus or interface activity and publishes transactions. |
| `uvm_scoreboard` | Compares expected and actual behavior and reports mismatches. |
| `uvm_sequence_item` | Represents one transaction, such as a read or write request. |
| `uvm_sequence` | Produces a stream of sequence items for the sequencer. |

## 3. Data flow

```text
sequence -> sequencer -> driver -> DUT -> monitor -> scoreboard
```

A sequence generates transactions. The sequencer forwards them to the driver in an ordered stream. The driver drives the transaction on the interface. Independently, the monitor observes the interface and publishes observed transactions to components such as the scoreboard and coverage collector.

## 4. Sequencer

A sequencer is a UVM component that manages the flow of sequence items from sequences to a driver. It coordinates sequences, arbitrates when multiple sequences are requesting service, and transfers transactions through the UVM transaction-level modeling (TLM) interface. A sequencer is usually created in an active agent, where stimulus is generated and delivered to the DUT.

```systemverilog
class adder_sequencer extends uvm_sequencer #(adder_transaction);

    `uvm_component_utils(adder_sequencer)

    function new(string name = "adder_sequencer",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

endclass
```

A sequence commonly creates a request using the factory:

```systemverilog
req = adder_transaction::type_id::create("req");
```

### Sequence and sequencer compared

| Sequence | Sequencer |
|---|---|
| Generates stimulus. | Controls transaction flow to the driver. |
| Extends `uvm_sequence`. | Extends `uvm_sequencer`. |
| Is a UVM object. | Is a UVM component. |
| Uses `uvm_object_utils`. | Uses `uvm_component_utils`. |
| Usually contains a `body()` task. | Normally does not contain stimulus-generation logic. |
| Creates and randomizes transactions. | Arbitrates between sequences and provides items to the driver. |
| Uses `start_item()` and `finish_item()`. | Connects to the driver. |
| Is started on a sequencer. | Is instantiated as part of an agent. |

### How a sequence, sequencer, and driver work together

1. The sequence creates a transaction object.
2. The sequence requests permission to send it with `start_item(req)`.
3. The sequence randomizes or fills in the request, then calls `finish_item(req)`.
4. The sequencer arbitrates among requesting sequences and passes the completed item to the driver.
5. The driver requests an item with `seq_item_port.get_next_item(req)`.
6. The driver drives the item onto the DUT interface.
7. The driver completes the handshake with `seq_item_port.item_done()`.

The driver port and sequencer export are inherited from their UVM base classes; they are not declared manually in these examples. They are connected in the agent's `connect_phase`:

```systemverilog
function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    drv.seq_item_port.connect(seqr.seq_item_export);
endfunction
```

The driver base class provides `seq_item_port`, while the sequencer base class provides `seq_item_export`, request management, arbitration, and sequence-item handling.

## 5. Driver

A driver receives transactions from the sequencer and converts them into signal-level inputs for the DUT. It uses a virtual interface to drive stimulus according to the protocol. Drivers are created in active agents.

```systemverilog
class adder_driver extends uvm_driver #(adder_transaction);

    `uvm_component_utils(adder_driver)

    virtual adder_if vif;

    function new(string name = "adder_driver",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        if (!uvm_config_db #(virtual adder_if)::get(this, "", "vif", vif))
            `uvm_fatal("DRV", "Virtual interface not found")
    endfunction

    task run_phase(uvm_phase phase);
        forever begin
            seq_item_port.get_next_item(req);
            drive_transaction(req);
            seq_item_port.item_done();
        end
    endtask

    task drive_transaction(adder_transaction req);
        vif.a <= req.a;
        vif.b <= req.b;
        #1;
    endtask

endclass
```

For a FIFO interface that uses a clocking block, a driver might drive signals like this:

```systemverilog
task drive_transaction(fifo_transaction req);
    @(vif.drv_cb);
    vif.drv_cb.wr_en   <= req.wr_en;
    vif.drv_cb.rd_en   <= req.rd_en;
    vif.drv_cb.data_in <= req.data_in;
endtask
```

## 6. Monitor

A monitor observes interface signals without driving them. It samples signal-level activity, converts it into transaction-level data, and publishes transactions to a scoreboard or coverage collector. Monitors are used in both active and passive agents.

```systemverilog
class read_monitor extends uvm_monitor;

    `uvm_component_utils(read_monitor)

    virtual adder_if.wmon_mp vif;
    adder_config m_cfg;
    adder_transaction data_sent;
    uvm_analysis_port #(adder_transaction) monitor_port;

    function new(string name = "read_monitor",
                 uvm_component parent);
        super.new(name, parent);
        monitor_port = new("monitor_port", this);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        if (!uvm_config_db #(adder_config)::get(this, "", "adder_config", m_cfg))
            `uvm_fatal("MONITOR", "Configuration not found")
    endfunction

    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        vif = m_cfg.vif;
    endfunction

    task run_phase(uvm_phase phase);
        super.run_phase(phase);
        forever begin
            data_sent = adder_transaction::type_id::create("data_sent");
            collect_data();
        end
    endtask

    task collect_data();
        @(posedge vif.wmon_cb.write);
        data_sent.write = vif.wmon_cb.write;
        monitor_port.write(data_sent);
    endtask

endclass
```

## 7. Agent

An agent groups a sequencer, driver, and monitor for one DUT interface or protocol. An active agent creates a sequencer and driver to generate and drive stimulus. A passive agent creates only a monitor to observe activity. The operating mode is represented by the UVM-provided `uvm_active_passive_enum`, whose values are `UVM_ACTIVE` and `UVM_PASSIVE`.

```systemverilog
uvm_active_passive_enum is_active = UVM_ACTIVE;
// Or:
uvm_active_passive_enum is_active = UVM_PASSIVE;
```

Example agent:

```systemverilog
class design_agent extends uvm_agent;

    `uvm_component_utils(design_agent)

    design_sequencer seqr;
    design_driver    drv;
    design_monitor   mon;
    design_config    m_config;

    function new(string name = "design_agent",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);

        if (!uvm_config_db #(design_config)::get(this, "", "config", m_config))
            `uvm_fatal("AGENT", "Configuration not found")

        mon = design_monitor::type_id::create("mon", this);

        if (m_config.is_active == UVM_ACTIVE) begin
            seqr = design_sequencer::type_id::create("seqr", this);
            drv  = design_driver::type_id::create("drv", this);
        end
    endfunction

    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        if (m_config.is_active == UVM_ACTIVE)
            drv.seq_item_port.connect(seqr.seq_item_export);
    endfunction

endclass
```

## 8. Environment

An environment groups and connects agents, scoreboards, coverage collectors, and other verification components. It keeps the testbench structure reusable and avoids placing all verification logic in the test class.

```systemverilog
class fifo_env extends uvm_env;

    `uvm_component_utils(fifo_env)

    fifo_agent      agent;
    fifo_scoreboard scb;
    fifo_coverage   cov;
    fifo_config     m_config;

    function new(string name = "fifo_env",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);

        if (!uvm_config_db #(fifo_config)::get(this, "", "config", m_config))
            `uvm_fatal("ENV", "Configuration not found")

        agent = fifo_agent::type_id::create("agent", this);
        scb   = fifo_scoreboard::type_id::create("scb", this);
        cov   = fifo_coverage::type_id::create("cov", this);
    endfunction

    function void connect_phase(uvm_phase phase);
        super.connect_phase(phase);
        agent.mon.analysis_port.connect(scb.analysis_export);
        agent.mon.analysis_port.connect(cov.analysis_export);
    endfunction

endclass
```

## 9. Test

A UVM test is the top-level component that creates and configures the environment and controls the scenario. Tests can reuse the same environment while starting different sequences for reset, read, write, or random testing.

```systemverilog
class fifo_test extends uvm_test;

    `uvm_component_utils(fifo_test)

    fifo_env    env;
    fifo_config m_config;

    function new(string name = "fifo_test",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);

        m_config = fifo_config::type_id::create("m_config");
        m_config.is_active = UVM_ACTIVE;
        uvm_config_db #(fifo_config)::set(this, "env.agent", "config", m_config);
        env = fifo_env::type_id::create("env", this);
    endfunction

    task run_phase(uvm_phase phase);
        fifo_sequence seq;
        phase.raise_objection(this);
        seq = fifo_sequence::type_id::create("seq");
        seq.start(env.agent.seqr);
        phase.drop_objection(this);
    endtask

endclass
```

Use `run_phase()` for time-consuming activities such as starting sequences, generating stimulus, and waiting for DUT operations. The test raises an objection while its work is in progress and drops it when complete.

### Creating different tests

The same environment can be reused with different sequences and scenarios:

| Test class | Typical scenario |
|---|---|
| `fifo_write_test` | Write transactions. |
| `fifo_read_test` | Read transactions. |
| `fifo_full_test` | Fill the FIFO until it is full. |
| `fifo_empty_test` | Attempt reads when the FIFO is empty. |
| `fifo_random_test` | Random read/write transactions. |

A base test can create and configure the common environment, while derived tests provide their own `run_phase()` sequence. For example, a `fifo_read_test` can extend `fifo_base_test` and start a `fifo_read_sequence`; a `fifo_random_test` can similarly start a `fifo_random_sequence`.

### Selecting and executing a test

The top-level module can call `run_test()` without an argument and select a test using the `UVM_TESTNAME` plusarg:

```systemverilog
initial begin
    run_test();
end
```

For example, run a write test with:

```text
+UVM_TESTNAME=fifo_write_test
```

Alternatively, pass a test name directly:

```systemverilog
initial begin
    run_test("fifo_test");
end
```

`run_test()` asks the UVM factory to create and execute the selected test.

## 10. Transaction factory overrides

The factory can substitute a derived transaction class while the sequence continues to request the base transaction type. This is useful for changing transaction constraints or behavior without modifying the sequence.

Original transaction:

```systemverilog
class fifo_transaction extends uvm_sequence_item;

    `uvm_object_utils(fifo_transaction)

    rand bit [7:0] data;
    rand bit       wr_en;
    rand bit       rd_en;

    function new(string name = "fifo_transaction");
        super.new(name);
    endfunction

endclass
```

Derived transaction with a data-range constraint:

```systemverilog
class fifo_extended_transaction extends fifo_transaction;

    `uvm_object_utils(fifo_extended_transaction)

    constraint data_range {
        data inside {[100:200]};
    }

    function new(string name = "fifo_extended_transaction");
        super.new(name);
    endfunction

endclass
```

The sequence creates the base type through the factory:

```systemverilog
class fifo_sequence extends uvm_sequence #(fifo_transaction);

    `uvm_object_utils(fifo_sequence)

    fifo_transaction req;

    function new(string name = "fifo_sequence");
        super.new(name);
    endfunction

    task body();
        repeat (10) begin
            req = fifo_transaction::type_id::create("req");
            start_item(req);
            if (!req.randomize())
                `uvm_error("SEQ", "Randomization failed")
            finish_item(req);
        end
    endtask

endclass
```

A derived test can register a type override before the base test builds the environment and runs the sequence:

```systemverilog
class fifo_override_test extends fifo_base_test;

    `uvm_component_utils(fifo_override_test)

    function new(string name = "fifo_override_test",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        fifo_transaction::type_id::set_type_override(
            fifo_extended_transaction::get_type()
        );
        super.build_phase(phase);
    endfunction

endclass
```

Because the sequence creates `fifo_transaction` through the factory, the factory supplies `fifo_extended_transaction` instead. The derived constraint then applies during randomization.

## 11. Instance factory overrides

An instance override substitutes a type only for objects created under a matching factory instance path. For example, an environment can contain two agents, each with its own sequencer:

```systemverilog
class fifo_env extends uvm_env;

    `uvm_component_utils(fifo_env)

    fifo_agent agent1;
    fifo_agent agent2;

    function new(string name = "fifo_env",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        agent1 = fifo_agent::type_id::create("agent1", this);
        agent2 = fifo_agent::type_id::create("agent2", this);
    endfunction

endclass
```

The base test can start a sequence on each sequencer:

```systemverilog
task run_phase(uvm_phase phase);
    fifo_sequence seq1;
    fifo_sequence seq2;

    phase.raise_objection(this);
    seq1 = fifo_sequence::type_id::create("seq1");
    seq2 = fifo_sequence::type_id::create("seq2");
    seq1.start(env.agent1.seqr);
    seq2.start(env.agent2.seqr);
    phase.drop_objection(this);
endtask
```

Register an instance override in a derived test:

```systemverilog
class fifo_instance_override_test extends fifo_base_test;

    `uvm_component_utils(fifo_instance_override_test)

    function new(string name = "fifo_instance_override_test",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
        fifo_transaction::type_id::set_inst_override(
            fifo_extended_transaction::get_type(),
            "env.agent1.seqr.*"
        );
        super.build_phase(phase);
    endfunction

endclass
```

The instance path must match the factory creation context of the object being overridden. In this example, the intended target is the transaction created by a sequence running on `env.agent1.seqr`; the corresponding sequence on `agent2` is not intended to be affected. Verify the exact context path used by your UVM implementation and testbench when setting an instance override.

## 12. Top-level module and virtual interface

The top-level module instantiates the interface and DUT, makes the virtual interface available through the configuration database, and starts UVM. The testbench must also ensure the interface and DUT signal names match the actual design.

```systemverilog
module top;

    import uvm_pkg::*;
    `include "uvm_macros.svh"

    bit clk = 0;
    always #5 clk = ~clk;

    fifo_if intf(clk);

    fifo dut (
        .clk      (clk),
        .rst      (intf.rst),
        .wr_en    (intf.wr_en),
        .rd_en    (intf.rd_en),
        .data_in  (intf.data_in),
        .data_out (intf.data_out),
        .full     (intf.full),
        .empty    (intf.empty)
    );

    initial begin
        uvm_config_db #(virtual fifo_if)::set(null, "*", "vif", intf);
        run_test();
    end

endmodule
```

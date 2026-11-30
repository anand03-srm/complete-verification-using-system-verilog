# UVM Transaction-Level Modeling (TLM) — Complete Guide

This guide explains UVM Transaction-Level Modeling (TLM), the interfaces used to connect components, common communication patterns, TLM FIFOs, sequence/driver communication, and the basics of TLM-2.0.

> **Scope:** UVM TLM is a broad topic. Most testbenches use UVM's TLM-1 interfaces (especially analysis ports and FIFOs). TLM-2.0 provides a more detailed transaction interface, commonly used for models that need timing and delay information.

## 1. What is Transaction-Level Modeling?

Transaction-Level Modeling is a way for testbench components to communicate using objects that represent meaningful operations, rather than directly exchanging every pin transition.

For example, a monitor can turn bus activity into a transaction object:

```text
Address = 0x1000
Operation = WRITE
Data = 0xA5A5
```

The monitor can send that transaction to a scoreboard or coverage collector. Those components can reason about the operation without needing to decode the interface pins again.

```text
DUT pins -> Monitor -> Transaction -> Scoreboard / Coverage
```

TLM does not replace pin-level interaction with the DUT. Drivers and monitors still connect to the DUT through a virtual interface. TLM is mainly used for communication between verification components.

## 2. Why use TLM?

- **Encapsulation:** Components communicate through defined interfaces instead of reaching into each other's internals.
- **Reuse:** A monitor or scoreboard can be reused with different environments if the transaction type and interface stay compatible.
- **Separation of concerns:** The monitor observes pins, while the scoreboard checks transactions.
- **Broadcasting:** An analysis port can publish one transaction to multiple subscribers.
- **Buffering:** A TLM FIFO can decouple a producer from a consumer.
- **Typed communication:** TLM interfaces can be parameterized with the transaction type.

## 3. Transactions are objects

A transaction is usually a class derived from `uvm_sequence_item` or `uvm_object`. Sequence items are commonly used for stimulus; monitor-to-scoreboard transactions may use either a sequence item or another `uvm_object` class.

```systemverilog
class bus_transaction extends uvm_sequence_item;
  `uvm_object_utils(bus_transaction)

  rand bit          write;
  rand bit [31:0]   address;
  rand bit [31:0]   data;
  bit               error;

  function new(string name = "bus_transaction");
    super.new(name);
  endfunction

  function string convert2string();
    return $sformatf("write=%0b address=%08h data=%08h error=%0b",
                     write, address, data, error);
  endfunction
endclass
```

A transaction class can also define constraints, field automation macros, `do_copy`, `do_compare`, `do_pack`, and other utility methods as required by the testbench.

## 4. TLM-1 interface building blocks

The three common building blocks are **port**, **export**, and **implementation (imp)**.

- A **port** initiates a method call. It is normally owned by the component that sends a request or transaction.
- An **export** exposes or forwards an interface provided elsewhere in the component hierarchy.
- An **imp** provides the actual implementation of the interface method, often by forwarding the call to a method on its component.

A typical connection is:

```text
Producer port -> optional export(s) -> Consumer imp
```

Ports and exports are connected during `connect_phase`, after components have been created. The types on both ends must be compatible.

### Naming pattern

Common UVM interface names include:

- `uvm_blocking_put_port #(T)`
- `uvm_nonblocking_put_port #(T)`
- `uvm_blocking_get_port #(T)`
- `uvm_nonblocking_get_port #(T)`
- `uvm_blocking_peek_port #(T)`
- `uvm_analysis_port #(T)`
- `uvm_analysis_export #(T)`
- `uvm_analysis_imp #(T, IMP)`

Here, `T` is the transaction type. For `uvm_analysis_imp`, `IMP` is the component class that implements the `write()` callback.

## 5. Put, get, and peek

These interfaces are useful for point-to-point communication or communication through a FIFO.

### Put

A producer sends a transaction to a consumer.

- `put()` is blocking and may wait.
- `try_put()` is non-blocking and reports whether the transaction was accepted.
- `can_put()` checks whether a put can currently succeed.

### Get

A consumer requests and removes a transaction.

- `get()` is blocking and may wait until data is available.
- `try_get()` is non-blocking and reports whether a transaction was obtained.
- `can_get()` checks whether data is available.

### Peek

A consumer examines the next transaction without removing it.

- `peek()` is blocking and may wait until data is available.
- `try_peek()` is non-blocking.
- `can_peek()` checks whether a transaction is available to inspect.

Blocking methods are tasks because they can wait. Non-blocking methods are functions because they must return without consuming simulation time.

## 6. Blocking put example

The following shows the shape of a blocking put connection. In a real component, construct the port/imp in `build_phase`, connect them in `connect_phase`, and implement the consumer callback.

```systemverilog
class txn_producer extends uvm_component;
  `uvm_component_utils(txn_producer)

  uvm_blocking_put_port #(bus_transaction) put_port;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    put_port = new("put_port", this);
  endfunction

  task send(bus_transaction tr);
    put_port.put(tr);
  endtask
endclass

class txn_consumer extends uvm_component;
  `uvm_component_utils(txn_consumer)

  uvm_blocking_put_imp #(bus_transaction, txn_consumer) put_imp;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    put_imp = new("put_imp", this);
  endfunction

  task put(bus_transaction tr);
    `uvm_info("CONSUMER", tr.convert2string(), UVM_MEDIUM)
    // Consume or store the transaction here.
  endtask
endclass
```

The environment connects them:

```systemverilog
function void connect_phase(uvm_phase phase);
  super.connect_phase(phase);
  producer.put_port.connect(consumer.put_imp);
endfunction
```

For this simple point-to-point example, the port connects directly to the implementation. An export can be inserted when an interface needs to be exposed or forwarded through a hierarchy.

## 7. Analysis ports: publish and subscribe

An analysis port broadcasts a transaction to all connected analysis implementations. This is the most common TLM pattern for monitor-to-scoreboard and monitor-to-coverage communication.

The producer calls `write()`. The call is a function and does not wait for subscribers. Therefore, an analysis callback must not consume simulation time.

### Monitor producer

```systemverilog
class bus_monitor extends uvm_monitor;
  `uvm_component_utils(bus_monitor)

  uvm_analysis_port #(bus_transaction) ap;
  virtual bus_if vif;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    ap = new("ap", this);
    // Get vif from uvm_config_db in a complete testbench.
  endfunction

  task run_phase(uvm_phase phase);
    bus_transaction tr;

    forever begin
      // Wait for and decode one completed bus transfer here.
      @(posedge vif.clk);
      if (vif.valid && vif.ready) begin
        tr = bus_transaction::type_id::create("tr");
        tr.write   = vif.write;
        tr.address = vif.address;
        tr.data    = vif.data;
        tr.error   = vif.error;
        ap.write(tr);
      end
    end
  endtask
endclass
```

The signal names and transfer-detection logic above are illustrative; adapt them to the interface protocol.

### Subscriber using `uvm_analysis_imp`

```systemverilog
class bus_scoreboard extends uvm_scoreboard;
  `uvm_component_utils(bus_scoreboard)

  uvm_analysis_imp #(bus_transaction, bus_scoreboard) analysis_export;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    analysis_export = new("analysis_export", this);
  endfunction

  function void write(bus_transaction tr);
    `uvm_info("SCOREBOARD", tr.convert2string(), UVM_MEDIUM)
    // Update the model and compare expected and observed behavior here.
  endfunction
endclass
```

Connect them in the environment:

```systemverilog
function void connect_phase(uvm_phase phase);
  super.connect_phase(phase);
  monitor.ap.connect(scoreboard.analysis_export);
endfunction
```

### One producer, multiple subscribers

An analysis port can connect to more than one subscriber:

```systemverilog
monitor.ap.connect(scoreboard.analysis_export);
monitor.ap.connect(coverage.analysis_export);
monitor.ap.connect(logger.analysis_export);
```

Each connected subscriber receives the transaction when the producer calls `write()`.

## 8. `uvm_subscriber`

`uvm_subscriber #(T)` is a convenient base class for a component that receives analysis transactions. It supplies an analysis export and requires the derived class to implement `write()`.

```systemverilog
class bus_coverage extends uvm_subscriber #(bus_transaction);
  `uvm_component_utils(bus_coverage)

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void write(bus_transaction tr);
    // Sample a covergroup using fields from tr.
  endfunction
endclass
```

Connect the monitor's analysis port to the subscriber's analysis export:

```systemverilog
monitor.ap.connect(coverage.analysis_export);
```

## 9. Analysis transaction ownership and cloning

An analysis port broadcasts a class handle; it does not automatically make a deep copy for every subscriber. Subscribers should treat received transactions as read-only. If a subscriber needs to retain or modify a transaction, clone or copy it first using the transaction class's copy/clone support.

Also be careful about reusing the same transaction object for multiple writes. If the producer modifies that object after publishing it, subscribers that saved the handle may see the changed values. A common pattern is to create or clone a transaction for each observed transfer.

## 10. TLM FIFOs

A TLM FIFO buffers transactions between a producer and a consumer. It has put-side and get-side interfaces and can help decouple when each side runs.

```systemverilog
uvm_tlm_fifo #(bus_transaction) fifo;

function void build_phase(uvm_phase phase);
  super.build_phase(phase);
  fifo = new("fifo", this); // Default FIFO is unbounded in common UVM implementations.
endfunction
```

Connections can be made between compatible interfaces, for example:

```systemverilog
producer.put_port.connect(fifo.blocking_put_export);
consumer.get_port.connect(fifo.blocking_get_export);
```

The producer can put transactions into the FIFO; the consumer can get them later. A bounded FIFO can be used when a capacity limit and backpressure behavior are needed. Check the constructor and API in the UVM version used by your project for the exact bounded-FIFO configuration.

Analysis FIFOs are also available for buffering analysis writes. A monitor can connect its analysis port to an analysis FIFO's analysis export, and a consumer can retrieve buffered transactions from the FIFO.

## 11. Analysis port versus put port

| Feature | Analysis port | Put port |
|---|---|---|
| Typical use | Monitor broadcasts observed transactions | Producer transfers to a consumer or FIFO |
| Number of receivers | Commonly many subscribers | Usually a point-to-point flow, depending on topology |
| Producer waits? | No; `write()` is a function | Blocking `put()` may wait; `try_put()` does not |
| Backpressure | No | Can be represented by blocking or non-blocking put behavior |
| Typical direction | Monitor to scoreboard/coverage | Producer to consumer/FIFO |

Use analysis communication when a monitor publishes information that multiple independent components may observe. Use put/get-style communication when the flow should include producer-consumer control or buffering.

## 12. Sequencer-driver communication

Sequences and drivers also exchange transaction objects, but they normally use UVM's sequence-item interface rather than a hand-built put port.

A driver commonly requests an item, drives it to the DUT, and tells the sequencer when it is done:

```systemverilog
task run_phase(uvm_phase phase);
  bus_transaction req;

  forever begin
    seq_item_port.get_next_item(req);
    drive_transfer(req);
    seq_item_port.item_done();
  end
endtask
```

A sequence creates and sends items through its sequencer:

```systemverilog
task body();
  bus_transaction req;

  req = bus_transaction::type_id::create("req");
  start_item(req);
  if (!req.randomize())
    `uvm_fatal("RANDFAIL", "Could not randomize request")
  finish_item(req);
endtask
```

The driver and sequencer are connected in the agent's `connect_phase`:

```systemverilog
driver.seq_item_port.connect(sequencer.seq_item_export);
```

The driver then translates the abstract request into pin-level activity using its virtual interface. The monitor observes the resulting pins and publishes observed transactions through an analysis port.

## 13. TLM-2.0 overview

TLM-2.0 is a transaction modeling standard used when a transaction needs information such as a command, address, data, byte enables, and timing delay. UVM provides TLM-2.0 interfaces such as blocking transport and non-blocking transport sockets.

A generic payload commonly represents a memory-mapped transaction and can carry fields such as:

- command (read or write)
- address
- data pointer and data length
- byte-enable information
- response status
- streaming width

A blocking transport call commonly has the form:

```systemverilog
b_transport(transaction, delay);
```

The initiator sends a transaction and a delay; the target processes it and may update the transaction and delay. The exact socket types, callback signatures, and timing rules depend on the SystemVerilog/UVM TLM-2.0 API and library version. Consult the project's UVM reference and examples when implementing TLM-2.0 sockets.

Use TLM-2.0 when the model genuinely needs its standard transaction payload and timing semantics. For most conventional UVM testbench paths—such as monitor to scoreboard—TLM-1 analysis ports and FIFOs are simpler and more common.

## 14. TLM connections and phase placement

The usual component lifecycle for TLM connections is:

1. Declare the port, export, or imp as a component property.
2. Construct it in `build_phase` (unless a base class constructs it for you).
3. Create producer and consumer components in the environment.
4. Connect compatible interfaces in `connect_phase`.
5. Send or receive transactions during runtime.

Do not create missing components in `connect_phase`; component construction belongs in `build_phase`. Do not wait for simulation time inside `connect_phase`, because it is a function phase.

## 15. Common mistakes

- **Mismatched transaction types:** The port, export, imp, FIFO, and callback must use compatible parameter types.
- **Connecting too early:** Make connections in `connect_phase`, after components have been built.
- **Missing `write()` implementation:** An analysis imp needs the appropriate callback in its implementation component.
- **Timed work in analysis `write()`:** `write()` is a function; do not put delays or event controls in it.
- **Changing a published transaction:** Subscribers may hold the same object handle. Treat received data as immutable or clone it before modification/retention.
- **Assuming a port creates a connection:** Declaring a port does not connect it; the environment must wire it up.
- **Using analysis when backpressure is required:** Analysis broadcasts do not provide a consumer-ready handshake.
- **Confusing TLM with DUT pin access:** TLM connects testbench components; the driver and monitor still use the virtual interface to interact with DUT signals.
- **Confusing `uvm_analysis_export` and `uvm_analysis_imp`:** An export forwards an interface; an imp provides the callback implementation. A subscriber's `analysis_export` is supplied by its base class.

## 16. Interview questions and answers

### What is transaction-level modeling?

It is a way for components to exchange high-level transaction objects through standard interfaces instead of directly depending on each other's internal signals or implementation.

### What is the difference between a port, export, and imp?

A port initiates an interface call, an export exposes or forwards an interface, and an imp supplies the final implementation of the method.

### What does an analysis port do?

It broadcasts a transaction through `write()` to all connected analysis subscribers. The producer does not wait for those subscribers.

### Why is an analysis `write()` function, not a task?

Analysis communication is intended to be immediate and non-blocking. A function cannot consume simulation time, so subscribers must do only zero-time work in the callback or arrange later processing.

### How does a monitor send a transaction to a scoreboard?

The monitor creates or fills a transaction and calls `analysis_port.write(tr)`. The environment connects that port to the scoreboard's analysis export/implementation in `connect_phase`.

### What is the difference between an analysis port and a put port?

An analysis port broadcasts without backpressure. A put port provides producer-consumer transfer semantics; a blocking put can wait for acceptance.

### What is the purpose of a TLM FIFO?

It buffers transactions between a producer and a consumer, separating their timing and execution.

### What is the difference between get and peek?

`get()` retrieves and removes the transaction. `peek()` inspects it without removing it.

### How does a driver receive sequence items?

It uses the sequencer-driver interface, commonly `seq_item_port.get_next_item()` followed by `item_done()` after the item has been driven.

### Does an analysis port clone a transaction automatically?

Do not assume it does. Analysis communication passes object handles; use a fresh object or clone/copy when independent ownership is needed.

## 17. Quick revision sheet

```text
TLM                   Transaction-based communication between components
Transaction           Object representing an operation or observed transfer
Port                  Initiates an interface method call
Export                Exposes or forwards an interface
Imp                   Provides the final method implementation
Analysis port         Broadcasts transactions with write()
Analysis subscriber   Receives analysis transactions through write()
Put                   Sends a transaction
Get                   Retrieves and removes a transaction
Peek                  Inspects without removing
TLM FIFO              Buffers transactions between producer and consumer
Sequence-item port    Connects driver and sequencer for stimulus items
TLM-2.0               Transaction interfaces with standardized payload/timing concepts
```

**Easy way to remember:** A monitor observes pins and publishes a transaction; TLM carries it to components that check, measure, buffer, or otherwise use it.

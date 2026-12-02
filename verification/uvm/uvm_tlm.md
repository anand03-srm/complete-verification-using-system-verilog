# UVM TLM (Transaction-Level Modeling)

## 1. TLM Overview

TLM (Transaction-Level Modeling) is a communication method in UVM used to transfer transactions between different testbench components through TLM ports, exports, and FIFOs. It allows components to communicate without directly accessing each other's internal details, making the testbench more modular, reusable, and flexible.

Consider a UVM testbench for a 4-bit adder.

The testbench contains:
- Generator / Sequence
- Driver
- Monitor
- Scoreboard

These components need to communicate with each other.

For example:
- Generator sends transactions to the driver.
- Monitor sends observed transactions to the scoreboard.
- Scoreboard receives transactions and compares expected and actual results.

### Where exactly do we use TLM in a UVM testbench?

| From | To | TLM mechanism |
|---|---|---|
| Sequencer | Driver | TLM-based sequence-item communication |
| Monitor | Scoreboard | Analysis port |
| Monitor | Coverage | Analysis port |
| Driver | Sequencer | Request/response communication |
| Producer | Consumer | Put/Get ports |

## 2. Initiator and Target

### What are Initiator and Target in TLM?

In UVM TLM:
- Initiator: The component that initiates a communication request.
- Target: The component that receives the request and provides the service or data.

## 3. Port, Export, and Implementation

### What is the difference between Port, Export and Implementation?

This is very important for understanding UVM TLM.

| Component | Purpose |
|---|---|
| Port | Initiates communication |
| Export | Passes communication to another interface |
| Implementation (Imp) | Implements the actual communication method |

Remember these three:
- Port = Requests communication.
- Export = Forwards communication.
- Imp = Implements communication.

### Other TLM syntax you should know

| Initiator side | Target side | Purpose |
|---|---|---|
| uvm_put_port | uvm_put_imp | Send transaction |
| uvm_get_port | uvm_get_imp | Retrieve transaction |
| uvm_blocking_get_port | uvm_blocking_get_imp | Blocking retrieval |
| uvm_analysis_port | uvm_analysis_imp | Broadcast transaction |
| uvm_blocking_put_port | uvm_blocking_put_imp | Blocking transaction transfer |

## 4. Blocking and Non-blocking TLM

In UVM TLM, Blocking and Non-blocking are two different ways of transferring transactions between UVM components.

You will frequently encounter these terms:
- uvm_blocking_get_port
- uvm_blocking_get_imp
- uvm_blocking_put_port
- uvm_blocking_put_imp
- uvm_nonblocking_get_port
- uvm_nonblocking_get_imp
- uvm_nonblocking_put_port
- uvm_nonblocking_put_imp

### 4.1 What is Blocking?

Blocking means the calling component waits until the requested operation is completed.

For example, suppose the generator sends a transaction to the driver.
1. Generator calls put().
2. Generator waits.
3. Driver receives and processes the transaction.
4. Driver completes the operation.
5. Generator continues execution.

### 4.2 What is Non-blocking?

Non-blocking means the calling component does not wait for the requested operation to become possible or complete.

It tries to perform the operation and immediately returns a status indicating whether it succeeded.

For example:
1. Generator tries to send a transaction.
2. If the receiver is ready, the transaction is transferred.
3. If the receiver is not ready, the operation returns failure.
4. Generator can continue executing other code.

### 4.3 Virtual Function

A virtual function is used in SystemVerilog OOP to support runtime polymorphism.

In simple words:

When a parent class and child class have a function with the same name, declaring the parent function as virtual allows the child class's overridden function to execute when called through a parent-class handle.

## 5. Blocking Put Port and Implementation

### Blocking Put Port in UVM

A blocking put port is a TLM communication port used to send a transaction from one UVM component to another. It calls the put() method, which blocks the sender until the receiving component accepts the transaction. It is commonly used when a generator or sequence needs to send transactions to a driver or another component through TLM communication.

### Blocking Put Implementation in UVM

Blocking put implementation is done using three main components: Put Port, Put Export, and Put Implementation (Imp). The sender uses the put port to send a transaction, while the receiver implements the put() method to accept that transaction. The connection is established in the connect_phase() using the connect() method.

### Example 1: Generator sends a transaction to a driver

```systemverilog
class generator extends uvm_component;

  `uvm_component_utils(generator)

  uvm_blocking_put_port #(adder_transaction) put_port;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    put_port = new("put_port", this);
  endfunction

  task run_phase(uvm_phase phase);

    adder_transaction tr;

    tr = adder_transaction::type_id::create("tr");

    tr.a = 4;
    tr.b = 5;

    put_port.put(tr);

    `uvm_info("GEN", "Put operation completed", UVM_LOW)

  endtask

endclass
```

#### Line-by-line explanation and use

- `class generator extends uvm_component;` — Declares a UVM component named `generator`. It is an initiator that creates and sends a transaction.
- `` `uvm_component_utils(generator) `` — Registers the component with the UVM factory.
- `uvm_blocking_put_port #(adder_transaction) put_port;` — Declares a blocking put port that sends `adder_transaction` objects. It is used on the generator/initiator side.
- The `new` function calls `super.new(...)` to construct the UVM component and creates the port with the name `put_port`.
- `run_phase` is where this generator performs its runtime activity.
- `adder_transaction tr;` — Declares a handle for the transaction to send.
- `type_id::create("tr")` — Creates the transaction through the UVM factory.
- `tr.a = 4;` and `tr.b = 5;` — Assign the input operands in this example transaction.
- `put_port.put(tr);` — Sends the transaction through the TLM port. Because it is a blocking put, the generator waits for the receiver's `put()` implementation to finish.
- The `uvm_info` call reports that the put operation completed after the call returns.
- `endtask` and `endclass` close the task and component.

**Where it is used:** This generator-side pattern is used when a producer must deliver transactions to a connected target, such as a driver. The port must be connected to a compatible implementation in the environment's `connect_phase()`.

### Example 2: Driver implements the blocking put

```systemverilog
class driver extends uvm_component;

  `uvm_component_utils(driver)

  uvm_blocking_put_imp #(adder_transaction, driver) put_imp;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    put_imp = new("put_imp", this);
  endfunction

  task put(adder_transaction tr);

    `uvm_info("DRV",
      $sformatf("Received a=%0d b=%0d", tr.a, tr.b),
      UVM_LOW)

    // Drive transaction to DUT here

  endtask

endclass
```

#### Line-by-line explanation and use

- `class driver extends uvm_component;` — Declares the receiving UVM component.
- `` `uvm_component_utils(driver) `` — Registers the driver with the factory.
- `uvm_blocking_put_imp #(adder_transaction, driver) put_imp;` — Declares the target-side implementation. The first parameter is the transaction type; the second identifies the class that implements the method.
- The constructor calls the parent constructor and creates the implementation handle named `put_imp`.
- `task put(adder_transaction tr);` — Implements the method invoked when the connected port calls `put(tr)`.
- The `uvm_info` call prints the received operands.
- The comment marks where DUT-driving behavior can be added; this snippet itself does not drive signals.
- When the `put` task returns, the blocking call in the generator can continue.

**Where it is used:** This target-side implementation is used in a driver or other receiving component. Connect the generator's put port to this implementation in `connect_phase()`.

### Example 3: Blocking put connection

```systemverilog
gen.put_port.connect(drv.put_imp);
```

- `gen` is the generator component handle.
- `put_port` is the generator's TLM put port.
- `connect(...)` establishes the TLM connection during the environment's `connect_phase()`.
- `drv` is the driver component handle.
- `put_imp` is the driver's implementation of the put operation.

**Where it is used:** Put this connection in the environment's `connect_phase()` so the generator's `put()` call reaches the driver's `put()` task.

### Example 4: Complete blocking put adder testbench

```systemverilog
interface adder_if(input logic clk);

  logic [3:0] a;
  logic [3:0] b;
  logic [4:0] sum;

endinterface


module adder_dut(
  input  logic [3:0] a,
  input  logic [3:0] b,
  output logic [4:0] sum
);

  assign sum = a + b;

endmodule


package adder_pkg;

  import uvm_pkg::*;
  `include "uvm_macros.svh"


  // 1. Transaction

  class adder_transaction extends uvm_sequence_item;

    rand bit [3:0] a;
    rand bit [3:0] b;

    `uvm_object_utils(adder_transaction)

    function new(string name = "adder_transaction");
      super.new(name);
    endfunction

  endclass



  // 2. Generator (Initiator)

  class adder_generator extends uvm_component;

    `uvm_component_utils(adder_generator)

    uvm_blocking_put_port #(adder_transaction) put_port;

    function new(string name, uvm_component parent);
      super.new(name, parent);

      put_port = new("put_port", this);

    endfunction


    task run_phase(uvm_phase phase);

      adder_transaction tr;

      phase.raise_objection(this);

      repeat(5) begin

        tr = adder_transaction::type_id::create("tr");

        if (!tr.randomize())
          `uvm_fatal("GEN", "Randomization failed")

        `uvm_info("GENERATOR",
          $sformatf("Sending transaction: a=%0d b=%0d",
          tr.a, tr.b), UVM_MEDIUM)

        put_port.put(tr);

        `uvm_info("GENERATOR",
          "PUT operation completed. Generator continues",
          UVM_MEDIUM)

      end

      phase.drop_objection(this);

    endtask

  endclass



  // 3. Driver (Target)

  class adder_driver extends uvm_component;

    `uvm_component_utils(adder_driver)

    uvm_blocking_put_imp #(adder_transaction, adder_driver) put_imp;

    virtual adder_if vif;


    function new(string name, uvm_component parent);
      super.new(name, parent);

      put_imp = new("put_imp", this);

    endfunction


    function void build_phase(uvm_phase phase);

      super.build_phase(phase);

      if (!uvm_config_db #(virtual adder_if)::get(
          this, "", "vif", vif))

        `uvm_fatal("DRV", "Interface not found")

    endfunction


    // Blocking PUT implementation

    task put(adder_transaction tr);

      `uvm_info("DRIVER",
        "Driver received transaction",
        UVM_MEDIUM)

      @(negedge vif.clk);

      vif.a = tr.a;
      vif.b = tr.b;

      `uvm_info("DRIVER",
        $sformatf("Driving a=%0d b=%0d",
        tr.a, tr.b), UVM_MEDIUM)

      @(posedge vif.clk);

      #1;

      `uvm_info("DRIVER",
        $sformatf("DUT output: a=%0d b=%0d sum=%0d",
        vif.a, vif.b, vif.sum), UVM_MEDIUM)

      `uvm_info("DRIVER",
        "PUT task completed",
        UVM_MEDIUM)

    endtask

  endclass



  // 4. Environment

  class adder_env extends uvm_env;

    `uvm_component_utils(adder_env)

    adder_generator gen;
    adder_driver drv;


    function new(string name, uvm_component parent);
      super.new(name, parent);
    endfunction


    function void build_phase(uvm_phase phase);

      super.build_phase(phase);

      gen = adder_generator::type_id::create("gen", this);

      drv = adder_driver::type_id::create("drv", this);

    endfunction


    function void connect_phase(uvm_phase phase);

      super.connect_phase(phase);

      gen.put_port.connect(drv.put_imp);

    endfunction

  endclass



  // 5. Test

  class adder_test extends uvm_test;

    `uvm_component_utils(adder_test)

    adder_env env;


    function new(string name, uvm_component parent);
      super.new(name, parent);
    endfunction


    function void build_phase(uvm_phase phase);

      super.build_phase(phase);

      env = adder_env::type_id::create("env", this);

    endfunction

  endclass

endpackage



// 6. Top module

module top;

  import uvm_pkg::*;
  import adder_pkg::*;

  bit clk = 0;

  always #5 clk = ~clk;

  adder_if intf(clk);


  adder_dut dut(
    .a(intf.a),
    .b(intf.b),
    .sum(intf.sum)
  );


  initial begin

    intf.a = 0;
    intf.b = 0;

    uvm_config_db #(virtual adder_if)::set(
      null,
      "uvm_test_top.env.drv",
      "vif",
      intf
    );

    run_test("adder_test");

  end

endmodule
```

#### Line-by-line explanation and use

- `interface adder_if(input logic clk);` — Defines the virtual interface's signal bundle and takes the clock as an input.
- The `a`, `b`, and `sum` declarations are the 4-bit operands and 5-bit adder result.
- `adder_dut` declares the adder module; `assign sum = a + b;` continuously computes its output.
- `package adder_pkg;` groups the UVM classes; `import uvm_pkg::*;` and the macro include make UVM types and registration macros available.
- `adder_transaction extends uvm_sequence_item` — Defines a transaction object. Its randomized `a` and `b` fields represent the operands. The factory macro registers it, and `new` calls the base constructor.
- `adder_generator extends uvm_component` — Defines the initiator component. The blocking put port carries `adder_transaction` objects. The constructor creates that port.
- In `run_phase`, the generator raises an objection so the phase remains active. It repeats five times, factory-creates and randomizes a transaction, reports its values, and calls `put_port.put(tr)`. That call blocks until the driver's implementation finishes. The following info message therefore appears after the driver completes the operation. The generator then drops its objection.
- `adder_driver extends uvm_component` — Defines the target component. Its blocking put implementation receives transactions, and `vif` is the virtual interface used to access DUT signals.
- The driver's constructor creates `put_imp`. In `build_phase`, `uvm_config_db::get` retrieves the interface; `uvm_fatal` stops simulation if it is missing.
- `task put(adder_transaction tr)` is the implementation called by the generator. It waits for the falling clock edge, drives `a` and `b`, waits for the next rising edge and one time unit, logs the DUT values, and returns. Its return allows the generator's blocked `put()` call to finish.
- `adder_env` declares and factory-creates the generator and driver in `build_phase`. Its `connect_phase` connects `gen.put_port` to `drv.put_imp`.
- `adder_test` creates the environment in `build_phase`; it is the test selected by `run_test("adder_test")`.
- `top` creates a clock toggling every five time units, instantiates the interface and DUT, initializes the operands, and places the interface into the configuration database under the driver's hierarchical path. `run_test` starts the UVM test.

**Where it is used:** This complete pattern demonstrates a generator-to-driver blocking put path. It is useful when each generated transaction should be driven and processed before the generator proceeds to the next one.

### Blocking put call flow

```text
Generator creates transaction

tr = adder_transaction::type_id::create("tr");



Generator sends transaction

put_port.put(tr);
Generator waits here



Driver's put() task executes

task put(adder_transaction tr);



Driver drives DUT

vif.a = tr.a;

vif.b = tr.b;



Driver waits for clock and reads output

@(posedge vif.clk);

#1;



Driver's put() task returns
PUT completed



Generator continues

Executes the statement after put_port.put(tr) and creates the next transaction.
```

This flow is used to understand why the blocking generator does not continue past `put_port.put(tr)` until the driver's `put()` task returns.

## 6. Blocking Get Port

### Blocking Get Port in UVM

A blocking get port is a TLM communication port used to receive transactions from another UVM component. It calls the get() method, which waits until the receiving component requests a transaction and the sender provides one. It is commonly used when a driver needs to receive transactions from a generator or another component.

### Blocking get port example

```systemverilog
uvm_blocking_get_port #(adder_transaction) get_port;

task run_phase(uvm_phase phase);

  adder_transaction tr;

  get_port.get(tr);

  $display("Received a=%0d b=%0d", tr.a, tr.b);

endtask
```

#### Line-by-line explanation and use

- `uvm_blocking_get_port #(adder_transaction) get_port;` — Declares a port for retrieving `adder_transaction` objects; this is the receiver/initiator side of a get operation.
- `run_phase` contains the component's runtime receive behavior.
- `adder_transaction tr;` — Declares the handle that receives the returned transaction.
- `get_port.get(tr);` — Requests a transaction and waits until the connected source supplies one.
- `$display(...)` prints the fields after the get completes.

**Where it is used:** A consumer such as a driver can use a blocking get port to obtain work from a connected producer or FIFO. The port must be connected to a compatible get export or implementation.

### Blocking get implementation example

```systemverilog
uvm_blocking_get_imp #(adder_transaction, producer) get_imp;

task get(output adder_transaction tr);

  // Wait until data becomes available
  mailbox.get(tr);

endtask
```

#### Line-by-line explanation and use

- `uvm_blocking_get_imp #(adder_transaction, producer) get_imp;` — Declares an implementation for a blocking get of `adder_transaction`, implemented by the `producer` class.
- `task get(output adder_transaction tr);` — Defines the get method and its output transaction handle.
- The comment describes that the operation waits for data.
- `mailbox.get(tr);` — Retrieves a transaction from the mailbox and blocks until one is available.

**Where it is used:** This is the target/source-side method for a connected blocking get port when the producer stores transactions in a mailbox.

### AHB get and APB put connections

```systemverilog
class my_env extends uvm_env;

  // AHB components
  ahb_generator ahb_genh;
  ahb_driver    ahb_drvh;

  // APB components
  apb_generator apb_genh;
  apb_driver    apb_drvh;

  function void connect_phase(uvm_phase phase);

    // AHB get connection
    ahb_drvh.get_port.connect(ahb_genh.get_imp);

    // APB put connection
    apb_genh.put_port.connect(apb_drvh.put_imp);

  endfunction

endclass
```

#### Line-by-line explanation and use

- `my_env extends uvm_env` — Declares an environment that owns the AHB and APB components.
- The AHB and APB declarations are handles for their respective generators and drivers.
- `connect_phase` is where component TLM connections are made.
- `ahb_drvh.get_port.connect(ahb_genh.get_imp);` — Connects the driver's get port to the generator's get implementation, as shown by this example's AHB get direction.
- `apb_genh.put_port.connect(apb_drvh.put_imp);` — Connects the APB generator's put port to the APB driver's put implementation.
- `endfunction` and `endclass` close the connection phase and environment.

**Where it is used:** Use connections like these in an environment when components communicate through TLM interfaces. The producer/consumer direction must match the selected TLM operation.

### Where `connect_phase()` is used

| UVM class | Do we use connect_phase()? | Purpose |
|---|---|---|
| uvm_test | Yes, when needed | Connect test-level components |
| uvm_env | Yes | Connect generator, agent, scoreboard, etc. |
| uvm_agent | Yes | Connect driver, sequencer and monitor-related TLM connections |
| uvm_driver | Can override it | Connect internal component-level connections if needed |
| uvm_monitor | Can override it | Connect analysis ports or other TLM connections if needed |
| uvm_sequence_item | No | It is an object, not a UVM component |
| uvm_sequence | No | It is an object, not a UVM component |

Most commonly, you will see `connect_phase()` in the environment and agent.

## 7. TLM FIFO

### TLM FIFO in UVM

A TLM FIFO (Transaction-Level Modeling FIFO) is a communication mechanism in UVM used to transfer and temporarily store transactions between two components. It works like a queue, where one component can put transactions into the FIFO and another component can get transactions from it. It helps components communicate independently without requiring a direct connection between them.

| FIFO interface | Purpose |
|---|---|
| put_export | Accepts transactions |
| get_export | Provides transactions |
| put | Inserts a transaction |
| get | Removes and returns a transaction |
| peek | Reads the next transaction without removing it |
| try_put | Attempts to insert without blocking |
| try_get | Attempts to retrieve without blocking |
| used() | Returns the number of stored entries |
| is_empty() | Checks whether FIFO is empty |
| is_full() | Checks whether FIFO is full |

### TLM FIFO example: generator to driver

```systemverilog
`include "uvm_macros.svh"
import uvm_pkg::*;

interface adder_if;
  logic [3:0] a, b;
  logic [4:0] sum;
endinterface

module adder_dut(adder_if intf);
  assign intf.sum = intf.a + intf.b;
endmodule

class adder_transaction extends uvm_sequence_item;

  rand bit [3:0] a, b;

  `uvm_object_utils(adder_transaction)

  function new(string name = "adder_transaction");
    super.new(name);
  endfunction

endclass


class adder_generator extends uvm_component;

  `uvm_component_utils(adder_generator)

  uvm_blocking_put_port #(adder_transaction) put_port;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    put_port = new("put_port", this);
  endfunction

  task run_phase(uvm_phase phase);
    adder_transaction tr;

    repeat (5) begin
      tr = adder_transaction::type_id::create("tr");

      assert(tr.randomize());

      put_port.put(tr);

      `uvm_info("GEN",
        $sformatf("Generated a=%0d b=%0d", tr.a, tr.b),
        UVM_MEDIUM)
    end
  endtask

endclass


class adder_driver extends uvm_component;

  `uvm_component_utils(adder_driver)

  uvm_blocking_get_port #(adder_transaction) get_port;

  virtual adder_if vif;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    get_port = new("get_port", this);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(virtual adder_if)::get(
      this, "", "vif", vif))
      `uvm_fatal("NOVIF", "Interface not found")
  endfunction

  task run_phase(uvm_phase phase);
    adder_transaction tr;

    repeat (5) begin
      get_port.get(tr);

      vif.a = tr.a;
      vif.b = tr.b;

      #1;

      `uvm_info("DRV",
        $sformatf("a=%0d b=%0d sum=%0d",
                  vif.a, vif.b, vif.sum),
        UVM_MEDIUM)
    end
  endtask

endclass


class adder_env extends uvm_env;

  `uvm_component_utils(adder_env)

  adder_generator gen;
  adder_driver drv;

  uvm_tlm_fifo #(adder_transaction) fifo;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    gen  = adder_generator::type_id::create("gen", this);
    drv  = adder_driver::type_id::create("drv", this);
    fifo = new("fifo", this, 5);
  endfunction

  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);

    gen.put_port.connect(fifo.put_export);
    drv.get_port.connect(fifo.get_export);
  endfunction

endclass


class adder_test extends uvm_test;

  `uvm_component_utils(adder_test)

  adder_env env;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    env = adder_env::type_id::create("env", this);
  endfunction

endclass


module top;

  adder_if intf();

  adder_dut dut(intf);

  initial begin
    uvm_config_db#(virtual adder_if)::set(
      null, "uvm_test_top.env.drv", "vif", intf);

    run_test("adder_test");
  end

endmodule
```

#### Line-by-line explanation and use

- The macro include and `uvm_pkg` import make UVM macros and classes available.
- `adder_if` declares the adder operands and output. `adder_dut` connects to that interface and continuously calculates the sum.
- `adder_transaction` is the sequence-item object carrying randomized operands. The factory macro registers it and `new` initializes its base class.
- `adder_generator` declares a blocking put port. Its constructor creates the port. In `run_phase`, it creates and randomizes five transactions and calls `put_port.put(tr)` for each one.
- `adder_driver` declares a blocking get port and a virtual interface. Its constructor creates the get port. In `build_phase`, it retrieves the interface from the configuration database and stops with a fatal message if the interface is not set.
- The driver's `run_phase` performs five gets. Each `get_port.get(tr)` waits for a transaction, then the driver assigns its operands to the interface and reports the observed signals.
- `adder_env` declares the generator, driver, and `uvm_tlm_fifo`. In `build_phase`, it creates the components and a FIFO with depth five.
- In `connect_phase`, the generator's put port connects to the FIFO's put export, and the driver's get port connects to the FIFO's get export. The FIFO stores transactions between the two components.
- `adder_test` creates the environment.
- `top` instantiates the interface and DUT, configures the driver's virtual interface, and starts the test with `run_test`.

**Where it is used:** Use a TLM FIFO between a producer and consumer when you want transactions to be queued rather than requiring the components to call each other directly. Here it decouples the generator's put path from the driver's get path.

## 8. Non-blocking Get Port

### Non-Blocking Get Port in UVM

A non-blocking get port is a TLM communication port used to receive transactions from another UVM component without waiting for the transaction to become available. It uses the try_get() method, which immediately checks whether a transaction is available. If a transaction is available, it receives it and returns 1; otherwise, it returns 0 and the component continues its execution without waiting.

### Non-blocking get example

```systemverilog
class driver extends uvm_component;

  uvm_nonblocking_get_port #(transaction) get_port;

  `uvm_component_utils(driver)

  function new(string name, uvm_component parent);
    super.new(name, parent);
    get_port = new("get_port", this);
  endfunction

  task run_phase(uvm_phase phase);
    transaction trans;
    bit status;

    status = get_port.try_get(trans);

    if (status)
      `uvm_info("DRV", "Transaction received", UVM_MEDIUM)
    else
      `uvm_info("DRV", "No transaction available", UVM_MEDIUM)

  endtask

endclass
```

#### Line-by-line explanation and use

- `driver extends uvm_component` — Declares a receiving UVM component.
- `uvm_nonblocking_get_port #(transaction) get_port;` — Declares a non-blocking get port for transactions.
- The factory macro registers the driver. The constructor calls the base constructor and creates the port.
- In `run_phase`, `trans` stores a retrieved transaction and `status` stores the result of the attempt.
- `status = get_port.try_get(trans);` — Tries to retrieve immediately; it does not wait for a transaction to arrive.
- The `if` statement logs whether a transaction was available.
- `endtask` and `endclass` close the runtime task and component.

**Where it is used:** Use this pattern when a component should check for available data and continue doing other work if no transaction is ready.

## 9. Analysis Interface

### Analysis Interface in UVM

An Analysis Interface in UVM is a TLM communication mechanism used to broadcast transactions from one component to multiple components without waiting for them to receive the transaction. It uses an analysis port on the sender side and an analysis implementation on the receiver side. It is mainly used to send monitored transactions from a monitor to components such as a scoreboard and coverage collector, allowing multiple components to receive the same transaction independently.

### Three important Analysis TLM components

| Component | Purpose | Role |
|---|---|---|
| uvm_analysis_port | Sends/broadcasts transactions | Initiator |
| uvm_analysis_export | Exposes/forwards analysis interface | Forwarding endpoint |
| uvm_analysis_imp | Receives and implements write() | Target |

### Can one Analysis Port connect to multiple components?

Yes! This is one of the biggest advantages of the analysis interface.

For example:

```systemverilog
mon.analysis_port.connect(sb.analysis_imp);

mon.analysis_port.connect(coverage.analysis_imp);

mon.analysis_port.connect(logger.analysis_imp);
```

- `mon.analysis_port` is the publisher's analysis port.
- Each `connect(...)` connects that port to a separate receiver's analysis implementation.
- This broadcasts the monitor's transactions to the scoreboard, coverage component, and logger.

**Where it is used:** Use one analysis port when the same observed transaction must be delivered to multiple independent subscribers.

### How do we connect Analysis Port and Analysis Imp?

We connect them inside the environment's connect_phase().

```systemverilog
function void connect_phase(uvm_phase phase);

  super.connect_phase(phase);

  mon.analysis_port.connect(sb.analysis_imp);

endfunction
```

Where:
- mon = monitor handle.
- analysis_port = monitor's analysis port.
- sb = scoreboard handle.
- analysis_imp = scoreboard's analysis implementation.

#### Line-by-line explanation and use

- `function void connect_phase(uvm_phase phase);` — Declares the environment's connection phase callback.
- `super.connect_phase(phase);` — Calls the parent implementation.
- `mon.analysis_port.connect(sb.analysis_imp);` — Connects the monitor's publisher port to the scoreboard's receiver implementation.
- `endfunction` — Ends the callback.

**Where it is used:** Place this in the environment's `connect_phase()` after the monitor and scoreboard have been created.

### Analysis Export in UVM

An Analysis Export in UVM is a TLM communication component used to forward an analysis interface from one component to another component in the testbench hierarchy. It does not receive or process transactions by itself; instead, it passes the communication connection to another component that has an analysis implementation. It is useful when we want to connect a monitor's analysis port to a receiver located at a higher level of the UVM testbench hierarchy.

Example
Suppose a monitor is inside an agent, and the scoreboard is inside the environment. We can use an analysis export in the agent to forward the monitor's analysis connection to the environment.

### Analysis FIFO in UVM

An Analysis FIFO in UVM is a TLM communication component used to receive and temporarily store transactions broadcast by an analysis port. It combines the functionality of an analysis interface and a FIFO, allowing a monitor to send transactions without waiting while another component retrieves and processes them whenever needed. It is commonly used to connect a monitor to a scoreboard when we want to store incoming transactions before checking them.

#### Why do we need Analysis FIFO?

Suppose a monitor continuously observes transactions from the DUT, but the scoreboard takes some time to process them. Instead of making the monitor wait, the analysis FIFO stores the transactions until the scoreboard is ready to retrieve them.

#### Where exactly do we use analysis FIFO in a real UVM testbench?

- Monitor → Scoreboard: Stores observed DUT transactions until the scoreboard processes them.
- Monitor → Coverage collector: Buffers transactions for coverage sampling.
- Multiple monitors → Scoreboard: Each monitor can have its own analysis FIFO, allowing the scoreboard to retrieve transactions independently.

## 10. Analysis Port and Scoreboard Example

```systemverilog
`include "uvm_macros.svh"
import uvm_pkg::*;

interface adder_if;
  logic [3:0] a, b;
  logic [4:0] sum;
endinterface

module adder_dut(adder_if intf);
  assign intf.sum = intf.a + intf.b;
endmodule


class adder_transaction extends uvm_sequence_item;

  bit [3:0] a, b;
  bit [4:0] sum;

  `uvm_object_utils(adder_transaction)

  function new(string name = "adder_transaction");
    super.new(name);
  endfunction

endclass


class adder_monitor extends uvm_monitor;

  `uvm_component_utils(adder_monitor)

  virtual adder_if vif;

  uvm_analysis_port #(adder_transaction) analysis_port;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    analysis_port = new("analysis_port", this);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(virtual adder_if)::get(
      this, "", "vif", vif))
      `uvm_fatal("NOVIF", "Interface not found")
  endfunction

  task run_phase(uvm_phase phase);

    adder_transaction tr;

    repeat (5) begin
      #10;

      tr = adder_transaction::type_id::create("tr");

      tr.a   = vif.a;
      tr.b   = vif.b;
      tr.sum = vif.sum;

      analysis_port.write(tr);

      `uvm_info("MON",
        $sformatf("a=%0d b=%0d sum=%0d",
                  tr.a, tr.b, tr.sum),
        UVM_MEDIUM)
    end

  endtask

endclass


class adder_scoreboard extends uvm_scoreboard;

  `uvm_component_utils(adder_scoreboard)

  uvm_analysis_imp #(adder_transaction, adder_scoreboard)
                    analysis_imp;

  function new(string name, uvm_component parent);
    super.new(name, parent);
    analysis_imp = new("analysis_imp", this);
  endfunction

  function void write(adder_transaction tr);

    bit [4:0] expected;

    expected = tr.a + tr.b;

    if (tr.sum == expected)
      `uvm_info("SB", "PASS: Adder output correct", UVM_MEDIUM)
    else
      `uvm_error("SB",
        $sformatf("FAIL: Expected=%0d Actual=%0d",
                  expected, tr.sum))

  endfunction

endclass


class adder_env extends uvm_env;

  `uvm_component_utils(adder_env)

  adder_monitor mon;
  adder_scoreboard sb;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    mon = adder_monitor::type_id::create("mon", this);
    sb  = adder_scoreboard::type_id::create("sb", this);
  endfunction

  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);

    mon.analysis_port.connect(sb.analysis_imp);
  endfunction

endclass


class adder_test extends uvm_test;

  `uvm_component_utils(adder_test)

  adder_env env;

  function new(string name, uvm_component parent);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    env = adder_env::type_id::create("env", this);
  endfunction

endclass


module top;

  adder_if intf();
  adder_dut dut(intf);

  initial begin
    uvm_config_db#(virtual adder_if)::set(
      null, "uvm_test_top.env.mon", "vif", intf);

    run_test("adder_test");
  end

  initial begin
    intf.a = 2; intf.b = 3;
    #10;
    intf.a = 4; intf.b = 5;
    #10;
    intf.a = 6; intf.b = 2;
    #10;
    intf.a = 7; intf.b = 8;
    #10;
    intf.a = 9; intf.b = 4;
  end

endmodule
```

### Line-by-line explanation and use

- The UVM include and import enable the UVM macros and classes used in the example.
- `adder_if` groups the operands and sum. `adder_dut` continuously computes the sum from the interface operands.
- `adder_transaction` carries the observed `a`, `b`, and `sum` values. The object utility macro registers it with the factory, and the constructor initializes the base sequence item.
- `adder_monitor extends uvm_monitor` declares the observing component. `vif` gives it access to the interface, and `analysis_port` publishes transactions. The constructor creates the analysis port.
- In the monitor's `build_phase`, the virtual interface is fetched from the configuration database. If it is unavailable, the fatal message ends the run.
- In `run_phase`, the monitor repeats five times: waits 10 time units, creates a transaction, samples the interface values into it, publishes it with `analysis_port.write(tr)`, and logs the sampled values. The analysis write broadcasts to connected subscribers without waiting for them to process the transaction.
- `adder_scoreboard extends uvm_scoreboard` declares the receiver. Its `uvm_analysis_imp` connects incoming analysis transactions to this class's `write()` method. The constructor constructs that implementation.
- `write(adder_transaction tr)` calculates the expected result as `tr.a + tr.b`, compares it with `tr.sum`, reports PASS for a match, and reports an error with expected and actual values on a mismatch.
- `adder_env` creates the monitor and scoreboard in `build_phase`. Its `connect_phase` connects the monitor's analysis port to the scoreboard's analysis implementation.
- `adder_test` creates the environment.
- `top` instantiates the interface and DUT, sets the monitor's virtual interface in the configuration database, and starts the named test. The second initial block applies five operand pairs at 10-time-unit intervals.

**Where it is used:** This monitor-to-scoreboard analysis connection is used to check DUT outputs from observed transactions. The same analysis port can also connect to coverage or logging subscribers.

## 11. Additional Direct Put Example

### Direct non-component adder TLM example

```systemverilog
interface adder_if(input logic clk);
  logic [3:0] a;
  logic [3:0] b;
  logic [4:0] sum;
endinterface


module adder_dut(
  input  logic [3:0] a,
  input  logic [3:0] b,
  output logic [4:0] sum
);

  assign sum = a + b;

endmodule


package adder_pkg;

  import uvm_pkg::*;
  `include "uvm_macros.svh"

  // 1. Transaction class

  class adder_transaction extends uvm_sequence_item;

    rand bit [3:0] a;
    rand bit [3:0] b;

    `uvm_object_utils(adder_transaction)

    function new(string name = "adder_transaction");
      super.new(name);
    endfunction

  endclass


  // 2. Driver class (Target)

  class adder_driver extends uvm_driver #(adder_transaction);

    `uvm_component_utils(adder_driver)

    virtual adder_if vif;

    uvm_put_imp #(adder_transaction, adder_driver) put_imp;

    function new(string name, uvm_component parent);
      super.new(name, parent);
      put_imp = new("put_imp", this);
    endfunction

    function void build_phase(uvm_phase phase);
      super.build_phase(phase);

      if (!uvm_config_db #(virtual adder_if)::get(
          this, "", "vif", vif))
        `uvm_fatal("DRV", "Interface not found")
    endfunction

    // TLM implementation

    task put(adder_transaction tr);

      @(negedge vif.clk);

      vif.a = tr.a;
      vif.b = tr.b;

      @(posedge vif.clk);

      #1;
      `uvm_info("DRIVER",
        $sformatf("a=%0d b=%0d sum=%0d",
        vif.a, vif.b, vif.sum), UVM_MEDIUM)

    endtask

  endclass


  // 3. Generator class (Initiator)

  class adder_generator extends uvm_component;

    `uvm_component_utils(adder_generator)

    uvm_put_port #(adder_transaction) put_port;

    function new(string name, uvm_component parent);
      super.new(name, parent);
      put_port = new("put_port", this);
    endfunction

    task run_phase(uvm_phase phase);

      adder_transaction tr;

      phase.raise_objection(this);

      repeat(10) begin

        tr = adder_transaction::type_id::create("tr");

        if (!tr.randomize())
          `uvm_fatal("GEN", "Randomization failed")

        `uvm_info("GENERATOR",
          $sformatf("Sending a=%0d b=%0d",
          tr.a, tr.b), UVM_MEDIUM)

        put_port.put(tr);

      end

      phase.drop_objection(this);

    endtask

  endclass


  // 4. Environment class

  class adder_env extends uvm_env;

    `uvm_component_utils(adder_env)

    adder_generator gen;
    adder_driver drv;

    function new(string name, uvm_component parent);
      super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
      super.build_phase(phase);

      gen = adder_generator::type_id::create("gen", this);
      drv = adder_driver::type_id::create("drv", this);

    endfunction

    function void connect_phase(uvm_phase phase);
      super.connect_phase(phase);

      gen.put_port.connect(drv.put_imp);

    endfunction

  endclass


  // 5. Test class

  class adder_test extends uvm_test;

    `uvm_component_utils(adder_test)

    adder_env env;

    function new(string name, uvm_component parent);
      super.new(name, parent);
    endfunction

    function void build_phase(uvm_phase phase);
      super.build_phase(phase);

      env = adder_env::type_id::create("env", this);

    endfunction

  endclass

endpackage


// 6. Top module

module top;

  import uvm_pkg::*;
  import adder_pkg::*;

  bit clk = 0;

  always #5 clk = ~clk;

  adder_if intf(clk);

  adder_dut dut(
    .a(intf.a),
    .b(intf.b),
    .sum(intf.sum)
  );

  initial begin

    intf.a = 0;
    intf.b = 0;

    uvm_config_db #(virtual adder_if)::set(
      null,
      "uvm_test_top.env.drv",
      "vif",
      intf
    );

    run_test("adder_test");

  end

endmodule
```

#### Line-by-line explanation and use

- `adder_if` declares the clocked interface signals; `adder_dut` calculates the sum continuously.
- `adder_pkg` imports UVM and the macros. `adder_transaction` defines randomized operands and registers the object with the factory.
- `adder_driver` is the target in this example. It extends `uvm_driver` parameterized by the transaction type, stores the virtual interface, and declares `uvm_put_imp`. Its constructor creates the implementation, and `build_phase` retrieves the interface or reports a fatal error.
- The driver's `put()` task is the TLM service. It waits for a falling clock edge, drives the operands, waits for the rising edge, waits one time unit, and reports the adder output.
- `adder_generator` is the initiator. It creates a put port, raises a phase objection, creates and randomizes ten transactions, reports each one, and sends each through `put_port.put(tr)`. It drops the objection after all sends complete.
- `adder_env` creates the generator and driver in `build_phase`; its `connect_phase` connects the generator port to the driver's implementation.
- `adder_test` creates the environment.
- `top` generates the clock, instantiates the interface and DUT, initializes the inputs, configures the driver's virtual interface, and invokes the test.

**Where it is used:** This is an end-to-end generator-to-driver TLM put example. It shows the initiator port, target implementation, environment connection, and virtual-interface path to the DUT.

## 12. Summary of TLM Connections

- Generator → Driver: Put port/implementation, or a FIFO between put and get sides.
- Monitor → Scoreboard: Analysis port connected to analysis implementation.
- Monitor → Coverage or logger: Additional subscribers can connect to the same analysis port.
- Producer → Consumer: Put/get ports or a FIFO can transfer and buffer transactions.
- Put/get and analysis connections are established in `connect_phase()`, most commonly in an environment or agent.

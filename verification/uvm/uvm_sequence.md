# UVM Sequence

A UVM sequence generates transactions and sends them to a sequencer. It controls stimulus by creating sequence items, randomizing or assigning fields, and starting items on a sequencer.

## 1. Sequence hierarchy

```text
uvm_sequence_item
└── uvm_sequence
    └── uvm_sequence #(transaction_type)
```

- `uvm_sequence_item` represents one transaction.
- `uvm_sequence` generates a stream of sequence items.
- `uvm_sequencer` arbitrates sequences and forwards items to a driver.

## 2. Sequence item

A sequence item is the transaction sent through the sequence–sequencer–driver path.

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

It usually extends `uvm_sequence_item` and registers with the UVM factory using `uvm_object_utils`.

## 3. Simple sequence

```systemverilog
class fifo_write_sequence extends uvm_sequence #(fifo_transaction);

    `uvm_object_utils(fifo_write_sequence)

    function new(string name = "fifo_write_sequence");
        super.new(name);
    endfunction

    task body();
        fifo_transaction req;

        repeat (10) begin
            req = fifo_transaction::type_id::create("req");

            start_item(req);
            if (!req.randomize())
                `uvm_fatal("SEQ", "Randomization failed")

            req.wr_en = 1;
            req.rd_en = 0;
            finish_item(req);
        end
    endtask

endclass
```

- `body()` contains the sequence behavior.
- `type_id::create()` creates the transaction through the factory.
- `start_item()` requests permission to send the item.
- `finish_item()` completes sending of the item.
- The sequence is started on a sequencer.

## 4. Sequence–sequencer–driver handshake

```text
Sequence                         Sequencer                         Driver
   |                                |                                |
   | start_item(req)                |                                |
   |-------------------------------►|                                |
   | finish_item(req)               |                                |
   |-------------------------------►| seq_item_export                |
   |                                |-------------------------------►|
   |                                | get_next_item(req)             |
   |                                |◄-------------------------------|
   |                                |                                | drive DUT
   |                                | item_done()                    |
   |                                |◄-------------------------------|
```

A typical sequence uses:

```systemverilog
start_item(req);
req.randomize();
finish_item(req);
```

A typical sequencer passes items to the driver through `seq_item_export`. The driver requests items using:

```systemverilog
seq_item_port.get_next_item(req);
// Drive the transaction.
seq_item_port.item_done();
```

## 5. Sequence and sequencer definitions

```systemverilog
class fifo_sequencer extends uvm_sequencer #(fifo_transaction);

    `uvm_component_utils(fifo_sequencer)

    function new(string name = "fifo_sequencer",
                 uvm_component parent);
        super.new(name, parent);
    endfunction

endclass
```

| Sequence | Sequencer |
|---|---|
| Generates transactions | Controls their flow |
| Extends `uvm_sequence` | Extends `uvm_sequencer` |
| Is a UVM object | Is a UVM component |
| Uses `uvm_object_utils` | Uses `uvm_component_utils` |
| Defines stimulus in `body()` | Arbitrates sequences and supplies items |
| Creates and randomizes items | Has `seq_item_export` |
| Is started on a sequencer | Is created in an agent |

## 6. Starting a sequence

A sequence is normally started from a test or environment:

```systemverilog
fifo_write_sequence seq;

seq = fifo_write_sequence::type_id::create("seq");
seq.start(env.agent.seqr);
```

The sequence can also use a sequencer handle stored inside the sequence:

```systemverilog
body();
```

No additional `m_sequencer` assignment is normally needed when `start(sequencer)` is used.

## 7. Returning a response

A sequence item can carry both the request and the response. The sequence waits for an item completion and optionally reads a response:

```systemverilog
req = fifo_transaction::type_id::create("req");
start_item(req);
assert(req.randomize());
finish_item(req);
get_response(rsp);
```

The driver should put the response into `rsp` before calling `item_done(rsp)`:

```systemverilog
fifo_transaction rsp;

seq_item_port.get_next_item(req);
// Drive req and collect the DUT response.
rsp = req;
seq_item_port.item_done(rsp);
```

If no response is needed, `get_response(rsp)` is normally omitted.

## 8. Multiple sequences

A sequencer can arbitrate multiple sequences. Each sequence starts on the same sequencer:

```systemverilog
fifo_write_sequence write_seq;
fifo_read_sequence  read_seq;

write_seq = fifo_write_sequence::type_id::create("write_seq");
read_seq  = fifo_read_sequence::type_id::create("read_seq");

fork
    write_seq.start(env.agent.seqr);
    read_seq.start(env.agent.seqr);
join
```

The sequencer arbitration controls the order in which items are granted.

## 9. Virtual sequence

A virtual sequence coordinates sequences on multiple sequencers. It usually extends `uvm_sequence` and does not itself send transactions to the sequencers in its environment.

```systemverilog
class virtual_fifo_test_sequence extends uvm_sequence;

    `uvm_object_utils(virtual_fifo_test_sequence)

    fifo_write_sequence write_seq;
    fifo_read_sequence  read_seq;

    fifo_env env;

    function new(string name = "virtual_fifo_test_sequence");
        super.new(name);
    endfunction

    task body();
        write_seq = fifo_write_sequence::type_id::create("write_seq");
        read_seq  = fifo_read_sequence::type_id::create("read_seq");

        write_seq.start(env.write_agent.seqr);
        read_seq.start(env.read_agent.seqr);
    endtask

endclass
```

The virtual sequence is useful when one scenario must coordinate stimulus across several agents or protocol interfaces.

## 10. Constraints and test-specific stimulus

Constraints on sequence items control their random values:

```systemverilog
class fifo_transaction extends uvm_sequence_item;

    `uvm_object_utils(fifo_transaction)

    rand bit [7:0] data;
    rand bit wr_en;
    rand bit rd_en;

    constraint valid_operation {
        wr_en != rd_en;
    }

endclass
```

A sequence can also disable randomization and assign values directly:

```systemverilog
req.wr_en = 1;
req.rd_en = 0;
req.data  = 8'hA5;
```

Use constraints for reusable legal stimulus and direct assignments for named, deterministic scenarios.

## 11. Factory override

A sequence can create base transaction types through the factory:

```systemverilog
req = fifo_transaction::type_id::create("req");
```

A test can override the transaction type:

```systemverilog
fifo_transaction::type_id::set_type_override(
    fifo_extended_transaction::get_type()
);
```

The sequence then receives the overridden derived transaction type. This allows a test to change transaction constraints without rewriting the sequence.

## 12. Starting a sequence from a test

```systemverilog
class fifo_write_test extends uvm_test;

    `uvm_component_utils(fifo_write_test)

    fifo_env env;

    function void build_phase(uvm_phase phase);
        super.build_phase(phase);
        env = fifo_env::type_id::create("env", this);
    endfunction

    task run_phase(uvm_phase phase);
        fifo_write_sequence seq;

        phase.raise_objection(this);

        seq = fifo_write_sequence::type_id::create("seq");
        seq.start(env.agent.seqr);

        phase.drop_objection(this);
    endtask

endclass
```

The objection keeps the runtime phase active until the sequence finishes.

## 13. Sequence phases

Sequences commonly use:

- `pre_start()` — prepare the sequence before `body()`.
- `body()` — generate and send sequence items.
- `post_body()` — perform cleanup or follow-up activity after `body()`.
- `post_start()` — perform final actions after sequence startup is complete.

These callbacks are sequence object callbacks and can be overridden when needed.

## 14. Objection and sequence lifetime

A test that starts a sequence should keep a runtime objection raised until the sequence is complete:

```systemverilog
phase.raise_objection(this);
seq.start(seqr);
phase.drop_objection(this);
```

Starting a sequence from a background process and immediately dropping the objection can allow the runtime phase to end before stimulus is complete.

## 15. Common interview questions

### Where is stimulus generated?
Stimulus is primarily generated in the sequence `body()` task.

### What does `start_item()` do?
It requests a sequencer slot for the transaction and prevents it from being arbitrarily sent before transaction fields are ready.

### What does `finish_item()` do?
It sends the completed transaction to the sequencer and waits according to the configured blocking behavior.

### Why create transactions through the factory?
Factory creation allows transaction type overrides to replace a base transaction with a derived type.

### What is a virtual sequence?
A sequence that coordinates other sequences across multiple sequencers.

### What is the difference between `uvm_sequence` and `uvm_sequencer`?
A sequence generates stimulus and is an object. A sequencer arbitrates sequences and transfers sequence items to the driver.

## 16. Summary

- A sequence creates and randomizes transaction objects.
- `start_item()` and `finish_item()` send transactions to a sequencer.
- The sequencer arbitrates transactions and forwards them to the driver.
- The driver converts transactions into DUT pin activity.
- Virtual sequences coordinate stimulus across several sequencers.
- A test commonly raises an objection, starts a sequence, and drops the objection after it finishes.

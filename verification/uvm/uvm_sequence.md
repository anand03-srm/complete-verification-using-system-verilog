# UVM Sequences

A **sequence** is a UVM object that generates and controls stimulus for a design under test (DUT). It creates sequence items (transactions), randomizes or configures them, and sends them to a sequencer. The sequencer arbitrates requests and passes granted items to the driver.

Sequences make it easier to create reusable scenarios such as reads, writes, resets, random traffic, boundary cases, and error conditions.

## 1. A basic sequence

The following sequence generates ten randomized transactions:

```systemverilog
class my_sequence extends uvm_sequence #(my_transaction);

  `uvm_object_utils(my_sequence)

  function new(string name = "my_sequence");
    super.new(name);
  endfunction

  virtual task body();
    repeat (10) begin
      req = my_transaction::type_id::create("req");

      start_item(req);

      if (!req.randomize())
        `uvm_fatal("SEQ", "Randomization failed")

      finish_item(req);
    end
  endtask

endclass
```

The usual item flow is:

1. Create a sequence item.
2. Call `start_item()` to request permission from the sequencer.
3. Randomize or otherwise prepare the item.
4. Call `finish_item()` to send the item to the sequencer and driver.

## 2. Reusing work with child and parent sequences

A sequence can start another sequence. This lets a smaller sequence focus on one reusable task, while a parent sequence controls how often that task runs.

For example, a RAM child sequence can generate ten transactions per batch:

```systemverilog
class ram_do_seq extends uvm_sequence #(write_xtn);

  `uvm_object_utils(ram_do_seq)

  function new(string name = "ram_do_seq");
    super.new(name);
  endfunction

  virtual task body();
    repeat (10) begin
      req = write_xtn::type_id::create("req");
      start_item(req);

      if (!req.randomize())
        `uvm_fatal("RAM_DO_SEQ", "Randomization failed")

      finish_item(req);
    end
  endtask

endclass
```

The parent sequence decides how many batches to run. `m_sequencer` is a built-in handle in a UVM sequence that refers to the sequencer on which the sequence is running. It can be used to start a child sequence on that same sequencer:

```systemverilog
class ram_main_seq extends uvm_sequence #(write_xtn);

  `uvm_object_utils(ram_main_seq)

  ram_do_seq seqh;

  function new(string name = "ram_main_seq");
    super.new(name);
  endfunction

  virtual task body();
    repeat (10) begin
      seqh = ram_do_seq::type_id::create("seqh");
      seqh.start(m_sequencer);
    end
  endtask

endclass
```

Here the child generates ten transactions per run and the parent starts it ten times, for 100 transactions in total. The same child can be reused by other parent sequences or tests.

## 3. Configuring a sequence

A sequence is often reused with different settings. For example, a basic RAM test may request 10 transactions, a boundary test 20, and a stress test 100. Rather than hardcoding the count in the sequence, put it in a configuration object.

### Configuration object

```systemverilog
class ram_config extends uvm_object;

  `uvm_object_utils(ram_config)

  int unsigned count;

  function new(string name = "ram_config");
    super.new(name);
  endfunction

endclass
```

### Reading the configuration in a sequence

```systemverilog
class ram_seq extends uvm_sequence #(write_xtn);

  `uvm_object_utils(ram_seq)

  ram_config m_cfg;

  function new(string name = "ram_seq");
    super.new(name);
  endfunction

  virtual task body();
    if (!uvm_config_db #(ram_config)::get(
          null, get_full_name(), "ram_config", m_cfg))
      `uvm_fatal("RAM_SEQ", "Configuration not found")

    repeat (m_cfg.count) begin
      req = write_xtn::type_id::create("req");
      start_item(req);

      if (!req.randomize())
        `uvm_fatal("RAM_SEQ", "Transaction randomization failed")

      finish_item(req);
    end
  endtask

endclass
```

The `get()` arguments are:

| Argument | Meaning |
| --- | --- |
| `ram_config` | Type of configuration object |
| `null` | No component context is supplied |
| `get_full_name()` | Instance path used to look up this sequence's setting |
| `"ram_config"` | Configuration field name |
| `m_cfg` | Handle that receives the retrieved object |

Sequences are objects, not UVM components, so they do not have a component `this` context for `uvm_config_db`. Using `null` and the sequence's full name provides the lookup path. `get()` returns 1 when it finds the setting and 0 otherwise; the `!` makes the failure case enter the error handler.

### Setting the configuration from a test

Set the object before starting the sequence, using the same instance path and field name that the sequence uses to retrieve it:

```systemverilog
class ram_basic_test extends uvm_test;

  `uvm_component_utils(ram_basic_test)

  ram_env    env;
  ram_config cfg;
  ram_seq    seq;

  function new(string name = "ram_basic_test",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  task run_phase(uvm_phase phase);
    phase.raise_objection(this);

    cfg = ram_config::type_id::create("cfg");
    cfg.count = 10;

    seq = ram_seq::type_id::create("seq");
    uvm_config_db #(ram_config)::set(
      null, seq.get_full_name(), "ram_config", cfg);

    seq.start(env.agent.seqr);

    phase.drop_objection(this);
  endtask

endclass
```

A stress test can use the same sequence and set `cfg.count = 100`; a boundary test can set it to 20. The sequence implementation does not need to change.

## 4. Default sequences

A **default sequence** is configured to run automatically on a sequencer during a specified UVM phase. The test does not explicitly call `seq.start(seqr)` for that default sequence.

Typical examples include:

| UVM phase | Example default sequence |
| --- | --- |
| `reset_phase` | Reset sequence |
| `configure_phase` | Configuration sequence |
| `main_phase` | Main traffic sequence |

Default-sequence configuration is normally written in the test's `build_phase()`, after creating the environment and before the configured phase starts.

### Method 1: Configure a sequence type

```systemverilog
uvm_config_db #(uvm_object_wrapper)::set(
  this,
  "env.agent.seqr.run_phase",
  "default_sequence",
  ram_write_seq::type_id::get()
);
```

- `uvm_object_wrapper` is the type of the factory wrapper stored in the database.
- `this` is the test component context.
- `"env.agent.seqr.run_phase"` identifies the sequencer and phase.
- `"default_sequence"` is the configuration field.
- `ram_write_seq::type_id::get()` supplies the sequence type's factory wrapper. The sequencer creates the sequence when the phase runs.

### Method 2: Configure a sequence instance

```systemverilog
ram_write_seq seq1_h;

seq1_h = ram_write_seq::type_id::create("seq1_h");

uvm_config_db #(uvm_sequence_base)::set(
  this,
  "env.agent.seqr.main_phase",
  "default_sequence",
  seq1_h
);
```

Here the test creates the sequence instance and stores it through the common `uvm_sequence_base` handle. In short, the wrapper method supplies a sequence type for UVM to create; the instance method supplies an already-created sequence object.

## 5. Sequence libraries

A **sequence library** is a collection of sequence types registered under one library class. It can select and execute registered sequences, instead of requiring a test to start each one individually. For a RAM environment, a library might contain:

| Sequence | Purpose |
| --- | --- |
| `ram_write_seq` | Generate write transactions |
| `ram_read_seq` | Generate read transactions |
| `ram_reset_seq` | Generate reset operations |
| `ram_error_seq` | Generate invalid or error transactions |

The same idea applies to other designs: a FIFO library could include write, read, overflow, and underflow sequences; an APB library could include reads, writes, back-to-back transfers, and wait-state scenarios; an SPI library could include transmit, receive, and CPOL/CPHA scenarios.

A library generally determines how many sequences to run, selects a registered sequence according to its selection mode, creates and starts it on the sequencer, waits for it to finish, and repeats until its configured sequence count is reached. The library's count is the number of sequence executions—not necessarily the number of transactions. If each selected sequence generates ten transactions, ten sequence executions could generate 100 transactions.

### Define a sequence library and register sequences

```systemverilog
class ram_seq_lib extends uvm_sequence_library #(write_xtn);

  `uvm_object_utils(ram_seq_lib)
  `uvm_sequence_library_utils(ram_seq_lib)

  function new(string name = "ram_seq_lib");
    super.new(name);
    init_sequence_library();
  endfunction

endclass
```

`init_sequence_library()` initializes the library's internal collection. Individual sequence classes can be registered with the macro:

```systemverilog
class ram_write_seq extends uvm_sequence #(write_xtn);

  `uvm_object_utils(ram_write_seq)
  `uvm_add_to_seq_lib(ram_write_seq, ram_seq_lib)

  // Constructor and body omitted here.

endclass
```

Use the same registration macro for `ram_read_seq`, `ram_reset_seq`, and other sequence types. A sequence may also be added to a particular library instance dynamically with `seq_lib.add_sequence(err_seq::get_type())`; this registers the type for that instance and does not start it immediately.

### Sequence-library selection modes

UVM provides four selection modes:

1. **`UVM_SEQ_LIB_RAND`** — randomly selects registered sequences; a sequence may be selected again before other sequences are selected.
2. **`UVM_SEQ_LIB_RANDC`** — randomly selects without repeating a sequence until the current cyclic set has been used.
3. **`UVM_SEQ_LIB_ITEM`** — generates sequence items of the library's request type rather than selecting registered child sequences.
4. **`UVM_SEQ_LIB_USER`** — uses user-defined selection behavior by overriding the library's selection method.

The selection mode can be configured directly, for example:

```systemverilog
seq_lib.selection_mode = UVM_SEQ_LIB_RANDC;
```

The library also has `min_random_count` and `max_random_count`, which bound the randomized `sequence_count`. For example, setting them to 5 and 15 lets the library choose a sequence-execution count in that range when randomized.

### Running a library as a default sequence

A library can be configured as a phase's default sequence using its factory wrapper. The sequence count and mode can be configured with related configuration fields:

```systemverilog
uvm_config_db #(uvm_object_wrapper)::set(
  this,
  "env.agent.seqr.main_phase",
  "default_sequence",
  ram_seq_lib::type_id::get()
);

uvm_config_db #(uvm_sequence_lib_mode)::set(
  this,
  "env.agent.seqr.main_phase",
  "default_sequence.selection_mode",
  UVM_SEQ_LIB_RANDC
);

uvm_config_db #(int unsigned)::set(
  this,
  "env.agent.seqr.main_phase",
  "default_sequence.min_random_count",
  5
);

uvm_config_db #(int unsigned)::set(
  this,
  "env.agent.seqr.main_phase",
  "default_sequence.max_random_count",
  15
);
```

The sequencer creates and runs the configured library when the phase starts.

### Creating and starting a library instance

Alternatively, the test can create and configure a library object directly:

```systemverilog
ram_seq_lib seq_lib;

seq_lib = ram_seq_lib::type_id::create("seq_lib");
seq_lib.min_random_count = 5;
seq_lib.max_random_count = 15;
seq_lib.selection_mode = UVM_SEQ_LIB_RANDC;

if (!seq_lib.randomize())
  `uvm_fatal("RAM_TEST", "Library randomization failed")

seq_lib.start(env.agent.seqr);
```

If adding a sequence dynamically, do so before randomizing and starting the library:

```systemverilog
seq_lib.add_sequence(err_seq::get_type());
```

When a test manually starts the library in `run_phase()`, keep the phase active with an objection until the blocking `start()` call returns.

## 6. Sequencer arbitration

When multiple sequences request items from the same sequencer, the sequencer arbitrates among their pending requests and grants permission to one sequence. Arbitration normally happens for each item request, not just once when a sequence starts.

For example, two sequences can run concurrently:

```systemverilog
fork
  write_seq.start(seqr);
  read_seq.start(seqr);
join
```

Each calls `start_item()` when it is ready to send an item. The sequencer chooses a pending request, the selected sequence completes its item with `finish_item()`, and the driver pulls it using `get_next_item()` and completes it with `item_done()`. The next request can then be arbitrated. Arbitration is useful when sequences share a sequencer, when priorities matter, or when random, fair, or custom scheduling is required.

The six standard arbitration modes are:

| Mode | Selection rule |
| --- | --- |
| `UVM_SEQ_ARB_FIFO` | Grant requests in arrival order; ignores sequence priority. This is the standard default. |
| `UVM_SEQ_ARB_WEIGHTED` | Randomly select among eligible requests using sequence priority as a weight. |
| `UVM_SEQ_ARB_RANDOM` | Randomly select among eligible requests without using priority. |
| `UVM_SEQ_ARB_STRICT_FIFO` | Select the highest-priority eligible request; break equal-priority ties in FIFO order. |
| `UVM_SEQ_ARB_STRICT_RANDOM` | Select among the highest-priority eligible requests randomly. |
| `UVM_SEQ_ARB_USER` | Use a custom selection function in a custom sequencer. |

Set the mode before starting the competing sequences:

```systemverilog
seqr.set_arbitration(UVM_SEQ_ARB_FIFO);
```

### Priority behavior

A sequence priority can be supplied as the third argument to `start()`:

```systemverilog
write_seq.start(seqr, null, 100);
read_seq.start(seqr, null, 200);
```

Priority behavior depends on the mode:

| Mode | How priority is used |
| --- | --- |
| FIFO | Ignored |
| Weighted | Used as a selection weight |
| Random | Ignored |
| Strict FIFO | Higher priority wins; ties use FIFO order |
| Strict Random | Higher priority wins; ties are randomized |
| User | Defined by the custom arbitration implementation |

Weighted selection is probabilistic, not a guaranteed transaction ratio. Strict-priority modes can starve lower-priority sequences if higher-priority requests are continuously available.

### User-defined arbitration

For a custom policy, derive a sequencer and override `user_priority_arbitration()`. For example, this policy prefers a sequence instance named `reset_seq`, then `write_seq`, then any remaining available request:

```systemverilog
class my_sequencer extends uvm_sequencer #(write_xtn);

  `uvm_component_utils(my_sequencer)

  function new(string name = "my_sequencer",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  virtual function integer user_priority_arbitration(
      integer avail_sequences[$]);
    uvm_sequence_base seq;

    foreach (avail_sequences[i]) begin
      seq = get_arbitration_sequence(avail_sequences[i]);
      if (seq.get_name() == "reset_seq")
        return avail_sequences[i];
    end

    foreach (avail_sequences[i]) begin
      seq = get_arbitration_sequence(avail_sequences[i]);
      if (seq.get_name() == "write_seq")
        return avail_sequences[i];
    end

    return avail_sequences[0];
  endfunction

endclass
```

Enable the custom policy with:

```systemverilog
seqr.set_arbitration(UVM_SEQ_ARB_USER);
```

The available-sequence queue contains the sequencer's arbitration indexes. The function must return one of the indexes in that queue. Custom policies can implement rules such as preferring reset traffic or applying a protocol-specific schedule.

### Applying each mode

To compare the standard modes, keep the transaction, driver, sequences, and environment the same and change the arbitration setting:

```systemverilog
// Choose one mode for the test:
env.seqr.set_arbitration(UVM_SEQ_ARB_FIFO);
// env.seqr.set_arbitration(UVM_SEQ_ARB_WEIGHTED);
// env.seqr.set_arbitration(UVM_SEQ_ARB_RANDOM);
// env.seqr.set_arbitration(UVM_SEQ_ARB_STRICT_FIFO);
// env.seqr.set_arbitration(UVM_SEQ_ARB_STRICT_RANDOM);
// env.seqr.set_arbitration(UVM_SEQ_ARB_USER);
```

For weighted or strict arbitration, assign different priorities to the sequences to observe their effect. For example, a reset sequence with higher priority can be preferred in strict modes. FIFO and random modes ignore those priority values.

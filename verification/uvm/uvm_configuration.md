# UVM Configuration

Configuration in UVM is a mechanism for passing values, objects, and virtual interfaces from one testbench component to another. It lets us control component behavior—for example, enabling or disabling coverage, selecting active or passive agent operation, and supplying a virtual interface.

The `uvm_config_db` class provides `set()` to publish configuration data and `get()` to retrieve it. A typical UVM testbench may contain a test, environment, agent, driver, monitor, and scoreboard. Configuration data can be set at a higher level and retrieved by the component that needs it, without directly connecting those components.

Common configuration values include:

1. Virtual interfaces
2. Active or passive agent settings
3. Number of transactions
4. Coverage enable/disable settings
5. Scoreboard checking enable/disable settings
6. Data width
7. Address width

For example, a driver needs a virtual interface to communicate with the DUT, but it should not need to know which interface instance is connected to the DUT. The top-level module can publish the interface through the configuration database, and a UVM component can retrieve it.

## Where do we write `set()` and `get()`?

| Configuration | Typical `set()` location | Typical `get()` location |
| --- | --- | --- |
| Virtual interface | Top module | Test, driver, or monitor |
| Number of agents | Test | Environment |
| Active/passive agent setting | Test | Agent |
| Coverage enable/disable setting | Test | Coverage component |
| Other configuration parameters | Test | Component that needs them |

## Example without a configuration class

Suppose we have one agent and want to configure it as active or passive. The test can set a value, and the agent can retrieve it. The same pattern works for other configuration values, such as a packet count.

The type parameter in `uvm_config_db#(int)` must match between `set()` and `get()`:

```systemverilog
// In the test: configure the agent to receive 10 packets.
uvm_config_db#(int)::set(
    this,
    "env_h.agent_h",
    "no_of_packets",
    10
);
```

```systemverilog
// In the component that receives the setting (for example, the agent).
if (!uvm_config_db#(int)::get(
    this,
    "",
    "no_of_packets",
    no_of_packets
)) begin
    `uvm_fatal("CONFIG", "no_of_packets was not configured")
end
```

## Understanding the `set()` and `get()` arguments

The first two arguments of `set()` and `get()` determine the context and the component instance path used to locate configuration data.

### Syntax

```systemverilog
uvm_config_db#(type)::set(context, instance_name, field_name, value);
uvm_config_db#(type)::get(context, instance_name, field_name, value);
```

- `this` refers to the current UVM component.
- `null` means no UVM component context is provided, as is common in a top-level module.
- `instance_name` specifies the target component path. With `this`, a non-empty path is relative to the current component; with `null`, it is typically a UVM hierarchy path or a wildcard path.
- `""` is an empty instance path. With `this`, it refers to the current component's scope.
- `field_name` is the configuration key, and `value` is the value being set or retrieved.

There are four commonly used combinations:

### 1. `(this, "path")` — configure a child component

Use this when setting a value for a particular child or descendant relative to the current component. For example, from the test, configure the agent inside the environment:

```systemverilog
uvm_config_db#(int)::set(
    this,
    "env_h.agent_h",
    "no_of_packets",
    10
);
```

The agent retrieves the setting from its own scope:

```systemverilog
uvm_config_db#(int)::get(
    this,
    "",
    "no_of_packets",
    no_of_packets
);
```

Here, `this` in the `set()` call is the test, and `env_h.agent_h` is the target path relative to the test.

### 2. `(this, "")` — configure the current component

Use this when the value is intended for the current component. For example, the test can set and retrieve its own packet-count setting:

```systemverilog
uvm_config_db#(int)::set(
    this,
    "",
    "no_of_packets",
    10
);
```

```systemverilog
uvm_config_db#(int)::get(
    this,
    "",
    "no_of_packets",
    no_of_packets
);
```

Both calls use the test component as their context and refer to its scope.

### 3. `(null, "path")` — configure using a UVM hierarchy path

Use this when setting a value outside a UVM component, such as in the top-level module. The path identifies the target component in the UVM hierarchy:

```systemverilog
// In the top-level module; intf is an instance of ram_if.
uvm_config_db#(virtual ram_if)::set(
    null,
    "uvm_test_top.env_h.agent_h",
    "vif",
    intf
);
```

A component below that path, such as the driver or monitor, can retrieve the virtual interface from its scope if the setting's scope matches that component:

```systemverilog
uvm_config_db#(virtual ram_if)::get(
    this,
    "",
    "vif",
    vif
);
```

This is a common way to pass a virtual interface from the top-level module to UVM components.

### 4. `(null, "*")` — configure a broad set of components

Use a wildcard instance path when a setting should be visible to components across a hierarchy. For example, the top-level module can publish a timeout to all matching UVM component paths:

```systemverilog
uvm_config_db#(int)::set(
    null,
    "*",
    "timeout",
    100
);
```

A component can retrieve the setting using the same field name and type:

```systemverilog
uvm_config_db#(int)::get(
    this,
    "",
    "timeout",
    timeout
);
```

Use wildcard paths carefully: a broad setting can match more components than intended. More-specific settings may take precedence according to UVM configuration database rules.

## Comparison of the four combinations

| Combination | Purpose | Typical usage |
| --- | --- | --- |
| `(this, "path")` | Configure a child or descendant relative to the current component | Test to agent |
| `(this, "")` | Configure the current component's scope | A component setting or reading its own value |
| `(null, "path")` | Configure a component using a hierarchy path without a component context | Top module to a UVM component |
| `(null, "*")` | Configure components whose paths match a wildcard | Top-level defaults, such as a timeout |

Always check the return value of `get()` when a configuration value is required. If it returns `0`, the requested field was not found for that component and field name.

## Configuration objects

A configuration object class in UVM is a user-defined class that stores configuration settings required by different testbench components. We use it to group related settings, such as active/passive mode, virtual interfaces, and coverage or checking controls. This avoids passing many individual values and makes configuration easier to manage and reuse.

A configuration class usually extends `uvm_object`, and the object is passed between components using `uvm_config_db`.

| Configuration variable | Purpose |
| --- | --- |
| `vif` | Virtual interface connecting the testbench to the DUT |
| `is_active` | Selects `UVM_ACTIVE` or `UVM_PASSIVE` operation |
| `coverage_enable` | Enables or disables functional coverage |
| `checks_enable` | Enables or disables checking |
| `no_of_agents` | Specifies the number of agents, when needed by the environment |
| Other control variables | Design-specific configuration |

### Important parts of a configuration class

- `extends uvm_object`: makes the configuration class a UVM object, rather than a component in the testbench hierarchy.
- `` `uvm_object_utils ``: registers the class with the UVM factory.
- `vif`: stores the virtual interface handle.
- `is_active`: determines whether an agent is active or passive.
- `coverage_enable` and `checks_enable`: control coverage collection and checking.
- `new()`: initializes default configuration values.

Example configuration class:

```systemverilog
class ram_agent_config extends uvm_object;

  `uvm_object_utils(ram_agent_config)

  // Virtual interface
  virtual ram_if vif;

  // Agent configuration
  uvm_active_passive_enum is_active;

  // Coverage and checker controls
  bit coverage_enable;
  bit checks_enable;

  function new(string name = "ram_agent_config");
    super.new(name);
    is_active       = UVM_ACTIVE;
    coverage_enable = 1;
    checks_enable   = 1;
  endfunction

endclass
```

## Creating and setting a configuration object

Normally, the test creates the configuration object, sets its values, and publishes it for the agent using `uvm_config_db`. The configuration setting must be in place before the agent retrieves it during build.

```systemverilog
class ram_test extends uvm_test;

  `uvm_component_utils(ram_test)

  ram_env          env_h;
  ram_agent_config m_cfg;

  function new(string name = "ram_test",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    // Create and configure the object.
    m_cfg = ram_agent_config::type_id::create("m_cfg");
    m_cfg.is_active       = UVM_ACTIVE;
    m_cfg.coverage_enable = 1;
    m_cfg.checks_enable   = 1;

    // Make it available to the agent.
    uvm_config_db#(ram_agent_config)::set(
      this,
      "env_h.agent_h",
      "ram_agent_config",
      m_cfg
    );

    env_h = ram_env::type_id::create("env_h", this);
  endfunction

endclass
```

## Getting the configuration object in the agent

The agent gets the complete configuration object in its `build_phase`. It can then access individual settings with expressions such as `m_cfg.is_active`, `m_cfg.vif`, `m_cfg.coverage_enable`, and `m_cfg.checks_enable`.

```systemverilog
class ram_agent extends uvm_agent;

  `uvm_component_utils(ram_agent)

  ram_agent_config m_cfg;
  ram_monitor      mon_h;
  ram_driver       drv_h;
  ram_sequencer    seqr_h;

  function new(string name = "ram_agent",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(ram_agent_config)::get(
      this,
      "",
      "ram_agent_config",
      m_cfg
    )) begin
      `uvm_fatal("CONFIG", "Configuration not found")
    end

    // Make the same configuration object available to descendants.
    uvm_config_db#(ram_agent_config)::set(
      this,
      "*",
      "ram_agent_config",
      m_cfg
    );

    // Create the monitor in both active and passive modes.
    mon_h = ram_monitor::type_id::create("mon_h", this);

    if (m_cfg.is_active == UVM_ACTIVE) begin
      drv_h  = ram_driver::type_id::create("drv_h", this);
      seqr_h = ram_sequencer::type_id::create("seqr_h", this);
    end
  endfunction

endclass
```

A driver or monitor can get the same object from its own scope and use the fields it needs:

```systemverilog
ram_agent_config m_cfg;
virtual ram_if    vif;

function void build_phase(uvm_phase phase);
  super.build_phase(phase);

  if (!uvm_config_db#(ram_agent_config)::get(
    this,
    "",
    "ram_agent_config",
    m_cfg
  )) begin
    `uvm_fatal("CONFIG", "Configuration not found")
  end

  vif = m_cfg.vif;
endfunction
```

A coverage component can use the same object to decide whether to collect coverage:

```systemverilog
if (!uvm_config_db#(ram_agent_config)::get(
  this,
  "",
  "ram_agent_config",
  m_cfg
)) begin
  `uvm_fatal("CONFIG", "Configuration not found")
end

if (m_cfg.coverage_enable) begin
  // Collect coverage.
end
```

## Passing a virtual interface through a configuration object

The top module creates the actual interface instance. A driver, however, is created inside the UVM hierarchy, so the top module usually does not have a direct handle to that driver. Declaring a virtual interface in the driver does not assign the actual interface instance to it. The configuration database provides a way to pass the handle without directly connecting the top module to the driver.

The following example sets the virtual interface for the test, and the test stores it in the agent configuration object before passing that object to the agent.

### Step 1: Set the interface in the top module

```systemverilog
module top;

  ram_if intf();

  ram dut (
    .clk   (intf.clk),
    .reset (intf.reset)
  );

  initial begin
    uvm_config_db#(virtual ram_if)::set(
      null,
      "uvm_test_top",
      "ram_vif",
      intf
    );

    run_test("ram_test");
  end

endmodule
```

### Step 2: Get the interface in the test and store it in the configuration object

```systemverilog
class ram_test extends uvm_test;

  `uvm_component_utils(ram_test)

  ram_agent_config m_cfg;
  ram_env          env_h;

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    m_cfg = ram_agent_config::type_id::create("m_cfg");

    if (!uvm_config_db#(virtual ram_if)::get(
      this,
      "",
      "ram_vif",
      m_cfg.vif
    )) begin
      `uvm_fatal("CONFIG", "Virtual interface not found")
    end

    m_cfg.is_active = UVM_ACTIVE;

    uvm_config_db#(ram_agent_config)::set(
      this,
      "env_h.agent_h",
      "ram_agent_config",
      m_cfg
    );

    env_h = ram_env::type_id::create("env_h", this);
  endfunction

endclass
```

The agent retrieves the object as shown above and makes it available to its driver and monitor. Those components can then assign `vif = m_cfg.vif` and use the interface to communicate with the DUT.

## Other configuration database value types

A configuration database entry is typed. The type used in `set()` must match the type used in `get()`. The database can carry scalar values, strings, virtual interfaces, and object handles. For example:

```systemverilog
uvm_config_db#(int)::set(this, "env_h.agent_h", "no_of_transactions", 10);
uvm_config_db#(string)::set(this, "env_h", "mode_name", "simulation");
uvm_config_db#(virtual ram_if)::set(null, "uvm_test_top", "ram_vif", intf);
uvm_config_db#(ram_agent_config)::set(this, "env_h.agent_h", "ram_agent_config", m_cfg);
```

Use an object when several related values belong together; use individual entries when a small number of independent settings is more appropriate.

## Wildcard configuration paths

We use `*` in the `uvm_config_db::set()` instance path as a wildcard to configure multiple components or matching component paths in a UVM testbench. This avoids writing the complete hierarchy path for every component. When a component calls `get()`, the configuration database checks whether its full hierarchy path matches the configured wildcard pattern.

Wildcards are useful for sharing the same setting with multiple agents, drivers, or monitors.

```systemverilog
uvm_config_db#(bit)::set(
  this,
  "*agent*",
  "is_active",
  1
);
```

The `bit` value can represent the agent mode:

- `1` means `UVM_ACTIVE`.
- `0` means `UVM_PASSIVE`.

Inside the agent, retrieve the setting from the agent's own scope:

```systemverilog
bit is_active;

if (!uvm_config_db#(bit)::get(
  this,
  "",
  "is_active",
  is_active
)) begin
  `uvm_fatal("CONFIG", "is_active not found")
end
```

### Wildcard argument meaning

| Argument | Meaning |
| --- | --- |
| `bit` | Data type of the configuration value |
| `set` | Stores a configuration entry |
| `this` | Current test component used as the context |
| `"*agent*"` | Target component hierarchy wildcard |
| `"is_active"` | Configuration field name |
| `1` | Value being passed |

The pattern `"*agent*"` can match component instance paths containing `agent`, such as:

- `uvm_test_top.env_h.agent_h`
- `uvm_test_top.env_h.apb_agent`
- `uvm_test_top.env_h.spi_agent`

### Complete active/passive agent example

```systemverilog
class ram_test extends uvm_test;

  `uvm_component_utils(ram_test)

  ram_env env_h;

  function new(string name = "ram_test",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    uvm_config_db#(bit)::set(
      this,
      "env_h.agent_h",
      "is_active",
      1
    );

    env_h = ram_env::type_id::create("env_h", this);
  endfunction

endclass
```

```systemverilog
class ram_env extends uvm_env;

  `uvm_component_utils(ram_env)

  ram_agent agent_h;

  function new(string name = "ram_env",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    agent_h = ram_agent::type_id::create("agent_h", this);
  endfunction

endclass
```

```systemverilog
class ram_agent extends uvm_agent;

  `uvm_component_utils(ram_agent)

  bit is_active;

  ram_driver drv_h;
  ram_sequencer seqr_h;
  ram_monitor mon_h;

  function new(string name = "ram_agent",
               uvm_component parent = null);
    super.new(name, parent);
  endfunction

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    if (!uvm_config_db#(bit)::get(
      this,
      "",
      "is_active",
      is_active
    )) begin
      `uvm_fatal("CONFIG", "is_active not found")
    end

    // The monitor is required in both modes.
    mon_h = ram_monitor::type_id::create("mon_h", this);

    if (is_active == 1) begin
      drv_h = ram_driver::type_id::create("drv_h", this);
      seqr_h = ram_sequencer::type_id::create("seqr_h", this);
    end
  endfunction

endclass
```

Using the UVM enumeration is more descriptive than using `bit`:

```systemverilog
uvm_config_db#(uvm_active_passive_enum)::set(
  this,
  "env_h.agent_h",
  "is_active",
  UVM_ACTIVE
);
```

```systemverilog
uvm_active_passive_enum is_active;

if (!uvm_config_db#(uvm_active_passive_enum)::get(
  this,
  "",
  "is_active",
  is_active
)) begin
  `uvm_fatal("CONFIG", "Configuration not found")
end
```

## Configuring a particular agent in an array

When an environment contains multiple agents, the test can give each agent instance a separate configuration.

```systemverilog
class ram_env extends uvm_env;

  ram_agent agent_h[];

  function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    agent_h = new[4];

    foreach (agent_h[i])
      agent_h[i] = ram_agent::type_id::create(
        $sformatf("agent_h[%0d]", i),
        this
      );
  endfunction

endclass
```

Here:

- `agent_h[0]` is the first agent.
- `agent_h[1]` is the second agent.
- `agent_h[2]` is the third agent.
- `agent_h[3]` is the fourth agent.

To configure the third agent as passive, use its instance name relative to the test:

```systemverilog
uvm_config_db#(uvm_active_passive_enum)::set(
  this,
  "env_h.agent_h[2]",
  "is_active",
  UVM_PASSIVE
);
```

The agent retrieves the setting using its own scope:

```systemverilog
uvm_active_passive_enum is_active;

if (!uvm_config_db#(uvm_active_passive_enum)::get(
  this,
  "",
  "is_active",
  is_active
)) begin
  `uvm_fatal("CONFIG", "Configuration not found")
end
```

### Result

| Agent | Configuration |
| --- | --- |
| `agent_h[0]` | Default / other setting |
| `agent_h[1]` | Default / other setting |
| `agent_h[2]` | `UVM_PASSIVE` |
| `agent_h[3]` | Default / other setting |

For a wildcard-style hierarchy pattern, use a path such as `"*.agent_h[2].*"` only if the wildcard syntax supported by your UVM/configuration database implementation matches the array instance name. A more direct and unambiguous example is `"env_h.agent_h[2]"` when the set call is made from `ram_test` with `this` as the context.

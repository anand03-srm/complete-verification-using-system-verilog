# UVM Configuration

Configuration in UVM is a mechanism for passing values, objects, and virtual interfaces from one testbench component to another. It lets us control component behavior—for example, enabling or disabling agents, setting the number of agents, and passing virtual interfaces—without hardcoding those details inside components. This makes a testbench more flexible and reusable.

The `uvm_config_db` class provides `set()` to publish configuration data and `get()` to retrieve it. A typical UVM testbench may contain a test, environment, agent, driver, monitor, and scoreboard. Configuration data commonly includes:

1. Virtual interfaces
2. Active or passive agent settings
3. Number of transactions
4. Coverage enable/disable settings
5. Scoreboard checking enable/disable settings
6. Data width
7. Address width

For example, a driver needs a virtual interface to communicate with the DUT, but it should not need to know which interface instance is connected to the DUT. The top-level module can provide the interface through `uvm_config_db`, and the driver can retrieve it.

## Where do we write `set()` and `get()`?

| Configuration | Typical `set()` location | Typical `get()` location |
| --- | --- | --- |
| Virtual interface | Top module | Driver or monitor |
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
- `instance_name` specifies the target component path. With `this`, a non-empty path is relative to the current component; with `null`, it is typically an absolute UVM hierarchy path.
- `""` is an empty instance path. With `this`, it refers to the current component's scope. With `null`, it can be used to set a broadly scoped value.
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

### 3. `(null, "path")` — configure using an absolute hierarchy path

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

A component below that path, such as the driver or monitor, can retrieve the virtual interface from its scope:

```systemverilog
uvm_config_db#(virtual ram_if)::get(
    this,
    "",
    "vif",
    vif
);
```

This is a common way to pass a virtual interface from the top-level module to UVM components.

### 4. `(null, "")` — set a broadly scoped value

Use this when setting a value without limiting it to a particular component path. For example, the top-level module can set a timeout value:

```systemverilog
uvm_config_db#(int)::set(
    null,
    "",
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

## Comparison of the four combinations

| Combination | Purpose | Typical usage |
| --- | --- | --- |
| `(this, "path")` | Configure a child or descendant relative to the current component | Test to agent |
| `(this, "")` | Configure the current component's scope | A component setting or reading its own value |
| `(null, "path")` | Configure a component using a hierarchy path without a component context | Top module to driver or monitor |
| `(null, "")` | Set a broadly scoped value without a component path | Global settings, such as a timeout |

Always check the return value of `get()` when a configuration value is required. If it returns `0`, the requested field was not found for that component and field name.

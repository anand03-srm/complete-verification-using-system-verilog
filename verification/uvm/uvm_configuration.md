# UVM Configuration

UVM configuration lets a testbench pass settings and objects to components in the hierarchy. Common examples include virtual interfaces, agent modes, test options, and reusable configuration objects. The usual API is `uvm_config_db`.

## `uvm_config_db` basics

```systemverilog
uvm_config_db #(type)::set(context, instance_path, field_name, value);
uvm_config_db #(type)::get(context, instance_path, field_name, variable);
```

The type, field name, and matching scope should agree between `set()` and `get()`. Check the return value of `get()` when the setting is required.

## Passing a virtual interface

Set the interface from the top-level module before starting the test:

```systemverilog
initial begin
  uvm_config_db #(virtual adder_if)::set(
    null, "uvm_test_top.env.agent.driver", "vif", intf);

  run_test("adder_test");
end
```

Retrieve it in the driver's `build_phase`:

```systemverilog
function void build_phase(uvm_phase phase);
  super.build_phase(phase);

  if (!uvm_config_db #(virtual adder_if)::get(this, "", "vif", vif))
    `uvm_fatal("NOVIF", "Virtual interface was not configured")
endfunction
```

The instance path must match the component hierarchy. Wildcards can target a group of components, for example `"uvm_test_top.env.agent.*"`.

## Configuration objects

A configuration object groups related settings in one reusable object:

```systemverilog
class agent_config extends uvm_object;
  `uvm_object_utils(agent_config)

  uvm_active_passive_enum is_active = UVM_ACTIVE;
  bit enable_coverage = 1;

  function new(string name = "agent_config");
    super.new(name);
  endfunction
endclass
```

The test creates and sets the object before the target component needs it:

```systemverilog
agent_config cfg;

cfg = agent_config::type_id::create("cfg");
cfg.is_active = UVM_ACTIVE;
uvm_config_db #(agent_config)::set(this, "env.agent", "config", cfg);
```

The agent retrieves it during build:

```systemverilog
if (!uvm_config_db #(agent_config)::get(this, "", "config", cfg))
  `uvm_fatal("NO_CFG", "Agent configuration was not found")
```

## Common mistakes

- Using a hierarchy path that does not match the component instance name.
- Using different types or field names in `set()` and `get()`.
- Setting required configuration only after the target component has tried to retrieve it.
- Ignoring the status returned by `get()`.

**Remember:** use configuration to share setup and policy; use sequence items and TLM for transaction traffic.

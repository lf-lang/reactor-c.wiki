**FIXME: Ignore this wiki for now. This is just thinking aloud.**

This page describes some basic structs used in the C runtime that the strategy of [[Inheritance in C]].

**FIXME:** The structs below omit an element that is currently the first element of all the structs:
```C
    token_type_t type
```
We hope to remove this to reduce memory footprint.

## User Facing Structs

When a reaction body refers to a port or action by name, it sees structs whose type follow the following pattern:
```mermaid
classDiagram
class NNNN_portname_t {
    lf_token_t* token
    size_t length
    bool is_present
    self_base_t* parent
    lf_port_internal_t _base
    T value
}

NNNN_portname_t <|-- lf_port_internal_t
class lf_port_internal_t {
    lf_sparse_io_record_t* sparse_record
    int destination_channel
    int num_destinations
}

class NNNN_actionname_t {
    lf_token_t* token
    size_t length
    bool is_present
    self_base_t* parent
    lf_action_internal_t _base
    bool has_value
    T value
}

NNNN_actionname_t <|-- lf_action_internal_t
class lf_action_internal_t {
   trigger_t* trigger
}

NNNNN_self_t <|-- self_base_t
class NNNNN_self_t {
    self_base_t base
    instances of ports
    instances of actions
    instances of timers
}
```

The internal structs contain information that a reaction body will not normally use and cannot safely use (the data structure may change in the future).

## Non-User-Facing Structs

The following structs are used internally in the C runtime and are required to have the same layout as the structs above:
```mermaid
classDiagram
class token_type_t {
    size_t element_size
    void (*destructor) (void* value)
    void* (*copy_constructor) (void* value)
}

token_template_t <|-- token_type_t
class token_template_t {
    token_type_t type
    lf_token_t* token
    size_t length
}

lf_port_or_action_t <|-- token_template_t
class lf_port_or_action_t {
    token_template_t tmplt
    bool is_present
    self_base_t* parent
}

lf_port_base_t <|-- lf_port_or_action_t
class lf_port_base_t {
    lf_port_or_action_t base
    lf_sparse_io_record_t* sparse_record
    int destination_channel
    int num_destinations
}

lf_action_base_t <|-- lf_port_or_action_t
class lf_action_base_t {
    lf_port_or_action_t base
    trigger_t* trigger
    bool has_value
}

lf_action_base_t --> trigger_t
```

## Supporting Structs

```mermaid
classDiagram

class self_base_t {
    allocation_record_t* allocations
    struct reaction_t* executing_reaction
    void* reactor_mutex [if LF_THREADED]
    reactor_mode_state_t _lf__mode_state [if MODAL_REACTORS]
}
NNNN_portname_t --> self_base_t
NNNN_actionname_t --> self_base_t

class lf_token_t {
    void* value
    size_t length
    token_type_t* type
    size_t ref_count
    struct lf_token_t* next
}
NNNN_portname_t --> lf_token_t
NNNN_actionname_t --> lf_token_t

class trigger_t {
    reaction_t** reactions
    int number_of_reactions
    bool is_timer
    interval_t offset
    interval_t period
    bool is_physical
    event_t* last
    lf_spacing_policy_t policy
    port_status_t status
    reactor_mode_t* mode
    tag_t last_known_status_tag [if FEDERATED]
    bool is_a_control_reaction_waiting [if FEDERATED]
    tag_t intended_tag [if FEDERATED]
    instant_t physical_time_of_arrival [if FEDERATED]
}

```

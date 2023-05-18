The C target uses a form of "inheritance" in struct definitions.
FIXME: More.

Here is a class diagram of some of the basic classes:
```mermaid
classDiagram
class token_type_t {
    size_t element_size
    void (*destructor) (void* value)
    void* (*copy_constructor) (void* value)
}

token_template_t <|-- token_type_t
class token_template_t {
    lf_token_t* token
    size_t length
}

trigger_base_t <|-- token_template_t
class trigger_base_t {
    self_base_t* parent
    bool is_present
}

class self_base_t {
    allocation_record_t* allocations
    struct reaction_t* executing_reaction
    void* reactor_mutex [if LF_THREADED]
    reactor_mode_state_t _lf__mode_state [if MODAL_REACTORS]
}
trigger_base_t --> self_base_t

port_base_t <|-- trigger_base_t
class port_base_t {
    lf_sparse_io_record_t* sparse_record
    int destination_channel
    int num_destinations
}

action_base_t <|-- trigger_base_t
class action_base_t {
    bool has_value
    trigger_t* trigger
}

action_base_t --> trigger_t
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

NNNNN_self_t <|-- self_base_t
class NNNNN_self_t {
    pointers to ports
    pointers to actions
    pointers to timers
}

NNNN_portname_t <|-- port_base_t
class NNNN_portname_t {
    T value
}

NNNN_actionname_t <|-- action_base_t
class NNNN_actionname_t {
    T value
}
```
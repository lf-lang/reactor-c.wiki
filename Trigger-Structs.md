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
    FIXME
}

action_base_t <|-- trigger_base_t
class action_base_t {
    FIXME
}

```
**FIXME: Ignore this wiki for now. This is just thinking aloud.**

The C target uses a form of "inheritance" in struct definitions.
By convention, when a struct type `B` "extends" a struct type `A`, then a field of `B` will have name `base` and type `A`.  For example,
```C
typedef struct {
    int a_element;
} A;

typedef struct {
    A base;
    int b_element;
} B;
```
Given a pointer `p` of type `B*`, you can access `a_element` as `p->base.a_element`
or as `((A*)p)->a_element`.
The cast works because the `base` element is the first one in the struct.
If you further extend the hierarchy:
```C
typedef struct {
    int c_element;
    B base;
}
```
then you can access `a_element` as `p->base.base.a_element`,
but a cast will no longer work because the `B` base is not the first element of the struct.
We represent such a hierarchy by abusing UML class diagrams as follows:
```mermaid
classDiagram
class A {
    int a_element
}
B <|-- A
class B {
    A base
    int a_element
}
C <|-- B
class C {
    int c_element
    B base
}
```

Here is a class diagram of some of the basic classes used in the C runtime:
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

lf_port_or_action_t <|-- token_template_t
class lf_port_or_action_t {
    self_base_t* parent
    bool is_present
}

class self_base_t {
    allocation_record_t* allocations
    struct reaction_t* executing_reaction
    void* reactor_mutex [if LF_THREADED]
    reactor_mode_state_t _lf__mode_state [if MODAL_REACTORS]
}
lf_port_or_action_t --> self_base_t

lf_port_base_t <|-- lf_port_or_action_t
class lf_port_base_t {
    lf_sparse_io_record_t* sparse_record
    int destination_channel
    int num_destinations
}

lf_action_base_t <|-- lf_port_or_action_t
class lf_action_base_t {
    bool has_value
    trigger_t* trigger
}

lf_action_base_t --> trigger_t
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

class NNNN_portname_t {
    bool is_present
    lf_token_t* token
    size_t length
    lf_port_base_t _base
    T value
}

class NNNN_actionname_t {
    bool is_present
    lf_token_t* token
    size_t length
    bool has_value
    lf_action_base_t _base
    T value
}

class lf_token_t {
    void* value
    size_t length
    token_type_t* type
    size_t ref_count
    struct lf_token_t* next
}
```
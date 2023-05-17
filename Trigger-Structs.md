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

```
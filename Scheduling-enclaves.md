This page describes the on-going work of implementing scheduling enclaves in the C target.
---

The goal is to decouple Reactors and avoid dependencies introduced by the global barrier synchronization. In the following program, `e2` could execute at a logical tag which is up to 100 msec greater than the current tag of `e1`. Scheduling enclaves enable this.

![image](https://github.com/lf-lang/reactor-c/assets/21197938/50f143c2-8ae5-4a8e-8357-64d14f6a5e51)


## Environments
Each enclave will be associated with an `environment_t` struct which holds all previously global data structures, except for data structures related to the tokens. The `environment_t` also contains a pointer to a scheduler and a set of worker threads.

Most functions in the run-time will need to take and additional `environment_t*` argument to know which event queues, mutexes, etc to work with. The `self_base_t` struct is also extended with an `environment_t*` field such that all reactors are also associated with an environment. 

## Enclaved Connections

### Connection patterns

#### Enclave to Enclave
![image](https://github.com/lf-lang/reactor-c/assets/21197938/0c312132-d5c4-40d0-ae88-0439828c383e)

#### Enclave to parent
![image](https://github.com/lf-lang/reactor-c/assets/21197938/5dcf279a-62e6-4010-a789-e22d546c31ff)

![image](https://github.com/lf-lang/reactor-c/assets/21197938/ed880bcc-5ab5-4e86-b770-1dd014fda118)

![image](https://github.com/lf-lang/reactor-c/assets/21197938/4360227a-fa27-421c-9d75-1cd7117bab31)

![image](https://github.com/lf-lang/reactor-c/assets/21197938/58ffc4dd-b88e-46db-a52e-d793186e9592)

#### Connections through multiple levels of hierarchy
![image](https://github.com/lf-lang/reactor-c/assets/21197938/2837723a-1553-4fe4-bb54-08930ef1134e)

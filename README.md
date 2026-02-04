# My First DSL Readme

```mermaid
stateDiagram-v2
    [*] --> RED : init (lightVal=LS_RED)

    state "RED" as RED
    state "GREEN" as GREEN
    state "YELLOW" as YELLOW
    state "DONE" as DONE

    %% Normal "next" cycling
    RED --> GREEN : 'n'
    GREEN --> YELLOW : 'n'
    YELLOW --> RED : 'n'

    %% Force immediate red (from any light state)
    GREEN --> RED : 'r'
    YELLOW --> RED : 'r'
    RED --> RED : 'r'

    %% Quit (from any light state)
    RED --> DONE : 'q'
    GREEN --> DONE : 'q'
    YELLOW --> DONE : 'q'

    DONE --> [*]
```
```

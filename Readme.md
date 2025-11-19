# Workshop Algorithm and Flowchart
### pseudocode
### Flowchart

## 1. Check Even or Odd Number


### ✔ Pseudocode

```text
START
    INPUT number
    IF number % 2 == 0 THEN
        PRINT Even
    ELSE
        PRINT Odd
    ENDIF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input N/]
    I --> B{N % 2 == 0 ?}
    B -->|Yes| C[/Print Even/]
    B -->|No| D[/Print Odd/]
    C --> E([End])
    D --> E([End])
```

## 2. Calculate Total and Average Marks

### ✔ Pseudocode
```text 
START
INPUT 
DECLARE Marks (3)
DECLARE TOtal 0
DECLARE Average 

For 1 to 3
OUTPUT "Maths 90/100"
OUTPUT "Science 85/100"
OUTPUT "Social Studies 70/100"

Total == 245/300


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
Mark 1, Mark 2, Mark 3

If 
Mark 1 + Mark 2 + Mark 3 = Total

Then
Average = 3/ Total


END
```

### Flowchart


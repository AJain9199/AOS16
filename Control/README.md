# Control Unit
Every module in the computer exposes certain *control signals* which control its behavior. As an example, for the ALU, they may control which operations are performed and if the output is pushed to the bus or not. 

The control unit performs the quintessential function of generating these control signals for the various boards, depending on the instruction. Each instruction from the program memory is implemented as a set of sub-instructions, each of which is a specific setting of the control signals which controls the computer's behavior (called the *control word*). The unit consists of an instruction register, which stores the currently running instruction, and a sub-instruction counter, which stores the index of the sub-instruction. The counter is incremented every clock cycle to run the sub-instructions in order.

The register and counter form the address for a set of microcode ROMs, in which the actual control word is stores for that specific sub-instruction.

![Control PCB](../pictures/Control.png)

```mermaid
flowchart TB
    subgraph sub2 ["Control Memory"]
        F[("CTRL ROM 0")]
        G[("CTRL ROM 1")]
        H[("CTRL ROM 2")]
        I[("CTRL ROM 3")]
    end
    A[/"INPUT"/]
    B(("IRI"))
    C["Instruction Register"]
    D["Counter"]
    E(("CLK"))
    J(("ADDR"))
    Z(("nMR"))
    K["Jump Logic"]
    L(("Control Word"))
    A --> C
    B --> C
    E --> D
    Z --> D
    D ---|"Sub-instruction"| J
    C ---|"Instruction"| J
    J --> F
    J --> G
    J --> H
    J --> I
    F --> K
    G --> K
    H --> K
    I --> K
    K --> L
    L --> Z
    L --> B
    %% mermaid-flow:pos F=658,471 G=490,471 H=322,471 I=154,471 A=341,100 B=188,100 C=265,212 D=559,212 E=624,100 J=406,324 Z=494,100 K=406,642 L=403,761
```
In addition, the circuit also consists of the register signal controller and zero-detection circuits. The control logic effectively functions as the flags register for the computer.

```mermaid
flowchart TB
    A[/"PORT"/]
    B[["Comparator<br/>(==0)"]]
    C(("nRGO"))
    D(("REG[0..3]"))
    E["Register Control Logic"]
    F(("CRY"))
    G(("GRDY"))
    H(("SGN"))
    I(("ZR"))
    A --> B
    B --> I
    D --> E
    C --> E
    I --> E
    F --> E
    G --> E
    H --> E
    I --> E
    J(("A[0..1]"))
    K(("nS0"))
    L(("nS1"))
    E --> J
    E --> K
    E --> L
    M(("FLAGS"))
    E --> M
    %% mermaid-flow:pos A=262,331 B=430,335 C=430,173 D=432,71 E=515,467 F=60,667 G=170,667 H=280,667 I=390,667
```
## Control word pinout
![Control Word Pinout](../pictures/Header%20pinout.png)

## Mistakes & Corrections
![](Pasted%20image%2020261128070126.png)
In the register control circuit, I made the genius mistake of connecting the individual gate ICs in opposite polarity. This is obviously a problem and shorted the entire board. 

In addition, the jump-if-not-zero (JNZ) signal, which is supposed to be driven from the internal register latch, was run from the external flags register output. 

The fix was to use the test points from the internal latch, and replicate the (correct) circuit on a breadboard. Luckily, since the JNZ was run to an output, I could run a skip-connection from the internal latch to the output exposed pin.
# Vending-Machine-using-Verilog
FPGA-Based Vending Machine Controller (Verilog HDL)

* Developed and simulated a synchronous Finite State Machine (FSM) in Verilog to control a vending machine accepting multiple coin denominations (10, 20, 50 units).

* Handled state transition and system behaviors using a robust, clean 3-always-block design pattern separating sequential state updates, combinational next-state logic, and output decoding.

* Implemented custom overflow logic to accurately handle exact-payment dispensing alongside dynamic change-return operations for overpayment scenarios.

* Optimized code readability and maintainability by structuring code using parameterized state and input vectors

  # Working
Start: Machine is at Sin (0).

First Coin: You insert twenty. The next state becomes S20.

Clock Edge: Machine transitions to S20. Outputs are still Z=0, change=0.

Second Coin: You insert another twenty. Based on the S20 logic, the next state becomes S40.

Clock Edge: Machine transitions to S40.

Result: Instantly, Z becomes 1 (Item drops!). Because it hit S40, the next state is scheduled back to Sin for the next user.

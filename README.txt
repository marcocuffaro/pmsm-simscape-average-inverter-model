PMSM Drive Modeling in Simscape

📌 Overview

This project presents a Permanent Magnet Synchronous Motor (PMSM) drive modeled in Simulink using Simscape.

The system includes:

Average-Value Inverter (Three-Phase)
PMSM model
Mechanical load (inertia)
Rotational motion sensor
Speed measurement and visualization (RPM)

⚙️ Modeling Approach

The inverter is implemented using an average-value model, which means:

Switching dynamics (PWM) are not explicitly simulated
The model operates with averaged electrical quantities
Simulation time is significantly reduced

This approach allows focusing on the electromechanical dynamics of the system rather than power electronics details.

🔌 System Architecture

DC Source → Average-Value Inverter → PMSM → Inertia → Speed Sensor → Scope

📊 Results

The motor speed is measured and converted from rad/s to RPM.

The system operates in open-loop configuration, without any control strategy.

As a result, the speed response shows:

A strong initial transient
Underdamped oscillations
Convergence to steady-state speed

This behavior is consistent with:

Instantaneous voltage application (step input)
Absence of current/speed control
Limited mechanical damping

📉 Key Insight

The observed transient response highlights the natural dynamics of a PMSM when driven in open-loop conditions, emphasizing the importance of control strategies in real-world applications.

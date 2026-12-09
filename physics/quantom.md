## Background Definitions

* A quantum (Quantom) is a discrete unit of a particular physical quantity; sometimes the smallest one.
* An elementary particle is a particle that is not composed of smaller particles, according to current physical knowledge.
* A photon is a quantum of the electromagnetic field, but it is a quantum object that exhibits wave-like and particle-like properties.
* Light is a wave composed of photons.
* Light is quantum electromagnetic radiation whose quanta are photons.
* Interference is a phenomenon in which two or more waves meet and influence one another.
* A qubit (Qubit) is the basic unit of information in a quantum computer, equivalent to a bit in a regular computer.
* Quantum superposition is a state in which a quantum system exists as a combination of several possible states simultaneously, rather than in just one defined state. For example, a qubit can be in a superposition of 0 and 1. When measured, it yields either 0 or 1, not both.

## Shor's Algorithm

It is easy to factor 15 into 3 and 5, but when dealing with numbers containing hundreds or thousands of digits or more, the task becomes very difficult for both humans and regular computers.

Shor's Algorithm is a mathematical method for factoring large integers into prime factors using a machine called a "quantum computer" (which in practice is not a regular computer and is not supposed to look like one externally).

A quantum computer can factor such numbers.

There is no boundary between a number that a regular computer can factor and a number that only a quantum computer can factor — but in scientific literature, it is common to distinguish between thousands of years of computation on a regular computer versus seconds, minutes, hours, or days on a quantum computer.

The human brain cannot precisely influence quanta and therefore cannot perform such a calculation without suitable technical equipment, such as a quantum computer.

A regular computer can perform classical calculations that simulate a quantum computation, but it cannot directly exploit quantum superposition and interference as a quantum computer does.

A regular computer can perform this, but very slowly, mainly due to architectural limitations (and less due to limitations related to the material from which it is made).

mermaid

```mermaid
flowchart TD
    A[Factoring a large number into prime factors]

    A --> B[Regular computer]
    A --> C[Quantum computer - Shor's Algorithm]

    B --> D[Checking possibilities one by one]
    D --> E[Identifying periodicity]
    E --> F[Calculating the prime factors]

    C --> G[Superposition]
    G --> H[Combining multiple computational states]
    H --> I[Interference]
    I --> J[Amplifying and weakening amplitudes]
    J --> K[Amplifying useful information and weakening non-useful information]
    K --> L[Identifying periodicity]
    L --> M[Calculating the prime factors]

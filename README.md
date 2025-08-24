Overview

This project reviews and analyzes the Java Swing–based Hotel Management System (Hotel Kabalana) with a focus on secure software engineering practices. The system integrates eight modules—Accommodation, Restaurant, Events, Bar, Supplier, Inventory, Employee, and Financial management—supported by a Derby relational database and role-based access control.

Objectives:

Identify insecure coding practices and potential attack paths.

Perform static analysis to detect critical, major, and minor issues.

Conduct dynamic testing (white-box JUnit tests, black-box scenarios, concolic execution).

Apply penetration testing & fuzzing to uncover runtime vulnerabilities.

Use formal methods (model checking, theorem proving) to verify authentication and workflow correctness.

 Tools & Techniques:

Static Analysis: SonarQube, PMD, CheckStyle

Unit & System Testing: JUnit, manual black-box scenarios

Taint-flow & Symbolic Execution: Java PathFinder, control-flow graphs

Penetration Testing & Fuzzing: SQL injection attempts, Echo Mirage, Javasnoop

Formal Verification: Kripke structures, CTL properties, Hoare logic proofs

Please refer to our final report for more information.


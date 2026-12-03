#### BOOSE Graphics Language Interpreter (C# / .NET)

An extensible, object-oriented graphics programming language interpreter developed in **C#** and **Windows Forms** for **Advanced Software Engineering**. The application parses and executes custom **BOOSE** drawing scripts—supporting variables, mathematical/boolean expression evaluation, control flow (if/else, while, for), user-defined methods, and canvas rendering—engineered using SOLID principles and classic software design patterns. 

#### Software Architecture & Design Patterns

* **Command Pattern (ICommand):** Encapsulates every drawing, variable, and control-flow instruction (DrawCommand, PenCommand, WriteCommand, VarCommand, AppIf, AppWhile, ForCommand) into uniform executable objects with Compile(), Execute(), and CheckParameters() lifecycles.
* **Factory Pattern (AppCommandFactory):** Decouples script parsing (Parser) from concrete command instantiation, dynamically mapping raw tokens to ICommand implementations.
* **Singleton Pattern (ExecutionContext):** Manages centralized, thread-safe runtime state across the graphics Canvas and VariableStore.
* **Custom Expression & Boolean Evaluators:** Implements a Reverse Polish Notation (RPN) boolean evaluator (BooleanExpressionEvaluator) and dynamic arithmetic resolver (ExpressionEvaluator, ValueResolver) with type inference and case-insensitive variable storage (int, real, and 1D/2D arrays).

#### Core Language Features Implemented

* **2D Vector Graphics Canvas:** moveto, drawto, circle, rect, RGB pen color control, and text rendering (write).
* **Variables & Data Structures:** Integer (int), floating-point (real), and array declarations with runtime bounds/restriction handling and loop safety guards (10,000-iteration infinite-loop protection).
* **Control Flow & Subroutines:** Nested if / else blocks, while loops, for loops with custom step increments, and parameterized method definitions with return values.
* **Unit Testing (BOOSE_App.Tests):** Automated test suite (Test1, VariableStoreTests, AppMethodTests, AppForTests, AppWhileTests) using MockCanvas to verify parser and execution accuracy independently of the UI.

#### Tech Stack & Tools

* **Language & Framework:** C#, .NET, Windows Forms
* **Design & Modeling:** UML Use Case, Class, and Layered Context Diagrams
* **Testing & IDE:** Visual Studio, MSTest / Unit Testing Framework

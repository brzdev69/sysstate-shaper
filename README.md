# sysstate-shaper

**Engine for modeling, processing, and enforcing system rules alongside persistent state tracking.**

sysstate-shaper is a comprehensive engine designed to manage complex system states. It provides the infrastructure to model system requirements, compile rule sets, process state changes through defined logic, and enforce resulting system constraints, all while maintaining persistent state tracking. It acts as a central point for configuration and rule enforcement, allowing complex conditions to be validated and state changes to be handled effectively.

## Features

*   **System State Modeling:** Define and track the current and desired state of system parameters.
*   **Rule Enforcement:** Model, compile, and enforce a declarative set of system rules against the current state.
*   **Persistent State Tracking:** Utilize persistent storage mechanisms (e.g., integrated state stores) to ensure continuity and history of system states.
*   **Configurable Rules:** Support dynamic configuration through external TOML configuration files.
*   **Process Handling:** Execute defined processing logic (e.g., calculating changes, applying diffs) based on rule evaluation.
*   **External Integration:** Mechanisms are built to handle external data feeds, such as GitHub providers and webhooks.
*   **Data Management:** Core components for managing data models and performing necessary condition validation before state transition.
*   **Testing Coverage:** Comprehensive unit and integration testing suite to ensure reliability in rule handling and state persistence.

## Getting Started

### Prerequisites

*   Go (supported by Go modules structure)

### Installation

Clone the repository and set up the dependencies:

```bash
git clone https://github.com/brzdev69/sysstate-shaper.git
cd sysstate-shaper
go mod init github.com/brzdev69/sysstate-shaper
```

### Configuration

The application relies on external configuration to define operational parameters and rules:

1.  **Module Configuration:** Set module-specific settings via `module_config.toml`.
2.  **Supabase Configuration:** Store persistence details and backend integrations via `supabase_config.toml`.

Review the design documents and rule definitions within the source code to understand how constraints are implemented.

## Core Concepts

**State Management:** The system manages persistent states implemented through stores (e.g., `persistent_map.go`, `container_store.go`), ensuring all relevant system snapshots are maintained.

**Rule Pipeline:** System flow is driven by:
1. Reading configuration.
2. Compiling rules from configuration.
3. Validating current state against defined conditions.
4. Processing resulting differences and enforcing desired state shifts.

## Development

The repository includes extensive test coverage (`src/tests/*.go`), ensuring that the logic for rule handling, state processing, and data validation is rigorously verified.

---

*Developed by brzdev69.*
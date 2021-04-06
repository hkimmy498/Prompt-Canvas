# Prompt-Canvas

A unified framework for architecting complex UI components, dynamic layout management, and interactive agent interaction flows.

Prompt-Canvas serves as a comprehensive system designed to unify the creation and interaction of complex application interfaces (both visual and agent-driven). It provides modular components for dynamic UI rendering, sophisticated state management, robust networking capabilities for agent interaction, and structured methods for defining and executing agent actions.

## ✨ Features

*   **Unified UI Architecture:** Provides a set of modular and customizable UI components (`modal`, `popover`, `skeleton_components`, etc.) built for dynamic layout management and complex screen composition.
*   **Interactive Agent Flows:** Establishes pathways for interacting with intelligent agents, including utilities for managing account actions, signal triggering, and context-aware selection flows.
*   **Core Action Handling:** Features core logic for managing and rendering complex expressions and artifact actions, giving developers granular control over agent-prompted responses and system states.
*   **Dynamic Layout and Rendering:** Utilities for fine-grained control over visualization, including dynamic decorations, log rendering, type pattern application, and date formatting necessary for structured information display.
*   **Network Integration:** Dedicated modules for facilitating external communication, handling specialized prompts (e.g., SSH), and managing system discovery.
*   **Application State Management:** Built-in store and data handling structures for persistent state tracking (e.g., `terminal_store`).

## 🚀 Getting Started

### Prerequisites

*   Node.js (Recommended versions listed in relevant dependency files)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hkimmy498/Prompt-Canvas.git
    cd Prompt-Canvas
    ```

2.  Install dependencies:
    ```bash
    npm install
    # or yarn install
    ```

### Usage

The framework is designed to be leveraged within a broader application context, utilizing the core modules for UI building, network operation, and agent interaction. Specific instructions for configuring external dependencies or initial setup within a deployment environment should be consulted based on the implementation of external files like `zero_native.toml` and specific module entry points.

To explore specific functionalities:

*   **UI Components:** Interact with `src/ui` modules to construct complex user interfaces.
*   **Agent Interactions:** Utilize functions found in `src/core/` and `src/network/` modules to manage agent prompts, selection actions, and signal triggering.
*   **Utilities:** Use `src/utils/` for localized string management, date formatting, and visualization overlays.

## 📁 Project Structure

The repository is organized around core logic, UI components, state management, and external communication.

*   **`src/core`**: Holds essential agent action handlers, expression rendering, and state execution logic.
*   **`src/ui`**: Contains pre-built, reusable interface components for constructing dynamic layouts.
*   **`src/network`**: Facilitates external communication, including specific prompt mechanisms and resource discovery.
*   **`src/store`**: Manages the persistent state of the application or session.
*   **`src/utils`**: Provides generalized utilities for formatting, pattern application, logging, and temporal operations.
*   **`cli_index.ts`**: Contains entry points for command-line interaction scripts.
*   **`tests/`**: Contains unit and integration tests to ensure framework reliability.
# cognerFlow

Manages dynamic agent workflow, real-time data streams, and complex tool context generation.

cognerFlow is a sophisticated framework designed for managing complex, multi-agent systems by integrating dynamic workflow orchestration, real-time data ingestion, and context-aware tool calling. It bridges the gap between raw data feeds and actionable, structured decisions within an automated execution environment.

## ✨ Features

*   **Dynamic Agent Workflow Management:** Orchestrates complex, multi-step workflows for autonomous agent execution.
*   **Real-Time Data Streams:** Handles real-time ingestion and processing of data, enabling immediate context updates for decision-making.
*   **Complex Tool Context Generation:** Automatically generates and manages contextual knowledge essential for agents to select and utilize the appropriate tools.
*   **Team Optimization Worker:** Efficiently coordinates team tasks and resource allocation through intelligent optimization routines.
*   **Secure API Interface:** Provides robust mechanisms for external data fetching and server management.
*   **Context Composition Engine:** Integrates disparate data sources into unified, actionable contexts for downstream processes.

## 🚀 Setup

This repository is structured around a modular architecture and relies on various configuration files for defining agent behaviors and system settings.

### Prerequisites

*   Node.js environment (for TypeScript and front-end dependencies)
*   npm or yarn

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jshu2918/cognerFlow.git
    cd cognerFlow
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Configure the system:**
    The agent flows and service functionality are highly dependent on environment and API configurations defined in the TOML files.
    *   Review and configure environments using the provided TOML files:
        *   `config.toml`: Core system parameters.
        *   `zero_native.toml`: Native agent/workflow specific settings.

## ⚙️ Structure & Core Components

The codebase is organized into API handlers, core agent logic, utility functions, and workspace components.

### Core Logic (`src/core/`)

This directory contains the heart of the system's decision-making and workflow management:

*   **`src/core/rag_agent.ts`**: The central component responsible for Retrieval Augmented Generation (RAG) and tool context application.
*   **`src/core/compose_context.ts`**: Manages the aggregation and compositional rules for creating complex tool contexts.
*   **`src/core/event_stream_renderer.ts`**: Manages the processing and distribution of real-time data streams into the workflow.
*   **`src/core/team_optimization_worker.ts`**: Handles the orchestration and optimization of team-based tasks.

### API and Data Access (`src/api/`)

Handles interaction with external services and data fetching mechanisms:

*   **`src/api/mcp_servers_service.ts`**: Service layer for managing and interacting with external MCP servers.
*   **`src/api/channel_data_fetcher.ts`**: Mechanism for fetching real-time data streams.
*   **`src/api/api_key_auth.ts`**: Manages API key authorization for external interactions.

### Utility and Context Functions (`src/utils/`)

Provides reusable functions for system operations, data structure management, and computation.

*   **`src/utils/codebase_tool_calling_loop.ts`**: Controls the iterative process of tool usage and code-based task completion.
*   **`src/utils/dep_optimizer.ts`**: Utilities for dependency optimization within the workflow.
*   **`src/utils/file_hashing.ts`**: Tools for reliable file management and metadata generation.
*   **`src/utils/dto_types.ts`**: Defines the data transfer objects used throughout the system.

## 🤝 Contributing

Contributions are welcome! Please follow standard Git branching practices and submit pull requests addressing implementation details, performance improvements, or new feature integrations to the agent architecture.
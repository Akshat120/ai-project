Pulse-Nexus 🩺

Pulse-Nexus is a lightweight, local-first health metrics aggregator. It simulates and monitors system "vitals" (CPU, Memory, and simulated Bio-data) and exposes them via a REST API for dashboarding.

🛠 Tech Stack

Runtime: Node.js (v22+)

Language: TypeScript

Framework: Express.js

Storage: SQLite

Testing: Vitest

🏗 Repository Structure

src/api/ - REST endpoints for metric retrieval.

src/services/ - Logic for processing raw data into health scores.

src/data/ - SQLite schema and connection logic.

tests/ - Unit and integration tests.

🚦 Getting Started

1. Installation

```bash
npm install
```

2. Environment Setup

Create a .env file in the root:
```text
PORT=3000
NODE_ENV=development
```

3. Running Tests

Antfarm agents use this command to verify their work:
```bash
npm test
```

🤖 Antfarm Agent Guidance

This repository is optimized for Antfarm/OpenClaw multi-agent workflows.

The Planner: Should decompose tasks into modular "Stories" located in the src/services/ layer.

The Developer: Must follow existing TypeScript patterns. New endpoints should always be documented in this README.

The Verifier: No code should be merged unless a corresponding test file exists in tests/ and passes.

📝 Project Roadmap

[ ] Auth: Add JWT authentication to the /metrics endpoint.

[ ] Logic: Implement a "Stress Level" calculation service based on CPU spikes.

[ ] Observability: Add a /health endpoint for OpenClaw monitoring.

[ ] Storage: Implement automated SQLite backups.

📄 License

MIT
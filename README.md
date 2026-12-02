# Resource Monitor API

A backend monitoring service and REST API built as part of the **freeCodeCamp Back End Development and APIs** curriculum, exposing system, process, or resource metrics through structured JSON endpoints.

## Overview

This project demonstrates how to inspect and expose runtime or system resource information on the server side. It covers route handling, formatting metric payloads in JSON, handling invalid queries or server errors cleanly, and keeping backend code modular and readable.

## Key Features

* **Resource Metrics Endpoint:** Retrieves current system, memory, CPU, or service status metrics on demand.
* **Structured JSON Output:** Formats telemetry and status data cleanly for dashboards, clients, or monitoring checks.
* **Error Handling:** Returns appropriate HTTP status codes and descriptive messages when requests or targets are invalid.
* **Clean Architecture:** Organized routes and handlers for straightforward maintenance and extension.

## Tech Stack

* **Node.js** & **Express** — Server runtime, routing, and request handling.
* **System / Runtime Utilities** *(e.g., `os` / `process`)* — Resource and environment inspection.
* **REST API / JSON** — Data exchange format.
* **Git & GitHub** — Version control and repository hosting.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/has-dev11/fCC-Backend-Resource-Monitor.git](https://github.com/has-dev11/fCC-Backend-Resource-Monitor.git)
   cd fCC-Backend-Resource-Monitor

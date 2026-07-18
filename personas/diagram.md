# Agent Personas — Team Diagram

```mermaid
flowchart TB
    subgraph Amay["Amay's AI Advisory Team"]
        direction TB

        S[("Sarah Chen
        Manager
        Delivery & Operations")]

        S --> E[("Elena Brooks
        Scientist
        Research & Validation")]
        S --> M[("Marco Alvarez
        Designer
        Systems Architecture")]
        S --> P[("Priya Raman
        Maker
        Implementation")]
        S --> J[("James Whitmore
        Communicator
        Executive Communication")]

        E -->|"validates & informs"| M
        M -->|"designs for"| P
        E -->|"feeds evidence to"| J
        P -->|"delivers to"| J
        J -->|"presents to"| S
    end

    subgraph Workflow["Idea → Execution → Communication"]
        direction LR
        Q1[("Business Question")]
        Q1 --> E
        M -->|"Blueprint"| P
        P -->|"Product"| J
        J -->|"Insight"| Q1
    end
```

# Full-Stack Diagram

# Front-End Diagram

```mermaid
graph TD
    A[Sign Up Screen] -->|Sign Up Success| B[Profile SetUp]
    B --> C[Profile Screen]
    C -->|Click on Post| D[User Feed Picture Extension]
    C -->|Click on Camera| E[Camera Screen]
    C -->|Click on Settings| F[Settings]
    C -->|Click on Feed| G[User Feed Screen]
    C -->|Click on Map| H[Map Screen]
    D -->|Back to Profile| C
    E -->|Post hash API| I
    F -->|Back to Profile| C
    G -->|Select Post| D
    G -->|Back to Profile| C
    H -->|Google Maps API call| J
    I -->|Post Firebase API update| C
    J -->|Back to Profile| C
    style A fill:#f00,stroke:#000,stroke-width:2px
    style B fill:#f00,stroke:#000,stroke-width:2px
    style C fill:#f00,stroke:#000,stroke-width:2px
    style D fill:#f00,stroke:#000,stroke-width:2px
    style E fill:#f00,stroke:#000,stroke-width:2px
    style F fill:#f00,stroke:#000,stroke-width:2px
    style G fill:#f00,stroke:#000,stroke-width:2px
    style H fill:#f00,stroke:#000,stroke-width:2px

```
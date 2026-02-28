```mermaid
  graph TD;
    A[User] -->|Uses| B(Frontend);
    B -->|Calls| C[API];
    C -->|Fetches Data| D(Database);
    C --> E[External Service];
    D -->|Returns| C;
    E -->|Returns| C;
    C -->|Responds with Data| B;
```

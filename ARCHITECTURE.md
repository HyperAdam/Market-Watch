# System architecture

Conceptual overview of the monitoring workflow.

```mermaid
flowchart TD
 A[Market data APIs] --> B[Data ingestion]
 B --> C[Market analysis]
 C --> D[Alert filtering]
 C --> E[Local AI analysis]
 E --> D
 D --> F[Telegram notifications]
 G[Linux VPS and systemd] -. hosts .-> B
```

## Design considerations
- Separate ingestion, analysis and notification responsibilities.
- Filter alerts to prioritise relevant market events.
- Monitor service health and data availability.
- Keep API credentials, bot tokens and private strategy configuration out of public documentation.

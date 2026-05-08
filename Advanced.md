## Advanced Features Overview

This page summarizes the advanced capability groups. Each has its own dedicated page with full details and guidance.

### 1. Proxy Assignment

Automatically assign a proxy from a configured list to each new temporary container. Supports HTTP, HTTPS, SOCKS4, and SOCKS5 with optional authentication. Proxies can be added manually, imported from a text or CSV file, and assigned randomly or sequentially.

- Full guide: [Proxy Assignment](Proxies)

### 2. History Deletion Containers

Isolated temporary containers that remove visited URLs from global history when the container is deleted. High privacy impact; use sparingly.

- Full guide: [History Deletion Containers](History-Deletion)

### 3. Cookie Injection

Configure specific cookies to be set for matching domain patterns in temporary containers (e.g., preference flags or lightweight auth tokens). Increases fingerprinting surface—avoid user/session unique values where possible.

- Full guide: [Cookie Injection](Cookie-Injection)

### 4. Script Injection

Run custom JavaScript at document start/end/idle for matching domains inside temporary containers. Powerful but risky: injected code can read/modify all page data.

- Full guide: [Script Injection](Script-Injection)

### Related

- [General Settings](General-Settings)
- [Global Isolation](Global-Isolation)
- [Per-Domain Rules](Per-Domain-Rules)

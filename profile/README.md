<div align="center">
  <img alt="SAGA: every hospital stands on its own; together, they share care" src="images/banner.png" />
</div>

<div align="center">
  <a href="https://github.com/Saga-comic-sans/saga-docs"><img alt="Documentation" src="images/docs.png" width="23%"></a>
  <a href="https://github.com/Saga-comic-sans/saga-core"><img alt="Core" src="images/core.png" width="23%"></a>
  <a href="https://github.com/Saga-comic-sans/saga-docs/tree/main/docs/Architecture"><img alt="Architecture" src="images/architecture.png" width="23%"></a>
  <a href="https://github.com/Saga-comic-sans/saga-docs/tree/main/docs/Brand"><img alt="Visual identity" src="images/brand.png" width="23%"></a>
</div>

<br/>

**SAGA** is local-first hospital management for a network of Algerian hospitals. Every hospital runs its own complete system: admission, emergency, wards, surgery, maternity, laboratory, pharmacy and radiology. It keeps working when the internet, a department or a neighbouring hospital goes down. Hospitals exchange transfers, referrals, results and reports directly with each other, agree on the shared patient file without a central server, and keep a tamper-evident record of every access.

- [saga-core](https://github.com/Saga-comic-sans/saga-core) - The distributed hospital system: hospital node, sync and consensus.
- [saga-docs](https://github.com/Saga-comic-sans/saga-docs) - Research on Algerian hospitals, product requirements, data model, architecture, decisions and visual identity.

### How it works

| | |
|---|---|
| **Stand alone** | Each hospital runs its own instance on its own server and local network. No cloud, no central identity provider. |
| **Install what you need** | Departments are modules. A new service or form is configuration, not code. |
| **Ask, and get an answer** | Every transfer, referral, lab sample or report is a request with an answer, and a reason when refused. |
| **Share safely** | Only records with a legal basis go to hospitals caring for the same patient. Peers agree on the current version; nothing is overwritten. |
| **Survive** | Offline, requests queue and sync once on reconnection. If one hospital goes down, the others still hold what they are authorised to read. |

### Resources

- [Documentation](https://github.com/Saga-comic-sans/saga-docs/blob/main/docs/README.md) - Start here
- [Product requirements](https://github.com/Saga-comic-sans/saga-docs/blob/main/PRD.md) - What SAGA does and why
- [Status and limits](https://github.com/Saga-comic-sans/saga-docs/blob/main/docs/Overview/03-status-and-limits.md) - What is done and what is still open

<sub>Built for DevFest Algiers 2026, Challenge 01: Resilient Hospital Infrastructure for Algeria. Repositories are private and open to organisation members.</sub>

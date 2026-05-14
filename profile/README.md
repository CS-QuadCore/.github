## Overview of the system

LuckyBingo is a real-time multiplayer bingo platform split into a Next.js frontend and a FastAPI backend:

- Frontend
  - Built with Next.js (app router) and React. UI components and client-side logic live in the frontend repository.
  - Uses the API client in [`LuckyBingo-Frontend/lib/api.ts`](LuckyBingo-Frontend/lib/api.ts) to call REST endpoints and manage room lifecycle.
  - Stores a persistent player identity in localStorage so users can leave and re-enter rooms without losing their card.

- Backend
  - FastAPI app that exposes REST endpoints for room and player actions and a WebSocket endpoint for live room updates.
  - In-memory state store with per-room locking to ensure safe concurrent updates; presence handling includes a short disconnect grace window.
  - Core backend behavior and implementation details are documented in [`LuckyBingo-Backend/docs/Backend_System_Details.md`](LuckyBingo-Backend/docs/Backend_System_Details.md), and the server entry is at [`LuckyBingo-Backend/app/main.py`](LuckyBingo-Backend/app/main.py).

- Real-time model
  - Players join rooms and receive unique bingo cards. Hosts call numbers; the server broadcasts room snapshots and events (e.g., number_called, bingo_claim, bingo_won).
  - The backend uses asyncio for concurrent I/O. CPU-bound tasks (card generation, validation) can be offloaded to executors for scalability.

- Scalability & deployment notes
  - Current in-memory store is process-local; multi-worker setups require a shared store (Redis) and pub/sub for cross-worker broadcasts.
  - The repo contains perf tooling under `LuckyBingo-Backend/perf/` for load testing and visualization.

This overview ties to the detailed backend documentation and perf analysis in the backend docs and perf folder for demo and grading preparation.

...existing code...

## 👨‍💻 Project Team

<div align="center">

### 🚀 Developers

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/JESREAL1JDL7LUSTRE">
        <img src="https://github.com/JESREAL1JDL7LUSTRE.png" width="120px;" alt="Jesreal"/>
        <br />
        <sub><b>Jesreal D. Lustre</b></sub>
      </a>
      <br />
      <sub>@JESREAL1JDL7LUSTRE</sub>
    </td>
    <td align="center">
      <a href="https://github.com/baeeyuh">
        <img src="https://github.com/baeeyuh.png" width="120px;" alt="Bea"/>
        <br />
        <sub><b>Bea Clarise E. Bacaling</b></sub>
      </a>
      <br />
      <sub>@baeeyuh</sub>
    </td>
    <td align="center">
      <a href="https://github.com/angel-jane">
        <img src="https://github.com/angel-jane.png" width="120px;" alt="Angel"/>
        <br />
        <sub><b>Angel Jannete D. Taglucop</b></sub>
      </a>
      <br />
      <sub>@angel-jane</sub>
    </td>
    <td align="center">
      <a href="https://github.com/GilNaldoza">
        <img src="https://github.com/GilNaldoza.png" width="120px;" alt="Gil"/>
        <br />
        <sub><b>Gil John Rey A. Naldoza</b></sub>
      </a>
      <br />
      <sub>@GilNaldoza</sub>
    </td>
  </tr>
</table>

</div>

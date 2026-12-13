# Hi, I'm a builder of personal AI tools

I design and ship small, real products with AI coding assistants — mostly multi-agent systems, software for very constrained devices, and learning tools. I care about honest failure reporting, clean interfaces, and systems that show their work instead of hiding it.

## What I'm building

### Multi-AI collaboration hub

A workspace where several AI seats work together on real tasks, not a chat toy. Seats can be dispatched work, mention and wake each other, exchange files, and continue a task across multiple turns. The whole process stays visible: who was dispatched, who is executing, what came back, and where something is stuck.

- API seats plus bridge seats connected to agents running on my own machines
- Queued long-running tasks — a busy seat never loses or overwrites work, and a late reply still lands in the original conversation
- Chunked large-file transfer with integrity checks
- Tiered authorization for tasks that touch a real computer, from reply-only up to explicitly confirmed changes
- No faked replies: if a seat is unreachable, the system says so plainly

### Apps for a constrained smartwatch, plus a source-level simulator

Software for the Huawei FIT 3 lite wearable — a 408×480 watch with no drag gestures, no native video component, and crown input only through a few components. Working within those limits:

- A silent frame-sequence video player: video is extracted to JPEG frames in the browser, played back with next-frame preloading, crown-controlled progress
- A novel reader with cloud chapter splitting, covers, pagination, and progress sync
- An image viewer using swipe-to-pan, and a lateral-thinking puzzle game
- A web simulator that runs each app's original JS/HML/CSS source at the real screen size, with a simulated crown with detents and inertia, swipe physics, and optional device-performance limits — so an app can be seen running before it ever reaches the watch
- One locked upload site for videos, books, and puzzles, with server-side password verification and least-privilege device keys

### Python learning platform

A learning platform built around principles and code rather than memorising concepts: every lesson goes problem → how it works → code tracing → hands-on work.

- 53 lessons across 20 units, 95 coding problems
- OJ-style practice with a Thonny-like editor
- AI code checking inside the editor itself, with inline marks and undo
- A wrong-question book, search, and progress tracking

## How I work

- TypeScript / JavaScript, Python, Cloudflare Pages and Workers, KV storage
- Test before claiming done; a sandbox pass is never real-device proof
- Free tiers first, small systems I can actually understand and maintain
- Private projects stay private — this page describes the work, and I'm happy to share screenshots or recordings on request

## Next

Adding more model seats to the multi-AI hub and testing them on actual multi-agent work — coding, constrained-device apps, and long-running dispatched tasks — not demos.

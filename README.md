![Prayag Pathak — Backend, Linux and open source](./terminal.svg)

I'm a computer science student who builds backend services and contributes to [Lunatik](https://github.com/luainkernel/lunatik). I like figuring out how systems recover when something goes wrong, from a Linux network setup that stops halfway to a simulated satellite drifting off course.

**Open to software engineering internships** · [Connect on LinkedIn](https://www.linkedin.com/in/prayagxplorer/)

## `~/projects`

| Project | What it does | Explore |
| :--- | :--- | :--- |
| **[Space Odyssey](https://github.com/prayagxplorer/spaceOdyssey)** | Tracks 50 simulated satellites. When debris gets too close, the autopilot plans an evasive burn and a return to its assigned slot. | [Live dashboard](https://space-odyssey-ashen.vercel.app/) · [Scheduler](https://github.com/prayagxplorer/spaceOdyssey/blob/main/backend/services/scheduler.py) |
| **[GitAdvent](https://github.com/Ashutosh-2109/GitAdvent)** | Turns GitHub issues into daily challenges. I built the API for claiming issues and the webhook that awards stars for pull requests. | [User guide](https://gitadvent-guide.vercel.app/) · [API code](https://github.com/Ashutosh-2109/GitAdvent/tree/main/apps/api) |
| **[VIT.alumni](https://github.com/prayagxplorer/VIT.alumni)** | Students ask questions anonymously, moderators review them, and alumni reply under their own names. | [Data model](https://github.com/prayagxplorer/VIT.alumni/blob/main/prisma/schema.prisma) |
| **[FloodGate AI](https://github.com/prayagxplorer/FloodGateAI)** | Maps flooded areas in satellite images. A U-Net model runs directly in the browser using ONNX Runtime Web. | [Try it](https://prayagxplorer.github.io/FloodGateAI/) · [Model training](https://github.com/prayagxplorer/Flood_Segmentation) |
| **[DSA Pipeline](https://github.com/prayagxplorer/DSA_PIPELINE)** | Runs candidate solutions against sampled test cases in Piston, then ranks them by tests passed and runtime. | [Sandbox runner](https://github.com/prayagxplorer/DSA_PIPELINE/blob/main/sandbox/run_sandbox.py) |

## `~/open-source/lunatik`

[Lunatik](https://github.com/luainkernel/lunatik) lets developers script the Linux kernel in Lua. I tested both of these merged changes on Ubuntu 24.04 with Linux 6.8.

- **[Recover from partial setup · #2816](https://github.com/luainkernel/lunatik/pull/2816)** — Fixed the `tcpreject` cleanup script so a missing network resource no longer prevents it from restoring IP forwarding settings.
- **[Use the kernel's UDP constant · #2792](https://github.com/luainkernel/lunatik/pull/2792)** — Replaced a hardcoded protocol number in two DNS examples with the named constant from `linux.socket`.

## `~/toolbox`

**Backend** · Python, FastAPI, TypeScript, Hono, PostgreSQL, Prisma  
**Systems** · Linux, Bash, Lua, C++  
**Web and ML** · Next.js, React, PyTorch, ONNX Runtime Web

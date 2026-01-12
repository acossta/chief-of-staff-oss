<p align="center">
  <img src="assets/logo.svg" width="120" height="120" alt="Chief of Staff Logo">
</p>

<h1 align="center">Chief of Staff</h1>

<p align="center">
  <strong>AI-powered executive coaching skills for Claude Code</strong>
</p>

<p align="center">
  <a href="https://github.com/acossta/chief-of-staff-oss/stargazers"><img src="https://img.shields.io/github/stars/acossta/chief-of-staff-oss?style=flat-square&color=D97757" alt="GitHub Stars"></a>
  <a href="https://github.com/acossta/chief-of-staff-oss/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License"></a>
  <a href="https://claude.ai/code"><img src="https://img.shields.io/badge/Claude_Code-compatible-D97757?style=flat-square" alt="Claude Code Compatible"></a>
</p>

---

## Skills

### Founder Coach

Executive coaching for startup founders based on methodologies from world-class coaches:

| Coach | Specialty |
|-------|-----------|
| **Bill Campbell** | Team building, operational decisions, giving feedback |
| **Jerry Colonna** | Self-doubt, burnout, emotional challenges |
| **Marshall Goldsmith** | Leadership development, behavioral change |
| **Ben Horowitz** | Hard things, wartime CEO decisions |
| **Fred Kofman** | Conscious business, authentic communication |
| **Matt Mochary** | CEO coaching, meeting efficiency |

```
/founder-coach
```

The coach asks powerful questions rather than giving advice, helping you find your own wisdom through guided reflection.

---

### Negotiation

Expert negotiation coaching combining Harvard, Kellogg, Wharton, HBS, and FBI methodologies.

| Source | Methodology |
|--------|-------------|
| **Harvard** | Principled negotiation, BATNA, interests vs positions |
| **Kellogg (Medvec)** | MESOs, first-offer strategy, ambitious goals |
| **Wharton** | Emotional intelligence, relationship management |
| **FBI (Voss)** | Tactical empathy, labeling, calibrated questions |
| **Camp** | "No" oriented negotiation, emotional control |

```
/negotiation
```

Use for salary negotiations, contract deals, conflict resolution, or any difficult conversation.

---

## Quick Start

### 1. Clone and install skills

```bash
git clone https://github.com/acossta/chief-of-staff-oss.git
cd chief-of-staff-oss
cp -r .claude/skills ~/.claude/
```

### 2. Use in Claude Code

```
/founder-coach
```

or

```
/negotiation
```

---

## Project Structure

```
chief-of-staff/
├── .claude/
│   └── skills/
│       ├── founder-coach/     # Executive coaching
│       └── negotiation/       # Negotiation coaching
├── assets/
│   └── logo.svg
└── README.md
```

---

## License

MIT

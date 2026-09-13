<p align="center">
  <a href="https://auditai.sh"><img src="./.github/assets/banner.png" alt="Audit AI. Your AI writes code. We prove it's safe to merge. Security audits for AI-built Next.js + Supabase apps." width="100%"></a>
</p>

### Audit AI

**Your AI writes code. Audit AI proves it's safe to merge.**

A verified security engineer for AI-generated Next.js + Supabase apps: find the bug that lets one
customer read another customer's data, reproduce it in a sandbox, propose the minimal fix, then run
the same attack again to prove the fix holds.

- Scan a public repository, free and without an account: [auditai.sh](https://auditai.sh) · [sample report](https://auditai.sh/r/demo)
- Open-source scanner and eval corpus: [auditai-scanner](https://github.com/audit0/auditai-scanner) · `npx auditai-scan .`
- A check on every pull request: [GitHub App](https://github.com/apps/auditai-sh)
- A deliberately vulnerable app to try the whole loop on: [auditai-playground](https://github.com/audit0/auditai-playground)
- Precision measured by hand on repositories the engine had never seen: [auditai.sh/stats](https://auditai.sh/stats)
- Building in public: [@Audit_AI](https://x.com/Audit_AI) · [Bluesky](https://bsky.app/profile/auditai.bsky.social) · [YouTube](https://youtube.com/@AuditAI_sh)

#### One missing line of SQL, 39 seconds

In our demo app one table has no row level security, so anyone holding the public key reads every
private note. A scan finds it, one migration closes it. The voice is synthetic; the demo is real.
Also on [X](https://x.com/Audit_AI/status/2099023882607063536).

https://github.com/user-attachments/assets/8b19a999-c484-4756-a5cb-cea44eb10319

#### From a scan to a verified fix, 54 seconds

[Watch on YouTube](https://youtube.com/shorts/_0e0qbXlorI) or in the [scanner README](https://github.com/audit0/auditai-scanner#try-the-whole-loop).

Solo founder plus AI coding agents, which is exactly the customer. Progress, numbers and failures
are published as they happen, the unflattering ones included.

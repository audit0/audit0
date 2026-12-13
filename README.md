<p align="center">
  <a href="https://auditai.sh"><img src="./.github/assets/banner.png" alt="Audit AI — Next.js & Supabase security audits and penetration testing." width="100%"></a>
</p>

### Audit AI

**Next.js & Supabase security audits, open-source RLS analysis, and independent penetration testing.**

We verify tenant isolation, Row Level Security policies, `SECURITY DEFINER` functions, and server-side authorization in Next.js + Supabase applications — from a 60-second read-only database check to fixed-scope penetration tests for SOC 2 and enterprise security reviews.

- **Free live database check** (read-only SQL catalog snapshot, nothing stored): [auditai.sh/check](https://auditai.sh/check)
- **Independent penetration testing** (SOC 2 & enterprise reviews, from $4,500, 10 business days, re-test included): [auditai.sh/enterprise](https://auditai.sh/enterprise) · [sample report](https://auditai.sh/enterprise/sample-report) · [trust & NDA terms](https://auditai.sh/trust)
- **Open-source scanner & eval corpus** (Apache-2.0): [auditai-scanner](https://github.com/audit0/auditai-scanner) · `npx auditai-scan .`
- **MCP server for Claude Code & Cursor** (7 local tools, no API key): [auditai-mcp](https://github.com/audit0/auditai-mcp) · `npx -y auditai-mcp`
- **Intentionally vulnerable demo app**: [auditai-playground](https://github.com/audit0/auditai-playground) · [example scan report](https://auditai.sh/r/demo)
- **Measured blind precision on unseen repositories**: [auditai.sh/stats](https://auditai.sh/stats)

#### One missing line of SQL, 39 seconds

In our demo app one table has no row level security, so anyone holding the public anon key reads every private note. A scan finds it, and one migration closes it.

https://github.com/user-attachments/assets/8b19a999-c484-4756-a5cb-cea44eb10319

#### From a scan to a verified fix, 54 seconds

[Watch on YouTube](https://youtube.com/shorts/_0e0qbXlorI) or see the walkthrough in the [scanner README](https://github.com/audit0/auditai-scanner#try-the-whole-loop).

---

Website: [auditai.sh](https://auditai.sh) · Docs: [auditai.sh/docs](https://auditai.sh/docs) · Contact: [hello@auditai.sh](mailto:hello@auditai.sh) · Security: [security@auditai.sh](mailto:security@auditai.sh)  
Follow: [X @Audit_AI](https://x.com/Audit_AI) · [Dev.to](https://dev.to/auditai) · [Bluesky](https://bsky.app/profile/auditai.bsky.social) · [YouTube](https://youtube.com/@AuditAI_sh)

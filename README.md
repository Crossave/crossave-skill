# EU import duty & VAT — an agent skill

`SKILL.md` teaches an AI assistant the customs rules that decide what a
cross-border purchase actually costs on delivery, and points it at a public
MCP server that computes the figures instead of guessing them.

- **Remote MCP server:** `https://crossave.com/mcp` (Streamable HTTP, no key,
  no account)
- **Human calculator:** https://crossave.com/calcolatore-dazi
- **Rules with their sources:** https://crossave.com/come-calcoliamo

Why it exists: since 1 July 2026 the EU has no EUR 150 duty-free threshold, so
nearly every parcel from outside the EU pays duty. Assistants asked about it
tend to answer with the old rule, or to invent a rate. The tool reads the
figures from published tariff sources and refuses to answer where it cannot.

Maintained by [Crossave](https://crossave.com), which compares the same
product across marketplaces with duty and VAT already inside the total.

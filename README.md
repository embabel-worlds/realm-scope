# realm-scope

> **Experimental.** One skill and nothing else.

How to build a realm around a scope: a Kubernetes namespace, a cloud account or a tag within it, a
repository or a forge organisation, a database, a SaaS tenant, a directory of code. The skill
interrogates the scope with whatever realms the appliance's catalogue can bring to bear, interviews
the owner, composes the realms the answers justify, writes the realm that gives the scope business
meaning, installs it with reads admitted and writes held back, and tests it against the sources
directly.

Each kind of scope has an **annex**, shipped by the realm that can see into it (the kubernetes
realm's `application-realm` for a namespace, the appliance's learn flow for a database, the
`project-realm` skill for a repository). The annex says how to look; this skill says what to do
with what you saw, and it is the same whatever the scope is.

Install it, then `activate_skill("scope-realm")`. It was written from building
[`realm-retail-store`](https://github.com/embabel-worlds/realm-retail-store) twice: once by hand,
once by a clean agent that had only the MCP door and a person to ask.

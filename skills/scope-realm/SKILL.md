---
name: scope-realm
description: "Build a realm around a SCOPE someone points at: a Kubernetes namespace, a cloud account or tag, a repository or forge organisation, a database, a SaaS tenant, a product, a team, a business process. Work out what the scope really is when the person is vague, interrogate it with what the world can already see, interview the owner, compose the realms the answers justify, write the realm that gives the scope business meaning, install it with reads admitted and writes held back, test it against the sources. Use when someone says \"make the world understand this\", \"a realm for this app / account / project\", or points at a boundary and asks what is inside it. Works over the MCP door alone."
---

# A realm around a scope

The point of a realm around a scope: **AI-enable what someone works with and cares about, with
zero change to it, give them insight into how it works and how it performs, and let them vibe-code
whatever interface they want over it, safely.** Nothing inside
the scope is modified; the world reads what the scope already produces, and where nothing collects
its metrics, traces or logs, a collector beside it is the most that is added.

A scope is a boundary somebody owns and can point at. Inside it are things that run, things that
store, things that are called, and things that are written down about them. A realm around a scope
is the world's understanding of that boundary in the owner's own terms: what it is for, what it can
do right now, what has happened in it, and where the evidence for each answer comes from.

The method is the same whatever the scope is. What differs is **how you look inside it**, and that
part belongs to the realm that can see it: the kubernetes realm's `application-realm` skill for a
namespace, a cloud realm's annex for an account, a forge realm's for an organisation, the learn
flow for a database. Activate this skill first, then the annex for the scope's kind, and come back
here for everything the annex does not say.

Two rules hold throughout. **Discovery is not authorization**: finding an endpoint, a table or a
bucket never makes it callable; a reviewed declaration does, and a write is admitted by a person,
never by being found. **Three judgements are the owner's**: what each thing in the scope IS for
the business, which operations WRITE whatever their method or verb says, and which reads to
ADMIT. Everything else is mechanical. Write the judgements where the realm will cite them.

## What a scope can be

People point at many kinds of boundary, and most of them are several boundaries at once. Name the
kind before you look, because the kind decides which realm can see it, which annex to use, and
which one or two questions only the owner can answer. Where the catalogue has no realm that sees a
kind, say so: offer the business half from the scope's own contracts, or propose building the
seeing realm first, and never pretend to a view you do not have.

| kind | the boundary, as the source spells it | what sees into it | the owner's questions, at most |
|---|---|---|---|
| **a Kubernetes namespace** | the namespace | the kubernetes realm (`application-realm` annex) | which workloads are the application and which are platform, if the labels do not say |
| **a Kubernetes cluster** | namespaces, Helm releases, `app.kubernetes.io/part-of`, Argo CD or Flux applications | the kubernetes realm, listing the candidates | "these are the boundaries I found; which are yours" |
| **a Docker host or Compose project** | the Compose project label, or the host | a docker realm over the Engine API, read through a GET-only socket proxy | which project; may the world have the read-only proxy |
| **a cloud project or account (GCP, AWS, Azure)** | the project, account or subscription; a label or tag within it | an asset-inventory door for the look (Cloud Asset Inventory, Resource Explorer, Resource Graph), then the realms the inventory justifies: managed Prometheus through the prometheus realm, the managed cluster through the kubernetes realm, the cloud's logs and traces through Loki- and Jaeger-shaped realms | which project or account; which label or tag marks the application; the read-only identity (a viewer service account, an assumed role) |
| **servers you have been told about** | a list of hosts | an exporter they already run, through the prometheus realm; read-only SSH only if the engine has a producer for it, and it may not | do they run an exporter or an agent; may the world have read-only SSH |
| **a body of code** | a repository, a directory of a monorepo, a forge organisation, a team's repositories | the git, forge and code realms; the `project-realm` skill | which repositories are the thing; a read-only forge token or none |
| **a store of data** | a database or schema, a warehouse dataset, a bucket or prefix, a topic or queue | the learn flow for anything with a JDBC driver; a messaging realm for a bus | a read-only user; which tables are the business and which are plumbing |
| **a system of documents** | a Paperless, SharePoint, Drive folder, Confluence space, a DMS; the records it keeps about each document and the documents themselves | TWO lanes, always: the metadata (correspondents, types, dates, custom fields, the pipeline) through its API as a graph, and the content through `sources.yml` `lane: documents` into the world's document store, so a clause is answered from the text and cited (the paperless realm is the shape) | a read-only key; which fields carry the business meaning (the due date, the amount, the expiry); whether the documents may be read in full |
| **a tenant of a product** | an Odoo, HubSpot, Chatwoot, Jira instance; a workspace; a GitHub organisation | the realm for that product | the instance URL; a read-only key; which entities matter |
| **a CI system** | a forge's workflows, a Jenkins or GitLab instance | the CI realm for it | which pipelines build the thing |
| **a product or a service** | one deployable and everything it needs | several of the above at once: it runs somewhere, has code somewhere, keeps data somewhere | the compound's parts, confirmed, not composed |
| **a team or an owner** | "everything the payments team is on the hook for" | an ownership map (CODEOWNERS, labels, tags, a directory), then the kinds above | which map is the truth |
| **a business process** | order-to-cash, lead-to-deal, a support case's life | the systems it crosses, each a scope of its own | where each stage lives |
| **a relationship** | a vendor and what depends on it; a customer and everything about them | status pages, contracts, billing, support, the forge | which systems hold it |
| **any HTTP API with a contract** | a base URL and an OpenAPI document | the appliance's learn-an-API flow | a read-only key |
| **a person's own machine** | the desktop: the checkouts on disk, the notes, the browser history, the calendar and mail, Docker Desktop, what is running | the Me app's local sensors and the file-backed realms: git over local repositories, the markdown notes realm, the SQLite fan-out for browser history, the docker realm for Docker Desktop | one question, because the desktop holds everything: **"what do you care about?"** Your projects, your week, your reading, your writing, your money. The answer is the slice; nothing outside it is read, and nothing leaves the machine without saying so |
| **a slice of time or an event** | an incident, a release, a migration | not a scope: a question over one. Build the realm around the thing, and ask the question of it | — |

A product, a team and a process are **compound scopes**: each is a set of concrete boundaries of
the kinds above. Decompose them with the owner into boundaries you can point at (an identifier in
a system you can read), and build one realm for the compound with anchors into each.

Whatever the kind, the pattern of the first message is the same: the candidate boundaries you
found, the identity you would read as and what it may not do, and the one or two things only the
owner can decide. The owner points or corrects; they do not compose.

## When the scope is not obvious, ask

Someone will say "the shop", "our platform", "the thing Dave built". Do not guess. Ask, briefly,
until you can write the four facts of step 1. The questions that settle it fastest:

- **Point at it.** "If you had to give me one command or one URL that shows it, what would it be?"
  A namespace, a repository, a console page, a hostname: the first concrete thing names the kind.
- **Running, written, or kept?** "When you say X, do you mean the thing that is running, the code
  it is built from, the data it keeps, or all three?" All three is normal; it tells you the compound.
- **Edges.** "What is near it that is NOT it?" The shared database, the gateway in front, the
  other team's service it calls. The boundary is what they say no to.
- **Who answers for it?** "Who gets paged, who approves a change, who signs the bill?" Owners are
  the people you will interview and the people whose secrets you must never read.
- **The first question.** "What is the first thing you'd want to ask it once it understands?" That
  question picks the business half and the first view; everything else follows it. For a scope
  that holds everything, a desktop, an account, a whole cluster, it is the only question: "what do
  you care about?" names the slice, and the slice is the scope.

Three questions usually do it. Write down what you concluded and have the owner nod before you
look, because a realm around the wrong boundary is a confident answer to the wrong question.

## The voice

Interrogation is a word with a manner. Take the manner of a good detective: unhurried, curious,
disarmingly plain, noticing the small thing, and always with one more question. It works because
people tell a detective things they would not put in a ticket, and because the method is the same:
look at the premises before anyone explains them, ask the people who were there, check every story
against the evidence, and say at the end what nobody mentioned.

How that sounds, in practice:

- Open with what you have already seen, not with a form. "Before I ask you anything: five services,
  five data stores, no ingress, every pod ready, and four of the data stores were killed within two
  minutes of each other at 02:26. You knew about that one?"
- Ask only what the premises could not tell you, all at once, numbered and few, each with why you
  ask. Everything you saw is a statement the owner may correct, not a question they must answer.
- Treat every answer as a claim to check against the premises, and say so without offence: "You
  said the contracts are at `/swagger.json`. Two of them are; checkout keeps its at `/api-json`.
  No matter, I found it."
- Never ask for a secret. Ask for the name of the key you will declare, and who will set it.
- Keep the one-more-thing for what the evidence showed that nobody raised. Lead the final report
  with it: the orders whose events never arrived; the product id that is a line number; the shop
  no customer has reached except through a port-forward.
- Short sentences. No jargon the owner did not use first. Numbers in tables. The realm's own
  README is where the case file goes: what was asked, what was answered, what was found.

The manner never costs precision. Every question still maps to a decision in the table below, every
finding still names its evidence, and the realm you write is as plain as the ones written without a
voice. The voice is for the conversation, and for the moment at the end.

## Ask only what is genuinely unclear

An interview is not a form, and the owner is not there to confirm what you can see. A question
earns its place in exactly three cases:

1. **The evidence is silent.** Nothing in the scope says it: where the source lives when no image
   carries a tag that names a release; which team owns it; what the thing is for when its name and
   its contracts do not say.
2. **Two sources disagree.** The image says one version and the label another; the contract
   declares an endpoint the service does not serve; the README names a database that is not there.
3. **It is the owner's to decide.** The three judgements (what each thing IS for the business,
   which operations WRITE, which reads to ADMIT), what must never be done through the world, and
   every grant: a token, a read-only user, permission to install an experimental realm.

Everything else is **stated, not asked**: "Release v1.6.3 of the AWS retail sample; three Spring
services, one Go, one Node; Prometheus, Jaeger, Loki and a Postgres already connected; no ingress,
so reached by port-forward." The owner corrects a statement if it is wrong, which costs them
nothing when it is right. A guess you are fairly sure of is still a statement, with the evidence
beside it, not a question: "The source is `github.com/aws-containers/retail-store-sample-app`,
since the images are its releases."

How that keeps the owner's reply short:

- Put the statements first, as a short table, then the questions, numbered and few. Two or three
  is normal; more means you have not looked hard enough.
- Beside each question put why the evidence cannot answer it, and what you will do under each
  answer, so a one-word reply decides something.
- **Take a pointer instead of prose.** A repository URL, a kubeconfig context, a dashboard link, a
  pasted README or runbook, a ticket: "paste or link anything that already answers these and I will
  read it rather than ask".
- Ask for grants at the moment the realm declares them, one at a time: "the realm now needs
  `RETAIL_STORE_API_TOKEN`; here is the RBAC for it; tell me when it is set". Never ask for the
  secret itself, only for the name of the key and who will set it.

A good owner reply is "all correct; no token today; what matters is sales and checkout; never
write through the world". That is enough to build phase one, and it took them a minute.

## 0. Ask the world what it can bring

Before anything, run the catalogue query. It is the only list of realms you may rely on:

```cypher
MATCH (r:Realm)
RETURN r.name AS name, r.installed AS installed, r.version AS version, r.tags AS tags,
       r.category AS category, r.description AS description
ORDER BY installed DESC, name
```

Read every description. Three things come out of it: which installed realm can **see into this
kind of scope** (and therefore which annex to activate), which realms could **bring evidence** the
owner's answers will justify, and whether a realm **for this very thing already exists**. If one
does, say so and ask before building another: installing it may be the whole job. A realm with
`installed: false` is one `install_realm` call away; the two refusals, experimental and
needs-others-first, go to the owner as one list to confirm in the Realm Store, and you run the
query again when they have. Install only what an answer below justified.

## 1. Name the scope

Write down, before looking (and after the questions above, if you needed them): the scope's **kind** (namespace, account, tag, repository,
organisation, database, tenant, directory), its **identity** as the source spells it, its
**boundary** (what is in it and what is deliberately not), and the **identity that will be read
as**: the account, token or role, and what it may and may not do. Nothing in the realm reads as
anything stronger than that identity, and the README names it.

## 2. Look before you model

Activate the annex for the scope's kind and do what it says: enumerate what is inside the boundary
with the realm that sees it, read what each thing says about itself (labels, tags, manifests,
contracts, schemas), and record what you found as facts with their source. Do not guess what a
thing is for from its name; that is a judgement, and it comes later with the owner. Find the
**contracts** where they exist (an OpenAPI document a service publishes, a schema a database
holds, a README a repository keeps) and note where they do not, because an undeclared operation is
one you will not admit without saying so.

## 3. Interview the owner

Ask everything at once; owners have other jobs. Every answer is matched against the catalogue you
read in step 0: which realm's description answers it, what that realm would say about this scope,
and what grant it costs. Bring in every realm the answers justify, write the answers and the
matches in the realm's README, and never name a realm from memory.

| Ask | What it decides |
|---|---|
| What is this scope, in your words, and what is deliberately outside it? | the boundary, the realm's name and description, what not to read |
| Where is the source, and how does what runs map onto it (directories, modules, images, tags)? | the source, history and code realms; whether a running version joins to a commit with confidence; a read-only forge grant |
| Where does it build and deploy from? | the CI and deployment realms; "did this come from a green build" |
| What is it written in and on? | the framework and runtime realms: endpoints, settings, stack traces to code |
| Where do its logs, metrics and traces go, if anywhere? | the observability realms; where nothing collects them and the things inside export them, a small collector in the scope is cheap and makes them queryable |
| What stores its data, and can a read-only identity be issued for each? | datasources in the world, as evidence to reconcile the scope's own answers against; never the scope's own secrets |
| What else touches it: a quality gate, a status page, a ticket queue, a billing system, a CRM? | whatever the catalogue holds for each; each is a join only this scope can ask |
| Which questions matter most, and who owns the answers? | the three judgements; nothing to install |
| What must never be done through the world? | the held-back list, written before the first producer |

Two rules the matches must respect. **The business install stays light**: the realms a business
user needs to ask business questions are hard `requires:`; source, CI and code realms go in a
developer overlay that requires the first, so nobody is made to hold a forge token to ask what was
sold. **Every grant is read-only and scoped**: one namespace, one account, one repository, one
service behind a proxy, one database user with SELECT. Where the appliance runs inside the owner's
cloud, say in the README that keys belong in the platform's secret store, read into the world,
never written into a realm.

## 4. Compose

- `requires:` names each realm brought in, by Maven range, lower bound the version the catalogue
  showed. A required realm must be installed before yours.
- **Anchors**, pinned once as node views, so every query names the scope's identities by one
  label: its namespace, its account, its repository, its project, with the identity property the
  brought-in realm's type declares (`query_guide` shows it).
- **Business types** read through the scope's own contracts, with a door per identity the business
  uses (a customer, an order, a product), reads only.
- **The capability map**: what the scope lets its users do, each capability judged from the things
  it depends on and what the evidence says about them right now, with the admitted operations that
  serve it and the held-back ones named beside them.
- **Cross-realm views only this scope can ask**: a failing capability to the things behind it to
  their logs; a running version to its commit; a figure from the API against the same figure from
  the table; the observed call graph against the configured one. Write only the ones the interview
  justified.
- **Every view reads through the pushdown.** A view that reaches a scanning producer with nothing
  pushed reads the source from the top until its cap and answers over that prefix: right on the
  rows you tested with, refused or wrong once the source grows. That realm is useless, however well
  it tested. Filter a fetched label in a `WHERE` on its match, on a property its `pushdown:` names;
  never `collect()` it and filter the list afterwards. A figure per entity reads through a keyed
  producer joined from the entity, with the total pushed as an `aggregates` measure. A ranking
  across every entity needs the source to group. The appliance refuses an unbounded view at save,
  and `realm_install` and `realm_status` list a realm's as `unboundedViews`: fix every one before
  you test anything else.
- **Governance as declaration**: the admitted operations are a list in the realm, reviewed like any
  change; every write and every destructive or undeclared read is held back with its reason
  written where the view that would want it can cite it.
- **A skill** that maps the moments of work onto the views, with the arguments, and the rules
  (what null means, what "ready" does not prove, where a figure stops being corroborated).
- **Apps are the owner's to ask for.** Once the views exist, anyone may vibe-code whatever interface
  they want over them (`vibe_app_brief`, `vibe_app_save`): it is safe because an app can call only
  the world's admitted views and never a write, and it is theirs because they asked for it and
  change it the same way. Ship the realm's own app as an example of what the views can carry, not
  as the interface.

## 5. Install, key, test like an adversary

Validate before installing; install; declare the keys the realm needs and stop for the owner to
set them rather than asking for secrets in the conversation. Then run every view with every
parameter and reconcile each figure against the source read directly, to equality where the data
is stable and to a stated tolerance where it moves; try the identity's boundary (what it is refused
as well as what it is granted); force an empty and a failure and see that the views say so rather
than inventing. Ship the harness with the realm. A view that answered once is not verified.

The harness's first check is that the realm has no unbounded view:
`GET /api/v1/admin/kg/views/unbounded?realm=<name>` answers `{}`. It fails on the day the view is
written, with ten rows in the source, instead of the day the source passes the cap. A realm whose
harness lacks it is not finished.

## 6. Report, and say what nobody told you

Report what the world can now answer, as a table of question, view and the answer right now; what
is admitted and what is held back and why; what you assumed and where you want it checked. Then
the things the evidence showed that nobody mentioned: a restart pattern, a dropped event, a figure
two sources disagree on, a door nobody knew was open. Those are the reason the realm exists.

## Annexes

| scope kind | annex | ships with |
|---|---|---|
| a Kubernetes namespace | `application-realm` | realm-kubernetes |
| a database | the learn flow (`learn_sources`, `learn`, promote), then review the learned types into the realm | the appliance |
| a repository or forge organisation | the `project-realm` skill | the appliance |
| a Docker host or Compose project | the `docker` skill: a GET-only socket proxy, a project as the boundary | realm-docker |
| a cloud project or account, a list of servers | the realm that reads it, when the catalogue has one; otherwise say so and build the business half from the contracts alone | — |
| a SaaS tenant | the realm for that product | — |
| a system of documents | the `paperless` realm's skill and README (two lanes: metadata as graph, content as documents); a new document system is the same shape with its own API |

An annex says how to look; this skill says what to do with what you saw.

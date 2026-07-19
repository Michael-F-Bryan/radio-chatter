# Radio Chatter project-direction and implementation interview

**Status:** Paused
**Started:** 2026-07-19T18:55:24+0800 (AWST)
**Project-direction phase completed:** 2026-07-19T20:07:19+0800 (AWST)
**Implementation-direction phase started:** 2026-07-19T20:10:55+0800 (AWST)
**Implementation-direction phase paused:** 2026-07-20T00:34:32+0800 (AWST)
**Timezone:** Australia/Perth (AWST)

## Source basis

- `README.md`: describes Radio Chatter as a CSU service for monitoring DFES radio traffic and improving situational awareness during emergencies.
- `_working/repo-orientation/README.md`: Claude's pre-deletion source review. The deleted implementation ingested live streams, split speech into transmissions, transcribed them with Whisper, stored the resulting hierarchy, and exposed it through GraphQL and a Next.js UI. It also recorded substantial weaknesses in authentication, subscriptions, shared storage, and deployment readiness.
- `/Users/work/Documents/communications-support-unit/doctrine/Doctrine/Doctrine/3. Operations/3.6 Duty Officer/3.6.A Callout Response.md`: the first 30 minutes after a callout are time-critical; the duty officer must gather and document information, plan the response, source a suitably qualified crew, turn them out, notify stakeholders, and then support the active incident. These activities overlap in practice.
- Current repository state: branch `fresh-start`; only `README.md` is tracked. The orientation document remains under `_working/`.

The previous implementation is context, not approved direction for the replacement.

## Interview purpose and decision horizon

Phase 1 elicited Michael's judgement about the operational purpose, users, boundaries, and success criteria for a fresh implementation of Radio Chatter. Phase 2 now elicits high-level implementation direction: component boundaries, architecture, deployment shape, and stack choices sufficient to inform a later implementation artefact.

## Authorised output and phase boundary

Continue the interview and durable record into implementation decisions. Architecture and stack choices may be elicited and calibrated, but do not draft a specification, implementation plan, or code unless Michael later authorises that phase.

## Calibrated direction

Radio Chatter should begin with a shared communications-log milestone that supports both intended futures: duty-officer situational awareness and incident base-radio logging. A source-neutral, deployable listener accepts an ffmpeg-compatible audio URI, extracts clips of continuous conversation, buffers through outages, and uploads to a central backend; the listener performs no transcription or AI. Segmentation prioritises completeness with generous context, tolerating silence, false positives, and occasional merging of nearby exchanges rather than clipping or losing traffic. This should preserve sender/receiver exchanges separated by short pauses; diarisation is expected to help distinguish speakers and accidentally merged transmissions, but that remains to be validated. Each uploaded source clip remains immutable evidence. Processing may derive one or more logical transmissions, speaker turns, transcripts, or cleaned artefacts from it, and the design must leave room to reprocess the same source with different parameters without rewriting the evidence. Processing runs and their outputs are append-only: each records its workflow version, models, parameters, timestamps, status, and artefacts, while a separate designation identifies the current interpretation. Append-only tables are the default throughout the data model unless a concrete reason justifies deletion or overwriting. A human-reviewed correction remains the current operational interpretation; later machine runs are append-only candidates and cannot silently displace it without review. Multiple listener lifecycles may contribute to one durable logical-channel log, whether the channel is indefinite like 6IP or finite and incident-specific. The restricted website presents timestamp, inferred sender and recipient, transcript and confidence, and source-audio playback. Signed-in users may record attributable overrides without erasing machine output. Missing a transmission is the primary failure; imperfect inference is tolerable when uncertainty and audio fallback are clear, and approximately 30 seconds of latency is acceptable. The milestone is validated by a sustained 6IP shadow run demonstrating reliable capture, usable transcripts, and correct replay. Intelligence features follow only after that foundation is credible.

Retention currently leans indefinite because only conversation clips are stored and few indefinite channels are expected, but the final policy is deferred until measured storage growth or a governance requirement makes the decision timely. FOV Raspberry Pi/SDR capture, fine-tuning from overrides, exact confidence semantics, and higher-level duty-officer/base-radio workflows remain later decisions rather than blockers for the shared-log milestone.

For the deployed MVP, the backend is deliberately narrow rather than absent. A full-stack Next.js application provides the browser UI and small user-facing API routes, probably on Vercel, while the browser accesses hosted Supabase directly for application data and identity. A Go ingestion service on the DigitalOcean droplet receives listener recordings, persists content-addressed audio to Supabase Storage through its S3-compatible API, records metadata in Supabase Postgres, and starts a deterministic Temporal workflow. Local development uses the local Supabase Storage service. The ingestion service returns `200` only after audio, metadata, and workflow start have all succeeded; listener retries use the same occurrence identity and safely skip completed work. Temporal, its Postgres persistence, and the Go workflow/activity worker run on the same droplet. Temporal is assumed to remain available to accept starts, while worker outages and downstream rate limits are normal workflow concerns handled later by Temporal. Immutable `audio_objects` are keyed by SHA-256 and stored at digest-derived object paths; separate transmission occurrences carry channel, capture time, listener, and workflow identity. Byte-identical independent radio recordings are considered practically impossible except for silence, but the split keeps storage identity conceptually correct at little cost. Supabase Storage is an MVP choice rather than a permanent abstraction requirement; revisit it only if implementation evidence exposes a material limitation. Terraform and a more production-grade topology are deferred until the MVP has earned them.

## Cumulative registers

### Assumptions

| ID | Claim | Source | Confidence | Validation | Status |
|---|---|---|---|---|---|
| A1 | Emergency-services radio traffic remains the input domain. | Michael, Q1 | High | Confirmed by Michael | Confirmed |
| A2 | CSU duty officers and base radio operators are the intended user groups. | Michael, Q1 | High | Confirmed by Michael | Confirmed |
| A3 | Ingestion, speech isolation, transcription, GraphQL, and a web UI are historical implementation choices, not requirements. | Phase boundary and fresh-start context | High | Interview | Active |
| A4 | The two use cases overlap substantially in their underlying communication record and central table, but may still need different higher-level workflows. | Michael, Q2 | High | Confirmed for the shared foundation; later workflows remain open | Narrowed |
| A5 | The raw-data browser is the MVP rather than merely an internal diagnostic tool. | Michael, Q2 and Q10 | High | Confirmed by milestone validation choice | Confirmed |
| A6 | A deployable, source-neutral listener with an ffmpeg-compatible URI is the preferred capture boundary. | Michael, Q4 and Q8 | High | Confirmed through lifecycle and offline-boundary answers | Confirmed |
| A7 | ffmpeg can reliably isolate continuous-conversation clips without missing transmissions. | Michael, Q9; completeness priority from Q3 | Medium | Validate against representative live radio traffic | Open |
| A8 | Docker Compose with the backend, `temporalio/auto-setup`, and Postgres is sufficient for initial development and the 6IP demonstration. | Michael, Q14 ("probably") | Medium-high | Verify during implementation planning and first deployment | Open |
| A9 | Available local compute can transcribe the sustained 6IP workload within the acceptable latency budget. | Michael, Q15; ~30-second tolerance from Q3 | Medium | Benchmark Whisper and Scribe on the intended worker host | Open |
| A10 | Supabase is the application database, identity, and browser-facing data platform. | Michael, Q18–Q20 | High | Confirmed by accepting direct frontend coupling and replacement cost | Confirmed |
| A11 | Next.js API routes deployed to Vercel can use a Temporal TypeScript client to start workflows. | Temporal official Next.js tutorial, checked 2026-07-19 | High | Supported, subject to secure network access to the self-hosted cluster | Confirmed |
| A12 | The self-hosted Temporal server will remain available enough for ingestion to synchronously start workflows. | Michael, Q23 | High | Listener retries preserve correctness during an exceptional outage; monitor availability during the 6IP run | Open |
| A13 | Two independent non-silent recordings will not be byte-identical after capture, segmentation, and encoding. | Michael, Q24 | High | SHA-256 collisions or identical independent recordings are not an operational MVP concern | Open |
| A14 | Diarisation can help distinguish sender and receiver segments and separate accidentally merged nearby transmissions. | Michael, Q26 | Medium | Evaluate diarisation against representative 6IP clips, especially short gaps and rapid exchanges | Open |

### Constraints

| ID | Boundary | Source | Consequence | Status |
|---|---|---|---|---|
| C1 | This phase is interview-only. | Michael's request and interview contract | No specification, recommendation, plan, or implementation yet. | Active |
| C2 | The project is being reconsidered from scratch. | Michael | Do not preserve old architecture or features without fresh justification. | Active |
| C3 | The system must not silently present uncertain transcription or station attribution as certain. | Michael, Q3 | Confidence must be visible enough for an experienced operator to decide when to replay the audio. | Active |
| C4 | Communication history is keyed to the logical radio channel, not the lifetime or location of a listener process. | Michael, Q5 | Listener restarts and replacements must not create separate logs for the same channel. | Active |
| C5 | Human corrections are stored as overrides rather than overwriting the original machine output. | Michael, Q6 | The system must preserve provenance and retain machine-versus-human labels for future training use. | Active |
| C6 | Website access is restricted to authorised users with individual sign-in. | Michael, Q7 | Anonymous access and anonymous correction are out of scope. | Active |
| C7 | Every override records the responsible user and timestamp. | Michael, Q7 | Correction history is individually attributable. | Active |
| C8 | Listener nodes must buffer captured material during upstream connectivity loss and upload it when the connection returns. | Michael, Q8 | Temporary network loss must not create gaps in the channel log. | Active |
| C9 | Listener nodes do not perform AI or transcription. | Michael, Q8 | Edge responsibilities are limited to capture, buffering/upload, and basic troubleshooting state. | Active |
| C10 | The listener's responsibility ends once the backend has persisted the clip record and original audio and Temporal has durably accepted its workflow. | Michael, Q12, amended by Q23 | Processing failures after workflow acceptance cannot be surfaced as a request for the listener to resubmit; failures before acceptance remain retryable. | Active |
| C11 | Backend processing must survive restarts and retry automatically after transient failures. | Michael, Q12 | Processing state must be durable and self-healing, with an explicit terminal failure state where retries cannot succeed. | Active |
| C12 | The MVP uses Temporal itself for clip-processing workflows. | Michael, Q14 | Workflow durability, retries, and version evolution are delegated to Temporal rather than reimplemented in application code. | Active |
| C13 | MVP speech-to-text runs locally on CSU-controlled worker compute rather than a paid managed API. | Michael, Q15 | Model runtime, worker packaging, and capacity must fit available hardware and near-zero operating budget. | Active |
| C14 | Temporal, its Postgres persistence, and the inference worker run on one host under Docker Compose. | Michael, Q16 and Q21 revision | Development runs locally; the deployed MVP runs these long-lived services on one DigitalOcean droplet. | Active |
| C15 | Long-lived server processes are Go; Next.js server-side API routes may use TypeScript. | Michael, Q17 and Q21 revision | Listeners and Temporal workflows/activities remain Go; there is no Python application service. | Active |
| C16 | The browser reads and writes application data directly through Supabase. | Michael, Q20 | RLS and database functions enforce authorisation and invariants; Go remains responsible for listener ingestion and Temporal interactions. | Active |
| C17 | The deployed application has no broad Go application API, but retains a narrow Go ingestion service. | Michael, Q21–Q22 revisions | Next.js supplies the UI and user-facing mini-backend; Go ingestion receives recordings, persists them, and starts workflows. | Active |
| C18 | Supabase runs locally for development and as a hosted platform for the deployed MVP. | Michael, Q21 | Schema, migrations, policies, and generated types remain repository-managed. | Active |
| C19 | Workflow starts are issued by the Go ingestion service on the Temporal droplet. | Michael, Q22 | Temporal remains private; no Vercel-to-Temporal connection or polling workflow bridge is required. | Active |
| C20 | Ingestion returns `200` only after audio, metadata, and the deterministic Temporal workflow start have all succeeded. | Michael, Q23 | A listener retains and idempotently retries any clip that does not receive `200`. | Active |
| C21 | Audio persistence is content-addressed by SHA-256. | Michael, Q23–Q24 | The digest keys the immutable audio record and digest-derived S3 path; separate occurrence rows carry operational identity. | Active |
| C22 | Immutable audio objects and transmission occurrences are separate records. | Michael, Q24 | `audio_objects` is keyed by SHA-256; occurrences retain channel, capture time, listener, and workflow identity while sharing stored bytes. | Active |
| C23 | Audio uses Supabase Storage for local development and the hosted MVP. | Michael, Q25 | The Go ingestion service uses the S3-compatible API; no separate MinIO, Spaces, or AWS S3 deployment is required for the MVP. | Active |
| C24 | Listener segmentation prioritises completeness over storage and processing efficiency. | Michael, Q26 | Use generous context and tolerate silence, false positives, and occasional merged exchanges rather than clipping or missing radio traffic. | Active |
| C25 | Uploaded source clips are immutable evidence; logical transmissions, speaker turns, transcripts, and cleaned media are derived artefacts. | Michael, Q27 | Processing and later reprocessing may reinterpret or regenerate derived outputs without modifying the captured source. | Active |
| C26 | Data tables are append-only by default; deletion or overwriting requires a concrete justification. | Michael, Q28 | Processing runs and outputs accumulate with full provenance, while separate references or projections identify the current interpretation. | Active |
| C27 | A reviewed human correction remains the current operational interpretation across later machine runs until another explicit review decision supersedes it. | Michael, Q29 | New machine output is retained as a candidate and cannot silently replace reviewed transcript, attribution, or boundaries. | Active |

### Unknowns

| ID | Unknown | Why it matters | Resolution | Status |
|---|---|---|---|---|
| U1 | Which of the two operational outcomes should orient the first usable milestone. | Determines the first validation context. | Michael amended Q2: the shared communications log is the milestone. | Resolved |
| U2 | Exact workflows, intervention points, and acceptable failure for each user group. | Determines latency, interface, reliability, and human-in-the-loop behaviour. | Later interview questions, after the orientation target is chosen. | Narrowed |
| U3 | Required quality and safe fallback behaviour for transcription and station inference. | The MVP exposes both inferred fields and source audio; poor output could mislead an operator. | Confidence must be marked; operators replay uncertain clips. Exact confidence semantics remain open. | Narrowed |
| U4 | Whether both use cases should be one product mode, separate modes on a shared core, or separate systems. | The shared table narrows the foundation, but higher-level workflows may still diverge. | Defer until operating workflows are clearer. | Narrowed |
| U5 | The relative harm of missed, incorrect, and late data. | Determines MVP acceptance priorities and how uncertainty must be presented. | Missed transmissions are worst; uncertain interpretation is tolerable with confidence and audio; ~30 seconds' delay is acceptable. | Resolved |
| U6 | Which live or recorded input paths the shared milestone must prove. | Determines whether “shared” means shared data/UI capability or end-to-end operation in both contexts. | First proof is the accessible online 6IP stream through the source-neutral listener; FOV hardware remains deferred. | Resolved |
| U7 | What gives a channel its identity across listener restarts, source changes, incidents, and inactive periods. | Determines continuity of history and what the operator selects in the UI. | A channel is an enduring logical radio channel; it may be indefinite or incident-specific and closed. | Resolved |
| U8 | Whether Raspberry Pi and SDR capture must be demonstrated in the MVP. | Hardware integration could enlarge the first milestone without changing the shared listener boundary. | Later scope cut after channel lifecycle is clear. | Open |
| U9 | Whether operators may correct, annotate, or only inspect machine-generated log rows. | Determines authority, provenance, auditability, and MVP UI scope. | Users may override transcript and station attribution while preserving machine output. | Resolved |
| U10 | How users are identified and authorised to create corrections. | Determines accountability, correction provenance, and security scope. | Individual authorised-user sign-in; record user and timestamp for every override. | Resolved |
| U11 | Required behaviour when an ad hoc incident listener or operator loses upstream connectivity. | Determines whether the MVP requires buffering, local operation, synchronisation, or only visible failure. | Buffer all captures and upload on reconnection; no full local log or local AI required. | Resolved |
| U12 | Retention policy for original audio, transcripts, metadata, and overrides on indefinite and incident-specific channels. | A 24/7 channel accumulates sensitive material, although clip-only storage may keep volume modest. | Leaning towards indefinite retention; defer pending measured volume and any governance requirement. | Deferred |
| U13 | What evidence proves the shared communications log is good enough to progress to intelligence features. | Determines the milestone's stopping rule. | Sustained 6IP shadow run demonstrating reliable capture, usable transcripts, and correct replay. | Resolved |
| U14 | How the central backend, processing pipeline, and web application should be divided into deployable components for the MVP. | Determines operational complexity, scaling boundaries, failure isolation, and stack freedom. | Central API application plus independently deployed Temporal workflow worker; listener remains separate. | Resolved |
| U15 | What durability and retry guarantees apply after a listener successfully uploads a clip. | Determines whether processing may be synchronous, needs a simple durable job mechanism, or warrants Temporal orchestration. | Persist DB record and S3 object before accepting; then backend processing survives restarts and retries automatically without listener involvement. | Resolved |
| U16 | Whether per-clip processing is one coarse idempotent job or several independently retriable/re-runnable stages. | This discriminates between a simple durable worker and workflow orchestration. | Treat each clip as a versioned Temporal-style workflow that evolves over time. | Resolved |
| U17 | Whether the MVP should run on Temporal itself or initially implement equivalent workflow boundaries with simpler infrastructure. | Determines immediate infrastructure cost and whether workflow semantics are provided by a platform or application code. | Use Temporal from day one; start with Docker Compose, `temporalio/auto-setup`, and Postgres. | Resolved |
| U18 | Whether MVP transcription uses a managed speech-to-text provider, a self-hosted model, or a provider abstraction spanning both. | Determines worker language, compute requirements, cost, privacy, and operational complexity. | Run Whisper, Scribe, or similar locally on the Temporal worker; no paid managed API. | Resolved |
| U19 | Where the inference-capable Temporal worker runs relative to the central API and Temporal services. | Determines hardware assumptions, deployment topology, connectivity, and worker packaging. | Same Docker Compose host as API, Temporal, and Postgres, locally or on one DigitalOcean droplet. | Resolved |
| U20 | Which implementation languages should be used for the listener, API, Temporal workflow/activities, and web UI. | Determines code sharing, ML ecosystem access, deployment images, and team maintenance burden. | Go for all server-side code; TypeScript for browser code; no Python application services. | Resolved |
| U21 | Whether application data and Temporal persistence share one Postgres service or use separate database deployments. | Determines operational simplicity, backup boundaries, resource coupling, and Compose topology. | Application persistence is Supabase; Temporal retains its own Postgres persistence. | Resolved |
| U22 | Whether the browser accesses application data through the Go API, directly through Supabase with RLS, or via a hybrid. | Determines the API's role, authorisation enforcement point, client coupling, and realtime implementation. | Browser reads and writes directly through Supabase; Go handles listener ingestion and Temporal operations. | Resolved |
| U23 | How much future frontend rewrite is acceptable if Supabase is replaced. | This consequence discriminates between direct browser reads and a fully abstracted Go API boundary. | Rewriting the frontend data-access layer is acceptable and expected to be straightforward with LLM assistance. | Resolved |
| U24 | Whether Supabase is hosted, self-hosted, or split between a local development stack and hosted MVP project. | Determines local parity, Compose scope, operating burden, and cost. | Local Supabase CLI/Docker stack for development; hosted Supabase for the deployed MVP. | Resolved |
| U25 | How workflow starts cross from the Vercel/Supabase side to self-hosted Temporal. | Determines whether Temporal must be internet-accessible, whether upload acceptance depends on cluster availability, and how workflow-start gaps recover. | The droplet-local Go ingestion service starts workflows directly. | Resolved |
| U26 | What acknowledgement guarantee applies when S3 and Supabase persistence succeed but the Temporal workflow start is unavailable. | There is no atomic transaction across object storage, Supabase, and Temporal; the system needs an explicit idempotent recovery rule. | Do not acknowledge; listener retries the same recording until the workflow start succeeds. | Resolved |
| U27 | Whether a SHA-256 identifies only an immutable audio blob or the transmission occurrence itself. | Identical bytes may be retried, captured twice, replayed, or associated with different channels/times; this affects deduplication and audit history. | SHA-256 identifies the immutable audio object; separate occurrence rows carry operational identity. | Resolved |
| U28 | Which S3-compatible object store holds audio locally and in the deployed MVP. | Determines whether storage stays inside Supabase, adds MinIO/Spaces, and how many credentials and services must be operated. | Use local and hosted Supabase Storage through its S3-compatible API for now. | Resolved |
| U29 | How conservative listener-side speech segmentation should be. | Missing a transmission is the primary trust failure, while more pre-roll, post-roll, silence, and false positives increase storage and processing cost. | Completeness first: preserve generous context and accept silence, false positives, and occasional merging. | Resolved |
| U30 | Whether an uploaded candidate clip is itself the durable transmission record or immutable evidence from which one or more logical transmissions or speaker turns are derived. | Conservative segmentation may combine nearby exchanges, while diarisation and later processing may identify boundaries not known at capture time. | Preserve the source clip as immutable evidence and derive logical transmissions, turns, and other cleaned artefacts from it. | Resolved |
| U31 | What history and provenance to retain when one source clip is processed repeatedly with different workflow versions, models, or parameters. | Determines whether derived results are append-only, replaceable, comparable, and safely associated with human overrides. | Retain every processing run and output; mark one successful run as the current interpretation without deleting or overwriting earlier data. | Resolved |
| U32 | How an existing human correction behaves when a later processing run produces a new machine interpretation or changes derived boundaries. | A new model must not silently erase reviewed operational knowledge, but a correction tied to an old segmentation may not map cleanly to a new one. | Preserve the reviewed interpretation as current; retain later machine runs as candidates requiring review before promotion. | Resolved |

### Learnings

| ID | Learning | Evidence |
|---|---|---|
| L1 | The duty-officer use case monitors the 6IP Perth metro control channel to detect CSU vehicle movements, changes in traffic pace, and incident context early enough to begin finding crews. | Michael, Q1; duty-officer callout doctrine |
| L2 | The base-radio use case listens locally at an incident and automatically builds a chronological communication record with transcripts and inferred sender/receiver stations. | Michael, Q1 |
| L3 | The base-radio record must support retrospective operational questions about team assignments, expected completion, and last contact—not merely display raw transcripts. | Michael, Q1 |
| L4 | Duty officers work under significant time pressure and parallel task load during the first 30 minutes of a callout, making advanced warning potentially operationally valuable. | Duty-officer callout doctrine |
| L5 | The first milestone is the shared communications log, not a duty-officer-specific slice. | Michael, Q2 amendment |
| L6 | The likely MVP is a chronological table with timestamp, sender station, recipient station, raw transcript, and playback of the original recording. | Michael, Q2 |
| L7 | Source-audio playback is the explicit fallback when transcription is poor; future intelligence is expected to layer over the raw evidence record. | Michael, Q2 |
| L8 | Missing a transmission entirely is the most damaging MVP failure. | Michael, Q3 |
| L9 | Experienced duty officers tolerate transcription and attribution errors when confidence is marked; they can replay and mentally triage a short clip. | Michael, Q3 |
| L10 | A delay of approximately 30 seconds from capture to display is acceptable for the duty-officer workflow. | Michael, Q3 |
| L11 | The radio-feed origin should be abstracted behind a listener that accepts an ffmpeg-compatible URI and emits transmissions into the database. | Michael, Q4 |
| L12 | The intended deployment model includes persistent listeners for common online channels and ad hoc listeners in the FOV; a Raspberry Pi with SDR is one possible local source. | Michael, Q4 |
| L13 | The UI should let the operator switch among channel-specific communications logs, including channels with active listeners. | Michael, Q4 |
| L14 | All listeners targeting the same logical radio channel contribute to one continuous communications log across process stops and starts. | Michael, Q5 |
| L15 | A logical channel can be indefinite, such as 6IP, or incident-specific with an explicit closed state. | Michael, Q5 |
| L16 | Users should be able to correct machine-generated transcription and sender/recipient attribution. | Michael, Q6 |
| L17 | Corrections should be explicit overrides that can later supply labelled examples for fine-tuning. | Michael, Q6 |
| L18 | The website requires individual access control, and each override should record the signed-in user and timestamp. | Michael, Q7 |
| L19 | The FOV has redundant connectivity (Starlink and 4G), onboard servers, and generator-backed power, so long outages should be uncommon even though buffering is required. | Michael, Q8 |
| L20 | A listener is a dumb recorder with local buffering and upload; a small local UI may expose troubleshooting and node state, but AI and transcription remain central. | Michael, Q8 |
| L21 | Michael currently leans towards indefinite retention because only a small number of indefinite channels are expected and storage contains transmission clips rather than the entire continuous stream. | Michael, Q9 |
| L22 | The shared-log milestone will be validated with a sustained 6IP shadow run because the online feed is readily accessible; incident or exercise validation would add coordination unrelated to proving the log itself. | Michael, Q10 |
| L23 | Michael is weighing a modular monolith against a separate API server and Temporal worker rather than considering a broad service split. | Michael, Q11 |
| L24 | Temporal is attractive for processing orchestration and retries, but its infrastructure complexity and cost may be disproportionate if transcription and AI processing remain trivial. | Michael, Q11 |
| L25 | Accepted clip ingestion and later processing are separate reliability domains: the listener stops after durable persistence, while the backend owns eventual processing and recovery. | Michael, Q12 |
| L26 | Per-clip processing should be a versioned Temporal-style workflow that can evolve as later enrichment stages are added. | Michael, Q13 |
| L27 | The MVP will run Temporal itself; initial infrastructure is expected to be a Docker Compose stack using `temporalio/auto-setup` and Postgres. | Michael, Q14 |
| L28 | With little or no project budget, transcription should run locally on the Temporal worker using Whisper, Scribe, or a similar model. | Michael, Q15 |
| L29 | A single-host Docker Compose stack is sufficient through the MVP, including automated CI/CD deployment to a DigitalOcean droplet. | Michael, Q16 |
| L30 | Python is unnecessary for the MVP because AI work is invoked as command-line tools or external APIs rather than models embedded in application code. | Michael, Q17 |
| L31 | Supabase is attractive for application persistence because its OAuth connectors and user-management capabilities address the existing individual-authentication requirement. | Michael, Q18 |
| L32 | Direct Supabase access would let the frontend use its TypeScript clients, generated types, and independent query development without a matching Go endpoint for every data need. | Michael, Q19 |
| L33 | Direct browser data access couples the UI to Supabase's query model and database schema, increasing the cost of replacing Supabase later. | Michael, Q19 |
| L34 | That coupling is acceptable: replacing Supabase would mostly mean rewriting the frontend data-access layer, which Michael considers bounded and suitable for LLM-assisted migration. | Michael, Q20 |
| L35 | A full-stack Next.js application can absorb the small user-facing API surface, eliminating the standalone Go backend while leaving long-running listeners and Temporal workers in Go. | Michael, Q21 |
| L36 | The local Supabase stack plus hosted production project is Supabase's documented development model and keeps development self-contained without self-hosting Supabase operationally. | Michael, Q21; Supabase documentation checked 2026-07-19 |
| L37 | A Temporal workflow that polls Supabase for uploads adds an indirect queue bridge and feels hackier than a narrow ingestion service starting workflows explicitly. | Michael, Q22 |
| L38 | The useful Go backend slice is recording ingestion: receive the clip, persist audio and metadata, and start its Temporal workflow. | Michael, Q22 |
| L39 | Worker outages and rate-limited downstream APIs do not block accepted ingestion once the workflow has started; Temporal retains the work until workers and dependencies recover. | Michael, Q23 |
| L40 | SHA-256 content addressing makes object persistence and listener retries naturally idempotent, with S3 keys derived from the digest. | Michael, Q23 |
| L41 | Byte-identical independent recordings are practically impossible because capture boundaries and encoding would have to match exactly; silence is the unimportant exception. | Michael, Q24 |
| L42 | Supabase Storage is the provisional MVP object store because it preserves local/hosted parity and avoids another storage service; this can be revisited if implementation evidence exposes a material limitation. | Michael, Q25 |
| L43 | Short gaps may separate sender and receiver speech within one logical exchange, so aggressive silence splitting could fragment useful context; the accepted counter-risk is merging two transmissions that occur close together. | Michael, Q26 |
| L44 | Later cleanup passes may address common capture or segmentation defects and generate new derived artefacts; the same immutable clip may therefore need reprocessing with different parameters. | Michael, Q27 |
| L45 | Processing history is append-only by default: later runs coexist with earlier results rather than deleting or overwriting them. | Michael, Q28 |
| L46 | New machine output does not automatically outrank reviewed human judgement; promotion of a later candidate is an explicit review action. | Michael, Q29 |

### Deferred decisions

| ID | Decision | Trigger | Evidence needed | Future owner | Status |
|---|---|---|---|---|---|
| D1 | Whether the two use cases are one product, separate modes, or separate systems. | After the workflows and capability overlap are understood. | Workflow, deployment, data-source, and validation requirements for both use cases. | Michael | Deferred |
| D2 | Whether Raspberry Pi and SDR capture are part of the MVP. | After the listener contract and first deployment target are settled. | Hardware availability, capture reliability, and operational setup burden. | Michael | Deferred |
| D3 | How and when corrections are used for model fine-tuning. | Once enough representative, reviewed overrides have accumulated. | Label volume and quality, model choice, evaluation set, and governance. | Michael | Deferred |
| D4 | Final retention periods for audio and derived records. | After representative volume is measured or a privacy/governance requirement is identified. | Storage growth, operational value of old records, and applicable policy. | Michael | Deferred |
| D5 | Production Temporal hosting topology. | When the Docker Compose deployment no longer meets reliability, operations, or cost needs. | Load, availability target, backup/restore needs, and managed-versus-self-hosted cost. | Michael | Deferred |
| D6 | Terraform and production-grade infrastructure topology. | After the single-droplet Compose deployment proves the MVP and concrete operational needs emerge. | Availability, scaling, repeatability, security, and cost requirements. | Michael | Deferred |
| D7 | Whether to replace Supabase Storage with another S3-compatible provider. | A concrete incompatibility, unacceptable cost, performance problem, or operational limitation appears during implementation or the 6IP run. | Measured API compatibility, storage growth, latency, reliability, and operating cost. | Michael | Deferred |
| D8 | Which cleanup passes and derived media artefacts to add. | Representative 6IP clips reveal recurring defects that materially affect transcription, diarisation, attribution, or playback. | Failure corpus, operator impact, candidate transformations, and measured improvement. | Michael | Deferred |

## Phase 1 completion

The project-direction phase established the product outcome, shared first milestone, capture and channel boundaries, primary failure priority, operator fallback and correction authority, access boundary, offline behaviour, and validation path. Michael then authorised a second interview phase focused on implementation direction.

## Interview pause

The implementation-direction interview is paused at Michael's request after Q29. No question is pending. The calibrated direction and registers above are the current implementation input; unresolved and deferred decisions remain explicit rather than being silently completed.

## Chronological record

### Q1 — Operational outcome

**Asked:** 2026-07-19T18:55:24+0800 (AWST)

**Question:** When Radio Chatter earns its place in CSU operations, what specific decision or action should it help an operator take that is difficult today?

**What this is trying to decide:** Establish the primary operational outcome and the real decision horizon before discussing users, workflows, interfaces, or architecture.

**Evidence basis:** `README.md`; `_working/repo-orientation/README.md`; A1–A3; U1–U3.

**Answer received:** 2026-07-19T19:12:29+0800 (AWST)

**Answer:**

> There are two general use cases that I would like to support.
>
> The original motivator was for supporting CSU's duty officer. What it'd do is listen to the 6IP network (the main control channel for the Perth metro area) and...
>
> - Detect when CSU vehicles report their movements (e.g. "6IP, this is Comms Support Truck turning out to tree/grass/scrub fire in Lower Chittering, over")
> - Monitor the general pace of traffic to predict when things might be starting to kick off, which provides the duty officer with advanced warning so they can start looking for crews
> - Infer general situational awareness about the incidents that are currently active
>
> For more context on what a Duty Officer is and their role, CSU has a doctrine folder with our various procedures. The actual response procedure is stored in `/Users/work/Documents/communications-support-unit/doctrine/Doctrine/Doctrine/3. Operations/3.6 Duty Officer/3.6.A Callout Response.md`.
>
> The other motivator was to support a base radio operator at an incident. Normally, their job is to act as the communication conduit between teams in the field and the incident management team - typically via radio. One of the key tasks is to maintain an accurate log of all communications into and out of their station. This is currently done by hand, but can be tedious and error-prone. It'd be nice if we could run some sort of listener on a computer in our forward operating vehicle and the base radio operator would automatically see a record of each past transmission, as well as the transcript and the inferred sender/receiver stations. That'd be especially helpful for when you need to answer questions like "which sector is team Alpha searching and when do we think they'll be finished?" or "when did we last hear from team Bravo?".

**Interpretation:** Radio Chatter has two intended operational outcomes rather than one. For the duty officer, it should turn 6IP traffic into early warning, movement detection, and a developing incident picture before or during callout response. For the base radio operator, it should reduce manual logging burden and make incident communications searchable and answerable in operational terms. Transcription is explicitly useful in the second context, but is only one possible mechanism in the first.

**Effect:** Confirmed the radio domain and two user groups; replaced the single-outcome framing with two distinct workflows; added the duty-officer doctrine as source evidence; made first-milestone orientation the next decision frontier.

**Register updates:** A1 confirmed; A2 confirmed; A4 added; U1 replaced with milestone-priority question; U2–U3 narrowed; U4 and D1 added; L1–L4 added.

### Q2 — First orientation target

**Asked:** 2026-07-19T19:12:29+0800 (AWST)

**Question:** Which use case should be the orientation target for the first genuinely usable milestone?

- **A. Duty officer:** prove early warning and metro situational awareness.
- **B. Base radio:** prove an accurate, queryable incident communications log.
- **C. Shared milestone:** it must demonstrate meaningful value in both contexts.
- **D. Keep both open:** first compare feasibility and risks before choosing.

Multiple selections or a different framing are welcome.

**What this is trying to decide:** Whether the first milestone should optimise for one operational workflow, deliberately prove shared value across both, or remain an exploratory comparison.

**Evidence basis:** Q1; L1–L4; U1; duty-officer callout doctrine.

**Answer received:** 2026-07-19T19:19:20+0800 (AWST)

**Answer:**

> Option "A" is probably going to provide value more quickly. That said, there'll be a fair amount of overlap between the two use cases. For example, I would envision the central UI element being some sort of table with columns for timestamp, sender station, recipient station, and raw transcript, with the ability to play the original recording if/when the transcript is bad.
>
> That's most likely going to be the MVP - a way to browse our raw data - with all future features just adding intelligence on top of it.

**Interpretation:** The first value-delivery context should be the duty officer, while the first product slice should establish a reusable evidence layer shared by both use cases. The MVP is not yet advanced situational-awareness inference: it is a live or near-live, human-inspectable communication record from which later intelligence can be derived. Original audio preserves provenance and lets the operator recover when speech-to-text is poor.

**Effect:** Resolved the first orientation target; identified the likely MVP and its central presentation; narrowed the common product foundation; moved the frontier from use-case selection to operator trust and reliability priorities.

**Register updates:** U1 resolved; A4 narrowed; A5 added; U3–U5 updated; L5–L7 added.

#### Amendment to Q2

**Received:** 2026-07-19T19:25:35+0800 (AWST)

**Amendment:**

> Sorry, re-reading my previous response I probably should have written option C instead of A. That shared comms log is a shared milestone.

**Interpretation:** The original answer's description of quicker duty-officer value remains useful context, but it does not set the first milestone boundary. The shared communications log itself is the orientation target.

**Effect:** Supersedes the Q2 interpretation that the duty-officer workflow should orient the first delivery. It does not alter the two intended long-term use cases.

**Register updates:** U1 corrected; L5 replaced; calibrated direction amended.

### Q3 — Trust-breaking failure

**Asked:** 2026-07-19T19:19:20+0800 (AWST)

**Question:** Of the following MVP failures, which would destroy operator trust fastest?

- **A.** A transmission is missed entirely.
- **B.** Sender or recipient attribution is confidently wrong.
- **C.** The transcript is wrong, although audio playback works.
- **D.** Rows arrive too late to affect a duty officer's response.

Pick one, rank them, or correct the framing if the answer depends on severity.

**What this is trying to decide:** Establish the MVP's reliability priority and the main uncertainty/fallback behaviour needed to earn operator trust.

**Evidence basis:** Q2; U3; U5; L5–L7.

**Answer received:** 2026-07-19T19:25:35+0800 (AWST)

**Answer:**

> Answer 3: The biggest failure would be "A" - missing a transmission entirely.
>
> You've got to remember that CSU's duty officer is always an experienced member who has listened to plenty of bad radio transmissions in the past. That means they'll have a higher tolerance for mis-transcription or mis-attribution *as long as confidence is marked accordingly*. If in doubt about a particular transmission, they would probably just play the 5-second clip back and mentally triage it themselves.
>
> The duty officer also doesn't need to be responding in realtime. If there's a 30-second delay between a transmission being recorded and it showing up on the page, I doubt anyone will care.

**Interpretation:** Completeness is the primary trust property. Transcription and station attribution may be probabilistic rather than silently “corrected”, provided their confidence is apparent and replaying the source clip is quick. The duty-officer workflow permits enough latency for non-streaming or queued processing; sub-second response is not an MVP requirement.

**Effect:** Establishes the primary reliability priority, the human fallback path, and an approximate latency budget. The next frontier is what end-to-end capture paths the shared milestone must actually prove.

**Register updates:** C3 added; U3 narrowed; U5 resolved; U6 added; L8–L10 added.

### Q4 — Meaning of a shared end-to-end milestone

**Asked:** 2026-07-19T19:25:35+0800 (AWST)

**Question:** When you call the communications log a shared milestone, how far must that milestone go end-to-end?

- **A.** Ingest 6IP only, while keeping the log suitable for a later local/FOV source.
- **B.** Prove both 6IP and local FOV/radio capture feeding the same log.
- **C.** Start with recorded or uploaded audio and defer live capture.
- **D.** Something else.

Context or combinations are welcome.

**What this is trying to decide:** Whether “shared milestone” describes the common data/UI capability or requires end-to-end operation in both intended environments.

**Evidence basis:** Q2 amendment; Q3; U6; L5–L10.

**Answer received:** 2026-07-19T19:34:48+0800 (AWST)

**Answer:**

> I feel like where the actual radio feed comes from shouldn't matter too much.
>
> I could imagine creating some sort of "listener" service that gets deployed somewhere (e.g. running on my laptop) and you just give it a URI that ffmpeg can use to retrieve the audio, then that audio gets chopped up into transmissions and pushed to the database.
>
> That way you might have a set of pre-deployed listeners running somewhere (streams for 6IP and a couple of other common channels are available online), then set up ad-hoc listeners in the FOV during an incident. Possibly on a Raspberry Pi with attached SDR.
>
> Then the UI gives you some sort of "channel" switcher which lets you switch between the various comms logs that are in the database and have an active listener.

**Interpretation:** “Shared” is primarily a common capture contract, database, and log UI rather than a requirement for separate ingestion implementations per environment. The listener is deployment-neutral and source-neutral as long as ffmpeg can retrieve the audio. Fixed online feeds and ad hoc incident feeds become instances of the same capture mechanism. The new “channel” concept introduces an unresolved lifecycle boundary between logical radio channels, listener sessions, and incidents.

**Effect:** Resolves the source-origin concern at the listener boundary, establishes the intended fixed/ad hoc deployment pattern, and moves the decision frontier to channel identity and persistence. Raspberry Pi/SDR remains a possible deployment rather than confirmed MVP scope.

**Register updates:** A6 added; U6 narrowed; U7–U8 and D2 added; L11–L13 added.

### Q5 — Channel identity and lifecycle

**Asked:** 2026-07-19T19:34:48+0800 (AWST)

**Question:** What should a “channel” represent when listeners stop, restart, or move?

- **A.** An enduring logical radio channel, such as 6IP, whose history continues across listener restarts or source changes.
- **B.** One listener deployment/session, with a new log each time it starts.
- **C.** An incident-scoped log that may receive audio from one or more listeners.
- **D.** A hybrid—for example, enduring logs for fixed channels and incident-scoped logs for ad hoc FOV deployments.

Another model is welcome.

**What this is trying to decide:** Establish what persists, what resets, and what the operator is actually selecting in the channel switcher.

**Evidence basis:** Q4; A6; U7; L11–L13.

**Answer received:** 2026-07-19T19:41:28+0800 (AWST)

**Answer:**

> Option A.
>
> Listeners should be able to stop and start, and as long as they are listening to the same logical radio channel all the comms logs will end up together. A logical radio channel could be a long-lived channel like 6IP (which runs 24/7 indefinitely), or an incident-specific channel (e.g. VHF 347 for the land search on July 8-10, 2026) that gets closed.

**Interpretation:** Channel identity is independent of listener-process identity. A channel is the durable aggregation boundary for transmissions, while listener processes are replaceable producers. Channel lifetime may be open-ended or bounded by an incident, with closure representing the end of active capture rather than a new listener session.

**Effect:** Resolves channel continuity and lifecycle at the level needed for the shared log. The next decision frontier is whether operators only consume machine output or may curate the operational record.

**Register updates:** C4 added; U7 resolved; U9 added; L14–L15 added.

### Q6 — Operator authority over the log

**Asked:** 2026-07-19T19:41:28+0800 (AWST)

**Question:** In the shared-log MVP, what authority should an operator have over a machine-generated row?

- **A.** Read-only: inspect confidence and replay the source audio.
- **B.** Correct the transcript or station attribution, while preserving the machine output and edit history.
- **C.** Add operator notes or classifications without changing the machine output.
- **D.** Both corrections and notes.

Different permissions by role, or another model, are welcome.

**What this is trying to decide:** Whether human correction and annotation belong in the MVP, and what provenance must be preserved.

**Evidence basis:** Q3; Q5; C3–C4; U9; L7–L9; L14–L15.

**Answer received:** 2026-07-19T19:45:23+0800 (AWST)

**Answer:**

> B - users should be able to correct a transcription or attribution. We'd record that as some sort of override, which can eventually be used for fine-tuning.

**Interpretation:** Human corrections are part of the shared-log MVP, but they must not erase the original inference. An override becomes the current human-approved value while retaining the machine result and enough provenance to serve as labelled training data later.

**Effect:** Resolves operator authority over rows, adds an explicit provenance constraint, and defers the fine-tuning pipeline itself until suitable labels exist. The next frontier is who may make overrides and how those actions are attributed.

**Register updates:** C5 added; U9 resolved; U10 and D3 added; L16–L17 added.

### Q7 — Identity and correction authority

**Asked:** 2026-07-19T19:45:23+0800 (AWST)

**Question:** For the MVP, how should user identity and correction authority work?

- **A.** Individual CSU sign-in; record who made each override and when.
- **B.** Trusted deployment; attribute overrides only to the station or device.
- **C.** No authentication initially; preserve override history but add identity later.
- **D.** Another boundary.

Role differences or combinations are welcome.

**What this is trying to decide:** Establish the minimum accountability and access boundary for an editable operational record and future training data.

**Evidence basis:** Q6; C5; U10; L16–L17; the deleted implementation's authentication was only a stub.

**Answer received:** 2026-07-19T19:55:08+0800 (AWST)

**Answer:**

> A. We'll need to restrict access to the website to certain users anyway, so recording the user and a timestamp is essentially free.

**Interpretation:** Individual authentication is already required by the website's access boundary, so editor attribution is not optional infrastructure added solely for audit. Every override can cheaply retain both user identity and edit time.

**Effect:** Resolves correction identity and establishes restricted authenticated access as a product constraint. The next frontier is the most consequential difference between a central online listener and an ad hoc FOV deployment: loss of connectivity.

**Register updates:** C6–C7 added; U10 resolved; U11 added; L18 added.

### Q8 — Connectivity failure at an incident

**Asked:** 2026-07-19T19:55:08+0800 (AWST)

**Question:** The FOV loses its upstream internet connection for 20 minutes during an incident; what must Radio Chatter do?

- **A.** Keep capturing and buffering locally, then upload after reconnection; the central UI may be unavailable meanwhile.
- **B.** Keep the local communications log fully usable, including processing and corrections, then synchronise later.
- **C.** Show a clear fault and stop; offline resilience can come later.
- **D.** Another fallback.

The MVP boundary may differ from the eventual product.

**What this is trying to decide:** Establish whether offline capture, local operation, and later synchronisation are MVP requirements or deferred resilience.

**Evidence basis:** Q1; Q4; Q7; C6–C7; U11; L2–L3; L11–L13; L18.

**Answer received:** 2026-07-19T19:59:14+0800 (AWST)

**Answer:**

> A. It should be able to buffer everything and upload when the connection comes back up. The FOV has a starlink on its roof, 4G connectivity, a rack with some servers in the back, and a built-in generator which draws from the fuel tank, so internet access should be pretty reliable.
>
> We might expose a simple UI on the listener node for troubleshooting and inspecting its state, but the node will be a dumb recorder with no AI or transcription capabilities.

**Interpretation:** The edge node must protect capture completeness through store-and-forward buffering, but it does not need to reproduce the central product while disconnected. Redundant FOV connectivity makes this a resilience path rather than the normal operating mode. Capture, buffering, upload, and minimal diagnostics are the listener boundary; compute-heavy and user-facing intelligence remain central.

**Effect:** Resolves offline behaviour without introducing a synchronising local application or edge inference. The next frontier is the lifecycle of the large and potentially sensitive evidence set created by continuous capture.

**Register updates:** C8–C9 added; U11 resolved; U12 added; L19–L20 added.

### Q9 — Retention of channel history

**Asked:** 2026-07-19T19:59:14+0800 (AWST)

**Question:** For a 24/7 channel such as 6IP, what should the default retention model be?

- **A.** Keep original audio, transcripts, metadata, and overrides indefinitely.
- **B.** Keep transcripts, metadata, and overrides indefinitely, but expire original audio on a rolling window.
- **C.** Use a rolling window for the entire communications log.
- **D.** Make retention channel-specific—for example, different policies for 6IP and finite incident channels.

Exact durations can remain a later configuration decision.

**What this is trying to decide:** Establish the lifecycle and evidence boundary before an indefinite channel accumulates sensitive audio and derived records without limit.

**Evidence basis:** Q3; Q5; Q8; C4–C5; C8–C9; U12; L7; L14–L15; L20.

**Answer received:** 2026-07-19T20:04:05+0800 (AWST)

**Answer:**

> I'm not sure. I feel like we can probably just store things indefinitely because there aren't going to be a massive number of those indefinite channels and audio data is relatively small. We would also rely on ffmpeg to break audio up into clips of continuous conversation rather than recording the entire stream 24/7 365 days a year,.

**Interpretation:** Indefinite retention is the present leaning, not a settled policy. Expected volume is bounded by storing detected conversation clips rather than continuous channel audio and by the small number of long-lived channels. That expectation depends on ffmpeg segmentation being both complete enough for the primary trust requirement and selective enough to control volume.

**Effect:** Defers the final retention policy to measured storage growth or a governance trigger rather than forcing a speculative duration. Adds conversation segmentation as an assumption requiring validation. The next frontier is the milestone's evidence bar.

**Register updates:** A7, U13, L21, and D4 added; U12 deferred.

### Q10 — Milestone validation

**Asked:** 2026-07-19T20:04:05+0800 (AWST)

**Question:** What evidence should be required before the shared communications log is considered successful enough to start adding intelligence features?

- **A.** A sustained 6IP shadow run showing reliable capture, usable transcripts, and correct replay.
- **B.** Use during an exercise or incident, with a base radio operator comparing it against the manual log.
- **C.** Both: prove the continuous channel and the incident workflow.
- **D.** Another validation bar.

Qualitative operator judgement, measured thresholds, or both are welcome.

**What this is trying to decide:** Establish a stopping rule for the shared milestone and avoid declaring the foundation complete after only a developer demonstration.

**Evidence basis:** Q1–Q9; A7; U13; L1–L21.

**Answer received:** 2026-07-19T20:07:19+0800 (AWST)

**Answer:**

> A. The 6IP stream is quite easy to access (published online) and therefore easier to demonstrate, whereas an exercise or incident would require some coordination effort outside of the actual comms log.

**Interpretation:** The milestone should be validated against the accessible live 6IP stream rather than blocked on an incident or exercise. The validation should be sustained and operationally representative, but does not need to prove the later FOV deployment before intelligence work can begin.

**Effect:** Resolves the milestone stopping rule and first deployment proof. No unresolved human judgement remains that would materially change the current project direction; later architecture or implementation work requires a separate authorisation.

**Register updates:** A5–A6 confirmed; U6 and U13 resolved; L22 added; project-direction phase marked complete.

## Phase 2 — Implementation direction

### Q11 — Central deployment shape

**Asked:** 2026-07-19T20:10:55+0800 (AWST)

**Question:** The earlier answers already imply a separate edge listener and a central web system. How should the central side be divided into deployable components for the MVP?

- **A. Modular monolith:** one central application owns the API, authentication, domain logic, and processing orchestration; the listener remains separate.
- **B. Application plus worker:** one central web/API application plus independently deployed processing workers for transcription and inference.
- **C. Service split:** separate API, transcription, inference, and other services from the start.
- **D. Another boundary.**

The components may still share one repository regardless of deployment shape.

**What this is trying to decide:** Establish the highest-level architecture boundary before choosing languages, frameworks, queues, or deployment infrastructure.

**Evidence basis:** Q4–Q10; C4 and C8–C9; U14; the deleted implementation used one Go binary as three processes, but that is context rather than direction.

**Answer received:** 2026-07-19T20:18:44+0800 (AWST)

**Answer:**

> I'm not sure - I'm tossing up between A and B.
>
> On one hand, it'd be quite nice to have a separate API server and Temporal worker, but bringing in Temporal is going to add more complexity and cost on the infra side of things. That keeps things clean because the API server is just focused on moving data around, and it also lets us rely on Temporal for orchestrating the processing, retries, and any other non-trivial work.
>
> But then, if it's really easy to transcribe a clip and do any other AI stuff, it could almost be run in the server as part of our handler logic. That could simplify the deloyment and infra story.

**Interpretation:** The broad service split is not under consideration. The unresolved choice is between one central deployable and an API/worker split, with Temporal as the likely worker/orchestration mechanism. The attraction of Temporal is durable orchestration and retries; the objection is additional infrastructure and cost. Running processing directly in an HTTP handler is one possible monolith implementation, but topology and synchronous request semantics are separate decisions.

**Effect:** Narrows the architecture choice but does not force it. The next question moves from preferred component shape to the failure guarantee that would justify—or weaken—the case for durable workflow infrastructure.

**Register updates:** U14 narrowed; U15 and L23–L24 added.

### Q12 — Processing guarantee after upload

**Asked:** 2026-07-19T20:18:44+0800 (AWST)

**Question:** A listener uploads a clip successfully, then the transcription provider is unavailable for 20 minutes and the central application restarts once. What guarantee should the system provide?

- **A.** The upload remains accepted; processing survives the restart and retries automatically until it succeeds or reaches an explicit terminal state.
- **B.** The upload request fails or times out; the listener retries the whole submission later.
- **C.** The clip is retained and marked failed, but a user or administrator manually retries processing.
- **D.** Another guarantee.

This decides the required semantics first; Temporal versus a simpler mechanism comes afterwards.

**What this is trying to decide:** Whether durable background processing is a product requirement rather than selecting Temporal because its abstraction is appealing.

**Evidence basis:** Q8; Q11; C8–C9; U14–U15; L20 and L23–L24.

**Answer received:** 2026-07-19T20:25:08+0800 (AWST)

**Answer:**

> A. As long as we've received the clip and persisted it to the database + S3, the listener's part is done. It shouldn't need to retry because the backend was having issues wth processing the clip. The backend would then automatically self-heal, retrying the processing when it is up again.

**Interpretation:** Clip acceptance is a durable hand-off: both the database record and S3 object must exist before the listener can discard its local copy. Transcription and inference are asynchronous backend responsibilities. Their transient failures and central restarts must not invalidate the accepted upload or involve the listener; the backend owns automatic eventual recovery.

**Effect:** Rules out synchronous handler processing and listener-level retries for accepted clips. It establishes durable background processing as a requirement but does not yet choose Temporal over a simpler database-backed job mechanism.

**Register updates:** C10–C11 added; U15 resolved; U16 and L25 added.

### Q13 — Processing lifecycle granularity

**Asked:** 2026-07-19T20:25:08+0800 (AWST)

**Question:** For the shared-log MVP, how should one accepted clip move through processing?

- **A. Coarse job:** one durable, idempotent job transcribes, attributes stations, and stores the result; a retry may repeat the whole job.
- **B. Explicit stages:** transcription and attribution have separate durable states, retries, and the ability to rerun one stage without repeating the others.
- **C. Workflow from day one:** model processing as a versioned workflow that can fan out into future enrichment and reprocessing steps.
- **D. Another lifecycle.**

All options retain the automatic retry guarantee from Q12.

**What this is trying to decide:** Determine whether a simple database-backed worker is sufficient or the workflow shape itself justifies Temporal.

**Evidence basis:** Q11–Q12; C10–C11; U14–U16; L23–L25.

**Answer received:** 2026-07-19T20:30:48+0800 (AWST)

**Answer:**

> Treat it like a Temporal workflow that evolves over time.

**Interpretation:** Per-clip processing is not a disposable coarse job. It should have explicit, versionable workflow semantics that support durable retries now and additional enrichment or reprocessing stages later. This materially favours a distinct worker boundary, but the wording does not yet establish whether the MVP must run Temporal itself.

**Effect:** Resolves processing granularity and narrows the central deployment shape towards an API application plus workflow worker. The next question isolates the runtime-infrastructure commitment.

**Register updates:** U14 narrowed; U16 resolved; U17 and L26 added.

### Q14 — Temporal commitment

**Asked:** 2026-07-19T20:30:48+0800 (AWST)

**Question:** Should the MVP actually depend on Temporal, or only adopt Temporal-style workflow boundaries?

- **A. Temporal from day one:** accept the infrastructure dependency and let Temporal own durability, retries, and workflow evolution.
- **B. Temporal-shaped, simpler runtime:** preserve workflow/activity boundaries but initially run them through a database-backed worker.
- **C. Short spike:** compare the operational and development cost before committing.
- **D. Another approach.**

Managed versus self-hosted Temporal can be decided separately.

**What this is trying to decide:** Separate commitment to Temporal's programming model from commitment to its runtime infrastructure.

**Evidence basis:** Q11–Q13; C10–C11; U14 and U16–U17; L23–L26.

**Answer received:** 2026-07-19T20:40:09+0800 (AWST)

**Answer:**

> A. Let's just run Temporal. We can probably get pretty far with a Docker compose file running the backend and the `temporalio/auto-setup` image, plus a Postgres database for temporal.

**Interpretation:** Temporal is an explicit MVP dependency rather than an abstraction to emulate. The accepted initial operational cost is a self-contained Compose stack using Temporal's auto-setup image and Postgres, sufficient for development and the early 6IP demonstration. Production-grade Temporal hosting remains a later trigger-based decision.

**Effect:** Resolves the central deployment shape and workflow runtime. The next high-level stack choice is where transcription executes, because that determines compute and language pressure on the Temporal worker.

**Register updates:** A8, C12, U18, L27, and D5 added; U14 and U17 resolved.

### Q15 — Transcription execution model

**Asked:** 2026-07-19T20:40:09+0800 (AWST)

**Question:** Where should speech-to-text run for the MVP?

- **A. Managed API:** send clips to a hosted speech-to-text provider; minimise compute and deployment work.
- **B. Self-hosted model:** run transcription on CSU-controlled compute; accept model-serving and hardware operations.
- **C. Provider boundary:** define a transcription interface, start with a managed API, and retain a deliberate path to self-hosting.
- **D. Short spike or another model.**

This choice precedes backend and worker language selection because self-hosted inference may pull the worker towards Python or a dedicated model-serving boundary.

**What this is trying to decide:** Establish the largest compute, privacy, and ecosystem constraint before selecting implementation languages.

**Evidence basis:** Q3; Q8–Q14; C3, C9, and C12; U18; L9, L20, and L23–L27.

**Answer received:** 2026-07-19T20:43:16+0800 (AWST)

**Answer:**

> I feel like we could just run `whisper` or `scribe` locally on the Temporal worker. We don't really have much/any budget to work with for this project.

**Interpretation:** A paid speech-to-text API is not a viable default. Transcription belongs in a Temporal activity running a local model on CSU-controlled compute. Whisper versus Scribe is an empirical model/runtime choice rather than a current product decision. The worker's host and language must fit the hardware already available and keep recurring cost near zero.

**Effect:** Resolves managed-versus-self-hosted transcription and introduces the worker-hosting decision that must precede language and model-runtime choices.

**Register updates:** A9, C13, U19, and L28 added; U18 resolved.

### Q16 — Inference worker placement

**Asked:** 2026-07-19T20:43:16+0800 (AWST)

**Question:** Where should the inference-capable Temporal worker run for the MVP?

- **A. Same host:** keep the API, Temporal, Postgres, and worker in one Docker Compose deployment on an existing machine.
- **B. Separate compute:** host the API and Temporal centrally, but run the worker on whatever existing Mac, server, or GPU machine can handle local inference.
- **C. Developer-hosted first:** run the worker on a developer machine for the 6IP demonstration and defer an always-on home.
- **D. Another topology or benchmark before deciding.**

Temporal supports remote workers, so this need not change the workflow model.

**What this is trying to decide:** Establish the hardware and deployment boundary before choosing worker language, model runtime, and packaging.

**Evidence basis:** Q3, Q14–Q15; A8–A9; C12–C13; U19; L27–L28.

**Answer received:** 2026-07-19T22:34:27+0800 (AWST)

**Answer:**

> Let's go with A. Run the entire stack with Docker Compose locally during development or when automatically deployed to a DigitalOcean droplet by CI/CD. That's enough to prove the MVP before we start deploying things "properly" via Terraform or whatever.

**Interpretation:** The MVP does not need a distributed inference topology. API, Temporal, Temporal persistence, and the model-running worker share one Docker Compose host. The same deployment unit serves local development and automated CI/CD delivery to a single DigitalOcean droplet. Production-grade infrastructure and Terraform are explicitly deferred until the product is proven.

**Effect:** Resolves worker placement and constrains the implementation to images that can run together on an ordinary DigitalOcean host. The next stack decision is language boundaries.

**Register updates:** C14, U20, L29, and D6 added; U19 resolved.

### Q17 — Implementation language boundaries

**Asked:** 2026-07-19T22:34:27+0800 (AWST)

**Question:** Which language split should the project use?

- **A. Specialised split:** Go listener and API, Python Temporal worker for local ML, and TypeScript web UI.
- **B. Unified central backend:** Go listener, Python API and Temporal worker, and TypeScript web UI.
- **C. Go backend:** Go listener, API, and Temporal worker, invoking local transcription through a CLI or model-server boundary; TypeScript web UI.
- **D. Another split.**

All options can remain in one repository and one Compose stack.

**What this is trying to decide:** Balance local-ML ecosystem access against language count, code sharing, and operational simplicity.

**Evidence basis:** Q4, Q8, and Q11–Q16; C9 and C12–C14; U20; L20 and L23–L29.

**Answer received:** 2026-07-19T22:39:58+0800 (AWST)

**Answer:**

> C. Let's write all the server-side code in Go, with TypeScript used in the browser. The "AI" work is mostly running command-line tools (e.g. `whisper`) or hitting LLM APIs, so there's no real need to write anything in Python. It's not like we're running models directly.

**Interpretation:** The language boundary is platform-based rather than component-specific. Listener, API, and Temporal workflows/activities are Go. Browser code is TypeScript. Local transcription is treated as an external executable invoked by an activity, and LLM enrichment as an API integration, so neither justifies a Python service or runtime in the application architecture.

**Effect:** Resolves implementation languages and keeps shared server contracts and libraries in one Go module or workspace. The next stack question is the application's relational persistence boundary.

**Register updates:** C15, U21, and L30 added; U20 resolved.

### Q18 — Postgres deployment boundary

**Asked:** 2026-07-19T22:39:58+0800 (AWST)

**Question:** How should application data relate to Temporal's Postgres persistence in the MVP Compose stack?

- **A. One Postgres service:** use separate databases and users for Radio Chatter and Temporal within one Postgres container.
- **B. Separate Postgres services:** give Radio Chatter and Temporal independent containers and volumes.
- **C. SQLite for Radio Chatter:** keep only Temporal on Postgres during the MVP.
- **D. Another persistence boundary.**

S3-compatible object storage remains the home for original audio; this question concerns relational metadata and derived records.

**What this is trying to decide:** Choose the relational persistence boundary before selecting data-access libraries and migrations.

**Evidence basis:** Q5–Q7, Q12, Q14, and Q16–Q17; C4–C7, C10, C12, and C14–C15; U21; L14–L18 and L25–L30.

**Answer received:** 2026-07-19T22:43:13+0800 (AWST)

**Answer:**

> D. I was thinking we could use Supabase because that'll give us nice things like OAuth connectors and user management.

**Interpretation:** Application persistence should not share Temporal's internal Postgres boundary. Supabase is the preferred candidate for application Postgres and identity because it provides OAuth integration and user lifecycle capabilities the product already needs. The statement is a direction rather than a complete access architecture: Supabase could remain behind the Go API or become a browser-facing backend with row-level security.

**Effect:** Narrows relational persistence to Supabase and moves the architecture frontier to where application reads, writes, and authorisation are enforced.

**Register updates:** A10, U22, and L31 added; U21 narrowed.

### Q19 — Supabase data-access boundary

**Asked:** 2026-07-19T22:43:13+0800 (AWST)

**Question:** What role should Supabase play between the browser and the Go backend?

- **A. Auth and database behind Go:** the browser signs in with Supabase, then sends its token to the Go API; all application reads and writes go through Go.
- **B. Supabase as browser backend:** the browser reads and writes application data directly through Supabase with row-level security; Go handles listener ingestion and Temporal workflows.
- **C. Hybrid:** direct Supabase reads/realtime subscriptions, but corrections and other mutations go through Go.
- **D. Another boundary.**

Hosted versus self-hosted Supabase can be decided afterwards.

**What this is trying to decide:** Preserve or deliberately change the role of the Go API now that Supabase can expose data and realtime updates directly to the browser.

**Evidence basis:** Q2, Q6–Q7, Q11–Q12, and Q16–Q18; C5–C7, C10–C12, and C14–C15; A10; U21–U22; L16–L18, L23–L25, and L29–L31.

**Answer received:** 2026-07-19T22:54:07+0800 (AWST)

**Answer:**

> I'm not sure - it's a toss up between A and B.
>
> On one hand, it'd be nice for the frontend to directly query supabase because auth is already handled and the supabase TypeScript library gives us nice things like server-side and client-side clients, as well as generated type definitions and so on. Otherwise every time the frontend needs to access something it'll require a change in the backend code too.
>
> On the other hand, using Supabase in the frontend effectively couples us to it forever, which isn't ideal.

**Interpretation:** Michael values the frontend's ability to evolve queries independently using Supabase's typed TypeScript ecosystem, but does not want application behaviour irreversibly encoded around Supabase. The choice is not primarily about authorisation capability; it is development speed versus replacement cost. The hybrid option may preserve direct, typed read ergonomics while keeping audited mutations and workflow effects behind Go.

**Effect:** Keeps U22 unresolved but identifies the real discriminating consequence: whether replacing Supabase may require rewriting the frontend read layer. The next question tests that migration tolerance directly rather than repeating the same architectural options.

**Register updates:** U22 narrowed; U23 and L32–L33 added.

### Q20 — Acceptable Supabase replacement cost

**Asked:** 2026-07-19T22:54:07+0800 (AWST)

**Question:** If Supabase were replaced in two years, what rewrite cost is acceptable?

- **A. Frontend reads may change:** use Supabase directly for reads and realtime updates, but keep corrections and other invariant-bearing mutations behind Go.
- **B. Frontend must remain insulated:** all application data goes through Go; only authentication may expose Supabase to the browser.
- **C. Replacement is not worth optimising for:** let the browser use Supabase directly for reads and writes, enforced through RLS and database functions where needed.
- **D. Prove the ergonomics with a thin vertical spike before deciding.**

The correction path is the important mutation boundary because it must preserve machine output, actor identity, timestamps, and later workflow effects atomically.

**What this is trying to decide:** Turn abstract vendor-lock-in concern into the concrete migration cost the architecture should actually avoid.

**Evidence basis:** Q6–Q7 and Q18–Q19; C5–C7 and C15; A10; U21–U23; L16–L18 and L30–L33.

**Answer received:** 2026-07-19T23:02:05+0800 (AWST)

**Answer:**

> Thinking about it a bit more, if we were swapping out supabase then, besides auth, the changes would be mostly in the frontend. I feel like migrating from supabase to something else (e.g. querying a backend API for data, with auth via Auth0) is easily within a LLM's abilities. So I guess that's option C then.

**Interpretation:** Supabase lock-in is an accepted implementation trade-off rather than an architecture blocker. The browser may use Supabase directly for both reads and writes, with RLS and database functions carrying the necessary authorisation and data invariants. Replacing Supabase later would primarily rewrite the frontend's data-access layer and authentication integration; Michael considers that migration bounded and well suited to LLM assistance.

**Effect:** Resolves the browser/backend boundary, confirms Supabase's platform role, and narrows the Go API to listener ingestion and Temporal-facing operations. The next question determines whether Supabase itself is hosted or part of the single-host stack.

**Register updates:** A10 confirmed; C16 and U24 added; U21–U23 resolved; L34 added.

### Q21 — Supabase hosting model

**Asked:** 2026-07-19T23:02:05+0800 (AWST)

**Question:** How should Supabase run during development and for the deployed MVP?

- **A. Hosted throughout:** use separate hosted Supabase projects for development and the deployed MVP.
- **B. Local development, hosted MVP:** run Supabase locally through its CLI/Docker stack, then use a hosted project from the DigitalOcean deployment.
- **C. Self-hosted throughout:** include Supabase services in the local and DigitalOcean Compose topology.
- **D. Another model.**

The schema, migrations, RLS policies, and generated frontend types remain repository-managed in every option.

**What this is trying to decide:** Set the actual infrastructure boundary now that Supabase is a committed browser-facing platform.

**Evidence basis:** Q7, Q14, Q16, and Q18–Q20; A8 and A10; C6–C7, C12, C14, and C16; U24; L18, L27, L29, and L31–L34.

**Answer received:** 2026-07-19T23:23:46+0800 (AWST)

**Answer:**

> Actually, what if the frontend provided API routes so it could almost be a mini-backend in and of itself? That way we could give it a Temporal connection string and the container running `next` would be able to trigger workflows as necessary. Then we can delete the backend altogether and trim this application down to a frontend (probably deployed to Vercel), a database (hosted by Supabase), listeners (running on a Pi or Digital Ocean droplet), and a temporal worker (also running on the droplet).
>
> ---
>
> Option B is probably the best way to use Supabase. Run it locally for development because then everythign is self-contained. Then "production" runs against the hosted version.

**Interpretation:** The standalone Go API is no longer justified. Next.js becomes a full-stack frontend with a deliberately small TypeScript server-side surface for operations that cannot happen safely in the browser. The deployed topology is Vercel Next.js, hosted Supabase, Go listeners on edge or DigitalOcean hosts, and self-hosted Temporal plus a Go worker on the droplet. Local development remains self-contained through local Supabase and Compose-managed long-running services. The earlier 'all server-side code is Go' decision is amended: long-lived services remain Go, while Next.js API routes are TypeScript. A direct Temporal client in Vercel is technically supported, but self-hosting creates a network-exposure and durable-handoff decision that must be explicit.

**Effect:** Removes the broad Go backend, resolves Supabase hosting, and moves the architecture frontier to the workflow-start bridge between Vercel/Supabase and private droplet services.

**Register updates:** A11, C17–C18, U25, and L35–L36 added; C14–C15 amended; U24 resolved.

### Q22 — Workflow-start bridge

**Asked:** 2026-07-19T23:23:46+0800 (AWST)

**Question:** How should Next.js/Supabase initiate workflows on the self-hosted Temporal cluster?

- **A. Direct from Next.js:** Vercel API routes connect to Temporal and start workflows. This is supported, but requires an internet-accessible TLS/authenticated Temporal endpoint and makes starts depend on its availability.
- **B. Durable Supabase outbox:** Next.js or a database function writes a workflow-start record transactionally; a small loop beside the Go worker drains it idempotently. Temporal stays private and outages do not break accepted uploads.
- **C. Hybrid:** use the outbox for listener uploads and direct Next.js calls for interactive workflow commands.
- **D. Keep a tiny Go ingestion service:** remove the broad backend, but retain one droplet-local API for durable upload acceptance and workflow starts.

My recommendation is **B**. It preserves the earlier guarantee that DB-plus-object persistence completes the listener's responsibility, without publicly exposing Temporal solely so a serverless route can reach it.

**What this is trying to decide:** Preserve durable hand-off semantics after deleting the Go backend and splitting Vercel from the self-hosted Temporal cluster.

**Evidence basis:** Q11–Q16 and Q21; A11; C10–C15 and C17–C18; U25; L23–L30 and L35–L36; Temporal official Next.js tutorial and Vercel Functions documentation checked 2026-07-19.

**Answer received:** 2026-07-19T23:39:45+0800 (AWST)

**Answer:**

> I dunno, I feel like having a small temporal workflow which polls the database for new uploads so we can trigger processing is a bit hacky.
>
> It feels better to have a small backend which receives recordings, uploads them to S3, and triggers the temporal workflows.

**Interpretation:** The database-outbox bridge is rejected in favour of an explicit ingestion boundary. The retained backend is not a general application API: it is a narrow Go service colocated with Temporal that accepts recordings, persists the durable evidence, and starts processing workflows. This keeps Temporal private, gives listeners one purpose-built endpoint, and avoids using a polling workflow as queue infrastructure.

**Effect:** Resolves workflow-start placement and partially reverses the backend deletion without restoring its former broad responsibilities. Exposes the remaining non-atomic gap between persistence and workflow start as the next reliability decision.

**Register updates:** C17 amended; C19, U26, and L37–L38 added; U25 resolved.

### Q23 — Ingest acknowledgement during a Temporal outage

**Asked:** 2026-07-19T23:39:45+0800 (AWST)

**Question:** The ingestion service has persisted a recording to S3 and Supabase, but Temporal is temporarily unavailable. What should it tell the listener?

- **A. Do not acknowledge yet:** return a retryable failure. The listener retains the clip and retries with the same recording ID; ingestion skips the already-completed S3/Supabase steps and retries only the deterministic Temporal workflow start.
- **B. Acknowledge after persistence:** the listener is done, and the ingestion service owns a durable pending-start record plus a small reconciliation loop until Temporal accepts the workflow.
- **C. Acknowledge and expose the gap:** leave the row visibly pending and require an operator retry if automatic start fails.
- **D. Another guarantee.**

My recommendation for the MVP is **A**. Stable recording IDs and deterministic workflow IDs make the retry idempotent, and it avoids adding a second durable queue solely to cover the small gap between persistence and workflow start. It does amend the earlier rule: the listener is finished after S3, Supabase, **and** workflow start, rather than after persistence alone.

**What this is trying to decide:** Make the unavoidable cross-system failure gap explicit rather than hiding it inside nominally simple ingestion code.

**Evidence basis:** Q8, Q11–Q16, and Q22; C8–C15, C17, and C19; U26; L20, L23–L30, and L37–L38.

**Answer received:** 2026-07-19T23:48:00+0800 (AWST)

**Answer:**

> Option A. We can deal with the temporal workers being down or out API keys getting rate limited, but we assume that the Temporal server will always be running and able to accept work. That way if a listener gets a 200 response it knows the data has been persisted and will be processed at some point in the future.
>
> We should probably have a separate table just for clips which is keyed on the SHA256, and tracks some basic metadata like when it was uploaded, the clip length, and the associated channel. That way persistence is idempotent. S3 paths can be just their SHA256 in a folder.

**Interpretation:** `200` is a strong acceptance receipt: the audio object and database metadata exist, and Temporal has durably accepted the workflow. The listener retains and retries anything else. Worker availability and downstream API throttling are explicitly decoupled from acceptance because Temporal retains queued work. Audio storage should be content-addressed by SHA-256, giving idempotent object and metadata writes. However, placing channel and occurrence metadata directly on a globally digest-keyed row may collapse legitimate repeated or cross-channel occurrences, so blob identity and transmission identity require one more decision.

**Effect:** Resolves the persistence/workflow-start gap without a second queue and introduces the exact content-addressed storage scheme. Moves the data-model frontier to repeated-occurrence semantics.

**Register updates:** A12, C20–C21, U27, and L39–L40 added; U26 resolved.

### Q24 — Audio identity versus transmission occurrence

**Asked:** 2026-07-19T23:48:00+0800 (AWST)

**Question:** If exactly the same audio bytes arrive twice, what should the log represent?

- **A. One global clip:** SHA-256 is the transmission identity, so identical bytes always collapse to one row and one workflow.
- **B. Shared audio, separate occurrences:** an `audio_objects` row and S3 object are keyed by SHA-256, while each captured transmission has its own ID, channel, capture time, listener, and workflow; retries reuse the same occurrence ID.
- **C. Conditional deduplication:** retries and near-simultaneous duplicates on one channel collapse, but the same bytes at a materially different time or channel create another occurrence.
- **D. Another identity rule.**

My recommendation is **B**. SHA-256 is excellent blob identity, but channel and capture time describe an occurrence. Keeping them separate avoids silently losing a legitimate replay or duplicate capture while still storing the bytes only once.

**What this is trying to decide:** Prevent content-addressed storage from accidentally defining the operational meaning of a transmission.

**Evidence basis:** Q3–Q5, Q8, Q12, and Q23; C3–C4, C8, C10–C11, and C20–C21; U27; L8, L11–L15, L20, L25, and L39–L40.

**Answer received:** 2026-07-19T23:52:27+0800 (AWST)

**Answer:**

> Let's go with B.
>
> Note that if two clips are byte for byte identical, then they must either be the same recording or pure silence. The former is going to be impossible in practice (how can two separate listeners record the exact same stream at the same time with the exact same start and end, then encode them identically?), and we don't really care about the latter case.

**Interpretation:** SHA-256 remains the immutable audio-object identity, while a separate occurrence record holds the operational context and workflow identity. This is conceptually robust even though practical independent digest duplication is not expected: distinct listeners, capture boundaries, and encoding would have to produce exactly the same bytes. Pure silence is the only plausible duplicate and carries little operational value.

**Effect:** Resolves content identity without adding meaningful operational complexity and moves the implementation frontier to the object-store provider.

**Register updates:** A13, C22, U28, and L41 added; U27 resolved.

### Q25 — Audio object-store provider

**Asked:** 2026-07-19T23:52:27+0800 (AWST)

**Question:** Which S3-compatible store should hold audio in development and the deployed MVP?

- **A. Supabase Storage:** use the local Supabase Storage service in development and hosted Supabase Storage in production through its S3-compatible API.
- **B. MinIO plus DigitalOcean Spaces:** run MinIO locally and use Spaces in production.
- **C. MinIO plus AWS S3:** run MinIO locally and use AWS S3 in production.
- **D. Another provider boundary.**

My recommendation is **A**. Supabase Storage is S3-compatible, is already part of the local Supabase stack, and avoids adding a second hosted data vendor or local service solely for audio.

**What this is trying to decide:** Finish the persistence topology and keep local development aligned with the hosted MVP.

**Evidence basis:** Q12, Q16, Q18, Q21, and Q23–Q24; C10, C14, C18, and C20–C22; U28; L25, L29, L31, L36, and L38–L41; Supabase Storage S3 compatibility documentation checked 2026-07-19.

**Answer received:** 2026-07-20T00:07:10+0800 (AWST)

**Answer:**

> Let's go with A for now.

**Interpretation:** Supabase Storage is the local-development and hosted-MVP object store. “For now” keeps this as a provisional MVP choice rather than a permanent storage abstraction requirement; it should only be revisited if concrete compatibility, cost, performance, or operational evidence warrants it.

**Effect:** Resolves the remaining persistence-provider choice without adding MinIO or another hosted storage vendor. The interview can move from topology choices into broader behavioural contracts.

**Register updates:** C23, D7, and L42 added; U28 resolved.

#### Interview-direction amendment after Q25

**Received:** 2026-07-20T00:07:10+0800 (AWST)

**Amendment:**

> Cast your net wider, what other things should we chat about when it comes to the implementation?

**Interpretation:** The implementation interview should move beyond provider and topology choices into behavioural contracts across capture, ingestion, processing, data, security, user experience, operations, deployment, and validation. It must still ask one material question at a time rather than becoming a questionnaire batch.

**Effect:** Broadens the implementation interview frontier while preserving the interview-only phase boundary. Q26 starts with capture completeness because it is the highest-risk implementation behaviour established by Q3.

**Register updates:** U29 added.

### Q26 — Segmentation completeness policy

**Asked:** 2026-07-20T00:07:10+0800 (AWST)

**Question:** Missing a transmission is the worst failure, so how conservative should the listener be when turning continuous radio into clips?

- **A. Completeness first:** use generous pre-roll and post-roll, tolerate silence and false-positive clips, and let the backend discard obvious rubbish later.
- **B. Balanced edge filtering:** use modest context around detected speech and tune ffmpeg to avoid most silence without chasing every marginal sound.
- **C. Efficiency first:** minimise uploaded audio and false positives, accepting a higher risk of clipped starts, clipped ends, or missed weak transmissions.
- **D. Fixed overlapping chunks:** avoid listener-side speech decisions; upload overlapping windows and derive transmission boundaries centrally.

My recommendation is **A**. Bandwidth and storage are recoverable costs; a missed transmission cannot be reconstructed. The 6IP shadow run can then tune away excess context without weakening the default guarantee.

**What this is trying to decide:** Turn the project's primary trust requirement into an explicit listener behaviour before discussing ffmpeg flags or buffering internals.

**Evidence basis:** Q3–Q4, Q8–Q10, and Q25; A6–A7; C8–C9 and C23; U29; L8, L11–L13, L20–L22, and L42.

**Answer received:** 2026-07-20T00:18:18+0800 (AWST)

**Answer:**

> Let's go with option A. It should also help us deal with situations where there is a gap between segments from the sender and receiver within the same logical transmission, at the risk of accidentally merging two separate transmissions that occur close together. But hopefully diarisation will help with that.

**Interpretation:** Listener segmentation should fail towards excess context rather than loss. Generous boundaries can preserve a sender/receiver exchange across short pauses, even though they may occasionally combine two nearby transmissions. Diarisation is a plausible way to recover speaker and exchange structure centrally, but it is an implementation assumption to validate rather than a guaranteed correction mechanism.

**Effect:** Resolves the completeness-versus-efficiency trade-off and exposes a new data boundary: the uploaded clip cannot automatically define the final logical transmission if processing may later split or structure it.

**Register updates:** A14, C24, U30, and L43 added; U29 resolved.

### Q27 — Captured clip versus logical transmission

**Asked:** 2026-07-20T00:18:18+0800 (AWST)

**Question:** When conservative segmentation captures several speaker turns—or accidentally combines nearby exchanges—what should be the durable data model?

- **A. Clip is the occurrence:** one uploaded clip remains one transmission record; diarised speaker turns are nested inside it, but processing never changes its outer boundary.
- **B. Clip is immutable evidence:** preserve the uploaded candidate clip, then derive one or more logical transmissions or speaker turns with time offsets; reprocessing may improve those boundaries without rewriting the source.
- **C. Push-to-talk burst is the occurrence:** split every detected burst into a separate transmission and group related bursts only in the UI or later intelligence.
- **D. Another model.**

My recommendation is **B**. It keeps the source audio and capture decision auditable while letting diarisation or later models repair boundaries without changing the evidence record.

**What this is trying to decide:** Keep capture identity, audio evidence, speaker turns, and operator-facing transmissions from collapsing into one concept now that segmentation is intentionally conservative.

**Evidence basis:** Q2–Q6, Q23–Q24, and Q26; A13–A14; C3–C5, C21–C22, and C24; U30; L6–L9, L14–L17, L40–L41, and L43.

**Answer received:** 2026-07-20T00:27:18+0800 (AWST)

**Answer:**

> Go with B. We'll always keep the source clip and treat it as immutable evidence, but maybe later on we'll add some passes that try to clean up common issues and generate derived artifacts. That implies we may need the ability to re-process a clip using different parameters at some point.

**Interpretation:** Capture and interpretation are separate layers. The uploaded clip is the permanent evidence object. Logical transmissions, speaker turns, transcripts, and any cleaned audio are derived artefacts that may evolve as processing improves. Reprocessing is a required architectural capability, although the specific cleanup passes and user-facing controls can wait until recurring defects are observed.

**Effect:** Resolves the durable identity boundary and moves the implementation frontier to processing-run provenance: whether repeated runs replace, selectively preserve, or append derived results.

**Register updates:** C25, U31, L44, and D8 added; U30 resolved.

### Q28 — Reprocessing history and provenance

**Asked:** 2026-07-20T00:27:18+0800 (AWST)

**Question:** When the same source clip is processed again with a different workflow version, model, or parameter set, what should happen to the earlier derived results?

- **A. Append-only processing runs:** retain every run with its workflow version, model, parameters, timestamps, status, and outputs; mark one successful run as the current interpretation.
- **B. Current result only:** replace previous machine-derived outputs while preserving only the immutable source clip and human overrides.
- **C. Selective history:** retain the current run plus any result that was reviewed, corrected, or explicitly pinned; discard routine superseded runs.
- **D. Another retention model.**

My recommendation is **A**. Derived text and metadata are cheap, and append-only runs make reprocessing explainable, comparable, and reversible without pretending the newest model is automatically better.

**What this is trying to decide:** Establish the provenance model that makes repeatable reprocessing safe before deciding workflow IDs, database tables, or correction behaviour.

**Evidence basis:** Q6, Q13, Q23–Q24, and Q27; C5, C12, C21–C22, and C25; U31; L17, L26, L39–L41, and L44.

**Answer received:** 2026-07-20T00:31:16+0800 (AWST)

**Answer:**

> A. We shouldn't delete or overwrite data - append only tables should be your default unless there is a good reason to do something different.

**Interpretation:** Every processing attempt and its derived outputs should remain available with enough provenance to explain and reproduce it. A separate current-selection mechanism may change, but the underlying runs do not. This is broader than reprocessing: append-only storage is the default data-model posture, with mutation or deletion requiring an explicit, case-specific reason.

**Effect:** Resolves processing-run retention and establishes a general persistence rule. The next frontier is precedence between append-only machine runs and previously reviewed human corrections.

**Register updates:** C26, U32, and L45 added; U31 resolved.

### Q29 — Human corrections after reprocessing

**Asked:** 2026-07-20T00:31:16+0800 (AWST)

**Question:** A user has corrected a transcript or station attribution, then a later processing run produces a different machine interpretation or changes the derived boundaries. Which result should the log treat as current?

- **A. Human correction remains authoritative:** carry it forward across later processing until a user explicitly supersedes or withdraws it.
- **B. New run starts unreviewed:** retain the correction against the earlier run, but show the newest machine result as current without applying that correction.
- **C. Preserve the reviewed interpretation:** keep displaying the corrected result; show the new machine run as a candidate requiring review before it can become current.
- **D. Another precedence rule.**

My recommendation is **C**. It keeps reviewed operational information authoritative without pretending an old correction can always be mapped safely onto changed time boundaries.

**What this is trying to decide:** Define the precedence between append-only machine runs and append-only human judgement without silently losing either.

**Evidence basis:** Q6–Q7, Q27–Q28; C5–C7 and C25–C26; U32; L16–L18 and L44–L45.

**Answer received:** 2026-07-20T00:34:32+0800 (AWST)

**Answer:**

> C.

**Interpretation:** A human-reviewed interpretation remains operationally current even when a later processing run produces new machine output or different boundaries. The later run is preserved as a candidate, and making it current requires an explicit review decision rather than an automatic newest-run-wins rule.

**Effect:** Resolves correction precedence across reprocessing and closes the immediate provenance frontier. The implementation-direction interview is paused for synthesis rather than marked complete.

**Register updates:** C27 and L46 added; U32 resolved.

#### Interview pause after Q29

**Received:** 2026-07-20T00:34:32+0800 (AWST)

**Direction:**

> Let's pause here and look back over the interview so far.

**Interpretation:** Stop asking implementation questions and assess whether the accumulated direction is sufficient to begin the MVP. Provide a product-level synthesis without drafting a specification, implementation plan, or code.

**Effect:** Marks the implementation-direction interview paused with no pending question. The existing interview-only phase boundary remains active.

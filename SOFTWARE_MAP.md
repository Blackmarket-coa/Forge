# Forge software map: BMC technical and creative workspace

**Updated:** November 27, 2026  
**Status:** Target product/ownership map. New surfaces, migrations and integrations below remain proposed; this documentation does not prove source implementation or production deployment. The [post-fork plan](FORGE_IMPLEMENTATION_PLAN.md) preserves historical implementation evidence.

## 1. Ownership map

| Product | Everyday experience and authoritative domain | Forge contribution |
| --- | --- | --- |
| FBM | Commerce, products/inventory, orders, checkout, sellers, entitlements and payouts | Website creation/connection, component/embed composition, domains, deployments and technical connector setup |
| Blackout | Social publishing, audiences, communities, Coalition, Coliseum and live participation; Matrix services | Self-host setup, federation/hosting operations, stream-source/simulcast/Owncast setup, embeds and advanced creator artifact authoring |
| Blackmask | Private conversations, Spaces, separately locked Vault, identities, personal/organization privacy, shared records and everyday access/recovery decisions | Protection preset/secure-record template authoring, organization deployment profiles, integration setup, host security, backup jobs and technical diagnostics |
| Blackstar | Eligible transport operations and their domain authority | Scoped project/integration/operational tooling only where explicitly supported |
| Forge | Building, customization, integration authoring, infrastructure operations, packaging and technical publishing | Reuse existing project/configuration/build/artifact/extension foundations; no duplicate commerce, chat, map or vault backend |

Advanced interfaces and orchestration move into Forge; authoritative backends stay with their domain owner. Support the intended self-hosted Fedora/Docker production architecture. A deployed site/community continues to operate when Forge closes. Do not require a cloud migration.

## 2. Destination and capability map

| Target destination | General capabilities | Blackmask/privacy/security responsibilities |
| --- | --- | --- |
| Projects | Connected sites/apps, communities, streams, environments and current project status | Reference authorized organization deployments and privacy profiles; show context, status source and return path |
| Create | Guided websites, themes, visual assets, overlays, widgets, templates, community/game packs and compatible extensions | Author versioned privacy presets, secure-record templates and organization policy templates; use sample schemas/data rather than decrypted records |
| Connect | Commerce components, embeds, services, APIs, webhooks and automations | Author narrowly scoped integrations with permission/data-flow previews and revocation; do not turn private content into default AI/tool input |
| Host | Domains/TLS, deployment, federation, media services, updates, backups/restores, logs and diagnostics | Configure owned-server WAF/rate limits, log minimization, secret references, backups and eligible host monitoring; no covert user-device agents |
| Publish | Website deployment, app/installers, enhancement packages, compatibility and release verification | Validate privacy-pack permissions/platform support and actual artifacts/SBOM/signing; follow canonical FBM publishing/entitlement authority |

These are stable proposed destinations, not claims that five full new screens already exist. Preserve the existing framework adapters, workspaces, configuration editing, process execution, artifacts/history, release-readiness and extension packaging where verified. Source presence is not a released binary or a working remote deployment service.

## 3. Surfaces in all supported apps

FBM, Blackout and Blackmask each expose a persistent **Forge** entry near Settings and Privacy. It opens an app-native launcher/status hub with relevant projects/tools and an all-tools link, not a duplicate technical editor. Contextual rows reach the specific tool where task context exists.

| App context | Keep everyday controls here | Technical action |
| --- | --- | --- |
| FBM My Website / connected site | Open website, inspect supported result/status and run commerce | Create/Edit/Connect website in Forge |
| FBM seller/team security | Review current commerce permissions and explicitly open Blackmask protection | Configure an authorized technical integration/deployment in Forge |
| Blackout go-live / stream sharing | Choose prepared destination, go live/end live and share a supported result | Configure stream routing, hosting or embed in Forge |
| Blackout appearance/community/Privacy | Apply installed enhancements, normal community/privacy controls and Blackmask handoff | Author enhancement/preset or manage authorized hosting in Forge |
| Blackmask Protection & privacy | Apply supported preset, review permissions/status, revoke supported grants and make incident/recovery decisions | Create/edit advanced preset, configure integration or authorized server diagnostics in Forge |
| Blackmask Vault / Space / organization | Unlock/use supported records; manage normal guests, access reviews and sharing | Create a reusable record/template or deployment profile in Forge without exporting actual secrets |
| Project status in any supported app | Inspect authorized state and open/use result | Resume relevant build, release, backup, restore or diagnostics tool in Forge |

Use contextual Back to FBM/Blackout/Blackmask and refresh originating status after a confirmed outcome. An unavailable Forge install/service must preserve intent and explain the supported next step; do not invent web/phone editors before they exist.

Maintain a proposed shared capability directory with stable ID, title, source apps, required role, contextual entries, launch destination, runtime/platform support, status source and return behavior. Every supported source app must have at least a hub entry or direct link; public discovery must not disclose private resource names.

## 4. New Blackmask workflow handoff map

The [36-workflow plan](https://github.com/Blackmarket-coa/blackmask/blob/main/docs/black-mask/individual-and-organization-security-plan.md) and [Blackmask software map](https://github.com/Blackmarket-coa/blackmask/blob/main/docs/black-mask/software-map.md) own everyday behavior.

| Blackmask workflow family | Remains in Blackmask | Advanced Forge scope |
| --- | --- | --- |
| Protection profiles / BM-P31 | Preview/apply/reset supported settings and understand actual state | Versioned authoring, compatibility checks, policy-profile packaging |
| Shared records, guests, onboarding/offboarding / BM-P07–BM-P11 | Membership, grants, access review, leave/revoke decisions and actual outcomes | Deployment schema/connector authoring; never administer personal content by assumption |
| Local sharing, intake and project rooms / BM-P14–BM-P18 | Select/redact/review/share and operate authorized workspaces | Build/test supported integrations and templates without real private content |
| Credential/tool permissions / BM-P08, BM-P24 | Authorize selected access and review/revoke it | Scoped connector configuration and references to operator secrets |
| Incident response / BM-P26 | Initiate authorized response steps and see per-service success/pending/failure | Execute only scoped operations on selected owned infrastructure; reviewed diagnostics |
| Recovery/backup / BM-P27–BM-P28 | Choose recipients/key custody, export and understand recovery | Configure server backup targets/jobs and test restores without receiving end-user plaintext/keys |
| Device/physical privacy / BM-P25, BM-P34 | Deliberate companion handoff and accurate platform-specific status | Optional native/build integration work, not blanket phone surveillance |

Blackmask retains Personal versus authorized Space/organization scope and the six Protection & privacy sections. No new primary tab, personal-vault access for administrators, duplicate messenger or secret-bearing Forge project is introduced.

## 5. Data and authority contract

Use explicit delegated, scoped service access. Owning a store does not grant community hosting, organization recovery or vault decryption. Linking an ecosystem account is not permission to correlate pseudonymous activity.

Handoff URLs carry selected resource identifiers and an authenticated short-lived reference, never raw bearer tokens, stream keys, deployment credentials, decrypted Vault records or message bodies. Source/destination services recheck current membership and operation authority. Forge project files, logs, previews and marketplace bundles must not contain user secrets.

A preset is data with an explicit compatible schema; it cannot execute arbitrary hidden code or silently weaken personal settings. Review effective changes before application. Distinguish organization policy from personal preference, and capability support from a saved setting.

Operator secrets/backup credentials are not end-user vault or Matrix keys. The host/backend owns actual deployment state; Forge shows evidence rather than converting a successful job request into a false live/secure badge.

## 6. OSS and engineering placement

The [136-repository privacy/security catalogue](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/product/BLACKOUT_PRIVACY_SECURITY_OSS_CATALOG.md) supplies optional app, companion, server and CI candidates, with archived/restricted holds and licensing scope.

Server-side Anubis/ALTCHA/WAF/host defenses, SOPS/OpenBao operations, restic/Borg jobs, redacted telemetry and release tools belong in authorized engineering/Forge configuration. User-facing protections, recipient review and recovery remain in Blackmask or the consuming app. No blanket challenge over Matrix sync/federation and no server plaintext scan of encrypted chats/vaults.

OSS screening is not integration, certification, release evidence or authorization to install/run tools against user devices or production. Favor existing components and one solution per real gap. Core privacy/recovery/accessibility remains usable without Forge or purchases.

## 7. Delivery map and acceptance

| Stage | Required result |
| --- | --- |
| Capability/surface directory | Each supported Forge capability has a source-app entry, role/runtime gate, status source and return path |
| Contextual handoff | Correct tool and authorized resource; signed-out/denied/unavailable states retain intent; no secrets in URLs/logs |
| Privacy profile/template slice | Author with samples, validate/package, preview/apply in Blackmask, confirm actual scoped state and return |
| Host protection/backup slice | Configure selected owned service, collect health evidence and test an isolated restore; no private key leakage |
| Release slice | Verify actual artifact permissions/compatibility/signature and consume through the canonical marketplace/service |
| Interface migration | Remove duplicate advanced interface only after parity, redirects and complete source-to-Forge-to-source checks pass |

The current implementation/release record stays distinct from this map. No marketplace pricing, commission, existing paid gate or production status is changed here.

## 8. Live participation authoring and setup map — November 28, 2026

**Status:** Planned cross-app requirements, not implemented live effects or a released Forge editor. The [Blackout live participation map](https://github.com/Blackmarket-coa/blackout/blob/14d2db501197f93130cd24a4cf3797739ba902bc/docs/features/BLACKOUT_LIVE_PARTICIPATION_FEATURE_MAP.md) owns LIVE-01 through LIVE-13 and their source/integration status.

| Forge destination | Applicable live capabilities | Forge work | Remains in Blackout or FBM |
| --- | --- | --- | --- |
| Projects | LIVE-01, LIVE-12, LIVE-13 | Authorized stream/project, saved configuration version, compatibility and runtime status references | Blackout owns actual sessions, presence, panel state and replay context |
| Create | LIVE-04–LIVE-08, LIVE-11 | Reusable overlay, alert, perk-board appearance and badge assets; sample-data preview | Hosts choose permitted runtime actions in Blackout; assets cannot create moderation or payment authority |
| Connect | LIVE-05, LIVE-06, LIVE-08 | Scoped event adapters, approved embed origins and mapping to declared effect types; integration dry run | FBM owns captured/refunded payment records; Blackout validates and executes session effects |
| Host | LIVE-01, LIVE-04, LIVE-12, LIVE-13 | Stream source, prepared simulcast destinations, media services, transport diagnostics and supported recording configuration | Ordinary Go live/End, device choices, chat and live moderation remain native Blackout actions |
| Publish | LIVE-06, LIVE-11, LIVE-13 | Versioned templates/assets, permission declarations, compatible host slots, preview and package tests | FBM owns listing, checkout, entitlement and delivery; Blackout applies compatible installed assets |

### Authoring versus operating a live

Timed turns, speak-next queues, opt-in temporary drop/revive seats, goal counters, watch missions, community joining and contributor recognition remain Blackout workflows. Forge may author a compatible configuration or visual template, but is not the live-session control plane. Closing Forge must not stop an event or prevent its host from moderating it. Generic gift/points primitives do not establish complete perk execution.

Place Configure streaming in Forge under Blackout Go live/Stream settings and Customize in Forge under Creator tools/Perks appearance. Preserve the permanent **Forge — Build, customize & host** entry beside Settings and Privacy. Carry the authorized project, intended tool and return destination; recheck access and retain intent through missing-install, sign-in or unsupported-device states.

### Template and event boundary

A live template declares its version, supported layout/slots, assets, required capabilities and configurable options. The Blackout backend retains effect definitions, eligibility, thresholds, limits/cooldowns, host override and action history. An overlay script or arbitrary webhook payload cannot grant a mic, revive a banned member, count a payment or execute an administrative action.

Keep synthetic audience/payment data in previews. Pass references rather than stream keys, bearer tokens, private research, audience identity histories or decrypted Vault content. Signed/validated packaging establishes package integrity, not permission to buy votes, contribution standing or evidence credibility.

Acceptance: author/preview a supported overlay or Perks appearance with samples; publish through the existing FBM path; install into an authorized test room; verify display and allowed event handling; test denied capabilities, expired/revoked grants, replayed events and return navigation. Verify live and recorded modes separately. Runtime policy and settlement tests remain with Blackout and FBM.
## 8. Full Forge session consolidation and competitor backlog

The [product map](PRODUCT_MAP.md) now records the expanded technical/creative scope, all five framework paths and current limitations, migration sources, domain contracts, app surfaces, release blockers, creator journeys, and the complete forty-item research backlog. The [competitor review](docs/COMPETITOR_FEATURE_REVIEW.md) retains official sources and per-feature placement.

| Research family | Feature IDs | Mapped capability |
| --- | --- | --- |
| WordPress Studio / WordPress / WooCommerce | WP1–WP4 | Blueprints, previews, import/export and contextual Open in Forge links |
| Shopify developer platform | SH1–SH4 | Host slots, sample stores, versioned extensions and private/public distribution |
| Coolify | CO1–CO4 | Deployment profiles, isolated previews, operations and recoverable releases |
| Cloudron | CL1–CL4 | Curated service catalog, pre-update backups, clone/migrate and explainable group access |
| Webflow | WF1–WF4 | Visual components, brand/language kits, reviewer comments and staged publishing |
| Replit | RE1–RE4 | Licensed remixing, durable drafts/checkpoints, visual history and one project workspace |
| Roblox Studio / Creator Store | RB1–RB4 | Versioned packs, creative roles, host/device tests and assets inside the editor |
| ToDesktop | TD1–TD4 | Native app settings, install/deep links, release center and update rehearsal |
| Streamlabs | SL1–SL4 | Broadcast kits, destination profiles, clean recordings and replay-to-product workflows |
| n8n | N81–N84 | Visual recipes, reusable sub-recipes, mock inputs and controlled execution retry |

These are included in the planning map, not claimed implemented. Reuse shared components instead of building forty independent systems. Existing privacy/security and 36-workflow mappings above remain intact.

Start with owner-scoped durable drafts and the authenticated app → Forge → app handoff. Then verify authored bytes through upload/package/sign/listing/checkout/entitlement/install using a real theme or declarative widget. Follow with a small blueprint gallery, schema-driven visual editors and previews; then supported hosting/recovery, media integrations, app releases and advanced recipes.

Current limitations remain explicit: the recipe form saves one step and the parallel flag still runs sequentially; iOS generation hands off to external tooling; the readiness matrix is not store submission; first release/licensing/update delivery requires real validation. Blackout's ordinary listing metadata call is not the signed artifact delivery path. No production behavior, pricing or backend ownership changes through this map.

## Ecosystem business and organization gaps — November 28, 2026

The [shared ten-gap register](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md) records source-backed foundations, proposed scope and completion criteria. This section maps Forge's responsibilities; it does not claim the gaps are implemented or verified in production.

**Primary ownership:** [G10](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g10)

| Gap | Capability | Forge responsibility |
| --- | --- | --- |
| [G01](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g01) | Complete merchant accounting | Support: configure supported accounting connections, mappings and advanced automation. |
| [G02](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g02) | Payroll and employee administration | Support: connect/configure supported payroll services; ordinary employer actions stay in FBM. |
| [G03](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g03) | Customer relationships and support | Support: configure authorized lead, contact and messaging sources plus follow-up automation. |
| [G04](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g04) | Collaborative office workspace | Support: install/configure eligible office services, domains, connectors and recovery; private everyday use belongs in Blackmask. |
| [G05](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g05) | Complete retail point of sale | Support: supported POS-device setup and diagnostics; checkout, inventory and payment authority remain in FBM. |
| [G06](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g06) | Regional payments and reconciliation | Support: scoped provider connections/webhooks and diagnostics; no independent payment custody or new settlement authority. |
| [G07](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g07) | Country-specific business administration | Support: author/install versioned country packs and connectors; domain apps enforce their own supported scope. |
| [G08](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g08) | Donor, grant, and nonprofit administration | Support: nonprofit reporting templates and scoped integrations over FBM financial records. |
| [G09](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g09) | Offline forms and field data collection | Support: advanced form/schema authoring, reusable packs and infrastructure; everyday fieldwork stays in Coalition. |
| [G10](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g10) | Existing-software migration and external connectors | Primary: migration/import mappings, dry runs, validation, duplicate detection, resumable runs, reconciliation and diagnostics; domain apps retain authoritative records. |

Keep daily tasks in their owning apps while Forge is closed. Recheck delegated permissions, preserve the return path, and keep secrets/private data out of project files, previews and logs.

Retain one-time enhancement ownership, the established applicable 3% coalition sale-fee direction after processing fees, and the intended self-hosted architecture. Keep existing hosted-storage exceptions and transaction-kind policies explicit; this planning update introduces no new fee or subscription. Close a gap only with an end-to-end workflow and recorded country/device/provider/configuration evidence, not a module name or successful connector request.

## Coliseum research, source intake and creator work — November 29, 2026

[Integration companion](docs/COLISEUM_RESEARCH_AND_CREATOR_INTEGRATION.md) maps source-adapter configuration, technical stream routing, recorded artifacts, overlays/perk templates, native product packaging and authorized security tooling to Forge. [Blackout strategy](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/coliseum/STRATEGY_AND_TOPIC_CATALOG.md) owns the learning/participation experience; [creator-income research](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/research/LIVESTREAM_CREATOR_INCOME_AND_RECORDED_VIDEO.md) supplies pilot hypotheses. Keep normal topic watching, research review, publishing, moderation, access/recovery and commerce in their authoritative apps. No private content, purchased influence or duplicate backend authority is introduced.

## End-to-end local AI selection, development, and optimization

Planned December 21, 2026. IBIS is the first reference project. Forge provides project setup, comparison, and operator review. A runner on the selected host executes isolated jobs, persists evidence, and keeps approved workloads running after Forge closes. IBIS owns its operational assistant and coding workflows. Keep Blackmask, encrypted channels, private Vault content, and their derivatives outside AI inputs.

| Stage | Operator workflow and deliverable |
| --- | --- |
| Define success | Select a role and representative workload. Freeze permitted inputs, baseline, expected behavior, test cases, and acceptance thresholds before comparing candidates. |
| Inspect and select | Inventory CPU topology, RAM, available disk and supported accelerators. Set resource reservations for existing services. Compare model licenses, immutable revisions, formats, quantizations, runtime compatibility and acquisition sizes. Record reproducible acquisition instructions. |
| Baseline | Run candidates in isolated environments against identical inputs. Preserve task outputs, runtime settings, correctness results, retries, elapsed time, memory and CPU use. Report failed and incomplete runs. |
| Develop | Version prompts, approved retrieval sources, tool permissions and worker roles. Progress coding trials from single repairs to dependent changes with repository regression coverage. Keep manual review visible in reported costs. |
| Optimize | Compare core placement, concurrency, context size, quantization and cold versus resident workers. Rank coding profiles by accepted work per hour and per core-hour under the host budget. Evaluate interactive roles on correctness and response latency. |
| Qualify and operate | Exercise cancellation, retry exhaustion, interruption, durable resume, upgrade and rollback. Require explicit operator approval for activation. Export the winning profile, evidence, dependencies and previous configuration. Retire unused weights after evaluation and dependency checks. |

Import prior experiments as versioned test definitions, scripts, manifests, configuration profiles and run receipts. Keep source and lineage with each artifact. Label prepared, mock-tested, host-executed and qualified results distinctly. A narrow component pass is evidence for that workload only.

### First delivery and acceptance

- [ ] Import the IBIS Fedora baseline and staged sequential/parallel development trials. Show previous failures and integrated results alongside the new run.
- [ ] Reproduce a matched comparison under the existing 16-physical-core cap. Verify independent component and integration tests, earlier regressions, elapsed time, retries and resource costs before recommending a profile.
- [ ] Execute the pending multi-wave trial on the actual host, then qualify failure recovery and representative larger repository work. Keep selection separate from production activation.
- [ ] Export and reopen a reproducible profile. Verify local service continuity after closing Forge and rehearse rollback in isolation.
- [ ] Include single-host inspection, baseline, comparison, export and rollback. Candidate one-time enhancements cover scheduled reevaluation, automated parameter sweeps, multi-host comparisons, and organization-specific suites. Offer scoped custom Forge integrations. Set capacity allowances only after measuring operating costs.

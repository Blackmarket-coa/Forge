# BMC competitor feature review

Research date: November 27, 2026.

Scope: all ten competitors previously identified for Forge. This report identifies forty candidate adaptations, four per competitor. They overlap intentionally: repeated patterns are consolidated into a smaller delivery sequence below. These are recommendations and research candidates, not forty approved commitments or claims of implemented BMC behavior.

## Findings

The strongest transferable patterns are reusable project blueprints, visual components, durable drafts, isolated previews, clear extension placement, versioned publishing, recoverable hosting, reusable automations, and a creator marketplace embedded in the authoring workflow.

Forge should author and operate these capabilities. FBM handles commerce and marketplace fulfillment; Blackout handles public/community participation and live sessions; Blackmask houses privacy/security operations and private user experiences. Each applicable app needs a contextual Forge link plus coverage in its permanent Forge hub, as required by the existing scope plan.

These recommendations draw from official product documentation rather than a hands-on comparison of every paid edition. Where a feature is plan-limited or platform-specific, the reusable idea does not imply BMC should adopt the same restriction. The review does not require subscriptions, AI personas, or migration away from self-hosted BMC production.

## 1. WordPress Studio and the WordPress/WooCommerce ecosystem

Verified patterns: declarative Blueprints, temporary shared previews, site import/export, and Open in Studio links that launch a preselected blueprint with an installation fallback. Blueprints can configure software versions, plugins, themes, options, and starter content. Studio previews are hosted copies, not live collaborative editing.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| WP1 | Reusable project blueprints | Combine website templates, app targets, theme, selected services, compatible extensions, and setup steps in a versioned recipe | FBM My Website → Start from a kit; Blackout Community setup → Use a kit; Blackmask Organization setup → Use a profile |
| WP2 | Shareable previews | Publish a temporary preview using synthetic/sample data, access controls, and expiration appropriate to the project | Preview website/theme/overlay links in the relevant app; a creator can show a client before release |
| WP3 | Portable export/import | Export selected project configuration and owned assets, with a dependency list and secret references; import into another environment | Project management → Export / Open in Forge; useful for migration and delivery of commissioned work |
| WP4 | Open in Forge links for templates | Open a specific kit or project action from listings, documentation, or another BMC app; preserve intent through installation/sign-in | Marketplace → Customize in Forge; creator shares a usable starting point rather than setup instructions |

Sources: [Blueprints](https://wordpress.studio/docs/blueprints/), [previews](https://wordpress.studio/docs/preview-sites/), [import/export](https://wordpress.studio/docs/import-export/), [Open in Studio](https://wordpress.studio/docs/blueprints/open-in-wordpress-studio-button/).

## 2. Shopify developer platform

Verified patterns: named extension locations in host interfaces, development stores with demo data, app configurations/extensions released as versions, and different distribution paths for individual merchants and public audiences.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| SH1 | Explicit extension placement | Let creators select supported slots and preview rendering: store panel, profile card, community sidebar, stream overlay, or another documented host surface | Appearance / Enhancements → Customize in Forge; users know where a product will appear before installing it |
| SH2 | Development stores and communities | Create isolated demo environments with sample products, orders, members, and permissions; test events never charge buyers or notify real members | My Website / Community tools → Test setup in Forge |
| SH3 | Versioned extension releases | Bind supported configuration and extension revisions into a release, show compatibility, and retain rollback metadata | Installed enhancements → Manage version in Forge; do not roll back orders/payments with a UI release |
| SH4 | Private, organization, and public distribution | Offer a private client delivery or organization install flow alongside FBM public listing; reuse one package contract | Creator tools → Publish in Forge; supports paid custom work without requiring a public listing |

Sources: [app extensions](https://shopify.dev/docs/apps/build/app-extensions), [development stores](https://shopify.dev/docs/storefronts/themes/tools/development-stores), [distribution](https://shopify.dev/docs/apps/launch/distribution).

## 3. Coolify

Verified patterns: Git/image/Compose deployment controls, separate preview deployments, resource configuration and health controls, scheduled engine-aware backups, and rollback to retained application images. An image rollback does not restore a database or undo an incompatible migration.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| CO1 | Deployment profiles for supported workloads | Connect a repository, image, or Compose definition; validate required values and deploy to an authorized environment | Website / Hosting → Deploy in Forge; reusable for FBM sites, Blackout communities, and supporting services |
| CO2 | Isolated preview environments | Give previews their own configuration, domains, credentials, and disposable data; expire them to control server use | Preview / Review in the app; proposed changes can be checked without touching live workloads |
| CO3 | Project operations view | Show service dependencies, logs, health, restart state, domain/TLS state, and resource usage together | Hosting → Status summary → Diagnose in Forge |
| CO4 | Recovery-aware releases | Schedule supported database and file backups, restore into disposable tests, and distinguish app-image rollback from data recovery | Hosting → Backup status / Open recovery in Forge |

Sources: [application controls](https://coolify.io/docs/applications/configuration/overview), [preview deployments](https://coolify.io/docs/applications/deployments/preview-deployments), [backups](https://coolify.io/docs/databases/backups), [rollbacks](https://coolify.io/docs/applications/deployments/rollbacks).

## 4. Cloudron

Verified patterns: a dashboard/catalog for installing apps, policy-controlled updates with a backup before application updates, cloning/restoration from backups, and user/group access to applications.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| CL1 | Curated service catalog | Offer maintained setup recipes for approved BMC workloads and optional supporting services; explain prerequisites and what will be installed | Hosting → Add a service in Forge; turns a collection of setup documents into a usable workflow |
| CL2 | Backup before supported updates | Coordinate an application-consistent recovery point before updates; stop the update if the required backup fails | Hosting → Updates ready / Manage updates in Forge |
| CL3 | Clone and migrate services | Build a test clone or migrate a service from an explicit recovery source, with a change plan and validation | Hosting → Clone or migrate in Forge; valuable for community operators and setup services |
| CL4 | Explainable organization access | Show which roles/groups grant access to each service; configure delegated operator permissions using BMC identity | Organization settings → Access summary / Configure in Forge; personal permissions remain in the native app |

Sources: [apps](https://docs.cloudron.io/apps/), [updates](https://docs.cloudron.io/updates/), [backups](https://docs.cloudron.io/backups/), [users and groups](https://docs.cloudron.io/user-management/).

## 5. Webflow

Verified patterns: reusable components with editable properties, design variables/localization, comments attached to the design, and staged publishing with change summaries. The documented advanced publishing workflow is restricted to certain Webflow plans; BMC should assess the workflow itself.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| WF1 | Visual component editor | Compose supported product grids, booking blocks, community cards, event panels, and stream embeds; expose only allowed instance properties | FBM My Website / Blackout customization → Edit layout in Forge |
| WF2 | Shared brand and language kits | Reuse colors, type, spacing, media, and localized text across compatible sites, apps, and overlays | Appearance → Select kit; create or edit the kit in Forge |
| WF3 | Review comments on previews | Attach feedback to a page, element, viewport, and version; invite a reviewer without granting deployment rights | Preview → Review / Comment; implement as a scoped collaboration surface, not another general messenger |
| WF4 | Draft-to-staging-to-live publication | Show what changes, who changed it, and which project/environment receives it; approve deployment separately from design editing | Project status → Review changes in Forge |

Sources: [component properties](https://help.webflow.com/hc/en-us/articles/33961219350547-Component-properties), [localized design](https://webflow.com/webflow-way/localization/localize-design-and-assets), [comments](https://help.webflow.com/hc/en-us/articles/33961339882131-Comments), [publishing workflow](https://help.webflow.com/hc/en-us/articles/46651740529811-Publishing-workflow).

## 6. Replit

Verified patterns: remixing an existing app, checkpoint/version history, visual Git controls, and an integrated development/publishing workspace. These patterns do not require making AI assistance mandatory. Development rollback and production database recovery are separate operations.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| RE1 | Remix a permitted project | Create a new project from a licensed kit, preserve attribution/lineage, and request new credentials and resource bindings | Template/product page → Remix in Forge; enables learning and commissioned variations |
| RE2 | Durable autosave and checkpoints | Save creator progress under the authenticated owner and retain useful versions across devices/sessions | Creator prompt → Resume in Forge; fixes loss of unfinished work before expanding editors |
| RE3 | Visual history and restore | Compare configuration/assets/code revisions and recover a selected draft; clearly distinguish local edits, published code, and live data | Project → History in Forge; lowers the cost of experimenting |
| RE4 | One project workspace | Connect editor/preview, test output, service logs, environment status, and publication state | Project card in any app → Open project in Forge; avoid repeated project selection and setup |

Sources: [remix](https://docs.replit.com/features/projects-and-artifacts/remix-an-app), [checkpoints](https://docs.replit.com/features/version-control/checkpoints-and-rollbacks), [version control](https://docs.replit.com/replit-workspace/workspace-features/version-control), [publishing](https://replit.com/deployments).

## 7. Roblox Studio and Creator Store

Verified patterns: reusable packages with configurable instances and controlled updates, collaborator permissions, device emulation/playtesting, and an asset store accessible inside the creation tool. Adapt these as ecosystem creation tools; this does not propose rebuilding a full 3D game engine.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| RB1 | Reusable versioned packs | Group assets/settings/scripts, show dependencies, preserve instance overrides, and let operators pin or deliberately update a package | Enhancements / Coalition kits → Customize or update in Forge |
| RB2 | Creative team roles | Define owner, designer, contributor, tester, reviewer, and publisher access by project; record contributions | Community/creator project → Collaborate in Forge; extend existing communication and identity services |
| RB3 | Host and device simulator | Preview supported screens, roles, and interaction states before publishing a quest, community kit, overlay, or extension | Preview → Test in Forge; real-device and runtime testing still required |
| RB4 | Marketplace within the editor | Browse owned/compatible assets, inspect license and author, try a preview, and insert into a project | Forge Create → Add an asset; FBM remains checkout/entitlement authority and native apps retain purchase/use surfaces |

Sources: [packages](https://create.roblox.com/docs/projects/assets/packages), [collaboration](https://create.roblox.com/docs/projects/collaboration), [Studio](https://create.roblox.com/docs/studio), [Creator Store](https://create.roblox.com/docs/production/creator-store).

## 8. ToDesktop

Verified patterns: web-app packaging with configurable native UI, desktop deep links, distribution links, and controllable auto-updates with local simulation of update events. Desktop capabilities vary by OS/framework; they should not be advertised uniformly across all Forge targets.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| TD1 | Guided native app configuration | Offer supported icons, menus, tray behavior, notifications, window rules, and keyboard shortcuts through framework-aware forms | My Website / Community customization → Build an app in Forge |
| TD2 | App links and download destinations | Generate validated links that open the right installed app or a suitable install page; keep source-app return context | All native Forge surfaces; creator website → Get the app |
| TD3 | Release center for generated apps | Track installer generation, signatures, download locations, versions, and compatibility by OS | Project → Publish in Forge; external store submission is still a separate integration |
| TD4 | Update rehearsal | Simulate available/downloaded/failed/restart events, test signed updates with a real version change, and support explicit release channels | Project → Test release in Forge; complements the existing updater integration rather than counting it as proven |

Sources: [Builder](https://www.todesktop.com/builder), [deep links](https://www.todesktop.com/builder/docs/application/app-protocols-and-deeplinks), [update configuration/simulation](https://www.todesktop.com/builder/docs/releases/configuring-auto-updates), [CLI distribution](https://www.todesktop.com/electron/docs/libraries/cli).

## 9. Streamlabs

Verified patterns: one-click themes/widgets, broadcasting to multiple platforms/custom RTMP, selective sources for stream versus recording, and replay/highlight tools. Some combinations, including selective recording with vertical output, have documented limitations.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| SL1 | Complete broadcast kits | Configure coordinated scenes, overlays, widgets, and branding; export or install into supported OBS/streaming tools | Blackout Go live → Choose a kit / Customize in Forge; designers can sell original kits through FBM |
| SL2 | Saved destination profiles | Configure external destinations, keys, per-destination state, and supported chat/alert integrations | Blackout Go live → Choose profile; technical changes open in Forge |
| SL3 | Separate broadcast and clean recording | Configure which sources appear live, in the archive, or both; preview both outputs | Blackout Stream settings → Configure outputs in Forge; useful for classes, events, and clean paid recordings |
| SL4 | Replay-to-product workflow | Configure replay capture and content export, then attach an owned clip/transcript/resource to a product or post | Blackout finished stream → Create a clip/resource; FBM handles paid delivery; basic clipping remains available in the native app |

Sources: [OBS plugin and widgets](https://streamlabs.com/plugin-for-obs), [selective recording](https://streamlabs.com/content-hub/post/selective-recording-in-streamlabs-desktop), [recording and replays](https://streamlabs.com/content-hub/post/streamlabs-desktop-recording-functionality).

## 10. n8n

Verified patterns: visual workflow composition and data mapping, reusable sub-workflows, development-only pinned/mock data, and execution history with retry. Adopting these interface patterns does not decide which workflow engine BMC should embed or license.

| ID | Candidate for BMC | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| N81 | Visual trigger/condition/action recipes | Offer a guided workflow editor with explicit inputs, authorized services, limits, and understandable steps | Connected services → Automate in Forge; e.g., publish an event notice after an organizer action |
| N82 | Reusable sub-recipes | Create modular, versioned actions that templates can reuse; define input/output schemas | Forge Connect → Recipe library; reduces duplicate integration work |
| N83 | Mocked inputs and dry runs | Test with synthetic products/orders/messages and disabled side effects before enabling a workflow | Automation settings → Test in Forge; avoid using decrypted Vault data or private messages as default fixtures |
| N84 | Execution history and controlled retry | Show each run and failing step, redact sensitive values, and retry with duplicate-event protection | App automation status → Diagnose in Forge; never duplicate payment, fulfillment, or public posting on replay |

Sources: [n8n overview](https://docs.n8n.io/), [mapping](https://docs.n8n.io/data/data-mapping/data-mapping-ui/), [sub-workflows](https://docs.n8n.io/flow-logic/subworkflows/), [mock/pinned data](https://docs.n8n.io/data/data-pinning/), [execution history](https://docs.n8n.io/workflows/executions/all-executions/).

## BMC foundations and gaps checked

This is a focused source check, not an exhaustive absence audit. A feature missing from the checked files may exist elsewhere. No full production workflow was exercised.

| Area | Evidence reviewed | Assessment for these recommendations |
| --- | --- | --- |
| Forge starter templates | `src-tauri/src/backend/extension_scaffold.rs` | Eight templates already exist, including themes, automation recipes, coalition kits, vault items, and privacy tools. Extend these into usable guided kits rather than introducing a duplicate artifact system. |
| Forge extension contract and packaging | `backend/extension_manifest.rs`, `backend/extension_package.rs` | Manifest validation, capabilities, compatibility metadata, deterministic packages, and digests are foundations to reuse. They are not proof of complete visual editors, runtime capability enforcement, or production fulfillment. |
| FBM website setup | `backend/src/shared/site-provisioning.ts` | Template-repository provisioning, domain normalization, callback verification, liveness and timeout handling already exist. Forge should orchestrate this path. Production configuration and end-to-end readiness remain unverified here. |
| Blackout artifact forms | `features/creators/sell/artifactFormRegistry.ts` | Guided artifact fields and mappings already exist. Move/reuse advanced authoring contracts; preserve simple native selling surfaces. |
| Blackout durable product drafts | `features/creators/sell/SellProductWizard.tsx`, creator-economy review | Checked wizard state is held in React component state; owner-scoped durable autosave/resume is a documented gap. Treat draft persistence as a prerequisite for a stronger authoring experience. |
| Blackout-to-FBM product handoff | `packages/api/src/integrations/marketplace/freeblackmarket.ts#createCreatorListing`, creator-economy review | The adapter sends listing metadata and explicitly omits artifact-kind/payload/upload fields. Its comment assigns byte delivery to a separate signed-bundle publish path. Verify and connect the complete path before claiming the ordinary listing call ships a working artifact. |
| Blackout installer | `features/monetization/install/pluginInstaller.ts` | Signed-bundle checks and per-kind handling exist. The source also documents sandbox RPC limits. Keep unsupported code-plugin capabilities disabled until the runtime is verified. |
| Blackmask boundary | Current Forge scope and Blackmask app direction reviewed earlier in this conversation | Personal privacy/security operation belongs in Blackmask. Forge may author profiles and configure infrastructure but must not become a general recipient of decrypted Vault data. This pass did not re-audit every Blackmask implementation. |

Repository sources: [Forge templates](https://github.com/Blackmarket-coa/Forge/blob/c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c/src-tauri/src/backend/extension_scaffold.rs), [manifest](https://github.com/Blackmarket-coa/Forge/blob/c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c/src-tauri/src/backend/extension_manifest.rs), [packaging](https://github.com/Blackmarket-coa/Forge/blob/c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c/src-tauri/src/backend/extension_package.rs), [FBM site provisioning](https://github.com/Blackmarket-coa/free-black-market/blob/f4d62faadd0fbabcea6be03a24aef5f4c47a3be7/backend/src/shared/site-provisioning.ts), [Blackout authoring registry](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/creators/sell/artifactFormRegistry.ts), [wizard](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/creators/sell/SellProductWizard.tsx), [FBM adapter](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/packages/api/src/integrations/marketplace/freeblackmarket.ts), [installer](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/monetization/install/pluginInstaller.ts), [creator-economy gaps](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/docs/product/BLACKOUT_CREATOR_ECONOMY.md).

## Recommended delivery sequence

### First: complete the reusable foundation

1. Owner-scoped autosave/resume for creator drafts and context-preserving Open in Forge handoffs.
2. Connect authoring to actual asset upload/package/sign/publish/entitlement/install; validate one real theme or declarative widget end to end, including redelivery and refund behavior.
3. Formalize supported host slots and capability contracts so creators know where an enhancement works.

Success means a creator starts from a real app surface, leaves and resumes, publishes an actual deliverable, and a buyer can obtain and use it. Listing creation, a successful build, or a payment record alone does not establish the entire journey.

### Next: make creation approachable

4. Launch a small blueprint gallery: local seller site, artist portfolio/shop, community event, livestream kit, and organization privacy profile.
5. Add schema-driven visual editing for existing theme/widget/kit kinds, preview with mock data, and reviewer links.
6. Offer licensed remixing and asset insertion from the FBM purchase library; show author, license, dependencies, supported host versions, and whether a component is modified.

Begin with reusable components and configuration forms. A full unconstrained visual website editor, real-time multiplayer editor, and 3D world engine are separate large investments and are not needed for the first useful workflow.

### Then: operate and distribute reliably

7. Add supported deployment profiles with health/status and separate app/data recovery plans; include backup-before-update and periodic restore drills.
8. Unify existing streaming configuration, kit application, external embeds, and clean recording through supported OBS/media integrations.
9. Add app release rehearsals, validated install/deep links, and tested signed updates for generated apps.
10. Expand automation authoring with dry runs, reusable steps, execution history, and controlled retry.

This sequence is a priority judgment about dependency and user value, not a delivery-time estimate. Hosting recipes should keep workloads on the intended self-hosted architecture. Previews, media processing, and backups need explicit capacity limits rather than an unlimited-hosting promise.

## Concrete BMC workflows this enables

- A cottage-food seller chooses a starter kit, previews a site with sample products, connects the real FBM catalog, and publishes. They continue handling products/orders in FBM.
- An artist designs a coordinated theme/overlay/icon kit, tries it in supported host previews, publishes a signed product through FBM, and offers a separately scoped custom setup service.
- A community organizer starts from an event/community kit, assigns a designer and reviewer, sets up streaming destinations, and goes live from Blackout using the saved profile.
- A technical operator deploys an approved community stack, checks service health, rehearses recovery, and provides a defined setup/migration service without receiving members' private Vault contents.
- A creator turns an owned recording into a clean replay and a separate paid resource pack. The original audience/access rules stay intact, and media rights are confirmed before publication.
- An organization authors a reusable security profile in Forge and applies/manages its supported protections in Blackmask. Technical setup and daily protection remain separate tasks.

## Product and technical constraints

- Every candidate implemented for an app needs at least a Forge hub entry there; use contextual links where the current task supplies meaningful project context.
- Keep ordinary browsing, buying, selling, posting, going live, messaging, and privacy controls in the relevant native apps.
- Preserve flat 3% coalition commission and processing-fees-first treatment. Do not add a second Forge fee to the same marketplace sale merely because a product was authored there.
- Keep optional native enhancements and creator assets compatible with the one-time-purchase direction. Hosting/storage/compute capacity must have explicit terms. No subscription tier or fee change is approved by this research.
- User privacy/security operations consolidate in Blackmask; Forge authoring and operational controls do not override the Vault lock or essential security access.
- Use synthetic fixtures by default. Project cloning, remixing, exported templates, and preview links must exclude secrets, real orders, private membership data, and private messages unless explicitly and appropriately scoped.
- Display actual capability and compatibility; a starter privacy template is not evidence of effective protection, and a code-plugin manifest is not evidence its host APIs are implemented.
- Reuse existing services and contracts. Evaluate adapters to existing deployment/streaming/workflow engines before independently rebuilding them. Any actual third-party software integration requires a separate compatibility and license review; this report recommends product patterns, not automatic code reuse.

## Evidence limitations

Official documentation can describe features behind particular plans, releases, or platform constraints. This review verifies the cited feature patterns and maps them to BMC; it does not certify those vendors' operational reliability or assert BMC has feature parity. No competitor account was created, no paid product was purchased, and no BMC deployment or application code was changed.


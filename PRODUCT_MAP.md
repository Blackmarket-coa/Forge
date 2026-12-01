# Forge Product Map — BMC Technical and Creative Workspace

Recorded: November 27, 2026

**Updated:** November 27, 2026 — complete session consolidation.

**Status:** Product map and implementation backlog. The expanded role, cross-app entry surfaces, migration boundaries, competitor comparisons, and all forty researched adaptations are included for planning. Source-backed foundations, planned consolidation, and unverified release behavior remain distinct. No application feature has been moved or deployed by this document update.

**Companion:** [Competitor feature review](docs/COMPETITOR_FEATURE_REVIEW.md). This product map is the planning reference; the review retains the research provenance. 

## Session decisions and scope

- Forge houses complex technical work, customization, infrastructure setup, and the creation tools used by technical creators and artists throughout BMC.
- Consolidate relevant FBM website launch/connect tools, Blackout self-hosting and broadcast setup, and advanced ecosystem authoring into Forge.
- Keep a permanent Forge entry beside Settings and Privacy in FBM, Blackout, and Blackmask, plus task-specific links. Every supported capability needs a surface or at least a link in each applicable app.
- Preserve everyday actions in those apps: manage orders, post, go live, apply a theme, choose a saved profile, message, and use privacy controls.
- Blackmask remains the security/privacy experience. Forge authors reusable profiles and manages technical configuration without gaining general access to private messages, decrypted records, or Vault keys.
- Reuse current domain backends, shared identity, commerce entitlements, and communication services. Forge is the advanced workspace and orchestration layer; services continue running when Forge closes.
- Incorporate all forty competitor-derived adaptations as mapped backlog items with dependencies and evidence limits. Inclusion is not an implementation claim, delivery deadline, new price, or decision to embed a particular competitor's software.

## Product definition

Forge is the BMC workspace for complex tasks, customization, infrastructure operations, and technical creators and artists. It houses the tools used to build, connect, customize, package, publish, host, and maintain experiences across FBM, Blackout, and Blackmask.

The everyday apps emphasize participation and finished results. Forge emphasizes making and operating those results. Visual creators should be able to use guided forms, templates, asset import, and previews; code and terminal access are advanced options rather than prerequisites.

This expands Forge beyond its existing website-to-app and extension packaging scope. A creator's project can contain a website, mobile and desktop apps, a stream, community services, and digital enhancements connected to the same BMC accounts.

## Ownership rule

Move advanced authoring and operational interfaces into Forge. Keep everyday actions in the app where people use their results. Keep authoritative backend services with their current domain owners, exposed to Forge through authenticated APIs.

| Product | Primary responsibility |
| --- | --- |
| FBM | Commerce: products, inventory, orders, checkout, sellers, listings, entitlements, and payouts |
| Blackout | Publishing, audiences, communities, Coalition, Coliseum, and live participation |
| Blackmask | Security/privacy experience for individuals and organizations; private conversations, Spaces, Vault, identities, and runtime protections |
| Forge | Building, advanced customization, integration setup, infrastructure operations, packaging, and technical publishing |

Examples: create a theme in Forge and apply it in Blackout; configure a streaming destination in Forge and choose it when going live in Blackout; build a store website in Forge and manage orders in FBM.

## Product capability map

Status vocabulary: **Foundation** = inspected source provides a relevant primitive; **Consolidate** = an existing app surface is to be rehomed/integrated; **Build** = a planned Forge capability; **Verify** = production/device or full workflow evidence is still required. A single module can have more than one status.

| Module | Product scope | Existing foundation / next work | App connection |
| --- | --- | --- | --- |
| Projects and environments | Sites, apps, communities, streams, extensions, roles, drafts, history, linked resources | Foundation: projects/workspaces and local state. Build: cross-service project references, durable drafts, collaboration, environment separation | App project/status card → exact Forge project |
| Websites and commerce embeds | Seller sites, portfolios, templates, domains, component layout, FBM Connect, previews | Consolidate FBM Launch/Connect; Build guided component editing and preview publication; Verify deployment and checkout | FBM My Website; supported Blackout creator/community sites |
| Multi-platform apps | Website wrappers, framework targets, native settings, installers, release/update workflows | Foundation: five adapters. Build framework-aware native options and release rehearsal; Verify each OS/device | My Website / organization customization → Build an app |
| Visual creation and brand kits | Themes, colors/type/spacing, layouts, icons, overlays, reusable components, localized content | Foundation: template assets and existing host forms. Build visual editors, shared properties, review comments | Appearance / creator tools → Customize in Forge |
| Extensions and creator products | Widgets, declarative/code plugins, assets, sounds, cosmetics, templates, compatibility, package/sign/publish | Foundation: manifest/semver/digests and FBM publish client. Consolidate Blackout authoring; Verify payload delivery and host runtime | Enhancements / marketplace → Create, customize, or manage version |
| Community/game kits | Community structure, roles, quest/learning packs, original game/companion assets, reusable packages | Foundation: coalition-kit template. Build appropriate editors, package dependencies and simulation; Verify host consumption | Coalition/community customization; compatible Spaces templates |
| Streaming and external embeds | Owncast/OBS setup, scene kits, simulcast, keys, player/chat embeds, separate live/archive outputs | Consolidate Blackout setup and existing runtime APIs. Build complete external-origin embed and output workflows | Blackout Go live / Share / Community settings |
| Automation and integration | APIs, webhooks, RSS/custom connections, recipes, reusable actions, test fixtures, execution diagnostics | Foundation: automation template and existing connectors. Build visual authoring and controlled replay | Connected services / app automation status |
| Hosting and maintenance | Deployments, domains/TLS, supported services, federation, health/logs, limits, upgrades | Consolidate self-host blueprint. Build real operations adapters and service catalog; Verify actual workload health | Authorized Hosting/Organization settings |
| Recovery and migration | Backups, restore drills, clone/migrate, app rollback, separate data recovery | Build supported application-consistent workflows; preserve intended self-hosted architecture | Hosting status → Recovery in Forge |
| Privacy/security configuration | Privacy profiles, secure-record templates, deployment policies, scoped integrations | Foundation: privacy-tool/vault-item templates. Build compatible profile tools; runtime protections and Vault authorization remain Blackmask responsibilities | Blackmask Protection & privacy / Vault templates; contextual app Privacy links |
| Marketplace and delivery | Owned asset library, licensed insertion/remix, public/private/organization releases, versioned entitlement/install | Foundation: FBM registry and signed bundle path. Verify complete producer-to-buyer chain and revocation/refund semantics | FBM owns listing/checkout/settlement; each host owns actual use |
| Preview, test, and review | Synthetic dev stores, role/device simulations, shareable previews, checkpoints and publication diffs | Build cross-host tooling; no real charges or private-data copying by default | Preview/reviewer links preserve app and project context |

## Existing Forge baseline and limitations

The session reviewed Forge master at `c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c` (latest reviewed commit dated September 25, 2026). This records source scope, not a new audit of production.

| Area | Inspected baseline | Limit to preserve in the map |
| --- | --- | --- |
| Architecture | Tauri v2/Rust backend, React 17/TypeScript 4.4/Create React App frontend; 40 registered IPC commands | Frontend modernization is queued; no browser-only production Forge editor was established |
| Local project management | Registration/scanning, framework detection, Git branch/dirty state, workspaces, configuration forms/JSON, validation, diffs, backups | Cross-app projects and delegated infrastructure operations are expansion work |
| Build execution | Framework commands, streamed process output, process termination, environment checks, installers/artifact collection, build history | Installer production depends on the appropriate toolchain and OS; artifacts alone do not certify freshness or readiness |
| Build recipes | Presets, timeline/results, sequential orchestration | The parallel flag currently does not create actual concurrent builds; the recipe form saves one step |
| Release readiness | Workspace/platform matrix of config, tools, and local artifact presence | It is not app-store submission or a full deployment proof |
| Extension creation | Eight templates, manifest/capability validation, compatibility/semver, deterministic packages, SHA-256 digests | Templates are starting files; full visual authoring and host capabilities still need work |
| Registry publishing | FBM listing create/update/publish client and registry browsing; FBM signs at publish | Requires configured API/account access. Asset-carrying bundles currently need author-provided public hosting; manifests need no separate blob |
| Commercial access | Free/Pro/Team definitions, two-project Free UI limit, paid UI features, backend checks for publishing/browsing, Keygen and cached offline validation | Team is not proof of shared collaboration. Current gates are evidence, not automatic approval of future pricing or creator access restrictions |
| Releases and updates | Updater integration, signed release workflow, latest reviewed commit CI success | No published GitHub releases were found during the session; first installer, configured licensing, and real update cycle remain unverified |
| Legacy contract cleanup | Manifest vocabulary still accepts legacy AI-persona entries | Retire new AI-persona authoring/sales consistently; preserve historic purchase records and user-managed privacy identities |

### Supported framework outputs

| Framework | Current scope | Boundary |
| --- | --- | --- |
| Tauri | Live-website desktop wrapper; macOS/Linux/Windows installer targets | OS/toolchain-specific builds; not automatic conversion into native screens |
| Electron | Live-website Chromium desktop wrapper and installers | Native settings and distribution still need per-platform verification |
| Capacitor | Website mobile shell; Android APK/AAB; iOS project handoff | Signing/store readiness and Xcode completion remain external steps |
| React Native + Expo | WebView shell, Expo preview, Android test APK, iOS project generation | Not a generated native-screen application; store build handoff remains |
| PWA | Manifest, service worker, icons, instructions packaged as ZIP | Upload/integrate the kit on the website; not a complete hosted deployment |

### Existing extension templates

Blank manifest plugin; Featured Vendor Widget; pinned navigation panel; theme; automation recipe; coalition kit; vault item; privacy tool. Declarative manifests, executable code, asset packs, and security profiles must retain distinct capability and delivery rules. A privacy template is not evidence that a protection is enforced.

## Migration map

| Existing source or feature | Forge responsibility | Everyday app experience |
| --- | --- | --- |
| FBM My Website: Launch | Site templates, provisioning controls, domain and deployment setup, customization, diagnostics | Website address, status, Open website, and Create/Edit in Forge |
| FBM My Website: Connect | Commerce component composition, embed previews/snippets, domain allowlists, SDK setup, credential configuration | Connected-site status and normal commerce operations |
| FBM Creator Studio | Custom webhook/RSS integration setup and other advanced connector controls | Creator links, attribution, campaigns, earnings, and payouts |
| Blackout self-host wizard | Import and improve Compose generation; server setup, deployment checks, upgrades, backups, restore, and federation administration | Join/use the community; authorized status summary and Manage hosting in Forge |
| Blackout simulcast settings | RTMP destination setup, credential rotation, Owncast configuration, routing, and runtime diagnostics | Go live, choose a prepared destination profile, end stream, and see failures |
| External website streaming | Design player/chat embeds, configure approved origins and public/private access, test placement and delivery | Share/embed shortcut for an already configured experience |
| Blackout Creator Studio | Advanced artifact authoring, manifests, code, assets, permissions, compatibility tests, packaging, and publishing | Browse/buy/apply enhancements; manage published content and earnings |
| Blackmask customization | Author privacy presets, secure-record templates, organization deployment profiles, integrations, and compatible enhancements | Enable protections, select a profile, manage identities, chat, and unlock/use Vault |
| Existing Forge projects | Preserve app creation, framework targets, environment checks, builds, configuration editing, artifacts, and release readiness | Open installed or hosted results |

This map splits mixed screens by task rather than moving every screen carrying the word “creator” or “settings.” Uploading art, posting content, selling a digital product, going live, and changing a personal preference remain available in the relevant everyday app.

## Evidence from current repositories

### FBM

Reviewed commit: `f4d62faadd0fbabcea6be03a24aef5f4c47a3be7`.

- `vendor-panel/src/routes/my-website/my-website.tsx` exposes Connect and Launch.
- `backend/src/shared/site-provisioning.ts` implements GitHub-template repository generation and configure-workflow dispatch. It also contains domain normalization, deploy-callback verification, liveness checks, and a provisioning timeout. Provisioning requires deployment configuration; source presence is not proof it works on the production server.
- `vendor-panel/src/routes/my-website/components/connect-panel.tsx` combines component selection, previews, snippets, domain setup, keys, and SDK examples. Components cover products, digital products, services, events, reviews, bookings, profile headers, and chat.
- `vendor-panel/src/routes/creator-studio/creator-studio.tsx` mixes technical connector configuration with ordinary creator commerce and earnings. Extract the former and preserve the latter.

Sources: [My Website](https://github.com/Blackmarket-coa/free-black-market/blob/f4d62faadd0fbabcea6be03a24aef5f4c47a3be7/vendor-panel/src/routes/my-website/my-website.tsx), [provisioning](https://github.com/Blackmarket-coa/free-black-market/blob/f4d62faadd0fbabcea6be03a24aef5f4c47a3be7/backend/src/shared/site-provisioning.ts), [Connect](https://github.com/Blackmarket-coa/free-black-market/blob/f4d62faadd0fbabcea6be03a24aef5f4c47a3be7/vendor-panel/src/routes/my-website/components/connect-panel.tsx).

### Blackout

Reviewed commit: `b1a373ebb7cab5d6e75220764640d68c2e7dcb35`.

- `features/federation-selfhost/SelfHostWizard.tsx` generates downloadable Compose YAML from community, domain, admin, federation, and optional Owncast inputs. It is a blueprint generator, not a demonstrated remote deployment manager.
- `features/federation-selfhost/composeTemplate.ts` defines PostgreSQL, Synapse, media repository, and optional Owncast services. Its comments/tests do not establish that a generated stack boots or that federation choices are fully enforced.
- `features/settings/simulcast-destinations/SimulcastDestinations.tsx` configures external RTMP destinations and exposes runtime state.
- `packages/api/src/services/rtmpFanoutWorker.ts` supervises ffmpeg forwarding from an Owncast HLS input to RTMP destinations, with restart/error state. The source notes an MVP global input override; a multi-creator deployment needs creator-specific source handling.
- `features/settings/creator-studio/CreatorStudio.tsx` authors themes, plugins, and asset packs and includes listings/payout surfaces. This overlaps directly with Forge's extension tools.
- `features/streams/EmbeddedDenChat.tsx` embeds authenticated Matrix chat beside a livestream inside Blackout. This is not proof of a complete external website embed product. External player/chat packaging and origin/auth behavior require separate verification and implementation.

Sources: [self-host wizard](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/federation-selfhost/SelfHostWizard.tsx), [simulcast settings](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/settings/simulcast-destinations/SimulcastDestinations.tsx), [fan-out worker](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/packages/api/src/services/rtmpFanoutWorker.ts), [Creator Studio](https://github.com/Blackmarket-coa/blackout/blob/b1a373ebb7cab5d6e75220764640d68c2e7dcb35/apps/blackout-client/src/app/features/settings/creator-studio/CreatorStudio.tsx).

### Blackmask

Reviewed commit: `70fe78b0e8e902c3973ece46ae88889cbf98b506`.

The app plan defines Chats, Spaces, and Vault and reuses Blackout communications infrastructure. Feature documentation describes personal privacy controls and local processing. These belong in the user's everyday Blackmask experience. Forge should configure infrastructure and author reusable assets without gaining blanket access to decrypted conversations or Vault content.

Sources: [app plan](https://github.com/Blackmarket-coa/blackmask/blob/70fe78b0e8e902c3973ece46ae88889cbf98b506/docs/black-mask/app-plan.md), [features](https://github.com/Blackmarket-coa/blackmask/blob/70fe78b0e8e902c3973ece46ae88889cbf98b506/docs/black-mask/features.md).

### Forge foundation

Reviewed commit: `c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c`.

Forge already has five framework adapters, projects/workspaces, configuration editing, process execution, artifacts/history, release readiness, and extension scaffold/validate/package/publish/browse. Build on these capabilities. The existing eight extension templates include themes, automation recipes, coalition kits, vault items, and privacy tools. FBM signs marketplace distributions; Forge does not hold marketplace signing keys.

Sources: [command registration](https://github.com/Blackmarket-coa/Forge/blob/c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c/src-tauri/src/lib.rs), [extension templates](https://github.com/Blackmarket-coa/Forge/blob/c2318d1df8c04146a1ed9471c5cbdf67ca1fb74c/src-tauri/src/backend/extension_scaffold.rs).

## Forge navigation — target product map

Use five top-level destinations and show tools relevant to the selected project:

1. **Projects** — connected sites, apps, communities, streams, environments, and project status.
2. **Create** — websites, themes, visual assets, overlays, widgets, templates, community/game packs, privacy presets, and extensions. Some are expansion proposals, not existing editors.
3. **Connect** — FBM components, embeds, external services, APIs, webhooks, and automation setup.
4. **Host** — server deployment, domains/TLS, federation, media/streaming services, updates, backups, restore, and logs.
5. **Publish** — website deployment, app installers, marketplace packages, versions, compatibility, and release checks.

Each project should support an appropriate workflow such as Draft → Preview → Test → Publish → Maintain. Avoid requiring every kind of project to pass through irrelevant steps.

## Forge access surfaces in every app

Direction added November 27, 2026: every Forge capability supporting another BMC app must have a discoverable surface in that app, or at minimum a clearly labeled link. Consolidation into Forge must not make features disappear from the place users expect to find them.

### Permanent entry point

FBM, Blackout, and Blackmask each get a persistent **Forge** entry beside Settings and Privacy in their account/sidebar menu, with the same icon and placement pattern across desktop and mobile. Supporting copy: **Build, customize & host**. It does not require a new primary feed tab.

The entry opens a lightweight, app-native Forge hub. Show the connected projects and available tools relevant to that app, plus a route to all Forge tools. Include search and links to current projects, drafts, deployment status, and published results where those resources exist. Use plain task names such as Website, Stream setup, Themes, and Hosting rather than requiring people to understand internal modules.

### Contextual entry points and coverage

The persistent entry is the minimum discoverability guarantee. Add contextual links where a user's current task supplies a useful starting point:

| Forge capability | FBM surface | Blackout surface | Blackmask surface | Handoff action |
| --- | --- | --- | --- | --- |
| Website creation, launch, customization | My Website / store profile | Creator or community website, when supported | Organization website, when supported | Create/Edit website in Forge |
| Website commerce connections | My Website / connected sites | Commerce widgets in creator/community pages | Relevant connected services, when supported | Connect a website in Forge |
| Mobile and desktop app packaging | My Website / store customization | Community customization | Organization customization | Build an app in Forge |
| Themes, visual assets, and layout customization | Store appearance | Appearance / profile / community appearance | Appearance / Space customization | Customize in Forge |
| Plugins, widgets, and asset packs | Enhancements / digital products | Enhancements / Creator tools | Enhancements, for compatible kinds | Create in Forge |
| Community and game kits | Relevant community/market activity configuration | Coalition / community setup | Space templates, for compatible kinds | Build a kit in Forge |
| Stream hosting, sources, and simulcast | Seller live-event setup, when supported | Go live / stream settings | Space broadcast setup, when supported | Configure streaming in Forge |
| External player/chat embeds | Website / event sharing, when supported | Stream sharing / community sharing | Space sharing, only for explicitly supported access models | Set up an embed in Forge |
| Server setup, federation, and domains | Authorized hosting/connected-service settings | Community settings / Hosting | Organization settings / Hosting | Manage hosting in Forge |
| Integrations, APIs, webhooks, and automations | Connected services | Integrations / Creator tools | Integrations, within supported privacy boundaries | Configure in Forge |
| Privacy profiles and secure-record templates | Relevant organization/security tools | Privacy / organization tools | Privacy / Vault template selection | Create a profile/template in Forge |
| Builds, releases, diagnostics, backups, and maintenance | Website/project status | Hosting/stream/project status | Hosting/project status | Open the relevant Forge project tool |

“When supported” identifies proposed integrations rather than claiming existing functionality. A tool without a natural contextual placement remains discoverable from the app's Forge hub. Do not invent an integration just to populate every table cell.

### What an in-app surface contains

Use a compact card or row: recognizable task name, current result/status when available, and one primary action. Examples: **My Website — Live — Edit in Forge**; **Streaming — 2 destinations configured — Configure in Forge**; **Privacy profiles — Custom profile active — Edit in Forge**. These are illustrative states, not current deployment claims.

Keep everyday controls beside these links: open website, go live, apply an installed theme, select a saved profile, and view a result. Technical setup opens in Forge. A lightweight hub is a launcher/status surface; it does not duplicate the full editor.

### Context-preserving handoff

- Open the specific Forge tool with the source app and authorized store, community, Space, website, or project already selected. A generic Forge homepage link alone is insufficient where task context exists.
- Preserve the intended action and any explicitly saved draft. Do not move unsaved text or private content across apps silently.
- Provide a clear Back to FBM, Back to Blackout, or Back to Blackmask destination. Refresh the originating status after completion, or on return when push updates are unavailable.
- Use the installed Forge app where supported. Otherwise use a verified web destination for tools available on the web, or show an install/desktop-required page that preserves the task for resumption. Do not claim a web editor exists before it is implemented.
- Handle signed-out, disconnected, unavailable-service, unsupported-device, and insufficient-permission states with a useful next action. Never send a user to a dead link or silently drop context.
- Carry identifiers and an authenticated handoff reference, never raw bearer tokens, stream keys, deployment secrets, or decrypted Vault records in URLs. The destination rechecks authorization.
- Author-only and server-operator controls respect the user's role. General discovery may explain a capability, but cannot expose restricted resource names or grant access.

### Shared capability directory

Maintain one shared descriptor for each Forge tool: stable tool ID, plain-language title, supported source apps, required role, contextual entry points, launch destination, supported device/runtime, status source, and return behavior. This is a proposed integration contract, not an existing implementation.

Generate or validate the app hub entries against that directory so a newly added Forge tool cannot become invisible in the apps it supports. Search should recognize ordinary terms such as website, host, stream, theme, embed, and plugin.

### Surface acceptance criteria

- Every Forge capability declares all apps it supports and has at least a hub entry or direct link in each one.
- Frequently used or context-specific capabilities also have a link at the relevant app screen.
- Users can find Forge from the same account/navigation area as Settings and Privacy on mobile and desktop.
- Handoffs reach the intended tool and authorized resource; returning reaches the correct app context.
- Existing everyday actions stay usable without opening Forge.
- Missing installations and unavailable tools preserve intent and explain the next step.
- Migrated advanced routes retain redirects or explicit replacement links until the new path is verified.
- Verify the complete handoff and return flow for each supported app, including role restrictions and unavailable-device behavior, before removing its prior interface.

## Technical boundaries

- Forge owns advanced interfaces and orchestration. FBM remains the commerce/registry authority; Blackout remains the communication/community service owner; Blackmask retains its vault boundary.
- Reuse API contracts and narrowly scoped adapters rather than copying backend business logic into Forge.
- Support the intended self-hosted BMC production architecture. Do not make a cloud migration a prerequisite.
- A deployed website, stream, or community must continue operating while Forge is closed.
- Use shared login and delegated, scoped service access; owning a store does not automatically grant community/server administration or vault access.
- Keep remote jobs on the selected server or execution service; Forge displays and controls them through authenticated interfaces. Do not expose arbitrary unauthenticated shell execution.
- Prefer references to secrets and explicit access grants. Project files, exports, previews, logs, and marketplace bundles must not contain deployment secrets or decrypted Vault data.
- Blackmask consolidates privacy/security operations, with relevant controls and links in the everyday apps. Advanced authoring/setup lives in Forge; essential protection must not depend on installing Forge.
- Preserve existing commerce and entitlement rules. Rehoming a feature does not by itself authorize pricing changes. Review Forge's current Pro gates separately against the creator participation goal.
- Eliminate stale AI-persona product entries during contract alignment; keep user-managed privacy identities distinct from synthetic AI personas.

## Migration sequence and acceptance criteria

### 1. Establish shared projects and handoffs

Inventory the exact advanced routes and API contracts. Add a project model capable of referencing sites, app targets, communities, streaming resources, and extensions. Establish the shared capability directory, permanent Forge hubs, and contextual surfaces specified above. Define authenticated, context-preserving Open in Forge links with a clear fallback when Forge is unavailable.

Acceptance: a user starts from their seller/community context, reaches the correct Forge project without re-entering identifiers, and returns to the correct app. Access checks reject unrelated resources.

### 2. Consolidate website creation and connection

Bring FBM Launch/Connect setup into Forge, reuse the existing provisioning and commerce APIs, and connect the result to Forge's app wrapper flow. Improve provisioning validation and status rather than treating workflow dispatch as a successful launch.

Acceptance: create or connect a website, verify its live status, complete a commerce transaction through FBM, and generate an app target. FBM presents a concise website card.

### 3. Consolidate server and streaming setup

Bring Blackout's blueprint generator and advanced simulcast setup into Forge. Add real deployment/health validation, creator-specific media source handling, and a separately verified external website embed flow. Keep live session controls in Blackout.

Acceptance: provision a test environment, verify community service health, restore from backup, and broadcast to an approved external destination. Verify private/public embed behavior on an actual separate origin.

### 4. Consolidate advanced creator tools

Unify Forge packaging with Blackout's artifact authoring contract. Add guided visual creation and asset previews. Keep simple uploads and marketplace use in the everyday apps. Separate authoring, listing management, and payouts rather than moving them as one block.

Acceptance: author an enhancement in Forge, publish through FBM, obtain its entitlement, and use it in a compatible host. Validate versions, permissions, package hashes, and author-hosted asset delivery.

### 5. Add Blackmask deployment and customization tools

Add safe template/profile authoring and operational configuration through explicit APIs. Preserve Blackmask's separately locked Vault and personal protection controls.

Acceptance: an authorized user deploys or configures a test environment and applies a reusable profile without exporting vault keys or decrypted records into Forge.

### 6. Simplify and retire duplicate interfaces

Replace advanced screens in FBM, Blackout, and Blackmask only after the corresponding Forge path has working feature parity and handoffs. Keep redirects, useful status, and a repair path during transition.

Acceptance: normal shopping, selling, publishing, going live, messaging, and privacy tasks require fewer steps; technical creators can complete advanced tasks in Forge; existing content, links, permissions, and entitlements still work.

## Competitive positioning and complete feature backlog

The closest ecosystem comparisons are WordPress Studio/WordPress/WooCommerce and Shopify's developer platform; Coolify and Cloudron are the closest hosting comparisons. ToDesktop is the most direct comparison to Forge's existing website-to-desktop workflow. Webflow, Replit, Roblox Studio, Streamlabs, and n8n contribute additional creation, marketplace, media, and automation patterns.

The following forty IDs are now included in the product map. They overlap and should be delivered through shared modules rather than forty isolated subsystems. They are planned adaptations, not promises of vendor parity or decisions to copy or embed proprietary/restricted code. Sources are retained from the session's official-documentation review; product plans and platform limits can differ.

### 1. WordPress Studio and the WordPress/WooCommerce ecosystem

Verified patterns: declarative Blueprints, temporary shared previews, site import/export, and Open in Studio links that launch a preselected blueprint with an installation fallback. Blueprints can configure software versions, plugins, themes, options, and starter content. Studio previews are hosted copies, not live collaborative editing.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| WP1 | Reusable project blueprints | Combine website templates, app targets, theme, selected services, compatible extensions, and setup steps in a versioned recipe | FBM My Website → Start from a kit; Blackout Community setup → Use a kit; Blackmask Organization setup → Use a profile |
| WP2 | Shareable previews | Publish a temporary preview using synthetic/sample data, access controls, and expiration appropriate to the project | Preview website/theme/overlay links in the relevant app; a creator can show a client before release |
| WP3 | Portable export/import | Export selected project configuration and owned assets, with a dependency list and secret references; import into another environment | Project management → Export / Open in Forge; useful for migration and delivery of commissioned work |
| WP4 | Open in Forge links for templates | Open a specific kit or project action from listings, documentation, or another BMC app; preserve intent through installation/sign-in | Marketplace → Customize in Forge; creator shares a usable starting point rather than setup instructions |

Sources: [Blueprints](https://wordpress.studio/docs/blueprints/), [previews](https://wordpress.studio/docs/preview-sites/), [import/export](https://wordpress.studio/docs/import-export/), [Open in Studio](https://wordpress.studio/docs/blueprints/open-in-wordpress-studio-button/).

### 2. Shopify developer platform

Verified patterns: named extension locations in host interfaces, development stores with demo data, app configurations/extensions released as versions, and different distribution paths for individual merchants and public audiences.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| SH1 | Explicit extension placement | Let creators select supported slots and preview rendering: store panel, profile card, community sidebar, stream overlay, or another documented host surface | Appearance / Enhancements → Customize in Forge; users know where a product will appear before installing it |
| SH2 | Development stores and communities | Create isolated demo environments with sample products, orders, members, and permissions; test events never charge buyers or notify real members | My Website / Community tools → Test setup in Forge |
| SH3 | Versioned extension releases | Bind supported configuration and extension revisions into a release, show compatibility, and retain rollback metadata | Installed enhancements → Manage version in Forge; do not roll back orders/payments with a UI release |
| SH4 | Private, organization, and public distribution | Offer a private client delivery or organization install flow alongside FBM public listing; reuse one package contract | Creator tools → Publish in Forge; supports paid custom work without requiring a public listing |

Sources: [app extensions](https://shopify.dev/docs/apps/build/app-extensions), [development stores](https://shopify.dev/docs/storefronts/themes/tools/development-stores), [distribution](https://shopify.dev/docs/apps/launch/distribution).

### 3. Coolify

Verified patterns: Git/image/Compose deployment controls, separate preview deployments, resource configuration and health controls, scheduled engine-aware backups, and rollback to retained application images. An image rollback does not restore a database or undo an incompatible migration.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| CO1 | Deployment profiles for supported workloads | Connect a repository, image, or Compose definition; validate required values and deploy to an authorized environment | Website / Hosting → Deploy in Forge; reusable for FBM sites, Blackout communities, and supporting services |
| CO2 | Isolated preview environments | Give previews their own configuration, domains, credentials, and disposable data; expire them to control server use | Preview / Review in the app; proposed changes can be checked without touching live workloads |
| CO3 | Project operations view | Show service dependencies, logs, health, restart state, domain/TLS state, and resource usage together | Hosting → Status summary → Diagnose in Forge |
| CO4 | Recovery-aware releases | Schedule supported database and file backups, restore into disposable tests, and distinguish app-image rollback from data recovery | Hosting → Backup status / Open recovery in Forge |

Sources: [application controls](https://coolify.io/docs/applications/configuration/overview), [preview deployments](https://coolify.io/docs/applications/deployments/preview-deployments), [backups](https://coolify.io/docs/databases/backups), [rollbacks](https://coolify.io/docs/applications/deployments/rollbacks).

### 4. Cloudron

Verified patterns: a dashboard/catalog for installing apps, policy-controlled updates with a backup before application updates, cloning/restoration from backups, and user/group access to applications.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| CL1 | Curated service catalog | Offer maintained setup recipes for approved BMC workloads and optional supporting services; explain prerequisites and what will be installed | Hosting → Add a service in Forge; turns a collection of setup documents into a usable workflow |
| CL2 | Backup before supported updates | Coordinate an application-consistent recovery point before updates; stop the update if the required backup fails | Hosting → Updates ready / Manage updates in Forge |
| CL3 | Clone and migrate services | Build a test clone or migrate a service from an explicit recovery source, with a change plan and validation | Hosting → Clone or migrate in Forge; valuable for community operators and setup services |
| CL4 | Explainable organization access | Show which roles/groups grant access to each service; configure delegated operator permissions using BMC identity | Organization settings → Access summary / Configure in Forge; personal permissions remain in the native app |

Sources: [apps](https://docs.cloudron.io/apps/), [updates](https://docs.cloudron.io/updates/), [backups](https://docs.cloudron.io/backups/), [users and groups](https://docs.cloudron.io/user-management/).

### 5. Webflow

Verified patterns: reusable components with editable properties, design variables/localization, comments attached to the design, and staged publishing with change summaries. The documented advanced publishing workflow is restricted to certain Webflow plans; BMC should assess the workflow itself.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| WF1 | Visual component editor | Compose supported product grids, booking blocks, community cards, event panels, and stream embeds; expose only allowed instance properties | FBM My Website / Blackout customization → Edit layout in Forge |
| WF2 | Shared brand and language kits | Reuse colors, type, spacing, media, and localized text across compatible sites, apps, and overlays | Appearance → Select kit; create or edit the kit in Forge |
| WF3 | Review comments on previews | Attach feedback to a page, element, viewport, and version; invite a reviewer without granting deployment rights | Preview → Review / Comment; implement as a scoped collaboration surface, not another general messenger |
| WF4 | Draft-to-staging-to-live publication | Show what changes, who changed it, and which project/environment receives it; approve deployment separately from design editing | Project status → Review changes in Forge |

Sources: [component properties](https://help.webflow.com/hc/en-us/articles/33961219350547-Component-properties), [localized design](https://webflow.com/webflow-way/localization/localize-design-and-assets), [comments](https://help.webflow.com/hc/en-us/articles/33961339882131-Comments), [publishing workflow](https://help.webflow.com/hc/en-us/articles/46651740529811-Publishing-workflow).

### 6. Replit

Verified patterns: remixing an existing app, checkpoint/version history, visual Git controls, and an integrated development/publishing workspace. These patterns do not require making AI assistance mandatory. Development rollback and production database recovery are separate operations.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| RE1 | Remix a permitted project | Create a new project from a licensed kit, preserve attribution/lineage, and request new credentials and resource bindings | Template/product page → Remix in Forge; enables learning and commissioned variations |
| RE2 | Durable autosave and checkpoints | Save creator progress under the authenticated owner and retain useful versions across devices/sessions | Creator prompt → Resume in Forge; fixes loss of unfinished work before expanding editors |
| RE3 | Visual history and restore | Compare configuration/assets/code revisions and recover a selected draft; clearly distinguish local edits, published code, and live data | Project → History in Forge; lowers the cost of experimenting |
| RE4 | One project workspace | Connect editor/preview, test output, service logs, environment status, and publication state | Project card in any app → Open project in Forge; avoid repeated project selection and setup |

Sources: [remix](https://docs.replit.com/features/projects-and-artifacts/remix-an-app), [checkpoints](https://docs.replit.com/features/version-control/checkpoints-and-rollbacks), [version control](https://docs.replit.com/replit-workspace/workspace-features/version-control), [publishing](https://replit.com/deployments).

### 7. Roblox Studio and Creator Store

Verified patterns: reusable packages with configurable instances and controlled updates, collaborator permissions, device emulation/playtesting, and an asset store accessible inside the creation tool. Adapt these as ecosystem creation tools; this does not propose rebuilding a full 3D game engine.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| RB1 | Reusable versioned packs | Group assets/settings/scripts, show dependencies, preserve instance overrides, and let operators pin or deliberately update a package | Enhancements / Coalition kits → Customize or update in Forge |
| RB2 | Creative team roles | Define owner, designer, contributor, tester, reviewer, and publisher access by project; record contributions | Community/creator project → Collaborate in Forge; extend existing communication and identity services |
| RB3 | Host and device simulator | Preview supported screens, roles, and interaction states before publishing a quest, community kit, overlay, or extension | Preview → Test in Forge; real-device and runtime testing still required |
| RB4 | Marketplace within the editor | Browse owned/compatible assets, inspect license and author, try a preview, and insert into a project | Forge Create → Add an asset; FBM remains checkout/entitlement authority and native apps retain purchase/use surfaces |

Sources: [packages](https://create.roblox.com/docs/projects/assets/packages), [collaboration](https://create.roblox.com/docs/projects/collaboration), [Studio](https://create.roblox.com/docs/studio), [Creator Store](https://create.roblox.com/docs/production/creator-store).

### 8. ToDesktop

Verified patterns: web-app packaging with configurable native UI, desktop deep links, distribution links, and controllable auto-updates with local simulation of update events. Desktop capabilities vary by OS/framework; they should not be advertised uniformly across all Forge targets.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| TD1 | Guided native app configuration | Offer supported icons, menus, tray behavior, notifications, window rules, and keyboard shortcuts through framework-aware forms | My Website / Community customization → Build an app in Forge |
| TD2 | App links and download destinations | Generate validated links that open the right installed app or a suitable install page; keep source-app return context | All native Forge surfaces; creator website → Get the app |
| TD3 | Release center for generated apps | Track installer generation, signatures, download locations, versions, and compatibility by OS | Project → Publish in Forge; external store submission is still a separate integration |
| TD4 | Update rehearsal | Simulate available/downloaded/failed/restart events, test signed updates with a real version change, and support explicit release channels | Project → Test release in Forge; complements the existing updater integration rather than counting it as proven |

Sources: [Builder](https://www.todesktop.com/builder), [deep links](https://www.todesktop.com/builder/docs/application/app-protocols-and-deeplinks), [update configuration/simulation](https://www.todesktop.com/builder/docs/releases/configuring-auto-updates), [CLI distribution](https://www.todesktop.com/electron/docs/libraries/cli).

### 9. Streamlabs

Verified patterns: one-click themes/widgets, broadcasting to multiple platforms/custom RTMP, selective sources for stream versus recording, and replay/highlight tools. Some combinations, including selective recording with vertical output, have documented limitations.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
| --- | --- | --- | --- |
| SL1 | Complete broadcast kits | Configure coordinated scenes, overlays, widgets, and branding; export or install into supported OBS/streaming tools | Blackout Go live → Choose a kit / Customize in Forge; designers can sell original kits through FBM |
| SL2 | Saved destination profiles | Configure external destinations, keys, per-destination state, and supported chat/alert integrations | Blackout Go live → Choose profile; technical changes open in Forge |
| SL3 | Separate broadcast and clean recording | Configure which sources appear live, in the archive, or both; preview both outputs | Blackout Stream settings → Configure outputs in Forge; useful for classes, events, and clean paid recordings |
| SL4 | Replay-to-product workflow | Configure replay capture and content export, then attach an owned clip/transcript/resource to a product or post | Blackout finished stream → Create a clip/resource; FBM handles paid delivery; basic clipping remains available in the native app |

Sources: [OBS plugin and widgets](https://streamlabs.com/plugin-for-obs), [selective recording](https://streamlabs.com/content-hub/post/selective-recording-in-streamlabs-desktop), [recording and replays](https://streamlabs.com/content-hub/post/streamlabs-desktop-recording-functionality).

### 10. n8n

Verified patterns: visual workflow composition and data mapping, reusable sub-workflows, development-only pinned/mock data, and execution history with retry. Adopting these interface patterns does not decide which workflow engine BMC should embed or license.

| ID | Mapped backlog capability | Forge responsibility | In-app surface and outcome |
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

## Integrated roadmap and creator workflows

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

## Cross-app contracts, ownership, and success measures

- **Project context:** stable resource IDs and authorized return destinations connect a store/community/Space/project to the correct Forge tool. Identity linking does not grant unrelated permissions.
- **Artifact contract:** supported kind, author/license, host slots, version/compatibility, required capabilities, payload/digests, and entitlement references agree across Forge, FBM, and the host.
- **Marketplace:** FBM owns checkout, payment processing, settlement/refunds, listings and entitlement authority. Maintain the flat 3% coalition share after processing fees; no duplicate Forge commission on the same sale.
- **Ownership:** separate owned, downloaded, installed, configured, enabled/equipped, updated and refunded states. A purchased version does not silently expire because a creator closes Forge or a host deselects the item.
- **Privacy/security:** Blackmask retains protection operations and independent Vault locking. Forge uses narrow configuration grants and secret references; preview/export/remix defaults exclude private data.
- **Infrastructure:** Forge controls authorized services through supported adapters. Existing FBM/Blackout/Blackmask/Blackstar backend authorities remain intact; closing Forge does not stop deployed workloads.
- **Blackstar:** retain logistics execution, eligibility, delivery claims/bids, handoffs and tracking in Blackstar and normal FBM operator views. Forge may configure connectors/deployment profiles where supported; this session does not authorize replacing its dispatch backend.
- **Commercial terms:** optional software enhancements follow the one-time-purchase direction. Storage and metered infrastructure have explicit terms. Exact new prices, recurring compute arrangements, and changes to existing Forge gates are undecided.
- **Success measures:** ability to resume a draft; time and failed steps from app entry to usable result; preview-to-publish completion; verified buyer access/install; creator receipt versus settlement; recovery-test success; and coverage of every applicable capability in native app hubs. Measure real events without collecting private content.

### First complete reference journeys

| Journey | Starting surface | Forge work | Completion in the domain app |
| --- | --- | --- | --- |
| Local seller site | FBM My Website | Select kit, customize, preview sample products, connect catalog, publish, optionally package app | Website live; FBM order/checkout continues normally |
| Artist enhancement | Blackout Appearance / FBM creator tools | Create theme/overlay, test supported hosts, package, publish | FBM purchase grants correct artifact; host can apply it |
| Community host and live event | Blackout Community settings / Go live | Deploy approved services, validate health, configure kit/destinations/embed and recovery | Community works and host goes live from Blackout |
| Organization protection profile | Blackmask Protection & privacy | Author compatible preset/template and configure authorized infrastructure | Blackmask applies supported controls without exporting Vault secrets |
| Licensed customization for a client | Marketplace / project invitation | Remix with permitted assets, reviewer feedback, scoped private delivery | Client receives usable project/package and correct ownership/entitlement |

## Verification limits

This is a repository-backed scope and migration plan. No production server was changed, no feature was removed, and no full deployment or cross-app flow was run during this review. Existing code, proposed Forge expansion, and future acceptance criteria are deliberately identified separately.

## Privacy/security software-map alignment — November 27, 2026

The [Forge software map](https://github.com/Blackmarket-coa/Forge/blob/master/SOFTWARE_MAP.md) now records this technical/creative scope, the five destination groups, per-app Forge hubs, contextual launch/return behavior, shared capability-directory requirements and the new Blackmask handoffs. The post-fork implementation plan links this map while preserving its historical release record.

The [Blackmask software map](https://github.com/Blackmarket-coa/blackmask/blob/main/docs/black-mask/software-map.md) assigns all 36 proposed individual/business/startup/organization/group workflows to six existing Protection & privacy sections. Blackmask remains the everyday privacy/security home, including ordinary organization membership, guests, access reviews, selected sharing, incident actions and recovery decisions. Organization administration does not expose personal vaults or unrelated private conversations.

| New capability | Remains in Blackmask | Advanced Forge contribution |
| --- | --- | --- |
| Privacy profiles and secure-record templates | Preview/apply/reset supported settings; unlock/use records | Author/test/version/package presets and templates with sample data |
| Organization protection | Shared collections, guest access, onboarding/offboarding, approvals and access reviews | Deployment profiles, connector authoring and technical compatibility |
| Safe sharing and confidential intake | Select/redact/review/share; operate authorized client/project/case workspaces | Build/test scoped integrations without exporting actual private content |
| Incident and device response | Authorize selected actions; show confirmed/pending/failed outcomes | Owned-host diagnostics and narrowly scoped operations through service APIs |
| Backup and recovery | Key-custody choices, encrypted export and understandable restoration | Server backup targets/jobs, isolated restore orchestration and diagnostics |
| Host and release defenses | Authorized plain-language status; personal core protection usable without Forge | Public-edge protection, server agents, secrets references, redacted telemetry and real artifact verification |

The [Blackout navigation map](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/product/BLACKOUT_APP_PLAN.md) and [FBM composition map](https://github.com/Blackmarket-coa/free-black-market/blob/main/docs/COMPOSITION_LAYER.md) now record corresponding contextual links and domain authority. Blackout keeps Matrix/Coalition/Coliseum/social services; FBM keeps commerce; Blackstar keeps eligible transport. No duplicate vault, identity provider, map, messenger or commerce ledger is introduced.

The 136-repository OSS screen remains evaluation, including archived/restricted holds and experimental anti-OCR limits. It is not installed or verified product functionality. No raw tokens/private payloads in URLs, project files, logs or marketplace bundles; destinations reauthorize and return to the correct source context. These are documentation/map updates, not code migration, production deployment, readiness certification or pricing changes.


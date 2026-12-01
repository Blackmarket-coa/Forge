# Forge integration for Coliseum research and creator work

**Updated:** November 29, 2026. **Status:** Proposed integration requirements; this document does not verify implementation, deploy services or enable billing.

The [full Blackout strategy](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/coliseum/STRATEGY_AND_TOPIC_CATALOG.md) owns the 192-topic learning record, Armory research, automatic topic discovery and everyday live/recorded participation. The [income study](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/research/LIVESTREAM_CREATOR_INCOME_AND_RECORDED_VIDEO.md) adds earning mechanisms, discrepancies and pilots. Forge supports the technical work behind these experiences through the existing [software map](../SOFTWARE_MAP.md).

| Forge capability | Keep in the source app | Technical scope and acceptance |
| --- | --- | --- |
| Research/source adapters | Blackout source discovery, exact claims, evidence review and topic status | Configure authorized official APIs/RSS/repositories/newsletters and licensed publisher inputs; rate limits, rights, provenance, retries, revision/dedup rules and stale-source status |
| Stream routing and hosting | Blackout Go live/End, prepared destinations, participant consent and moderator controls | Authorized simulcast/hosting/embed setup; honest external API/platform support and crosspost export fallback |
| Recorded artifacts | Blackout publishing, recorded labels, current questions/offers and historical results | Accessible export, transcripts/caption assets, source timestamps, compatible media tracks and packaging; a mixed recording cannot promise independent speaker mute |
| Templates, overlays and perks | Blackout permitted room actions and authority | Author/version/test assets with explicit permissions; packages cannot grant roles, mic access, votes or payment privileges |
| Native products and creator tools | FBM listing, checkout, ownership, receipt/refund and actual delivery | Artifact builds, compatibility, signing and install/reinstall validation; one-time enhancement terms and real product delivery |
| Private research and cybersecurity | Blackmask selected sharing, locks, access/recovery and incident decisions | Authorized connectors, protection presets, host patch/backup/restore/diagnostic tooling; no default private-content transfer |

Do not create duplicate topic/evidence databases, messenger backends, maps, rewards or wallets. Domain services remain authoritative while Forge is closed. Imported text cannot become executable instructions; sanitize content, constrain fetch destinations and reject internal-network/metadata access. Dedicated newsletter access is explicitly authorized and does not require scanning a personal mailbox.

Every supported capability needs a contextual source-app entry, required role, actual device/runtime support, status source, consented handoff and return destination. Preserve intent when unavailable/denied. Handoffs carry minimal authorized references with short-lived authentication, not bearer tokens, stream keys, Vault contents or donor/beneficiary data in URLs/projects/logs.

Validate one complete source-release → deduplicated topic update → Armory inspection → live/replay use → correction journey, then expand adapters. Election source authority, preliminary/certified results, release-date versus reference-period semantics, weather expiry and research corrections require source-specific rules. No universal election API, data rights, global payment availability or fully automatic factual judgment is assumed.

The intended production architecture remains self-hosted Fedora/Docker. This document does not authorize service changes, new paid providers or deploying any adapter.

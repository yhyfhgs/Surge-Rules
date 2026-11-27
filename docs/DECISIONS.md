# Current routing decisions

## Full upstream refresh and comment-free distribution (2026-11-28)

All 415 tracked upstream inputs across 11 repositories and 13 branches were
refreshed and re-verified (`sources.lock.json:routing_review`, `SOURCES.md`).
Seventeen lists changed (+152/−4, net +148 rules; 53 lists, 141,340 total source
rules) while keeping all list names, routing order, policies, modifiers,
ChinaIP exclusions/holdbacks, ProxyGFW expiry guards, and optional overlay
structures unchanged.

- Independent AI gains 7 evidenced domains; ecosystem AI follows its ecosystem
  owner (Google `gemma.ai`, Meta `metaaiusercontent.com` with an A10 private-PSL
  exemption matching `oaiusercontent.com`/`claudeusercontent.com`, Twitter/X
  `grokbot.com`, Microsoft Copilot WebPubSub exact host & `bingstatic.com`).
  Shared-cloud OpenAI Voice `/32` IPs, telemetry domains, `chatbotclaude.com`,
  blanket `mchost.guru`, and `metaaivm.com` remain withheld.
- GamesIP admits 12 Valve Corporation AS32590 CIDRs verified non-overlapping with
  ChinaIP and existing IP sets. PrivateLAN adds `127.0.0.1` loopback hosts
  (`localhost.weixin.qq.com`, `localhost.work.weixin.qq.com`,
  `loopback.nssurge.com`).
- All distributed rule files (`lists/*.list`, `clash/*.list`,
  `clash/rule-providers.yaml`, `overlays/**/*.list`,
  `overlays/clash/rule-providers.yaml`) and rendered Surge `[Rule]` / `[Host]`
  sections are now emitted strictly without `#` comment lines.

## Machine-layer refresh and IPv6 literal guard (2026-11-21)

ChinaIP follows blackmatrix7 `0b6897dc` only where RDAP registration and the
actual Country MMDB both establish CN across the whole range. The new upstream
mainly adds overseas cloud ranges of mainland providers; routing them DIRECT
would send sites hosted in the US, Singapore, Hong Kong or Europe outside the
proxy, so those 359 additions stay held back as new coverage. Five additions are
admitted. The existing HK retention principle and hard exclusions are unchanged:
two previously approved HK entries and one CN-verified Guangdong range are kept,
and foreign-registered removals are accepted. ChinaDomain admits 348 additions
after passing its unchanged 70% resolution gate; `in.th` stays withheld.

The optional `IPv6Any` overlay supports a private-profile requirement: the
IPv4-only residential exits must never receive IPv6 requests. Profiles reject
IPv6 literal destinations before any proxy rule unless they fall in PrivateLANIP,
PKUIP, AppleCNIP or ChinaIP. Domain requests are unaffected because the selector
never initiates resolution, and fake-IP traffic is unaffected because Surge
returns no AAAA records and Mihomo's fake IPv6 pool is ULA. The overlay is not a
routing owner and does not change the 53-list order; the guard rule and node
details stay in the private profiles.


The review adds 29 evidenced common service domains (Academic 16, AI 6,
ProxyGFW 6, Microsoft 1), plus the owner's existing `pku-dasys.cn` selector in
PKU. No shared-cloud IP, generic SaaS component, tenant boundary or unidentified
infrastructure is newly assigned. The common first-match order is unchanged.

[Optional device overlays](DEVICE-OVERLAYS.md) are a separate, policy-free
composition layer, not new global owners. Campus selectors derive PKU/Academic
and reviewed campus-service sources; standard Tailscale address space and the
owner-approved campus destination have explicit no-resolve boundaries. UK keeps
its restricted AI ordering. The Macmini retains its listener/source guards and
private transport exemptions; publishing selectors does not publish or weaken
those guards. Port-constrained tunnel/Windows exceptions keep their constraints.

Surge and Mihomo outputs are generated together and included in the publisher's
CDN verification set. Private profiles select only their required overlays via
`@main`; updates do not require editing local service rules. Credentials, OS
bypass settings, private process guards and server configuration are not public
rule-list content. Native syntax does not establish target-device reachability,
authentication, campus entitlement or actual QUIC forwarding.

## List-only upstream refresh (2026-10-09)

All 53 existing lists were reviewed against 415 freshly verified upstream
inputs. Six source lists change; names, ordering, policies, modifiers, DNS
mappings, provider URLs and every user configuration remain unchanged. Existing
v2 `@main` consumers receive the content on their next successful resource
refresh; this is not an instant push or an upgrade for old pinned/mixed-list
profiles.

- AI gains eleven evidenced independent service/tooling domains. `muse.ai` and
  the existing `limitless.ai` belong to Meta. Current first-party pages, not
  stale cached product descriptions or acquisition headlines, establish these
  choices. Manus and Rewind retain AI; Google/Microsoft AI remains with its
  ecosystem, and model-transfer exceptions are unchanged.
- Payment gains Paddle hosted checkout, Square payment links and its exact
  checkout host, and Nuvei's `safecharge.com` family. The old DownloadCDN
  `cdn.safecharge.com` child is removed so the checkout and 3DS SDK stay together.
  Documented Paddle/Square/Adyen/Wise sandbox endpoints are included. Neither
  `paddle.io` nor the `square.site` tenant parent is claimed. Unknown Adyen
  production-region hosts and issuer ACS domains are not invented.
- `megapay.nz` is MEGA's own payment session surface, not a general gateway;
  it follows the existing MEGA DownloadCDN family (including account/API hosts),
  rather than creating a new session split. Another 38 residual domains
  follow the refreshed blocking references. Six unowned exact CDN/download
  hosts are admitted; `fal.media`, `static.gamma.app`, `download.manus.im` and
  `releases.claude.com` retain AI. Sony's account assets are not an evidenced
  standalone download exception.
- ChinaIP admits `43.241.100.0/23`, `163.52.246.0/23` and `2402:7820::/32` after
  APNIC and full-interval Country-MMDB verification. It withholds new Vietnam
  and Greek-registered coverage, preserving the old `/48` within the latter
  scope without re-certifying it. Fresh HK registration supports retaining the
  existing `103.144.244.0/23` and `2406:840:9680:6666::/64` removed upstream.
  No hard exclusion or matching parameter changes. Telegram's official set
  plus its reviewed `/20` is unchanged; Sukka's new Anthropic ASN is already
  present in AIIP.
- ChinaDomain remains unchanged: only 229/396 new candidates resolved in its
  additions-only shadow run (57.8% versus the required 70%). The gate was not
  lowered, no partial output was installed, and deletion hysteresis was not
  advanced. A future refresh needs a successful guarded run.

Retained omissions: no aggregate Reject imports, shared-cloud IP/ASN or tenant
parents, `metaaivm.com`, generic telemetry/CAPTCHA expansion, or partial Firefly
API/S3 changes without shared-authentication review. Stripe Terminal's local
reader namespace is not international checkout traffic. Existing historical AI
telemetry and Payment `online-metrix.net` exceptions remain as-is; this batch
neither generalizes them nor silently reconciles them with the newer neutral
component policy. Authenticated AI use, checkout/3DS and every remote client's
refresh remain separate from static validation and CDN publication.

Current source pins and first-party evidence are in [Sources](../SOURCES.md).
Batch validation and publication results are recorded in the
[Changelog](../CHANGELOG.md).

## Device profile standardization (2026-10-05)

The owner requested five complete private configurations for manual distribution:
macOS with independent Tailscale, iOS with native Surge Tailscale, Windows with
independent Tailscale, campus Windows, and a campus Mac mini gateway. Both campus
devices physically use the campus network; Mac mini starts from the same private
base as the local Mac. No remote-campus exit is inferred.

One private inventory now supplies shared node addresses and group membership,
retaining protocol-specific Snell/VLESS parameters and device-local certificate
material. Campus overlays preserve Reject priority and explicitly route academic,
institutional-login and evidenced software families through campus DIRECT.
Desktop-only, reasoned Tailscale transport exceptions prevent nested capture;
the public source-list process-rule prohibition is unchanged. Windows uses TUN
with strict routing off, plus separate application preferences for system proxy
off. See [Device profiles](DEVICE-PROFILES.md) for generation and deployment.

The owner's DNS follow-up makes Surge/Mihomo the desktop DNS owner. Independent
Tailscale clients use `accept-dns=false`; only MagicDNS queries are explicitly
forwarded to Quad100. Tailnet-wide MagicDNS remains enabled. The build ships
manual deployment scripts because a proxy profile cannot change Tailscale's
application preference. iOS keeps native Surge Tailscale resolution.

The subsequent encrypted-DNS request adds DoT and expands each public resolver
pool from two to four endpoints (two DoH, two DoT), shared by all five private
outputs through `config/device-dns.json`. Global and domestic pools remain
separate. Desktop Tailscale control DNS uses the direct encrypted pool; MagicDNS,
LAN and campus resolver exceptions remain intact. All eight endpoints passed
certificate-verified wire queries locally. After reloading the local Mac,
resolver traces demonstrated domestic DoT, global DoH and dedicated MagicDNS;
SSH banners remained available over both Tailscale address families and the full
peer name. Sixteen device regressions and all five native checks passed; the
public-rule candidate passed all 5,094 scenario assertions, including 2,232 DNS
assertions. Other devices still require import and runtime verification.

The subsequent local SSH diagnosis found that the generated IPv4 Tailscale
exclusion installed a physical-gateway route that won over Tailscale. Mac variants
now remove IPv4 tailnet/subnet exclusions while retaining the existing IPv6
exclusions: removing both families also broke IPv6 in the live check. See the
[device routing boundary](DEVICE-PROFILES.md#tailscale-boundaries).

The owner's next clarification separates DNS capture from application bypass:
queries should enter Surge/Mihomo, select their dedicated upstream by domain,
and only then let selected application destinations bypass capture. The builder
now retains `hijack-dns = *:53`, which existed in the imported Mac base and active
profile but was being deleted on regeneration. The owner's follow-up explicitly
requires the whole `ts.net` namespace to use Quad100, replacing the previous
tailnet-specific narrowing. All five profiles derive domain patterns instead of
enumerating tailnets or devices; desktop real-IP and bypass selectors use the
same scope. The private inventory uses PKU's documented `162.105.129.122` /
`162.105.129.88` instead of `system`.
Campus Mac mini now pairs PKUIP/extra-CIDR TUN exclusions with hostname/IP
`skip-proxy` and real-IP exceptions; Windows includes extra campus domains in
its real-IP filter. Conflicting VPN or fake-IP exclusions fail generation.
Public publisher/CDN traffic retains its campus DIRECT overlay.

Status is **VALIDATED_NOT_PUBLISHED**. Twenty-one device regressions, all five native
checks, output byte comparison, 5,094 public scenario assertions (2,232 DNS),
actual-MMDB relationships and the Clash contract passed. Static audit retains
three existing P3 findings and no P0/P1/P2. All five private outputs were rebuilt
and the local Mac reloaded. Effective configuration confirms DNS capture and
the complete `ts.net` mapping; live traces select domestic/global encrypted pools
and Quad100, and the client receives a real MagicDNS address.

The local UDP-53 probe returns a fake IP, but TCP-53 returns public real IPs;
universal DNS interception is therefore **not established**. Quad100 and a real
peer's IPv4 route use Tailscale's interface. The current IPv6 route probe did not
return a usable interface; earlier successful IPv6 observations are historical,
not verification of this reload. Remote profile deployment, campus-resolver
reachability, institutional access and gateway forwarding remain unverified.
Public routing lists and CDN artifacts are unchanged.

Consolidated on 2026-09-13 against the v2 sources and updated for the
2026-09-26 upstream refresh. This document retains the
decisions and unresolved evidence that still affect maintenance. List content,
order and modifiers remain in `lists/` and `config/routing.json`; operating
procedures belong in [Maintenance](MAINTENANCE.md). Historical measurements below
describe their recorded batch, not a new runtime check.

## Microsoft and OneDrive

OneDrive storage, synchronization, SharePoint-backed files, shared sign-in,
authentication assets, MFA, `office.live.com` and `g.live.com` use Microsoft.
The user reversed the DIRECT trial on 2026-09-12 after OneDrive failed to open.
At that time, direct probes to `onedrive.live.com` and `skyapi.onedrive.live.com`
timed out; local DNS returned Meta-owned addresses while encrypted DNS returned
different Microsoft service answers. No fixed IP or DNS override was adopted.

The v2 manifest places Microsoft before the later DIRECT block. Its four broad
parents (`microsoft.com`, `live.com`, `office.com`, `msn.com`) were narrowed to
service scopes to preserve MicrosoftCN update/CDN/preview exceptions. The former
DIRECT choice for `files.1drv.com` is superseded. Do not restore OneDrive DIRECT
exceptions, the old MicrosoftCN-first ordering, or MicrosoftFallback on refresh.

The existing OneDrive scenario protects 67 session endpoints and separate
boundary witnesses. Seven proposed Office resource DIRECT changes were withheld
because a broad vendor parent did not establish an authenticated resource's
independence. Existing DownloadCDN decisions remain. Shared cloud namespaces and
compatibility entries in vendor documentation are not blanket OneDrive owners.

Official consumer and Microsoft 365 documentation is recorded as observed HTML
in `sources.lock.json:onedrive_review`, not as imported rule lists. Native
matching and unauthenticated HTTP responses do not establish successful account
sign-in or file synchronization; a real authenticated sync remains unverified.

## Google and session ownership

Google owns `google.com`, `googleapis.com`, `googleusercontent.com` and
`ggpht.com` after the earlier YouTube/download exceptions. The user explicitly
included Google API tenant traffic in that decision. This does not authorize
generalizing unrelated shared-cloud namespaces into service rules.

Box's `boxcloud.com` file namespace follows its existing account/session owner.
1Password account content stays with its proxy family; F1 consent follows
Streaming. Explicit firmware/model-transfer downloads may retain independent
download ownership. Redirects, login, API and authenticated resources otherwise
remain one session family.

When a regional owner holds a site, its static asset hosts follow that owner
instead of DownloadCDN. `note.com` and its asset domain `st-note.com` therefore
use Japan; ProxyGFW does not take a site that has a regional owner. Trip.com's
`tripcdn.com` uses Domestic with `ctrip.com`, because its GSLB returns mainland
addresses to domestic resolvers. DownloadCDN excludes embeddable SaaS widgets
such as accessibility, support or identity components.

## AI ownership and regional exceptions

Independent international AI uses AI. Google/Microsoft/Meta/X products retain
their ecosystem owner; domestic products use Domestic or the appropriate CN
vendor. Nationality, a `.com`/`.ai` suffix or an upstream `scope: cn` flag alone
does not establish an endpoint's region.

| Surface | Retained decision |
|---|---|
| DashScope international/US, Hong Kong DashScope and international Coding Plan | Exact AI endpoints precede AlibabaCN's parent; Beijing APIs, account/login and consoles retain AlibabaCN. |
| `maas.aliyuncs.com` regions `ap-southeast-1`, `us-east-1`, `eu-central-1`, `ap-northeast-1`, `cn-hongkong` | The five documented serving suffixes use AI; do not infer additional regions. |
| `traeapi.us`, `trae-api-sg.mchost.guru` | AI. The observed `trae-api-cn.mchost.guru` exact host belongs to ByteDanceCN. |
| Other `mchost.guru` hosts | No blanket AI or DIRECT suffix; only evidenced regional endpoints receive those owners. |
| `modelscope.cn`, `qianwen.com`, `qoder.cn`, `tongyi.com`; domestic Coze family | AlibabaCN and ByteDanceCN respectively. Their international products retain separate AI ownership. |
| `lingyiwanwu.com` | Domestic; its Chinese website is distinct from the international `01.ai` entry. |
| OpenAI Azure Blob / Cloudflare asset hosts | Exact owned hosts only; no shared tenant-parent expansion. |
| Hugging Face browsing/API and bulk transfers | Browsing/API uses AI; Xet/LFS and evidenced bulk model/dataset delivery use the earlier ModelDownloadCDN owner. |
| Meta Llama API and weight downloads | The API stays with Meta. `llamameta.net`, which `meta-llama/llama-models` names as the weight download host, uses ModelDownloadCDN. |

The 18 review inputs are pinned in `sources.lock.json:ai_review.inputs`; full
accepted endpoint details and original official references remain in the
[AI review](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-07-ai-upstream.md).
These pins reproduce review evidence, not every curated destination list.

Keep these omissions and limits when refreshing:

- Do not import process rules, URL regexes, broad brand/telemetry keywords,
  shared cloud/CDN parents or DigitalOcean's ASN merely from an AI aggregate.
- `hf.space`, `repl.co`, `replit.app`, `replit.dev` and `windsurf.build` are
  tenant-hosting boundaries, not whole-service model API rules.
- `anthropic.com.cn` and `chatbotclaude.com` lacked sufficient first-party active
  service evidence in the review; they were neither admitted nor declared dead.
  An unauthenticated Auth0 redirect did not justify changing `anthropic.auth0.com`.
- `mcbaas.work`, `mcdemo.show`, `tcwqqdy.guru` and `trae.guru` retain their existing
  AI ownership pending endpoint/traffic evidence; their complete regional scope
  was not established. Generic Alibaba accounts and ByteDance telemetry/CDNs
  retain their existing owners.

## IP ownership and guarded admission

The v2 review kept 35 existing list names and split out 17 IP lists. Domain
ownership completes before reviewed IP sets may initiate encrypted resolution.
Regional IP calls subtract PrivateLANIP, PKUIP, AppleCNIP and ChinaIP; actual
Country/ASN MMDB intervals establish the effective sets.

- StreamingIP retains verified or narrowly bounded Netflix scope. Official
  network guidance identifies AS2906/40027/55095; fresh RDAP responses support
  only their returned ranges. Unknown historical cloud/ISP cache ranges remain
  quarantined. Expansion needs real traffic capture and a shadow comparison.
- Fresh registered ownership supported AI/Meta/X readmissions where the ASN
  database alone was incomplete. A missing ASN record does not prove reassignment.
- TelegramIP follows the exact official CIDR set with equivalent collapse,
  plus `95.161.64.0/20`, readmitted on 2026-09-26 from observed client traffic
  and its RIPE registration (see [FINAL review](#final-monitor-review)). GamesIP keeps directly allocated Blizzard addresses; old cloud/ISP probes
  without a dedicated binding remain excluded. JapanIP retains reviewed LINE/LY
  ranges and JP fallback, without the five removed whole-operator ASNs.
- `config/ip-review-exclusions.json` is the anti-reentry registry. Quarantine
  does not mean an address is dead. ChinaIP's lock entry preserves exclusion,
  retention and address-set guards; uncertain ranges require fresh evidence.
- The 2026-09-26 ChinaIP refresh accepted four upstream removals whose RDAP
  registrations are foreign (Cloud Innovation US ranges and China Telecom South
  Africa). It held back the new `64.96.5.0/24` and `2620:57:4004::/47` ranges,
  registered to Uniregistry/Tucows (US/CA), in the lock's review holdback.

The 2026-09-13 ChinaDomain additions-only review failed the 70% resolution gate
twice and admitted nothing. On 2026-09-26 the same gate passed at 78.3%, and 371
positive KEEP rows were admitted without lowering the threshold. P10 carrier pins
only protect existing rows from deletion; they never justify a new row, so the
public suffix `in.th` was withheld.
The corrected 21,906-value manual-domain sweep established no confirmed expiry:
timeouts, NODATA, parking hints and isolated NXDOMAIN answers were insufficient.
Use the current [expiry workflow](MAINTENANCE.md#generated-layers-and-upstreams).

The synthetic `battle.blizzard.com` candidate was rejected after NXDOMAIN and
replaced with verified service scope; it was not added to the expiry denylist.
Figma/Obsidian/Cloudflare control-plane additions to ProxyGFW were withheld:
first-party ownership alone did not establish blocking. Figma and Obsidian
unauthenticated roots responded through both tested paths. The 2026-09-26 user
decision below superseded this for Obsidian; Figma and the Cloudflare control
plane remain unowned.

## FINAL monitor review

The private FINAL monitor recorded 6,766 connections to 287 destinations from
2026-09-15 to 2026-09-26 (16 controlled probe connections excluded). Every
destination still reached FINAL under the rules published before this batch.
The 2026-09-26 batch assigned 99 of them, which carried 5,354 connections
(79.1%). Classification uses observed hosts and processes plus RDAP, registry,
application metadata or page-title checks. Per-host usage stays in the private
monitor. The accepted user decisions are:

- **ProxyGFW:** identified overseas first-party services that lack a specific
  owner may enter without blocking evidence. This covers applications and sites
  used directly, such as Obsidian, Zotero, Tailscale, Typora, NodeSeek and
  finance/data sites. The Overleaf compile host joins `overleaf.com`, like the
  1Password content domains. Hosting and proxy-provider sites were withheld from
  the public lists because they would disclose private infrastructure.
- **Academic:** a new DIRECT list after PKU holds the academic sites seen in
  FINAL, so campus IP access reaches institutional subscriptions. A second user
  decision on the same day moved the academic publishers and search sites out
  of ProxyGFW: arXiv, OpenReview, Semantic Scholar, Elsevier/ScienceDirect,
  Springer, Nature, IEEE, ACM and Science. Elsevier's content CDNs
  (`sciencedirectassets.com`, `els-cdn.com`) left DownloadCDN, and
  `springernature.com` was added for Springer Nature's shared assets.
  Before the move, every host answered a DIRECT request through Surge. A
  direct connection that bypassed Surge also succeeded for each domestic-DoH
  answer with a valid certificate. For `link.springer.com` and
  `www.nature.com`, domestic DoH returns a Google Cloud entry that presents a
  valid `*.nature.com` certificate. `paperswithcode.com` was reset on every
  direct attempt and stays in ProxyGFW. Publishers already in ChinaDomain
  (Wiley, Taylor & Francis, SAGE, OUP, Cambridge, JSTOR, APS, ACS, IOP, PNAS,
  Scopus and others) route DIRECT and were not duplicated. Universities keep
  their regional owners. Institutional access applies only on the campus
  network; elsewhere DIRECT uses the local ISP address.
- **Reject:** only ad delivery and bidding endpoints were added (DSP/SSP,
  cookie sync, native/video ads, the Freestar bidding stack, Naver ads). Under
  the existing "block ads, not analytics" rule, measurement (Comscore, Nielsen,
  DoubleVerify, IAS), identity graphs, ABM intent/visitor identification and
  attribution pixels are not rejected.
- **Ecosystem and service owners:** the Gemini API docs MCP and Colab runtimes
  join Google; Microsoft Clarity joins Microsoft, as Google Analytics joins
  Google. Cloudflare's MCP server and STUN host, observed from AI clients, join
  AI as exact hosts. Writefull and AI-detection services join AI. A Tencent
  Cloud IM login endpoint failed repeatedly through the proxy, so TencentCN now
  owns `qcloud.com` as a suffix. The earlier-listed ProxyGFW exception
  `shortconn.im.qcloud.com` is an ordered-safe child in v2.
- **TelegramIP:** Telegram client traffic to `95.161.76.100` (ports 80, 443
  and 5222) was observed on seven days. RIPE registers `95.161.64.0/20` as TM-SUBNETS, with Telegram
  Messenger Inc as abuse contact and MNT-TELEGRAM as maintainer. The range left
  the quarantine registry with that evidence.

The remaining FINAL traffic is intentional:

- Third-party SaaS components stay on the neutral exit under the 2026-08-31
  audit ruling. This includes Customer.io/Gist, Segment, HubSpot, Hotjar,
  Optimizely, consent managers, support widgets and site builders.
- Bot-defense, CAPTCHA, fingerprinting and IP-geolocation components share the
  calling page's exit. This includes AWS WAF, PerimeterX, DataDome,
  FingerprintJS and ipapi.co.
- The rest are tenant boundaries (`github.io`, `cloudfront.net`,
  `supabase.co`), raw IPs, unidentified domains and personal sites.
- Raw IPs include Tencent Cloud and Azure addresses contacted without a
  hostname. Shared-cloud CIDRs cannot own a service, and process rules are
  forbidden.

## Latest recorded release and open verification

Routing commit `02dd50c` is **PUBLISHED_AND_VERIFIED** (2026-11-21): 53 lists,
141,192 source rules, 17 optional overlays (36 artifacts), 5,595 scenario
assertions including 2,401 DNS assertions. The release gates passed with actual
Country/ASN MMDBs; static audit kept only the three existing P3 notices. The
engine self-test now expects the residential exit B topology that followed the
2026-11-15 retirement of exit A. All 8 changed CDN paths were purged and matched
afterwards. The local Mac and the campus Mac mini loaded the new overlay; IPv6
literal destinations are rejected at handshake while ChinaIP and campus IPv6
stay DIRECT.

Routing commit `52753b133521899bdf9026e41d70294bb219bce4` is
**PUBLISHED_AND_VERIFIED** (2026-10-09): 53 lists, 140,817 source rules,
5,388 scenario assertions including 2,345 DNS assertions, and 84 adversarial
assertions. All final release gates passed with actual Country/ASN MMDBs;
static audit retained only the three existing P3 notices. All 12 changed CDN
paths were explicitly purged, then all 107 distribution files matched both
`@main` and the immutable commit; the 12 changed GitHub files matched too.
Only six existing local external resources were refreshed. All 69 newly added
rule witnesses matched their expected source lists in running Surge. No profile,
policy-group or configuration changes were made; 38 configuration-related files
remained byte-identical. Remote-client refreshes and authenticated AI/payment
success were not established. ChinaDomain admission remains blocked by its
resolution-rate gate, as described above.

Earlier routing commit `f48f68aeee7e313fad298de2cee7191fd3839619` (academic publishers to
Academic) was recorded as **PUBLISHED_AND_VERIFIED** on 2026-09-26. It contained
53 lists and 140,749 source rules; 5,090 scenario assertions passed, including
2,232 DNS assertions, as did 84 adversarial assertions. The static gates kept
three existing P3 notices. Its pre-check found all six changed distribution
files current, so it sent no purge. Surge's own download still returned the
previous ProxyGFW, Academic and DownloadCDN content. An explicit purge of the
six files fixed the lag, and Surge's cached copies then matched the published
files byte for byte. All 20 native routing witnesses matched afterwards. The
publishers answered through DIRECT under the active rules; `paperswithcode.com`
stayed on Proxy. After a release, compare the client's cached copies with
`lists/` before assuming it has loaded them.

The previous routing release, `6cbd13c6a86ffefa4000d4e47e491cbb64ce1fc7`
(FINAL monitor review), was recorded as **PUBLISHED_AND_VERIFIED** on 2026-09-26. It contained 53 lists
and 140,748 source rules. The 5,058 scenario assertions passed, including 2,216
DNS assertions, as did 84 adversarial assertions. The full MMDB/static gates
reported no P0/P1/P2 findings and three existing P3 notices. `update.sh` matched
all 25 changed distribution files on the CDN. The private Surge profile gained
only the Academic rule and its DNS mapping. After it reloaded, all 53 rule sets
refreshed, including the upstream-refresh lists below, and 47 native routing
witnesses matched their new owners. The private Clash file gained the Academic
provider and rule; no production Clash process was running.

Before it, `4632936d8ff6dab58f9b1f86279ab799d3ccba23`
(2026-09-26 upstream refresh, 52 lists, 140,674 rules), passed 4,852 scenario
assertions and matched 105/105 distribution files at both `@main` and its
immutable commit. The release before it, `8c92cbbd70dd082df48f696751c5a30e120183f2`
(2026-09-13, 140,282 rules), also passed 84 adversarial assertions.

After the coordinated immutable-revision rollout, the user's final choice was
official production `@main` URLs for both private clients, including Surge Host
DNS mappings and Clash's v2 provider cache. The recorded follow-up verified
105/105 CDN files, 52/52 ready Surge resources and 90/90 native routing witnesses
(including 67/67 OneDrive endpoints). This is the retained deployment convention.

No production Clash process was running during that release. An isolated
TUN-disabled Mihomo instance loaded all 52 CDN providers and passed dual-stack
DNS plus 8/8 connection-policy witnesses, then stopped. It did not establish
production-client reload or OS-wide DNS interception. Real authenticated
login/sync/payment/playback and a daily FINAL-rate improvement remain outside
those observations. See the [Clash contract](CLASH.md).

## Historical evidence

Superseded designs and full batch measurements remain at this immutable Git
revision; they are evidence, not current routing instructions.

| Record | Retained purpose |
|---|---|
| [Domain/IP v2](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-13-domain-ip-v2.md) | Source review, readmissions, per-list deltas, publication and final `@main` activation. |
| [OneDrive proxy restoration](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-12-onedrive-proxy.md) | Current proxy decision and its connectivity limits. |
| [OneDrive DIRECT trial](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-12-onedrive-direct.md) | Failed trial and DNS observations; routing superseded. |
| [AI review](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-07-ai-upstream.md) | Pinned inputs, exact accepted endpoints, omissions and source links. |
| [Google/Microsoft suffix review](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-07-clash-routing.md) | Google tenant scope; old MicrosoftFallback design superseded. |
| [Microsoft list merge](https://github.com/yhyfhgs/surge-rules/blob/caf887f791185f46c371d482788af690677c4573/docs/evidence/2026-09-07-microsoft-merge.md) | Retired fallback list; old ordering/DIRECT choices superseded. |

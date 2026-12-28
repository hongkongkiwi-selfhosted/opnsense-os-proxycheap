# OPNsense Stealth Tunnels — Preset Lists

Auto-generated multi-format GeoIP & split-tunnel rule lists. Last updated: `2026-12-28T12:53:11Z`.

Base raw URL: `https://raw.githubusercontent.com/hongkongkiwi-selfhosted/opnsense-os-stealth-tunnels/lists/<format>/<category>/<id>.<ext>`

## Formats

| Format | Extension | Use With |
|--------|-----------|----------|
| `plain` | `.txt` | OPNsense Firewall Alias (URL Table), scripts |
| `clash` | `.yaml` | Clash, Mihomo, Clash Verge, Stash |
| `singbox` | `.json` | sing-box, SFA, SFI, Hiddify |
| `surge` | `.list` | Surge (iOS/macOS) |
| `qx` | `.list` | Quantumult X |
| `loon` | `.list` | Loon |
| `shadowrocket` | `.list` | Shadowrocket |
| `amnezia` | `.json` | AmneziaVPN split-tunnel import |
| `wireguard` | `.txt` | WireGuard / AmneziaWG `AllowedIPs` |
| `xray` | `.json` | Xray / V2RayN / V2RayNG routing rule |

## Lists

| Category | ID | Name | Policy | IPv4 | IPv6 | Domains |
|----------|----|------|--------|-----:|-----:|--------:|
| `countries` | `cn` | China (CN) | `DIRECT` | 5644 | 2139 | 0 |
| `countries` | `us` | United States (US) | `PROXY` | 43212 | 20130 | 0 |
| `countries` | `hk` | Hong Kong (HK) | `PROXY` | 8507 | 3134 | 0 |
| `countries` | `tw` | Taiwan (TW) | `PROXY` | 2437 | 2262 | 0 |
| `countries` | `jp` | Japan (JP) | `PROXY` | 11754 | 5241 | 0 |
| `countries` | `sg` | Singapore (SG) | `PROXY` | 8825 | 6595 | 0 |
| `countries` | `kr` | South Korea (KR) | `PROXY` | 3925 | 1606 | 0 |
| `countries` | `gb` | United Kingdom (GB) | `PROXY` | 26503 | 8466 | 0 |
| `countries` | `de` | Germany (DE) | `PROXY` | 26878 | 12235 | 0 |
| `countries` | `fr` | France (FR) | `PROXY` | 15942 | 5831 | 0 |
| `countries` | `nl` | Netherlands (NL) | `PROXY` | 16550 | 5585 | 0 |
| `countries` | `ca` | Canada (CA) | `PROXY` | 15899 | 7171 | 0 |
| `countries` | `au` | Australia (AU) | `PROXY` | 10952 | 5312 | 0 |
| `countries` | `nz` | New Zealand (NZ) | `PROXY` | 2287 | 1367 | 0 |
| `countries` | `in` | India (IN) | `PROXY` | 13671 | 6457 | 0 |
| `countries` | `ru` | Russia (RU) | `PROXY` | 11812 | 11683 | 0 |
| `countries` | `ir` | Iran (IR) | `PROXY` | 1891 | 663 | 0 |
| `countries` | `br` | Brazil (BR) | `PROXY` | 11548 | 12933 | 0 |
| `countries` | `mx` | Mexico (MX) | `PROXY` | 4453 | 1971 | 0 |
| `countries` | `id` | Indonesia (ID) | `PROXY` | 6800 | 4382 | 0 |
| `countries` | `vn` | Vietnam (VN) | `PROXY` | 2298 | 1603 | 0 |
| `countries` | `th` | Thailand (TH) | `PROXY` | 2117 | 1544 | 0 |
| `countries` | `my` | Malaysia (MY) | `PROXY` | 2756 | 1265 | 0 |
| `countries` | `ph` | Philippines (PH) | `PROXY` | 2209 | 1077 | 0 |
| `countries` | `ae` | United Arab Emirates (AE) | `PROXY` | 2976 | 1754 | 0 |
| `countries` | `tr` | Turkey (TR) | `PROXY` | 3466 | 2385 | 0 |
| `countries` | `ch` | Switzerland (CH) | `PROXY` | 6013 | 2515 | 0 |
| `countries` | `se` | Sweden (SE) | `PROXY` | 6334 | 3564 | 0 |
| `countries` | `pl` | Poland (PL) | `PROXY` | 8291 | 3522 | 0 |
| `countries` | `ua` | Ukraine (UA) | `PROXY` | 4607 | 2370 | 0 |
| `countries` | `za` | South Africa (ZA) | `PROXY` | 3542 | 1442 | 0 |
| `countries` | `it` | Italy (IT) | `PROXY` | 9628 | 3273 | 0 |
| `countries` | `eu` | EU Core Aggregate | `PROXY` | 65413 | 31540 | 0 |
| `countries` | `asia-east` | East Asia Aggregate | `PROXY` | 29251 | 17403 | 0 |
| `split-tunnel` | `lan-private` | LAN & Private Networks | `DIRECT` | 16 | 12 | 132 |
| `split-tunnel` | `china-direct-ip` | China Direct IPs | `DIRECT` | 5644 | 2139 | 0 |
| `split-tunnel` | `china-direct-domains` | China Direct Domains | `DIRECT` | 0 | 0 | 107613 |
| `split-tunnel` | `gfw-proxy-domains` | GFW Proxy Domains | `PROXY` | 0 | 0 | 4537 |
| `split-tunnel` | `china-apple-direct` | Apple China CDN Direct | `DIRECT` | 0 | 0 | 170 |
| `ai` | `ai-all` | All AI Services | `PROXY` | 383 | 1 | 327 |
| `ai` | `openai` | OpenAI / ChatGPT | `PROXY` | 382 | 0 | 47 |
| `ai` | `anthropic` | Anthropic / Claude | `PROXY` | 1 | 1 | 22 |
| `ai` | `google-ai` | Google Gemini & AI | `PROXY` | 0 | 0 | 62 |
| `ai` | `github-copilot` | GitHub Copilot | `PROXY` | 0 | 0 | 52 |
| `ai` | `cursor-codeium` | Cursor, Windsurf & AI IDEs | `PROXY` | 0 | 0 | 11 |
| `ai` | `perplexity-xai` | Perplexity, xAI & More AI | `PROXY` | 0 | 0 | 259 |
| `streaming` | `streaming-all` | All International Streaming | `PROXY` | 0 | 0 | 701 |
| `streaming` | `netflix` | Netflix | `PROXY` | 0 | 0 | 32 |
| `streaming` | `youtube` | YouTube | `PROXY` | 0 | 0 | 182 |
| `streaming` | `disney-plus` | Disney+ | `PROXY` | 0 | 0 | 234 |
| `streaming` | `spotify` | Spotify | `PROXY` | 0 | 0 | 32 |
| `streaming` | `tiktok` | TikTok | `PROXY` | 0 | 0 | 60 |
| `streaming` | `twitch` | Twitch | `PROXY` | 0 | 0 | 36 |
| `streaming` | `bbc-iplayer` | BBC iPlayer | `PROXY` | 0 | 0 | 36 |
| `streaming` | `hbo-max` | Max / HBO Max | `PROXY` | 0 | 0 | 90 |
| `streaming` | `bilibili` | Bilibili (Direct) | `DIRECT` | 0 | 0 | 120 |
| `social-gaming` | `telegram` | Telegram | `PROXY` | 8 | 4 | 27 |
| `social-gaming` | `discord` | Discord | `PROXY` | 0 | 0 | 29 |
| `social-gaming` | `whatsapp` | WhatsApp | `PROXY` | 0 | 0 | 14 |
| `social-gaming` | `x-twitter` | X / Twitter | `PROXY` | 0 | 0 | 27 |
| `social-gaming` | `meta-instagram` | Meta / Instagram / Facebook | `PROXY` | 0 | 0 | 556 |
| `social-gaming` | `reddit` | Reddit | `PROXY` | 0 | 0 | 15 |
| `social-gaming` | `steam` | Steam | `PROXY` | 0 | 0 | 70 |
| `social-gaming` | `gaming-consoles` | Gaming Consoles & Riot/Epic | `PROXY` | 0 | 0 | 278 |
| `adblock-privacy` | `ads-hagezi-light` | HaGeZi Light Adblock | `REJECT` | 0 | 0 | 13 |
| `adblock-privacy` | `ads-oisd-small` | OISD Small Blocklist | `REJECT` | 0 | 0 | 70713 |
| `adblock-privacy` | `ads-adguard` | AdGuard / Reject List | `REJECT` | 0 | 0 | 219250 |
| `adblock-privacy` | `malware-phishing` | Malware & Phishing (HaGeZi TIF Mini) | `REJECT` | 0 | 0 | 0 |
| `adblock-privacy` | `trackers-telemetry` | OS & App Trackers / Telemetry | `REJECT` | 0 | 0 | 39930 |
| `cloud-dev` | `github` | GitHub | `PROXY` | 0 | 0 | 68 |
| `cloud-dev` | `google` | Google Services | `PROXY` | 0 | 0 | 987 |
| `cloud-dev` | `apple` | Apple Services | `DIRECT` | 0 | 0 | 1820 |
| `cloud-dev` | `microsoft` | Microsoft & Azure | `PROXY` | 0 | 0 | 836 |
| `cloud-dev` | `cloudflare` | Cloudflare | `PROXY` | 17 | 7 | 76 |
| `cloud-dev` | `aws` | Amazon Web Services (AWS) | `PROXY` | 0 | 0 | 229 |
| `ai` | `deepseek-cn-ai` | DeepSeek & China AI | `DIRECT` | 0 | 0 | 12 |
| `ai` | `ai-media-hubs` | AI Media & Inference Hubs | `PROXY` | 0 | 0 | 19 |
| `regional-media` | `jp-media` | Japan Streaming & Media | `PROXY` | 0 | 0 | 56 |
| `regional-media` | `uk-media` | UK Streaming & Media | `PROXY` | 0 | 0 | 8 |
| `regional-media` | `us-media` | US Streaming & Media | `PROXY` | 0 | 0 | 8 |
| `regional-media` | `tw-hk-media` | Taiwan & Hong Kong Media | `PROXY` | 0 | 0 | 6 |
| `regional-media` | `kr-media` | South Korea Streaming & Media | `PROXY` | 0 | 0 | 6 |
| `social-gaming` | `line-kakao` | LINE & Kakao | `PROXY` | 0 | 0 | 23 |
| `social-gaming` | `signal` | Signal Messenger | `PROXY` | 0 | 0 | 3 |
| `social-gaming` | `vr-meta-quest` | Meta Quest / VR | `PROXY` | 0 | 0 | 4 |
| `cloud-dev` | `package-registries` | Developer Package Registries | `PROXY` | 0 | 0 | 13 |
| `cloud-dev` | `vps-clouds` | VPS & Cloud Providers | `PROXY` | 0 | 0 | 6 |
| `finance-shopping` | `crypto-exchanges` | Crypto Exchanges | `PROXY` | 0 | 0 | 9 |
| `finance-shopping` | `jp-shopping` | Japan Retail & Payments | `PROXY` | 0 | 0 | 7 |
| `ai` | `meta-muse` | Meta Muse (Facebook AI) | `PROXY` | 0 | 0 | 15 |
| `ai` | `fireworks-ai` | Fireworks AI | `PROXY` | 0 | 0 | 7 |
| `ai` | `openrouter` | OpenRouter | `PROXY` | 0 | 0 | 3 |

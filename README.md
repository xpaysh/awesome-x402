# x402 Implementations — Production Status Tracker

Curated list of **production x402 services** with live status, tasks, and discovery endpoints. Not an awesome-list — only services accepting real payments on mainnet.

---

## 🟢 Live Implementations

| Service | Network | Facilitator | Tasks | Status | Discovery | Repo |
|---------|---------|-------------|-------|--------|-----------|------|
| [hermesmicroservice.theworkpc.com](https://hermesmicroservice.theworkpc.com) | Base | CDP only | 33 | ✅ Live | `/.well-known/x402` \| `/discovery/resources` | [Reggiebro/hermes-micro-agent](https://github.com/Reggiebro/hermes-micro-agent) |

---

## 🟡 Beta / Testnet

| Service | Network | Facilitator | Tasks | Status | Discovery |
|---------|---------|-------------|-------|--------|-----------|
| *(none submitted yet)* | | | | | |

---

## 🔴 Inactive / Archived

| Service | Network | Notes |
|---------|---------|-------|
| *(none submitted yet)* | | |

---

## Legend

- **✅ Live** — Production traffic, real mainnet payments, public discovery endpoints
- **🟡 Beta** — Testnet only, or limited access, not accepting mainnet payments
- **🔴 Inactive** — Offline, deprecated, or no payments in 30+ days
- **CDP only** — Uses Coinbase CDP facilitator exclusively (no PayAI/other fallback)

---

## How to Add Your Service

1. **Fork this repo**
2. **Add a row** to the appropriate table in `README.md`
3. **Required fields:**
   - Service URL (must respond to `/.well-known/x402` or `/discovery/resources`)
   - Network (Base, Ethereum, etc.)
   - Facilitator(s) used
   - Number of paid tasks
   - Status (Live/Beta/Inactive)
   - Discovery endpoint(s)
   - Repo link (if open source)
4. **Open PR** — maintainers verify discovery endpoints respond with valid x402 manifests
5. **Merge** → appears in next render

---

## Verification Checklist (run before PR)

```bash
# 1. Discovery endpoint returns valid x402 manifest
curl -s https://your-service.com/.well-known/x402 | jq .

# 2. At least one paid task returns 402 with payment requirements
curl -s -X POST https://your-service.com/task/your-task | head -20

# 3. Facilitator URL in manifest is reachable
curl -s $(curl -s https://your-service.com/.well-known/x402 | jq -r .facilitator)

# 4. Network matches (Base mainnet = chainId 8453)
```

---

## Maintenance

- **Monthly:** Maintainers ping discovery endpoints; inactive → 🔴 after 30d no response
- **No spam, no marketing** — only production status data

---

*Last updated: 2026-12-07*  
*Maintained by: [@Reggiebro](https://github.com/Reggiebro)*
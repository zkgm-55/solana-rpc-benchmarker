# solana-rpc-benchmarker
Open-source tool to benchmark Solana RPC endpoints by latency and reliability — helps developers choose the fastest and most decentralized option.
# solana-rpc-benchmarker

> Benchmark Solana RPC endpoints by latency and reliability — find the fastest, most decentralized option for your dApp.



![Solana](https://img.shields.io/badge/Solana-mainnet-9945FF?style=flat&logo=solana)




![Status](https://img.shields.io/badge/status-live-14F195)




![License](https://img.shields.io/badge/license-MIT-blue)



## What this is

Most Solana developers default to a single RPC provider without knowing its actual performance or centralization risk. There is no simple, public tool to compare endpoints in real-time.

This tool benchmarks multiple Solana RPC endpoints simultaneously — measuring latency across 3 rounds per endpoint, displaying a live leaderboard, and recommending the most reliable option for your current network conditions.

**Live demo:** [zkgm-55.github.io/solana-rpc-benchmarker](https://zkgm-55.github.io/solana-rpc-benchmarker)

## Endpoints covered

| Provider | Type |
|----------|------|
| Helius | Premium |
| Solana Public | Official |
| Triton | Decentralized pool |
| GenesysGo | DAO-operated |
| Ankr | Public |

## Features

- Real-time latency benchmark across 3 rounds per endpoint
- Avg / min / max breakdown per provider
- Color-coded results: green (fast) / yellow (ok) / red (slow)
- Auto-ranking: #1, #2, #3 fastest
- Recommendation panel after each run
- Zero backend, zero dependencies — pure HTML/JS
- Mobile-first, works in any browser

## Why this matters

RPC centralization is a real risk for Solana dApps. If all developers default to one or two providers, the network becomes dependent on those providers staying online and neutral. This tool makes it easy to compare decentralized alternatives and make an informed choice.

## Usage

Open `index.html` in any browser, or visit the live demo. Click **Run Benchmark** — results appear in seconds.

No wallet connection required. No API keys needed for the public endpoints.

## Run locally

```bash
git clone https://github.com/zkgm-55/solana-rpc-benchmarker
cd solana-rpc-benchmarker
open index.html

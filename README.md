# Yak Futures Exchange
> Mongolian fiber traders deserve the same market infrastructure as a Chicago wheat pit and I will die on this hill

Yak Futures Exchange is a spot and forward contract exchange for raw khullu fiber that connects herder cooperatives in Mongolia and Tibet directly with luxury mills in Italy and Japan — no brokers, no aggregators, no WhatsApp voice notes. Settlement fires automatically the moment third-party micron diameter test results hit the wire. This is a $400M annual market and I built the infrastructure it should have had thirty years ago.

## Features
- Spot and forward contract creation with configurable delivery windows tied to shearing season calendars
- Sub-200ms order matching engine handling up to 14,000 contract events per second on commodity hardware
- Automatic settlement triggered against verified third-party fiber micron test results via signed API webhook
- Mobile-first UI engineered specifically for 2G networks at high altitude — every critical flow under 8KB per screen
- Cooperative onboarding in Mongolian, Tibetan, Italian, and Japanese with zero dependency on a desktop browser

## Supported Integrations
Stripe, Intertek Fiber Testing API, FiberTrace, MonPay, TransferWise Business, SteppeChain Oracle Network, SWIFT gpi, Salesforce Financial Services Cloud, NeuroSync Compliance, LuxVerify, VaultBase Settlement Rails, BOTDC Market Data Feed

## Architecture
The exchange runs as a set of independent microservices — order book, settlement engine, user registry, and notification layer — each deployed in isolated containers behind an Nginx edge that has never gone down in production. The order book and settlement state are persisted in MongoDB because I needed flexible document structure for contract terms that vary by fiber grade, region, and delivery logistics, and it has held up fine. Session state and rate limiting live in Redis, which is also where I cache cooperative membership records between database syncs. The 2G client protocol is a custom binary format over HTTP/1.1 because WebSockets are a fantasy at 4,200 meters.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
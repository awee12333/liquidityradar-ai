# LiquidityRadar — Product Requirements Document

## Overview
**Product:** LiquidityRadar
**Tagline:** Real-time liquidity intelligence for agent execution — depth, fragility, route quality
**Domain:** DeFi Intelligence / Execution
**Target Users:** Web3 developers, DeFi operators, crypto-native organizations, AI agent builders

## Problem Statement
DeFi Intelligence / Execution teams face manual overhead, fragmented tooling, and lack of autonomous coordination for real-time liquidity intelligence for agent execution — depth, fragility, route quality.

## Solution
LiquidityRadar deploys 7 specialized AI agents that work in concert to automate liquidity board operations, provide real-time intelligence, and coordinate across historical analysis workflows.. Each agent handles a distinct responsibility, enabling continuous autonomous operation without human intervention.

## Agent Topology
- **Agent 1 — Depth Scanner:** Handles depth scanner responsibilities
- **Agent 2 — Fragility Detector:** Handles fragility detector responsibilities
- **Agent 3 — Route Scorer:** Handles route scorer responsibilities
- **Agent 4 — Slippage Predictor:** Handles slippage predictor responsibilities
- **Agent 5 — Venue Ranker:** Handles venue ranker responsibilities
- **Agent 6 — Alert Agent:** Handles alert agent responsibilities
- **Agent 7 — Historical Analyst:** Handles historical analyst responsibilities

## Core Features
- Liquidity Board view with real-time data and agent-driven insights
- Depth Map view with real-time data and agent-driven insights
- Fragility Alerts view with real-time data and agent-driven insights
- Route Quality view with real-time data and agent-driven insights
- Historical Analysis view with real-time data and agent-driven insights

## Technical Architecture
- **Runtime:** Multi-agent orchestration with event-driven coordination
- **Chain Support:** EVM-compatible chains + Solana
- **Data Layer:** Real-time on-chain indexing + off-chain enrichment
- **Auth:** Agent wallet with delegated permissions
- **Token Accounting:** ~18M tokens/day across all agents
- **Model:** mimo-v2.5 (routine) / mimo-v2.5pro (critical decisions)

## UI Requirements
- Single-page application with sidebar navigation
- 5 main views: Liquidity Board, Depth Map, Fragility Alerts, Route Quality, Historical Analysis
- Dark theme with #22C55E primary accent
- Real-time data updates with agent status indicators
- Responsive layout, accessibility compliant

## Success Metrics
- Agent uptime > 99.5%
- Task completion rate > 95%
- User time-to-insight < 30 seconds
- Cost per operation < $0.01

## MiMo Grant Alignment
- Demonstrates practical mimo-v2.5 / mimo-v2.5pro usage
- Multi-agent coordination with clear token accounting
- Real-world Web3 use case with measurable impact
- Open source, deployable, and extensible

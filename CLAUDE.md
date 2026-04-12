# CLAUDE.md — Kommune Staking Contracts
> 상위 가이드 상속 (kommune-dao/CLAUDE.md). 여기서는 반복하지 않음.

## Overview

Kaia 블록체인 리퀴드 스테이킹 프로토콜. 사용자가 KAIA를 스테이킹하면 **KoKAIA** (stKAIA) 토큰을 수령하며, 스테이킹 보상이 자동 복리로 적용됨. DeFi 활용을 위한 ERC-4626 래핑 토큰 (WKoKaia) 제공.

## Architecture

| Contract | 역할 |
| --- | --- |
| `KoKaia.sol` / `KoKaiaV2.sol` | 리퀴드 스테이킹 토큰 (KIP7 Upgradeable, share 기반) |
| `WKoKaia.sol` | ERC-4626 래핑 토큰 (DeFi composability) |
| `Treasury.sol` / `TreasuryV2.sol` | 프로토콜 자금 관리 |
| `NodeManager.sol` | 밸리데이터 노드 조율 |
| `NodeHandler.sol` / `NodeHandlerV2.sol` | 노드 운영 핸들러 |
| `UnstakingReceiver.sol` | 언스테이킹 출금 처리 |
| `Timelock1.sol` / `Timelock2.sol` | 거버넌스 타임락 (2일 딜레이) |
| `CnStakingV2.sol` / `CNStakingContract.sol` | Kaia CN 스테이킹 인터페이스 |
| `ArbitrageBot.sol` | 차익거래 봇 컨트랙트 |

- **Proxy 패턴**: OpenZeppelin UUPS Upgradeable
- **표준**: KIP7 (Kaia ERC-20), ERC-4626

## Tech Stack

- **Solidity**: 0.8.18 (주력), 0.8.20, 0.6.12, 0.4.24 (레거시)
- **Framework**: Hardhat 2.13
- **Upgrades**: `@openzeppelin/contracts-upgradeable` v4.8, `@openzeppelin/hardhat-upgrades`
- **Kaia SDK**: `@klaytn/contracts` v1.0.6
- **Test**: Chai, Mocha, hardhat-chai-matchers

## Networks

| 이름 | Chain ID | RPC |
| --- | --- | --- |
| Cypress (Mainnet) | 8217 | `https://public-en.node.kaia.io` |
| Kairos (Testnet) | 1001 | `https://public-en-kairos.node.kaia.io` |

## Commands

```bash
npx hardhat compile                                          # 컴파일
npx hardhat test                                             # 테스트
npx hardhat run --network baobab scripts/deploy-KoKaia-all.ts   # Kairos 배포
npx hardhat run --network cypress scripts/deploy-KoKaia-all.ts  # Cypress 배포
npx hardhat run --network cypress scripts/upgrade_KoKAIA.ts     # KoKaia 업그레이드
npx hardhat run --network cypress scripts/upgrade_Treasury.ts   # Treasury 업그레이드
npx hardhat run --network cypress scripts/upgrade_wKoKAIA.ts    # WKoKaia 업그레이드
```

## Key Paths

- `contracts/` — Solidity 소스 (핵심 컨트랙트, `interfaces/`, `library/`, `utils/`)
- `scripts/` — 배포/업그레이드 스크립트 (`utils/` 포함)
- `test/` — 테스트 파일
- `hardhat.config.ts` — Hardhat 설정 (네트워크, 컴파일러)
- `typechain-types/` — 자동 생성 TypeScript 타입

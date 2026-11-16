# 소형 코인 스크리너 — 2026-11-16

생성: 2026-11-16 10:29 KST · 출처: DefiLlama 무료 API (`/overview/fees`, `/protocols`, `/lite/protocols2`, `/summary/fees/{slug}`) + CoinGecko 무료 API (`/coins/markets`) — CoinGecko 633/761개 조회

필터: mcap $5M~$100M · rev_30d ≥ $50,000 · trend ≥ 1.0 · 토큰 보유

- rev = DefiLlama `dailyRevenue`, 자식 프로토콜은 부모(토큰) 단위로 합산
- rev_annual = rev_30d × 12 · pf = FDV(없으면 mcap) ÷ rev_annual — `(기준)` 표시
- trend = 최근 완결 3개월 월평균 ÷ 그 전 3개월 월평균 (진행 중인 달 제외)
- mcap·FDV = CoinGecko 값 우선 (없으면 DefiLlama mcap) · 유통비율 = mcap ÷ FDV · pf_mcap = mcap ÷ rev_annual
- 플래그: `mcap불일치` DefiLlama·CoinGecko mcap 차이 >30% (토큰 매핑 오류 의심) · `유통<25%` 향후 언락 희석 위험 · `pf<1 데이터확인` 매출 과대집계 의심
- FDV 기준 행: 40/40

## 결과 (40개, pf 오름차순)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ORE Protocol | Gamified Mining | $48.13M | $48.13M | 100% | $4.07M | 1.03 | 1.0x (FDV) | 1.0x | $4.13M | 1/1 | pf<1 데이터확인 | [DefiLlama](https://defillama.com/protocol/ore-protocol) |
| 2 | Graphite Protocol | Launchpad | $9.04M | $14.80M | 61% | $1.07M | 16.10 | 1.2x (FDV) | 0.7x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/graphite-protocol) |
| 3 | THORSwap | DEX Aggregator | $9.69M | $9.69M | 100% | $545.47K | 1.46 | 1.5x (FDV) | 1.5x | $409.07K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/thorswap) |
| 4 | Inverse Finance | CDP | $6.25M | $6.35M | 98% | $280.01K | 1.60 | 1.9x (FDV) | 1.9x | $9.34K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/inverse-finance) |
| 5 | GMX | Derivatives | $77.21M | $77.21M | 100% | $3.23M | 1.83 | 2.0x (FDV) | 2.0x | $3.11M | 1/4 | - | [DefiLlama](https://defillama.com/protocol/gmx) |
| 6 | Peapods Finance | Yield | $9.77M | $9.77M | 100% | $356.07K | ∞ | 2.3x (FDV) | 2.3x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/peapods-finance) |
| 7 | Solv Protocol | Bridge | $26.10M | $42.69M | 61% | $1.22M | 1.13 | 2.9x (FDV) | 1.8x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/solv-protocol) |
| 8 | Marinade | Staking Pool | $10.72M | $13.73M | 78% | $366.88K | 1.89 | 3.1x (FDV) | 2.4x | $183.44K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/marinade-finance) |
| 9 | Usual | RWA | $19.72M | $19.78M | 100% | $500.96K | 1.27 | 3.3x (FDV) | 3.3x | $343.09K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/usual) |
| 10 | KyberSwap | DEX Aggregator | $19.69M | $22.68M | 87% | $543.06K | 1.08 | 3.5x (FDV) | 3.0x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/kyberswap) |
| 11 | Stargate Finance | Cross Chain Bridge | $10.72M | $10.72M | 100% | $215.03K | 2.73 | 4.2x (FDV) | 4.2x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/stargate-finance) |
| 12 | Dolomite | Lending | $9.94M | $19.17M | 52% | $341.53K | 1.17 | 4.7x (FDV) | 2.4x | - | 1/3 | - | [DefiLlama](https://defillama.com/protocol/dolomite) |
| 13 | Overtime | Prediction Market | $9.83M | $9.83M | 100% | $172.95K | 1.17 | 4.7x (FDV) | 4.7x | $69.80K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/overtime) |
| 14 | Chainflip | Dexs | $37.92M | $37.92M | 100% | $582.12K | 1.41 | 5.4x (FDV) | 5.4x | $582.12K | 1/6 | - | [DefiLlama](https://defillama.com/protocol/chainflip) |
| 15 | Gains Network | Derivatives | $7.75M | $7.75M | 100% | $117.75K | 1.27 | 5.5x (FDV) | 5.5x | $20.51K | 2/4 | - | [DefiLlama](https://defillama.com/protocol/gains-network) |
| 16 | Liquity | CDP | $13.93M | $14.10M | 99% | $176.71K | 2.42 | 6.6x (FDV) | 6.6x | $146.39K | 2/3 | - | [DefiLlama](https://defillama.com/protocol/liquity) |
| 17 | Securitize | RWA | $39.51M | $216.08M | 18% | $2.50M | 1.01 | 7.2x (FDV) | 1.3x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/securitize) |
| 18 | Tokenlon | Dexs | $20.04M | $22.55M | 89% | $242.49K | 1.03 | 7.8x (FDV) | 6.9x | - | 2/6 | - | [DefiLlama](https://defillama.com/protocol/tokenlon) |
| 19 | Spark | Onchain Capital Allocator | $46.40M | $134.05M | 35% | $1.41M | ∞ | 7.9x (FDV) | 2.8x | $354.39K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/spark) |
| 20 | SSV Network | Staking Pool | $27.63M | $27.63M | 100% | $264.19K | 2.21 | 8.7x (FDV) | 8.7x | $264.21K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/ssv-network) |
| 21 | Ekubo Protocol | Dexs | $7.04M | $7.04M | 100% | $61.47K | 1.80 | 9.5x (FDV) | 9.5x | $59.97K | 3/6 | - | [DefiLlama](https://defillama.com/protocol/ekubo) |
| 22 | Lista DAO | CDP | $28.89M | $53.45M | 54% | $459.08K | 2.36 | 9.7x (FDV) | 5.2x | $17.39K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/lista-dao) |
| 23 | Orca | Dexs | $72.61M | $89.57M | 81% | $757.13K | 2.46 | 9.9x (FDV) | 8.0x | $246.34K | 4/6 | - | [DefiLlama](https://defillama.com/protocol/orca) |
| 24 | Aethir | Developer Tools | $79.96M | $166.85M | 48% | $1.10M | 1.31 | 12.6x (FDV) | 6.1x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/aethir) |
| 25 | Strike Finance Perpetuals | Derivatives | $8.47M | $11.76M | 72% | $76.02K | 1.22 | 12.9x (FDV) | 9.3x | $76.02K | 3/4 | - | [DefiLlama](https://defillama.com/protocol/strike-finance-perpetuals) |
| 26 | Rhea Finance | Dexs | $13.51M | $32.62M | 41% | $154.24K | 2.52 | 17.6x (FDV) | 7.3x | - | 5/6 | - | [DefiLlama](https://defillama.com/protocol/rhea-finance) |
| 27 | Tornado Cash | Privacy | $21.46M | $44.96M | 48% | $204.00K | 1.37 | 18.4x (FDV) | 8.8x | $204.01K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/tornado-cash) |
| 28 | Cetus | Dexs | $15.79M | $16.22M | 97% | $72.98K | 1.44 | 18.5x (FDV) | 18.0x | - | 6/6 | - | [DefiLlama](https://defillama.com/protocol/cetus) |
| 29 | Venus | Lending | $39.14M | $68.87M | 57% | $306.67K | 1.78 | 18.7x (FDV) | 10.6x | $84.72K | 2/3 | - | [DefiLlama](https://defillama.com/protocol/venus-finance) |
| 30 | Avalon Labs | Lending | $6.97M | $14.85M | 47% | $52.37K | 3.11 | 23.6x (FDV) | 11.1x | - | 3/3 | - | [DefiLlama](https://defillama.com/protocol/avalon-labs) |
| 31 | stake.link | Liquid Staking | $7.76M | $20.55M | 38% | $65.00K | 1.46 | 26.3x (FDV) | 10.0x | $39.08K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/stake.link) |
| 32 | dYdX | Derivatives | $66.37M | $75.17M | 88% | $226.07K | 1.27 | 27.7x (FDV) | 24.5x | $238.49K | 4/4 | - | [DefiLlama](https://defillama.com/protocol/dydx) |
| 33 | Flying Tulip | Services | $48.44M | $51.54M | 94% | $133.08K | 1.12 | 32.3x (FDV) | 30.3x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/flying-tulip) |
| 34 | Definitive | DEX Aggregator | $19.89M | $72.47M | 27% | $143.93K | 2.16 | 42.0x (FDV) | 11.5x | $29.14K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/definitive) |
| 35 | Origin Protocol | Liquid Staking | $14.95M | $28.14M | 53% | $50.24K | 1.09 | 46.7x (FDV) | 24.8x | $52.07K | 2/3 | - | [DefiLlama](https://defillama.com/protocol/origin-defi) |
| 36 | Kinetiq | Liquid Staking | $78.61M | $242.60M | 32% | $223.77K | 1.16 | 90.3x (FDV) | 29.3x | $133.98K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/kinetiq) |
| 37 | Safe | Services | $60.32M | $76.29M | 79% | $57.77K | 3.23 | 110.0x (FDV) | 87.0x | - | 2/2 | - | [DefiLlama](https://defillama.com/protocol/safe) |
| 38 | Lombard | Restaked BTC | $39.99M | $100.84M | 40% | $51.84K | 1.87 | 162.1x (FDV) | 64.3x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/lombard-finance) |
| 39 | Concrete | Onchain Capital Allocator | $20.17M | $106.15M | 19% | $50.32K | 17.11 | 175.8x (FDV) | 33.4x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/concrete) |
| 40 | o1.exchange | Launchpad | $77.60M | $485.02M | 16% | $162.53K | 5.13 | 248.7x (FDV) | 39.8x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/o1-exchange) |

## 필터 단계별 탈락

| 단계 | 개수 |
|---|---|
| 대상 (매출 보고 프로토콜, 부모 단위 합산) | 2102 |
| 토큰 없음 | 1173 |
| mcap 5M~100M 범위 밖 (mcap 미상 포함) | 753 |
| rev_30d < $50,000 | 107 |
| trend 계산 불가 (완결 월 6개 미만/데이터 없음) | 5 |
| trend < 1.0 | 24 |
| 최종 통과 | 40 |

## 검증 행: Infinex (필터 무관)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | Infinex | Interface | $6.78M | $33.99M | 20% | $23.07K | 0.82 | 122.8x (FDV) | 24.5x | - | - | 유통<25% | [DefiLlama](https://defillama.com/protocol/infinex) |

- 사용한 완결 월: 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10 · 합산 자식: Infinex Perp, Infinex Spot, Infinex Hyperliquid Spot, Infinex Outcome, Infinex Lighter

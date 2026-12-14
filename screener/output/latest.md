# 소형 코인 스크리너 — 2026-12-14

생성: 2026-12-14 18:47 KST · 출처: DefiLlama 무료 API (`/overview/fees`, `/protocols`, `/lite/protocols2`, `/summary/fees/{slug}`) + CoinGecko 무료 API (`/coins/markets`) — CoinGecko 648/807개 조회

필터: mcap $5M~$100M · rev_30d ≥ $50,000 · trend ≥ 1.0 · 토큰 보유

- rev = DefiLlama `dailyRevenue`, 자식 프로토콜은 부모(토큰) 단위로 합산
- rev_annual = rev_30d × 12 · pf = FDV(없으면 mcap) ÷ rev_annual — `(기준)` 표시
- trend = 최근 완결 3개월 월평균 ÷ 그 전 3개월 월평균 (진행 중인 달 제외)
- mcap·FDV = CoinGecko 값 우선 (없으면 DefiLlama mcap) · 유통비율 = mcap ÷ FDV · pf_mcap = mcap ÷ rev_annual
- 플래그: `mcap불일치` DefiLlama·CoinGecko mcap 차이 >30% (토큰 매핑 오류 의심) · `유통<25%` 향후 언락 희석 위험 · `pf<1 데이터확인` 매출 과대집계 의심
- FDV 기준 행: 41/41

## 결과 (41개, pf 오름차순)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ORE Protocol | Gamified Mining | $40.50M | $40.50M | 100% | $2.51M | 1.18 | 1.3x (FDV) | 1.3x | $2.49M | 1/1 | - | [DefiLlama](https://defillama.com/protocol/ore-protocol) |
| 2 | THORSwap | DEX Aggregator | $8.94M | $8.94M | 100% | $462.94K | 1.95 | 1.6x (FDV) | 1.6x | $347.14K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/thorswap) |
| 3 | Graphite Protocol | Launchpad | $5.83M | $9.54M | 61% | $483.93K | 23.05 | 1.6x (FDV) | 1.0x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/graphite-protocol) |
| 4 | CoWSwap | DEX Aggregator | $47.51M | $82.71M | 57% | $2.93M | 1.17 | 2.4x (FDV) | 1.4x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/cowswap) |
| 5 | GMX | Derivatives | $73.88M | $73.88M | 100% | $2.45M | 2.23 | 2.5x (FDV) | 2.5x | $2.09M | 1/3 | - | [DefiLlama](https://defillama.com/protocol/gmx) |
| 6 | Frankencoin | CDP | $8.65M | $8.65M | 100% | $285.81K | 12.17 | 2.5x (FDV) | 2.5x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/frankencoin) |
| 7 | Usual | RWA | $19.05M | $19.10M | 100% | $527.63K | 1.12 | 3.0x (FDV) | 3.0x | $392.39K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/usual) |
| 8 | Solv Protocol | Bridge | $20.94M | $33.19M | 63% | $892.22K | 1.19 | 3.1x (FDV) | 2.0x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/solv-protocol) |
| 9 | Dolomite | Lending | $7.43M | $14.19M | 52% | $378.46K | 1.43 | 3.1x (FDV) | 1.6x | - | 1/7 | - | [DefiLlama](https://defillama.com/protocol/dolomite) |
| 10 | Trust Wallet | Interface | $99.22M | $238.13M | 42% | $5.39M | 2.05 | 3.7x (FDV) | 1.5x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/trust-wallet) |
| 11 | Marinade | Staking Pool | $9.48M | $12.15M | 78% | $228.51K | 1.91 | 4.4x (FDV) | 3.5x | $114.25K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/marinade-finance) |
| 12 | Venus | Lending | $34.80M | $61.23M | 57% | $1.08M | 1.49 | 4.7x (FDV) | 2.7x | $233.79K | 2/7 | - | [DefiLlama](https://defillama.com/protocol/venus-finance) |
| 13 | Maple Finance | Lending | $79.00M | $85.81M | 92% | $1.42M | 1.41 | 5.1x (FDV) | 4.7x | $283.13K | 3/7 | - | [DefiLlama](https://defillama.com/protocol/maple-finance) |
| 14 | Veranta | Derivatives | $20.52M | $51.34M | 40% | $759.50K | 2.12 | 5.6x (FDV) | 2.3x | $252.50K | 2/3 | - | [DefiLlama](https://defillama.com/protocol/veranta) |
| 15 | Tokenlon | Dexs | $16.86M | $18.98M | 89% | $258.49K | 1.02 | 6.1x (FDV) | 5.4x | - | 1/7 | - | [DefiLlama](https://defillama.com/protocol/tokenlon) |
| 16 | Save Protocol | Lending | $7.47M | $7.47M | 100% | $92.49K | 1.05 | 6.7x (FDV) | 6.7x | - | 4/7 | - | [DefiLlama](https://defillama.com/protocol/save-protocol) |
| 17 | Liquity | CDP | $12.01M | $12.14M | 99% | $149.93K | 2.28 | 6.7x (FDV) | 6.7x | $26.86K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/liquity) |
| 18 | Chainflip | Dexs | $16.56M | $16.56M | 100% | $200.77K | 1.81 | 6.9x (FDV) | 6.9x | $200.77K | 2/7 | - | [DefiLlama](https://defillama.com/protocol/chainflip) |
| 19 | Meteora | Dexs | $89.98M | $156.74M | 57% | $1.52M | 1.60 | 8.6x (FDV) | 4.9x | $358.50K | 3/7 | - | [DefiLlama](https://defillama.com/protocol/meteora) |
| 20 | Benqi | Liquid Staking | $10.04M | $10.04M | 100% | $95.13K | 1.22 | 8.8x (FDV) | 8.8x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/benqi) |
| 21 | Railgun | Privacy | $58.09M | $58.09M | 100% | $495.70K | 1.21 | 9.8x (FDV) | 9.8x | $145.58K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/railgun) |
| 22 | Orca | Dexs | $59.77M | $73.74M | 81% | $627.72K | 2.18 | 9.8x (FDV) | 7.9x | $57.94K | 4/7 | - | [DefiLlama](https://defillama.com/protocol/orca) |
| 23 | Yield Basis | Leveraged Farming | $20.45M | $49.35M | 41% | $364.80K | 1.16 | 11.3x (FDV) | 4.7x | $310.09K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/yield-basis) |
| 24 | Spark | Lending | $46.88M | $130.72M | 36% | $964.86K | 3.30 | 11.3x (FDV) | 4.0x | $279.68K | 5/7 | - | [DefiLlama](https://defillama.com/protocol/spark) |
| 25 | SSV Network | Staking Pool | $25.65M | $25.65M | 100% | $184.77K | 1.56 | 11.6x (FDV) | 11.6x | $184.77K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/ssv-network) |
| 26 | Lista DAO | Lending | $34.46M | $63.75M | 54% | $458.96K | 1.36 | 11.6x (FDV) | 6.3x | $16.06K | 6/7 | - | [DefiLlama](https://defillama.com/protocol/lista-dao) |
| 27 | Threshold Network | Decentralized BTC | $36.91M | $36.91M | 100% | $249.22K | 1.58 | 12.3x (FDV) | 12.3x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/threshold-network) |
| 28 | Tree News | SoFi | $15.35M | $19.12M | 80% | $129.00K | 1.48 | 12.4x (FDV) | 9.9x | $129.00K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/tree-news) |
| 29 | Fluid | Lending | $82.77M | $98.89M | 84% | $608.13K | 1.16 | 13.6x (FDV) | 11.3x | - | 7/7 | - | [DefiLlama](https://defillama.com/protocol/fluid) |
| 30 | Rhea Finance | Dexs | $9.21M | $22.34M | 41% | $122.65K | 2.88 | 15.2x (FDV) | 6.3x | - | 5/7 | - | [DefiLlama](https://defillama.com/protocol/rhea-finance) |
| 31 | Cetus | Dexs | $12.83M | $13.12M | 98% | $65.69K | 1.52 | 16.6x (FDV) | 16.3x | - | 6/7 | - | [DefiLlama](https://defillama.com/protocol/cetus) |
| 32 | Convex Finance | Yield | $84.22M | $90.37M | 93% | $379.80K | 1.29 | 19.8x (FDV) | 18.5x | $351.24K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/convex-finance) |
| 33 | dYdX | Derivatives | $47.59M | $53.91M | 88% | $202.46K | 1.08 | 22.2x (FDV) | 19.6x | $202.46K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/dydx) |
| 34 | stake.link | Liquid Staking | $6.22M | $16.39M | 38% | $51.51K | 1.37 | 26.5x (FDV) | 10.1x | $34.97K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/stake.link) |
| 35 | Aquarius Stellar | Dexs | $8.93M | $19.98M | 45% | $61.49K | 1.07 | 27.1x (FDV) | 12.1x | $61.49K | 7/7 | - | [DefiLlama](https://defillama.com/protocol/aquarius-stellar) |
| 36 | Safe | Services | $45.51M | $57.01M | 80% | $155.57K | 1.22 | 30.5x (FDV) | 24.4x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/safe) |
| 37 | Flying Tulip | Services | $43.48M | $51.14M | 85% | $121.52K | 1.02 | 35.1x (FDV) | 29.8x | - | 2/2 | - | [DefiLlama](https://defillama.com/protocol/flying-tulip) |
| 38 | Jito | DAO Service Provider | $87.22M | $157.92M | 55% | $294.70K | 1.47 | 44.7x (FDV) | 24.7x | $7.25K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/jito) |
| 39 | KernelDAO | Liquid Restaking | $11.46M | $39.42M | 29% | $59.77K | 1.06 | 55.0x (FDV) | 16.0x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/kelp-dao) |
| 40 | Definitive | DEX Aggregator | $19.07M | $69.06M | 28% | $102.81K | 1.57 | 56.0x (FDV) | 15.5x | $20.56K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/definitive) |
| 41 | KAIO | RWA | $9.86M | $144.72M | 7% | $55.76K | 1.13 | 216.3x (FDV) | 14.7x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/kaio) |

## 필터 단계별 탈락

| 단계 | 개수 |
|---|---|
| 대상 (매출 보고 프로토콜, 부모 단위 합산) | 2247 |
| 토큰 없음 | 1253 |
| mcap 5M~100M 범위 밖 (mcap 미상 포함) | 825 |
| rev_30d < $50,000 | 103 |
| trend 계산 불가 (완결 월 6개 미만/데이터 없음) | 4 |
| trend < 1.0 | 21 |
| 최종 통과 | 41 |

## 검증 행: Infinex (필터 무관)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | Infinex | Interface | $6.55M | $32.86M | 20% | $21.79K | 1.12 | 125.7x (FDV) | 25.1x | - | - | 유통<25% | [DefiLlama](https://defillama.com/protocol/infinex) |

- 사용한 완결 월: 2026-06, 2026-07, 2026-08, 2026-09, 2026-10, 2026-11 · 합산 자식: Infinex Perp, Infinex Spot, Infinex Hyperliquid Spot, Infinex Outcome, Infinex Lighter

# 소형 코인 스크리너 — 2026-11-30

생성: 2026-11-30 12:03 KST · 출처: DefiLlama 무료 API (`/overview/fees`, `/protocols`, `/lite/protocols2`, `/summary/fees/{slug}`) + CoinGecko 무료 API (`/coins/markets`) — CoinGecko 637/789개 조회

필터: mcap $5M~$100M · rev_30d ≥ $50,000 · trend ≥ 1.0 · 토큰 보유

- rev = DefiLlama `dailyRevenue`, 자식 프로토콜은 부모(토큰) 단위로 합산
- rev_annual = rev_30d × 12 · pf = FDV(없으면 mcap) ÷ rev_annual — `(기준)` 표시
- trend = 최근 완결 3개월 월평균 ÷ 그 전 3개월 월평균 (진행 중인 달 제외)
- mcap·FDV = CoinGecko 값 우선 (없으면 DefiLlama mcap) · 유통비율 = mcap ÷ FDV · pf_mcap = mcap ÷ rev_annual
- 플래그: `mcap불일치` DefiLlama·CoinGecko mcap 차이 >30% (토큰 매핑 오류 의심) · `유통<25%` 향후 언락 희석 위험 · `pf<1 데이터확인` 매출 과대집계 의심
- FDV 기준 행: 39/39

## 결과 (39개, pf 오름차순)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ORE Protocol | Gamified Mining | $40.77M | $40.77M | 100% | $3.39M | 1.03 | 1.0x (FDV) | 1.0x | $3.35M | 1/1 | - | [DefiLlama](https://defillama.com/protocol/ore-protocol) |
| 2 | Graphite Protocol | Launchpad | $8.02M | $13.14M | 61% | $807.48K | 16.10 | 1.4x (FDV) | 0.8x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/graphite-protocol) |
| 3 | Inverse Finance | CDP | $5.35M | $5.43M | 99% | $227.23K | 1.60 | 2.0x (FDV) | 2.0x | $8.72K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/inverse-finance) |
| 4 | Chainflip | Dexs | $14.79M | $14.79M | 100% | $521.30K | 1.41 | 2.4x (FDV) | 2.4x | $521.30K | 1/5 | - | [DefiLlama](https://defillama.com/protocol/chainflip) |
| 5 | THORSwap | DEX Aggregator | $10.60M | $10.60M | 100% | $340.16K | 1.46 | 2.6x (FDV) | 2.6x | $255.10K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/thorswap) |
| 6 | Frankencoin | CDP | $8.94M | $8.94M | 100% | $276.87K | 1.06 | 2.7x (FDV) | 2.7x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/frankencoin) |
| 7 | GMX | Derivatives | $90.67M | $90.67M | 100% | $2.63M | 1.83 | 2.9x (FDV) | 2.9x | $2.47M | 1/4 | - | [DefiLlama](https://defillama.com/protocol/gmx) |
| 8 | Solv Protocol | Bridge | $23.96M | $39.20M | 61% | $1.08M | 1.13 | 3.0x (FDV) | 1.9x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/solv-protocol) |
| 9 | KyberSwap | DEX Aggregator | $19.43M | $22.38M | 87% | $506.41K | 1.08 | 3.7x (FDV) | 3.2x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/kyberswap) |
| 10 | Marinade | Staking Pool | $10.38M | $13.30M | 78% | $290.56K | 1.89 | 3.8x (FDV) | 3.0x | $145.27K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/marinade-finance) |
| 11 | Overtime | Prediction Market | $9.39M | $9.39M | 100% | $196.48K | 1.17 | 4.0x (FDV) | 4.0x | $69.40K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/overtime) |
| 12 | Dolomite | Lending | $9.18M | $17.70M | 52% | $338.69K | 1.17 | 4.4x (FDV) | 2.3x | - | 1/5 | - | [DefiLlama](https://defillama.com/protocol/dolomite) |
| 13 | Usual | RWA | $22.95M | $23.34M | 98% | $437.08K | 1.27 | 4.5x (FDV) | 4.4x | $290.61K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/usual) |
| 14 | Gains Network | Derivatives | $8.11M | $8.11M | 100% | $151.41K | 1.27 | 4.5x (FDV) | 4.5x | $41.07K | 2/4 | - | [DefiLlama](https://defillama.com/protocol/gains-network) |
| 15 | Stargate Finance | Cross Chain Bridge | $8.42M | $8.42M | 100% | $132.65K | 2.73 | 5.3x (FDV) | 5.3x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/stargate-finance) |
| 16 | Maple Finance | Lending | $81.37M | $88.38M | 92% | $1.34M | 1.50 | 5.5x (FDV) | 5.1x | $267.73K | 2/5 | - | [DefiLlama](https://defillama.com/protocol/maple-finance) |
| 17 | Meteora | Dexs | $88.83M | $155.07M | 57% | $2.17M | 2.32 | 6.0x (FDV) | 3.4x | $422.07K | 2/5 | - | [DefiLlama](https://defillama.com/protocol/meteora) |
| 18 | Securitize | RWA | $33.25M | $182.07M | 18% | $2.51M | 1.01 | 6.1x (FDV) | 1.1x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/securitize) |
| 19 | Spark | Onchain Capital Allocator | $42.06M | $119.97M | 35% | $1.47M | ∞ | 6.8x (FDV) | 2.4x | $401.30K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/spark) |
| 20 | Liquity | CDP | $13.29M | $13.44M | 99% | $157.18K | 2.42 | 7.1x (FDV) | 7.0x | $31.86K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/liquity) |
| 21 | Tokenlon | Dexs | $19.50M | $21.95M | 89% | $216.02K | 1.03 | 8.5x (FDV) | 7.5x | - | 3/5 | - | [DefiLlama](https://defillama.com/protocol/tokenlon) |
| 22 | Strike Finance Perpetuals | Derivatives | $8.08M | $11.22M | 72% | $101.15K | 1.22 | 9.2x (FDV) | 6.7x | $101.15K | 3/4 | - | [DefiLlama](https://defillama.com/protocol/strike-finance-perpetuals) |
| 23 | Orca | Dexs | $75.07M | $92.60M | 81% | $625.00K | 2.46 | 12.3x (FDV) | 10.0x | $57.69K | 4/5 | - | [DefiLlama](https://defillama.com/protocol/orca) |
| 24 | SSV Network | Staking Pool | $34.29M | $34.29M | 100% | $225.83K | 2.21 | 12.7x (FDV) | 12.7x | $225.83K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/ssv-network) |
| 25 | Venus | Lending | $37.92M | $66.71M | 57% | $405.79K | 1.78 | 13.7x (FDV) | 7.8x | $104.05K | 3/5 | - | [DefiLlama](https://defillama.com/protocol/venus-finance) |
| 26 | Rhea Finance | Lending | $10.19M | $24.90M | 41% | $125.81K | 2.52 | 16.5x (FDV) | 6.7x | - | 4/5 | - | [DefiLlama](https://defillama.com/protocol/rhea-finance) |
| 27 | Lista DAO | Lending | $43.57M | $80.60M | 54% | $376.32K | 2.36 | 17.8x (FDV) | 9.6x | $15.13K | 5/5 | - | [DefiLlama](https://defillama.com/protocol/lista-dao) |
| 28 | Tornado Cash | Privacy | $18.05M | $37.87M | 48% | $166.18K | 1.37 | 19.0x (FDV) | 9.1x | $166.18K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/tornado-cash) |
| 29 | Railgun | Privacy | $89.94M | $89.94M | 100% | $383.94K | 1.09 | 19.5x (FDV) | 19.5x | $173.80K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/railgun) |
| 30 | Cetus | Dexs | $14.58M | $14.97M | 97% | $59.98K | 1.44 | 20.8x (FDV) | 20.3x | - | 5/5 | - | [DefiLlama](https://defillama.com/protocol/cetus) |
| 31 | stake.link | Liquid Staking | $7.65M | $20.24M | 38% | $67.14K | 1.46 | 25.1x (FDV) | 9.5x | $42.30K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/stake.link) |
| 32 | dYdX | Derivatives | $58.59M | $66.37M | 88% | $203.00K | 1.27 | 27.2x (FDV) | 24.1x | $203.00K | 4/4 | - | [DefiLlama](https://defillama.com/protocol/dydx) |
| 33 | Flying Tulip | Services | $45.79M | $51.68M | 89% | $131.38K | 1.12 | 32.8x (FDV) | 29.0x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/flying-tulip) |
| 34 | Aethir | Developer Tools | $73.73M | $153.85M | 48% | $348.33K | 1.31 | 36.8x (FDV) | 17.6x | $64.85K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/aethir) |
| 35 | Safe | Services | $62.56M | $78.36M | 80% | $123.22K | 3.23 | 53.0x (FDV) | 42.3x | - | 2/2 | - | [DefiLlama](https://defillama.com/protocol/safe) |
| 36 | Definitive | DEX Aggregator | $19.28M | $70.19M | 27% | $98.09K | 2.16 | 59.6x (FDV) | 16.4x | $19.62K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/definitive) |
| 37 | Yearn | Yield Aggregator | $56.49M | $57.74M | 98% | $53.25K | 1.02 | 90.4x (FDV) | 88.4x | $41.83K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/yearn) |
| 38 | Kinetiq | Liquid Staking | $91.60M | $243.58M | 38% | $203.72K | 1.16 | 99.6x (FDV) | 37.5x | $135.30K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/kinetiq) |
| 39 | o1.exchange | Launchpad | $93.44M | $583.98M | 16% | $114.70K | 5.13 | 424.3x (FDV) | 67.9x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/o1-exchange) |

## 필터 단계별 탈락

| 단계 | 개수 |
|---|---|
| 대상 (매출 보고 프로토콜, 부모 단위 합산) | 2165 |
| 토큰 없음 | 1200 |
| mcap 5M~100M 범위 밖 (mcap 미상 포함) | 785 |
| rev_30d < $50,000 | 114 |
| trend 계산 불가 (완결 월 6개 미만/데이터 없음) | 5 |
| trend < 1.0 | 22 |
| 최종 통과 | 39 |

## 검증 행: Infinex (필터 무관)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | Infinex | Interface | $8.92M | $44.71M | 20% | $16.49K | 0.81 | 225.9x (FDV) | 45.1x | - | - | 유통<25% | [DefiLlama](https://defillama.com/protocol/infinex) |

- 사용한 완결 월: 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10 · 합산 자식: Infinex Perp, Infinex Spot, Infinex Hyperliquid Spot, Infinex Outcome, Infinex Lighter

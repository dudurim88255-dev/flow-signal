# 소형 코인 스크리너 — 2026-11-23

생성: 2026-11-23 11:06 KST · 출처: DefiLlama 무료 API (`/overview/fees`, `/protocols`, `/lite/protocols2`, `/summary/fees/{slug}`) + CoinGecko 무료 API (`/coins/markets`) — CoinGecko 622/769개 조회

필터: mcap $5M~$100M · rev_30d ≥ $50,000 · trend ≥ 1.0 · 토큰 보유

- rev = DefiLlama `dailyRevenue`, 자식 프로토콜은 부모(토큰) 단위로 합산
- rev_annual = rev_30d × 12 · pf = FDV(없으면 mcap) ÷ rev_annual — `(기준)` 표시
- trend = 최근 완결 3개월 월평균 ÷ 그 전 3개월 월평균 (진행 중인 달 제외)
- mcap·FDV = CoinGecko 값 우선 (없으면 DefiLlama mcap) · 유통비율 = mcap ÷ FDV · pf_mcap = mcap ÷ rev_annual
- 플래그: `mcap불일치` DefiLlama·CoinGecko mcap 차이 >30% (토큰 매핑 오류 의심) · `유통<25%` 향후 언락 희석 위험 · `pf<1 데이터확인` 매출 과대집계 의심
- FDV 기준 행: 37/37

## 결과 (37개, pf 오름차순)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ORE Protocol | Gamified Mining | $42.30M | $42.30M | 100% | $3.89M | 1.03 | 0.9x (FDV) | 0.9x | $3.85M | 1/1 | pf<1 데이터확인 | [DefiLlama](https://defillama.com/protocol/ore-protocol) |
| 2 | Graphite Protocol | Launchpad | $7.73M | $12.65M | 61% | $1.01M | 16.10 | 1.0x (FDV) | 0.6x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/graphite-protocol) |
| 3 | Chainflip | Dexs | $11.41M | $11.41M | 100% | $629.13K | 1.41 | 1.5x (FDV) | 1.5x | $629.13K | 1/5 | - | [DefiLlama](https://defillama.com/protocol/chainflip) |
| 4 | Inverse Finance | CDP | $5.38M | $5.47M | 98% | $257.74K | 1.60 | 1.8x (FDV) | 1.7x | $9.06K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/inverse-finance) |
| 5 | GMX | Derivatives | $78.49M | $78.49M | 100% | $2.97M | 1.83 | 2.2x (FDV) | 2.2x | $2.81M | 1/4 | - | [DefiLlama](https://defillama.com/protocol/gmx) |
| 6 | Solv Protocol | Bridge | $23.13M | $37.85M | 61% | $1.15M | 1.13 | 2.8x (FDV) | 1.7x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/solv-protocol) |
| 7 | THORSwap | DEX Aggregator | $11.21M | $11.21M | 100% | $286.33K | 1.46 | 3.3x (FDV) | 3.3x | $214.72K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/thorswap) |
| 8 | KyberSwap | DEX Aggregator | $19.18M | $22.09M | 87% | $553.56K | 1.08 | 3.3x (FDV) | 2.9x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/kyberswap) |
| 9 | Marinade | Staking Pool | $10.28M | $13.17M | 78% | $326.65K | 1.89 | 3.4x (FDV) | 2.6x | $163.32K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/marinade-finance) |
| 10 | Usual | RWA | $21.97M | $22.06M | 100% | $525.99K | 1.27 | 3.5x (FDV) | 3.5x | $374.68K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/usual) |
| 11 | Overtime | Prediction Market | $9.37M | $9.37M | 100% | $188.18K | 1.17 | 4.1x (FDV) | 4.1x | $69.60K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/overtime) |
| 12 | Liquity | CDP | $13.20M | $13.35M | 99% | $265.87K | 2.42 | 4.2x (FDV) | 4.1x | $147.58K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/liquity) |
| 13 | Stargate Finance | Cross Chain Bridge | $8.96M | $8.96M | 100% | $172.23K | 2.73 | 4.3x (FDV) | 4.3x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/stargate-finance) |
| 14 | Gains Network | Derivatives | $7.05M | $7.05M | 100% | $132.35K | 1.27 | 4.4x (FDV) | 4.4x | $27.47K | 2/4 | - | [DefiLlama](https://defillama.com/protocol/gains-network) |
| 15 | Dolomite | Lending | $9.25M | $17.83M | 52% | $333.62K | 1.17 | 4.5x (FDV) | 2.3x | - | 1/4 | - | [DefiLlama](https://defillama.com/protocol/dolomite) |
| 16 | Securitize | RWA | $29.75M | $162.83M | 18% | $2.55M | 1.01 | 5.3x (FDV) | 1.0x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/securitize) |
| 17 | Spark | Onchain Capital Allocator | $40.70M | $116.81M | 35% | $1.60M | ∞ | 6.1x (FDV) | 2.1x | $376.91K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/spark) |
| 18 | Tokenlon | Dexs | $19.58M | $22.04M | 89% | $278.29K | 1.03 | 6.6x (FDV) | 5.9x | - | 2/5 | - | [DefiLlama](https://defillama.com/protocol/tokenlon) |
| 19 | SSV Network | Staking Pool | $22.96M | $22.96M | 100% | $245.16K | 2.21 | 7.8x (FDV) | 7.8x | $245.16K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/ssv-network) |
| 20 | SoSoValue | Indexes | $94.41M | $263.60M | 36% | $2.13M | 1.17 | 10.3x (FDV) | 3.7x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/sosovalue) |
| 21 | Strike Finance Perpetuals | Derivatives | $8.27M | $11.49M | 72% | $92.08K | 1.22 | 10.4x (FDV) | 7.5x | $92.08K | 3/4 | - | [DefiLlama](https://defillama.com/protocol/strike-finance-perpetuals) |
| 22 | Ekubo Protocol | Dexs | $6.42M | $6.42M | 100% | $51.23K | 1.80 | 10.4x (FDV) | 10.4x | $49.04K | 3/5 | - | [DefiLlama](https://defillama.com/protocol/ekubo) |
| 23 | Orca | Dexs | $73.73M | $90.95M | 81% | $714.34K | 2.46 | 10.6x (FDV) | 8.6x | $191.70K | 4/5 | - | [DefiLlama](https://defillama.com/protocol/orca) |
| 24 | Venus | Lending | $36.94M | $64.99M | 57% | $415.60K | 1.78 | 13.0x (FDV) | 7.4x | $107.36K | 2/4 | - | [DefiLlama](https://defillama.com/protocol/venus-finance) |
| 25 | Lista DAO | Lending | $33.30M | $61.61M | 54% | $373.66K | 2.36 | 13.7x (FDV) | 7.4x | $17.18K | 3/4 | - | [DefiLlama](https://defillama.com/protocol/lista-dao) |
| 26 | Rhea Finance | Lending | $11.26M | $27.13M | 42% | $142.83K | 2.52 | 15.8x (FDV) | 6.6x | - | 4/4 | - | [DefiLlama](https://defillama.com/protocol/rhea-finance) |
| 27 | Cetus | Dexs | $14.32M | $14.70M | 97% | $68.66K | 1.44 | 17.8x (FDV) | 17.4x | - | 5/5 | - | [DefiLlama](https://defillama.com/protocol/cetus) |
| 28 | Tornado Cash | Privacy | $18.87M | $39.59M | 48% | $179.51K | 1.37 | 18.4x (FDV) | 8.8x | $179.51K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/tornado-cash) |
| 29 | Railgun | Privacy | $89.05M | $89.05M | 100% | $396.66K | 1.09 | 18.7x (FDV) | 18.7x | $173.80K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/railgun) |
| 30 | stake.link | Liquid Staking | $7.37M | $19.48M | 38% | $69.17K | 1.46 | 23.5x (FDV) | 8.9x | $41.58K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/stake.link) |
| 31 | dYdX | Derivatives | $58.56M | $66.33M | 88% | $228.68K | 1.27 | 24.2x (FDV) | 21.3x | $228.68K | 4/4 | - | [DefiLlama](https://defillama.com/protocol/dydx) |
| 32 | Flying Tulip | Services | $49.70M | $53.00M | 94% | $133.36K | 1.12 | 33.1x (FDV) | 31.1x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/flying-tulip) |
| 33 | Aethir | Developer Tools | $72.00M | $150.23M | 48% | $350.51K | 1.31 | 35.7x (FDV) | 17.1x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/aethir) |
| 34 | Definitive | DEX Aggregator | $19.49M | $70.96M | 27% | $126.85K | 2.16 | 46.6x (FDV) | 12.8x | $25.37K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/definitive) |
| 35 | Safe | Services | $56.70M | $71.70M | 79% | $94.57K | 3.23 | 63.2x (FDV) | 50.0x | - | 2/2 | - | [DefiLlama](https://defillama.com/protocol/safe) |
| 36 | Kinetiq | Liquid Staking | $54.26M | $167.21M | 32% | $214.58K | 1.16 | 64.9x (FDV) | 21.1x | $134.36K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/kinetiq) |
| 37 | o1.exchange | Launchpad | $97.21M | $607.59M | 16% | $137.79K | 5.13 | 367.5x (FDV) | 58.8x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/o1-exchange) |

## 필터 단계별 탈락

| 단계 | 개수 |
|---|---|
| 대상 (매출 보고 프로토콜, 부모 단위 합산) | 2134 |
| 토큰 없음 | 1193 |
| mcap 5M~100M 범위 밖 (mcap 미상 포함) | 768 |
| rev_30d < $50,000 | 107 |
| trend 계산 불가 (완결 월 6개 미만/데이터 없음) | 5 |
| trend < 1.0 | 24 |
| 최종 통과 | 37 |

## 검증 행: Infinex (필터 무관)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | Infinex | Interface | $6.30M | $31.58M | 20% | $18.39K | 0.81 | 143.1x (FDV) | 28.5x | - | - | 유통<25% | [DefiLlama](https://defillama.com/protocol/infinex) |

- 사용한 완결 월: 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10 · 합산 자식: Infinex Perp, Infinex Spot, Infinex Hyperliquid Spot, Infinex Outcome, Infinex Lighter

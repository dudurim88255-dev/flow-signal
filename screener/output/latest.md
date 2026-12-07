# 소형 코인 스크리너 — 2026-12-07

생성: 2026-12-07 11:57 KST · 출처: DefiLlama 무료 API (`/overview/fees`, `/protocols`, `/lite/protocols2`, `/summary/fees/{slug}`) + CoinGecko 무료 API (`/coins/markets`) — CoinGecko 641/797개 조회

필터: mcap $5M~$100M · rev_30d ≥ $50,000 · trend ≥ 1.0 · 토큰 보유

- rev = DefiLlama `dailyRevenue`, 자식 프로토콜은 부모(토큰) 단위로 합산
- rev_annual = rev_30d × 12 · pf = FDV(없으면 mcap) ÷ rev_annual — `(기준)` 표시
- trend = 최근 완결 3개월 월평균 ÷ 그 전 3개월 월평균 (진행 중인 달 제외)
- mcap·FDV = CoinGecko 값 우선 (없으면 DefiLlama mcap) · 유통비율 = mcap ÷ FDV · pf_mcap = mcap ÷ rev_annual
- 플래그: `mcap불일치` DefiLlama·CoinGecko mcap 차이 >30% (토큰 매핑 오류 의심) · `유통<25%` 향후 언락 희석 위험 · `pf<1 데이터확인` 매출 과대집계 의심
- FDV 기준 행: 45/45

## 결과 (45개, pf 오름차순)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Graphite Protocol | Launchpad | $6.29M | $10.31M | 61% | $730.23K | 23.05 | 1.2x (FDV) | 0.7x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/graphite-protocol) |
| 2 | ORE Protocol | Gamified Mining | $40.37M | $40.37M | 100% | $2.70M | 1.18 | 1.2x (FDV) | 1.2x | $2.67M | 1/1 | - | [DefiLlama](https://defillama.com/protocol/ore-protocol) |
| 3 | THORSwap | DEX Aggregator | $8.58M | $8.58M | 100% | $444.16K | 1.95 | 1.6x (FDV) | 1.6x | $333.05K | 1/3 | - | [DefiLlama](https://defillama.com/protocol/thorswap) |
| 4 | GMX | Derivatives | $75.02M | $75.02M | 100% | $2.70M | 2.17 | 2.3x (FDV) | 2.3x | $2.36M | 1/4 | - | [DefiLlama](https://defillama.com/protocol/gmx) |
| 5 | CoWSwap | DEX Aggregator | $48.13M | $83.77M | 57% | $3.00M | 1.17 | 2.3x (FDV) | 1.3x | - | 2/3 | - | [DefiLlama](https://defillama.com/protocol/cowswap) |
| 6 | Frankencoin | CDP | $8.76M | $8.76M | 100% | $291.27K | 12.17 | 2.5x (FDV) | 2.5x | - | 1/3 | - | [DefiLlama](https://defillama.com/protocol/frankencoin) |
| 7 | Solv Protocol | Bridge | $20.69M | $32.79M | 63% | $991.36K | 1.19 | 2.8x (FDV) | 1.7x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/solv-protocol) |
| 8 | Usual | RWA | $20.01M | $20.08M | 100% | $582.55K | 1.12 | 2.9x (FDV) | 2.9x | $440.98K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/usual) |
| 9 | Dolomite | Lending | $7.36M | $14.10M | 52% | $358.58K | 1.43 | 3.3x (FDV) | 1.7x | - | 1/6 | - | [DefiLlama](https://defillama.com/protocol/dolomite) |
| 10 | Chainflip | Dexs | $15.20M | $15.20M | 100% | $330.88K | 1.81 | 3.8x (FDV) | 3.8x | $330.88K | 1/8 | - | [DefiLlama](https://defillama.com/protocol/chainflip) |
| 11 | Marinade | Staking Pool | $9.41M | $12.05M | 78% | $256.92K | 1.91 | 3.9x (FDV) | 3.1x | $128.45K | 1/2 | - | [DefiLlama](https://defillama.com/protocol/marinade-finance) |
| 12 | Trust Wallet | Interface | $98.46M | $236.31M | 42% | $4.92M | 4.09 | 4.0x (FDV) | 1.7x | $10.87K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/trust-wallet) |
| 13 | Venus | Lending | $34.16M | $60.10M | 57% | $1.23M | 1.49 | 4.1x (FDV) | 2.3x | $266.85K | 2/6 | - | [DefiLlama](https://defillama.com/protocol/venus-finance) |
| 14 | Maple Finance | Lending | $76.06M | $82.62M | 92% | $1.58M | 1.41 | 4.4x (FDV) | 4.0x | $315.26K | 3/6 | - | [DefiLlama](https://defillama.com/protocol/maple-finance) |
| 15 | Veranta | Derivatives | $19.35M | $48.75M | 40% | $831.07K | 2.12 | 4.9x (FDV) | 1.9x | $309.76K | 2/4 | - | [DefiLlama](https://defillama.com/protocol/veranta) |
| 16 | Liquity | CDP | $11.14M | $11.26M | 99% | $162.95K | 2.28 | 5.8x (FDV) | 5.7x | $38.98K | 2/3 | - | [DefiLlama](https://defillama.com/protocol/liquity) |
| 17 | Tokenlon | Dexs | $17.27M | $19.43M | 89% | $240.02K | 1.02 | 6.7x (FDV) | 6.0x | - | 2/8 | - | [DefiLlama](https://defillama.com/protocol/tokenlon) |
| 18 | Spark | Lending | $40.21M | $114.69M | 35% | $1.34M | 3.30 | 7.1x (FDV) | 2.5x | $379.89K | 4/6 | - | [DefiLlama](https://defillama.com/protocol/spark) |
| 19 | Meteora | Dexs | $90.87M | $158.46M | 57% | $1.83M | 1.60 | 7.2x (FDV) | 4.1x | $394.84K | 3/8 | - | [DefiLlama](https://defillama.com/protocol/meteora) |
| 20 | Strike Finance Perpetuals | Derivatives | $7.55M | $10.49M | 72% | $118.10K | 1.83 | 7.4x (FDV) | 5.3x | $118.10K | 3/4 | - | [DefiLlama](https://defillama.com/protocol/strike-finance-perpetuals) |
| 21 | Benqi | Liquid Staking | $10.16M | $10.16M | 100% | $111.96K | 1.22 | 7.6x (FDV) | 7.6x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/benqi) |
| 22 | Save Protocol | Lending | $7.48M | $7.48M | 100% | $71.89K | 1.05 | 8.7x (FDV) | 8.7x | - | 5/6 | - | [DefiLlama](https://defillama.com/protocol/save-protocol) |
| 23 | Railgun | Privacy | $53.98M | $53.98M | 100% | $452.31K | 1.21 | 9.9x (FDV) | 9.9x | $145.58K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/railgun) |
| 24 | Orca | Dexs | $66.32M | $81.81M | 81% | $672.69K | 2.18 | 10.1x (FDV) | 8.2x | $62.09K | 4/8 | - | [DefiLlama](https://defillama.com/protocol/orca) |
| 25 | Lista DAO | CDP | $34.14M | $63.16M | 54% | $517.09K | 1.36 | 10.2x (FDV) | 5.5x | $17.23K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/lista-dao) |
| 26 | Tree News | SoFi | $14.46M | $18.01M | 80% | $132.00K | 1.48 | 11.4x (FDV) | 9.1x | $132.00K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/tree-news) |
| 27 | Threshold Network | Decentralized BTC | $34.92M | $34.92M | 100% | $242.36K | 1.58 | 12.0x (FDV) | 12.0x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/threshold-network) |
| 28 | SSV Network | Staking Pool | $29.45M | $29.45M | 100% | $203.84K | 1.56 | 12.0x (FDV) | 12.0x | $203.84K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/ssv-network) |
| 29 | Yield Basis | Leveraged Farming | $17.64M | $43.29M | 41% | $282.09K | 1.02 | 12.8x (FDV) | 5.2x | $282.09K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/yield-basis) |
| 30 | Fluid | Lending | $85.41M | $102.04M | 84% | $635.29K | 1.16 | 13.4x (FDV) | 11.2x | - | 6/6 | - | [DefiLlama](https://defillama.com/protocol/fluid) |
| 31 | Cetus | Dexs | $12.59M | $12.92M | 97% | $71.19K | 1.52 | 15.1x (FDV) | 14.7x | - | 5/8 | - | [DefiLlama](https://defillama.com/protocol/cetus) |
| 32 | Convex Finance | Yield | $77.79M | $83.47M | 93% | $456.33K | 1.29 | 15.2x (FDV) | 14.2x | $424.57K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/convex-finance) |
| 33 | Rhea Finance | Dexs | $11.32M | $27.46M | 41% | $129.05K | 2.88 | 17.7x (FDV) | 7.3x | - | 6/8 | - | [DefiLlama](https://defillama.com/protocol/rhea-finance) |
| 34 | dYdX | Derivatives | $45.11M | $51.09M | 88% | $194.67K | 1.08 | 21.9x (FDV) | 19.3x | $194.67K | 4/4 | - | [DefiLlama](https://defillama.com/protocol/dydx) |
| 35 | stake.link | Liquid Staking | $6.75M | $17.88M | 38% | $58.15K | 1.37 | 25.6x (FDV) | 9.7x | $37.77K | 2/2 | - | [DefiLlama](https://defillama.com/protocol/stake.link) |
| 36 | Aquarius Stellar | Dexs | $8.80M | $19.71M | 45% | $63.31K | 1.07 | 25.9x (FDV) | 11.6x | $63.31K | 7/8 | - | [DefiLlama](https://defillama.com/protocol/aquarius-stellar) |
| 37 | Flying Tulip | Services | $44.42M | $51.50M | 86% | $125.77K | 1.02 | 34.1x (FDV) | 29.4x | - | 1/2 | - | [DefiLlama](https://defillama.com/protocol/flying-tulip) |
| 38 | Safe | Services | $48.17M | $60.34M | 80% | $132.29K | 6.86 | 38.0x (FDV) | 30.3x | - | 2/2 | - | [DefiLlama](https://defillama.com/protocol/safe) |
| 39 | Jito | DAO Service Provider | $88.02M | $159.37M | 55% | $326.17K | 1.36 | 40.7x (FDV) | 22.5x | $8.13K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/jito) |
| 40 | KernelDAO | Liquid Restaking | $10.35M | $35.61M | 29% | $67.07K | 1.06 | 44.2x (FDV) | 12.9x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/kelp-dao) |
| 41 | Definitive | DEX Aggregator | $17.73M | $64.38M | 28% | $96.33K | 1.57 | 55.7x (FDV) | 15.3x | $19.26K | 3/3 | - | [DefiLlama](https://defillama.com/protocol/definitive) |
| 42 | Yearn | Yield Aggregator | $50.84M | $51.97M | 98% | $52.97K | 1.11 | 81.8x (FDV) | 80.0x | $42.19K | 1/1 | - | [DefiLlama](https://defillama.com/protocol/yearn) |
| 43 | VVS Finance | Dexs | $23.73M | $51.82M | 46% | $50.80K | 2.10 | 85.0x (FDV) | 38.9x | $36.63K | 8/8 | - | [DefiLlama](https://defillama.com/protocol/vvs-finance) |
| 44 | Lombard | Restaked BTC | $23.94M | $57.08M | 42% | $55.14K | 2.11 | 86.3x (FDV) | 36.2x | - | 1/1 | - | [DefiLlama](https://defillama.com/protocol/lombard-finance) |
| 45 | KAIO | RWA | $9.75M | $143.16M | 7% | $51.96K | 1.13 | 229.6x (FDV) | 15.6x | - | 2/2 | 유통<25% | [DefiLlama](https://defillama.com/protocol/kaio) |

## 필터 단계별 탈락

| 단계 | 개수 |
|---|---|
| 대상 (매출 보고 프로토콜, 부모 단위 합산) | 2221 |
| 토큰 없음 | 1240 |
| mcap 5M~100M 범위 밖 (mcap 미상 포함) | 810 |
| rev_30d < $50,000 | 103 |
| trend 계산 불가 (완결 월 6개 미만/데이터 없음) | 4 |
| trend < 1.0 | 19 |
| 최종 통과 | 45 |

## 검증 행: Infinex (필터 무관)

| # | 이름 | 분야 | mcap | FDV | 유통비율 | rev_30d | trend | pf (기준) | pf_mcap | holders_rev_30d | 분야 내 pf 순위 | 플래그 | 링크 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | Infinex | Interface | $6.17M | $30.92M | 20% | $21.18K | 1.12 | 121.7x (FDV) | 24.3x | - | - | 유통<25% | [DefiLlama](https://defillama.com/protocol/infinex) |

- 사용한 완결 월: 2026-06, 2026-07, 2026-08, 2026-09, 2026-10, 2026-11 · 합산 자식: Infinex Perp, Infinex Spot, Infinex Hyperliquid Spot, Infinex Outcome, Infinex Lighter

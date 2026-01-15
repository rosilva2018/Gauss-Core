# 

```mermaid
flowchart LR

  subgraph A[Fontes de Dados]
    A1[Carteira / Broker]
    A2[Preços & OHLCV]
    A3[Macro & Taxas]
    A4[Fundamentos]
    A5[Notícias / Sentimento]
  end

  subgraph B[Ingestão & Qualidade]
    B1[ETL / Collectors]
    B2[Normalização]
    B3[Data Quality]
  end

  subgraph C[Armazenamento]
    C1[(Data Lake)]
    C2[(Time Series DB)]
    C3[(Feature Store)]
    C4[(Portfolio DB)]
  end

  subgraph D[Research & Simulação]
    D1[Research API / Notebooks]
    D2[Backtesting]
    D3[Simulação<br/>Custos & Impostos]
  end

  subgraph E[Modelos Quant]
    E1[Forecast Retorno]
    E2[Fatores]
    E3[Detecção de Regime]
    E4[Correlação / Covariância]
  end

  subgraph F[Risco & Restrições]
    F1[VaR / CVaR]
    F2[Drawdown]
    F3[Concentração]
    F4[Liquidez]
  end

  subgraph G[Otimização]
    G1[Função Objetivo]
    G2[Otimizador]
    G3[Plano de Rebalanceamento]
  end

  subgraph H[Execução]
    H1[Construção de Ordens]
    H2[Checagens Pré-Trade]
    H3[Execução]
  end

  subgraph I[Monitoramento]
    I1[Performance]
    I2[Risco]
    I3[Drift de Modelo]
    I4[Auditoria]
  end

  A --> B --> C
  C --> D --> E --> F --> G --> H --> C4
  H --> C4
  C --> I
  E --> I
  F --> I
  G --> I
```


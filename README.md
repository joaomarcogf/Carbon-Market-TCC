# Projeção do preço do carbono no EU ETS

TCC de Engenharia de Produção (PUC-Rio) em parceria com a Petrobras.

**Autores:** João Marco Ferreira, Mariana Capistrano e Pedro Brun Cotrim
**Orientador:** Prof. Igor Tona Peres

O trabalho busca uma projeção de longo prazo para o preço da permissão de emissão europeia (EUA). Este
repositório reúne o código das duas primeiras etapas técnicas em um único notebook executável.

## Conteúdo

| Arquivo | O que é |
|---|---|
| `pipeline_eua_sprints_2_e_3.ipynb` | Notebook consolidado (Partes A e B, descritas abaixo) |
| `requirements.txt` | Bibliotecas Python necessárias |
| `dados/raw/` | Dados brutos baixados das fontes públicas (cache) |
| `dados/processed/` | Bases tratadas, geradas pela Parte A |
| `figuras/` | Gráficos da análise exploratória, gerados pela Parte A |

### Parte A: base de dados e análise exploratória (Sprint 2)

1. **Coleta** de oito blocos de fontes públicas: preço da EUA (ICAP), commodities e bolsa (Yahoo Finance e
   World Bank Pink Sheet), câmbio (BCE), setor elétrico por país (Ember e Eurostat), clima (Open-Meteo e
   Eurostat), população, produção industrial e inflação (Eurostat) e índices de incerteza (EPU e CPU).
2. **Tratamento:** conversão para euro, deflação pelo HICP sem energia, normalização por tCO₂, agregação dos
   27 países em UE-27 e variáveis derivadas.
3. **Análise exploratória** em 14 blocos: cobertura, descritivas, sazonalidade, correlações,
   estacionariedade, cointegração, quebras estruturais, não linearidade, multicolinearidade, Granger e
   heterogeneidade entre países.
4. **Exportação** das bases, entre elas `dados/processed/base_simplificada.xlsx`, usada na modelagem.

### Parte B: experimentos da camada estatística (Sprint 3)

Base mensal de janeiro de 2019 a maio de 2026 (89 meses), em logaritmo, com seis determinantes: gás TTF,
produção industrial, razão gás/carvão, Brent, STOXX 600 e participação eólica + solar.

| Experimento | Resultado |
|---|---|
| **E1:** naive contra média histórica e dois OLS com os determinantes (previsão de 1 mês, 40 previsões fora da amostra) | Nenhum modelo supera o naive; erros de 6% a 14% maiores, sem diferença significativa (Diebold-Mariano) |
| **E2:** ARDL com correção de erros (bounds test, elasticidades, robustez, ridge e validação) | Sem cointegração (F = 1,48, abaixo do limite de 2,03 a 10%); erro 8% maior que o naive fora da amostra |

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook pipeline_eua_sprints_2_e_3.ipynb   # depois: Kernel → Restart & Run All
```

Rode a partir desta pasta. Com o cache em `dados/raw/`, nada é baixado e o notebook reproduz os números dos
relatórios das Sprints 2 e 3 em menos de um minuto. Sem o cache, ele baixa os dados das fontes, e os
números podem mudar porque as fontes são revisadas e ganham meses novos.

A Parte B pode ser rodada sozinha, desde que `dados/processed/base_simplificada.xlsx` exista.

## Observações

* O arquivo bruto do Ember (`ember_monthly_long.csv`, cerca de 70 MB) fica guardado compactado como
  `ember_monthly_long.csv.gz`, que o notebook lê diretamente.
* A tabela de TNAC e emissões verificadas da camada estrutural (`estrutural_tnac_A_CONFERIR.csv`) ainda
  precisa ser conferida contra as publicações da Comissão Europeia antes de ser usada na calibração.

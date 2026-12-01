# ✈️ Análise de Precificação e Comportamento de Compra — Passagens Aéreas

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?style=flat&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualização-4C72B0?style=flat)
![Status](https://img.shields.io/badge/Status-Concluído-2E7D32?style=flat)

Diagnóstico exploratório e estatístico desenvolvido para apoiar a **equipe comercial** na definição de estratégias de precificação dinâmica, campanhas de compra antecipada (*Early Bird*) e mitigação de perdas por cancelamento e reembolso.

**Autor:** Kayon Tavares Feliciano

---

## 📁 Estrutura do Repositório

```text
📦 analise-passagens-aereas
├── 📂 imagens/
│   ├── grafico_1_boxplot_classes.png        # Boxplot: valor pago por classe vs. média geral
│   ├── grafico_2_antecedencia_classes.png   # Barras: preço médio por janela de antecedência
│   └── grafico_3_volume_vs_receita.png      # Assimetria comercial: volume vs. receita efetiva
├── Passagens_Areas_3.ipynb                  # Notebook completo (auditoria, ETL, estatística e gráficos)
├── reservas.csv                             # Base transacional de reservas (55.000 registros)
├── voos.csv                                 # Tabela dimensão de voos (10.600 registros)
├── relatorio_precificacao_passagens.pdf     # Relatório Técnico Executivo ilustrado
└── README.md                                # Documentação do projeto
```

---

## 🎯 Problema de Negócio e Metodologia

A partir do cruzamento entre **55.000 reservas** (`reservas.csv`) e **10.600 voos** (`voos.csv`), o estudo respondeu a quatro perguntas centrais:

1. **Qualidade e Regra de Receita Efetiva:** Das 55.000 reservas, **48.285 (87,79%)** foram confirmadas, **4.531 (8,24%)** canceladas e **2.184 (3,97%)** reembolsadas. Reservas não confirmadas foram isoladas das métricas de precificação para evitar distorção no faturamento realizado (**R$ 43,10 milhões**).
2. **Distorção da Média Geral:** Explicação estatística e visual do motivo pelo qual o desvio padrão geral (**R$ 907,56**) supera a média consolidada (**R$ 892,54**).
3. **Efeito da Antecedência de Compra:** Segmentação das reservas em três janelas (`≤ 7 dias`, `8 a 30 dias` e `> 30 dias`) para medir o encarecimento de última hora dentro de cada cabine.
4. **Recomendações Comerciais:** Plano de ação orientado a dados para aumento de margem, *upsell* entre cabines e retenção de reembolsos.

---

## 📊 Principais Resultados

### 1. Estatística Descritiva por Classe (Reservas Confirmadas)

| Segmento | Volume | % Volume | Receita Efetiva | % Receita | Média | Mediana | Desvio Padrão |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Geral (Consolidado)** | **48.285** | **100,00%** | **R$ 43,10 Mi** | **100,00%** | **R$ 892,54** | **R$ 599,86** | **R$ 907,56** |
| **Econômica** | 33.727 | 69,85% | R$ 16,20 Mi | 37,59% | R$ 480,34 | R$ 478,16 | R$ 168,48 |
| **Premium** | 9.660 | 20,01% | R$ 11,12 Mi | 25,81% | R$ 1.151,42 | R$ 1.147,08 | R$ 298,29 |
| **Executiva** | 4.898 | 10,14% | R$ 15,77 Mi | 36,60% | R$ 3.220,32 | R$ 3.221,28 | R$ 1.013,97 |

![Distribuição do Valor Pago por Classe](imagens/grafico_1_boxplot_classes.png)

> **Por que a média geral não representa o cliente típico?** A distribuição consolidada possui forte assimetria à direita: a classe **Econômica** concentra quase 70% do volume com mediana de **R$ 478,16**, enquanto a **Executiva** (apenas 10,14% dos bilhetes) possui preços até 6,7x maiores, puxando a média geral para **R$ 892,54** e inflando a dispersão.

---

### 2. Impacto da Antecedência de Compra (`≤ 7 dias` vs. `> 30 dias`)

| Classe | Preço Médio (`≤ 7 dias`) | Preço Médio (`8 a 30 dias`) | Preço Médio (`> 30 dias`) | Variação (`≤ 7` vs. `> 30 dias`) |
| :--- | :---: | :---: | :---: | :---: |
| **Econômica** | R$ 524,92 | R$ 466,03 | R$ 450,83 | **+16,44%** |
| **Premium** | R$ 1.267,56 | R$ 1.113,07 | R$ 1.077,85 | **+17,60%** |
| **Executiva** | R$ 3.505,26 | R$ 3.142,16 | R$ 3.016,98 | **+16,18%** |

![Preço Médio por Janela de Antecedência](imagens/grafico_2_antecedencia_classes.png)

---

## 💡 Síntese dos Insights e Recomendações

1. **Campanhas *Early Bird* na Janela Intermediária:** Como **48,07%** das vendas ocorrem entre `8 e 30 dias` antes do embarque e compras na última semana encarecem até **17,60%**, recomenda-se oferecer incentivos de antecipação para migrar clientes recorrentes para a faixa `> 30 dias`, aumentando a previsibilidade de ocupação sem abrir mão da margem cheia nas compras corporativas de última hora (`≤ 7 dias`).
2. **Estratégia Dual de Cabine (*Escala vs. Margem*):** A classe **Executiva** gera quase o mesmo faturamento total da **Econômica** (**R$ 15,77 Mi** vs. **R$ 16,20 Mi**) com um sétimo do volume. Recomenda-se usar a Econômica para giro de inventário em aeronaves maiores e ofertar *upgrades* dinâmicos para a **Premium** na janela intermediária.
3. **Retenção de Cancelamentos e Reembolsos:** Os **12,21%** de bilhetes não convertidos representam **R$ 5,98 milhões** em receita perdida. Recomenda-se a criação de tarifas flexíveis monetizadas no checkout e conversão de reembolsos em **vouchers com bônus de 5%** para reter o capital dentro da agência.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3** (`pandas`, `matplotlib`, `seaborn`, `statistics`)
* **Google Colaboratory** (ambiente de desenvolvimento e análise)

---

## 🤖 Nota de Transparência (Uso de Inteligência Artificial)

Durante o desenvolvimento deste projeto, ferramentas de Inteligência Artificial generativa foram utilizadas como **assistente técnico de apoio** nas seguintes frentes:

* **Tira-dúvidas pontuais:** Esclarecimento de sintaxe em Python (`pandas` e `seaborn`), boas práticas de manipulação de datas e resolução de comandos de versionamento no Git/GitHub.
* **Visualização de dados:** Refinamento estético e formatação dos gráficos comparativos exportados para o repositório.
* **Documentação e relatório:** Apoio na estruturação editorial e diagramação do relatório executivo em PDF e deste `README.md`.

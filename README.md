# Análise de Performance Comercial e Comportamento do Cliente | Olist

Análise exploratória do e-commerce da Olist, com foco em desempenho comercial, experiência do cliente e eficiência operacional. O resultado é um dashboard em Power BI e uma apresentação com recomendações de negócio.

![Dashboard Power BI](images/dashboard.png)

🔗 [Abrir o dashboard interativo](https://app.powerbi.com/view?r=eyJrIjoiM2JiYjJkZDItYzNjMS00YTY1LTkwMDctNjMzNjQ2ZTI5OTA5IiwidCI6IjZmMmVlYTM5LWY3ZjgtNDJlZi04Y2RmLWU0NWYyZDlhOWMzZCJ9) · 📄 [Apresentação (PDF)](apresentacao/apresentacao-olist.pdf) · 🎥 [Apresentação em vídeo](apresentacao/apresentacao-olist.mp4) · 📊 [Baixar o arquivo .pbix](https://github.com/JuliaRobertaFP/olist-analise-ecommerce/releases/latest)

---

## Contexto e objetivo

A Olist conecta pequenos e médios lojistas (sellers) aos principais marketplaces do Brasil. O objetivo do projeto foi investigar três frentes:

- **Desempenho comercial:** evolução do faturamento entre 2016 e 2018.
- **Experiência do cliente:** satisfação, recompra e comportamento de compra.
- **Eficiência operacional:** entregas no prazo e tempo de aprovação de pagamentos.

## Base de dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), disponível no Kaggle. Base pública com cerca de 100 mil pedidos reais e anonimizados, realizados entre 2016 e 2018, distribuídos em tabelas de pedidos, itens, pagamentos, clientes, sellers e avaliações.

## Ferramentas

| Ferramenta | Uso no projeto |
|---|---|
| Power BI | Modelagem dos dados, medidas DAX e construção do dashboard |
| Power Query | Importação e preparação das tabelas |
| PowerPoint | Apresentação dos resultados e recomendações |

## Indicadores

| Indicador | Resultado |
|---|---:|
| Faturamento acumulado (2016–2018) | R$ 16,01 mi |
| Crescimento do faturamento em 2018 | 20% |
| Total de clientes | 96 mil |
| Clientes que fizeram recompra | 3 mil |
| Taxa de recompra | 3,12% |
| Recompras feitas com outro seller | 70,04% |
| Clientes satisfeitos ¹ | 77,07% |
| Entregas no prazo | 93,43% |
| Tempo médio de aprovação do pagamento | 1,87 → 0,51 dia (2016 → 2018) |
| Média de itens por pedido | 1,13 |

¹ Foram considerados satisfeitos os clientes com nota de avaliação maior ou igual a 4 (escala de 1 a 5).

O dashboard permite filtrar os indicadores por **ano**, **estado** e **tipo de pagamento**.

## Principais achados

**1. Crescimento comercial.** O faturamento passou de R$ 0,1 mi em 2016 para R$ 7,2 mi em 2017 e R$ 8,7 mi em 2018.

**2. Operação eficiente.** 93,43% dos pedidos foram entregues no prazo, e o tempo médio de aprovação do pagamento caiu de 1,87 para 0,51 dia no período. 77,07% dos clientes avaliaram a experiência de forma positiva.

**3. Baixa recorrência.** De uma base de 96 mil clientes, apenas 3 mil voltaram a comprar (3,12%). As compras são predominantemente pontuais: a maioria dos pedidos tem apenas um item.

**4. Recompra pulverizada entre sellers.** 70,04% das recompras aconteceram com um seller diferente do da primeira compra. A fidelização, quando ocorre, não está concentrada em um lojista específico.

> **Conclusão:** a principal oportunidade identificada está na **retenção e fidelização de clientes**.

## Recomendações

![Recomendações, riscos e próximos passos](images/recomendacoes.png)

- Criar ações de relacionamento após a compra.
- Recomendar produtos complementares.
- Estimular uma segunda compra.
- Fortalecer a presença da Olist durante a jornada do cliente.

**Riscos considerados:** aumento de custos e possível redução de margem; incentivos que geram recompra pontual, sem fidelização sustentável; possível conflito de interesses com sellers; retorno abaixo do investimento.

**Próximos passos:** testar as iniciativas de retenção em pequena escala, medir o impacto sobre recompra e margem, e ampliar apenas as ações com retorno comprovado.

### Cenário potencial

Se a taxa de recompra subisse de **3,12% para 10%**, com uma única compra adicional por cliente e o valor médio por pedido mantido próximo ao atual, a receita incremental estimada seria de **R$ 1,06 mi**.

*Trata-se de uma simulação com premissas simplificadas, não de uma projeção.*

## Limitações

- A base cobre de setembro de 2016 a 2018, e **2016 e 2018 não estão completos**. O crescimento de 2018 compara um ano parcial com 2017 completo, então deve ser lido com cautela.
- O faturamento foi calculado a partir do valor pago pelos clientes (`payment_value`).
- Os dados são de um período passado e servem para fins de estudo, não refletindo a situação atual da empresa.

## Estrutura do repositório

```
olist-analise-ecommerce/
├── README.md
├── images/
│   ├── dashboard.png
│   └── recomendacoes.png
└── apresentacao/
    ├── apresentacao-olist.pdf
    └── apresentacao-olist.mp4
```

O arquivo do Power BI (`.pbix`, 53 MB) está disponível na página de [Releases](https://github.com/JuliaRobertaFP/olist-analise-ecommerce/releases/latest). Para abrir, use o [Power BI Desktop](https://www.microsoft.com/pt-br/power-platform/products/power-bi/desktop) (gratuito).

## Competências aplicadas

Análise exploratória · Construção de KPIs · Modelagem de dados · Visualização de dados · Storytelling com dados · Recomendação de negócio

---

**Júlia Roberta** · [LinkedIn](https://www.linkedin.com/in/j%C3%BAlia-roberta-618a43257) · juuliapaulini@gmail.com

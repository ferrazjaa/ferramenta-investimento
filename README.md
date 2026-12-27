# 📊 Ferramenta de Simulação de Investimentos

## Sobre o projeto

Esta planilha foi desenvolvida para simular o crescimento de patrimônio por meio de investimentos mensais em Fundos de Investimento Imobiliário (FIIs).

A ferramenta permite personalizar o valor investido mensalmente, o prazo de investimento e a taxa de rendimento, além de visualizar uma sugestão de distribuição dos investimentos de acordo com o perfil do investidor.

## 🎯 O que a ferramenta responde?

A ferramenta responde às seguintes perguntas:

| Pergunta | Onde encontrar a resposta |
|---|---|
| Quanto investir por mês? | Campo D17 – Investimento mensal |
| Por quantos anos investir? | Campo D18 – Prazo de investimento |
| Qual a taxa de rendimento mensal? | Campo D19 – Taxa de rendimento |
| Quanto de patrimônio será acumulado? | Campo D20 – Patrimônio acumulado |
| Quanto receberá de dividendos por mês? | Campo D21 – Dividendos mensais |

Além disso, a planilha apresenta cenários de acumulação de patrimônio e dividendos para diferentes períodos: 2, 5, 10, 20 e 30 anos.

## 🧮 Fórmulas utilizadas

### 1. VF (Valor Futuro)

A função VF é utilizada para calcular o patrimônio acumulado ao longo do tempo, considerando os aportes mensais e uma taxa de rendimento.

**Fórmula utilizada:**

`=VF(taxa_mensal;qtd_anos*12;aporte*-1)`

A função considera:
- Taxa de rendimento mensal;
- Quantidade de anos multiplicada por 12 meses;
- Valor do aporte mensal.

O resultado é apresentado no campo D20.

A mesma lógica é utilizada na seção de cenários para calcular o patrimônio acumulado em diferentes períodos.

### 2. PROCV

A função PROCV é utilizada para buscar automaticamente os percentuais de distribuição dos investimentos conforme o perfil selecionado.

**Fórmula utilizada:**

`=PROCV(perfil&"-"&B37;tbl_apoio!$A:$D;4;FALSO)`

A busca combina o perfil do investidor com o tipo de FII, formando uma chave de pesquisa.

A tabela de apoio contém os percentuais correspondentes a cada combinação.

O resultado determina:
- O percentual recomendado para cada categoria de FII;
- O valor financeiro destinado a cada categoria, considerando o aporte mensal.

A busca é realizada na aba `tbl_apoio`.

## 📌 Intervalos nomeados

Foram utilizados intervalos nomeados para facilitar a leitura das fórmulas e tornar a planilha mais organizada.

| Nome | Finalidade |
|---|---|
| `salario` | Salário informado pelo usuário |
| `rendimento_carteira` | Rendimento mensal da carteira |
| `percentual_investimento` | Percentual do salário destinado aos investimentos |
| `sugestao_ivestimento` | Valor sugerido para investir |
| `aporte` | Valor do investimento mensal |
| `qtd_anos` | Prazo do investimento em anos |
| `taxa_mensal` | Taxa de rendimento mensal |
| `patrimonio` | Patrimônio acumulado |
| `perfil` | Perfil do investidor selecionado |
| `perfil_investidor` | Referência ao perfil do investidor |

**Observação:** alguns intervalos nomeados precisam ter suas referências corrigidas no arquivo atual, pois apresentam `#REF!`.

## 📈 Perfis de investidores e percentuais

A ferramenta apresenta três perfis de investidores, cada um com uma distribuição diferente entre as categorias de FIIs.

Os percentuais estão cadastrados na aba `tbl_apoio`.

| Tipo de FII | Conservador | Moderado | Agressivo |
|---|---:|---:|---:|
| Papel | 30% | 32% | 50% |
| Tijolo | 50% | 35% | 10% |
| Híbridos | 10% | 8% | 5% |
| FOFs | 10% | 5% | 5% |
| Desenvolvimento | 0% | 10% | 20% |
| Hotelarias | 0% | 10% | 10% |
| **Total** | **100%** | **100%** | **100%** |

Os percentuais estão organizados de acordo com os três perfis apresentados na ferramenta de referência do Expert e são utilizados pela função PROCV para calcular a distribuição dos aportes.

## 🎨 Modificações realizadas em relação à ferramenta original do Expert

Foram realizadas algumas melhorias para tornar a ferramenta mais flexível, organizada e fácil de utilizar:

- **Personalização do percentual de investimento:** na ferramenta original, o percentual sugerido era fixo em 30%. Nesta versão, o usuário pode escolher qual porcentagem do salário deseja investir.
- **Sugestão automática de investimento:** o valor sugerido é calculado automaticamente com base no salário e no percentual escolhido.
- **Alteração das cores:** a identidade visual foi modificada para melhorar a apresentação e a organização das informações.
- **Intervalos nomeados:** foram utilizados nomes para identificar as células e facilitar a compreensão das fórmulas.
- **Organização visual:** os campos de configuração, simulação, cenários e distribuição dos investimentos foram organizados para facilitar a utilização.

## 🛠️ Tecnologias e recursos utilizados

- Microsoft Excel
- Fórmulas financeiras (VF)
- PROCV
- Intervalos nomeados
- Formatação condicional e personalização visual
- Tabelas de apoio

## 📂 Estrutura da planilha

**Página Inicial:** interface principal, onde o usuário informa os dados, visualiza as projeções e consulta a distribuição dos investimentos.

**tbl_apoio:** tabela auxiliar que armazena os percentuais de distribuição para cada perfil de investidor e categoria de FII.

---
## 🖼️ Créditos da imagem

A imagem utilizada na planilha foi obtida no site [Pixnio](https://pixnio.com/pt/objetos/notas/moedas-de-metal/dinheiro-moedas-dinheiro-moedas-poupanca).

- **Fonte:** Pixnio
- **Link:** https://pixnio.com/pt/objetos/notas/moedas-de-metal/dinheiro-moedas-dinheiro-moedas-poupanca

Imagem utilizada para fins ilustrativos na apresentação da ferramenta.

*Projeto desenvolvido com o objetivo de praticar e aprimorar conhecimentos em Excel, fórmulas financeiras, funções de busca e organização de dados.*

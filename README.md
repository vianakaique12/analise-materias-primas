# 🌾 Análise de Preços de Matérias-Primas Agrícolas

Análise exploratória de dados (EDA) sobre a evolução dos preços de **12 matérias-primas agrícolas** ao longo de **30 anos (1990–2020)**, utilizando Python e suas principais bibliotecas de ciência de dados.

---

## 📋 Sobre o Projeto

Este projeto investiga como os preços de commodities agrícolas se comportaram ao longo das últimas três décadas, identificando tendências de mercado, correlações entre materiais e padrões de variação mensal.

**Matérias-primas analisadas:**
- Lã grossa (Coarse Wool)
- Copra
- Algodão (Cotton)
- Lã fina (Fine Wool)
- Madeira tora dura (Hard Log)
- Madeira serrada dura (Hard Sawnwood)
- Couro (Hide)
- Compensado (Plywood)
- Borracha (Rubber)
- Madeira tora suave (Softlog)
- Madeira serrada suave (Soft Sawnwood)
- Polpa de madeira (Wood Pulp)

---

## 🗂️ Dataset

| Campo | Descrição |
|---|---|
| **Fonte** | Banco Mundial — Agricultural Raw Material Prices |
| **Período** | Abril/1990 a Abril/2020 |
| **Frequência** | Mensal |
| **Linhas** | 361 registros |
| **Colunas** | 25 (preço e variação % de cada material) |

---

## 🛠️ Tecnologias

- **Python 3**
- **Pandas** — manipulação e limpeza de dados
- **NumPy** — operações numéricas
- **Matplotlib** — visualizações de séries temporais
- **Seaborn** — heatmaps e gráficos estatísticos

---

## 🔍 Etapas da Análise

1. **Carregamento dos dados** com Pandas
2. **Análise exploratória inicial** — estrutura, tipos e nulos
3. **Limpeza dos dados** — remoção de caracteres especiais (`%`, `,`, `-`) e valores inválidos
4. **Conversão de tipos** — colunas numéricas para `float64`
5. **Indexação temporal** — coluna `Month` como índice datetime
6. **Visualizações:**
   - Mapa de calor de correlação entre preços
   - Mapa de calor de correlação entre variações mensais
   - Séries temporais de evolução de preço
   - Histogramas de distribuição de variações
   - Scatter plots e Box plots

---

## 📊 Principais Conclusões

- A maioria das matérias-primas apresentou **tendência de alta no longo prazo**, especialmente após 2000.
- O período **2007–2011** foi marcado por alta volatilidade — reflexo da crise financeira global e da recuperação posterior.
- A **Borracha** teve a maior variação percentual, com pico em 2011 e queda acentuada depois.
- Forte correlação entre **Madeira tora (Hard Log)** e **Madeira serrada (Hard Sawnwood)** — esperada por serem do mesmo recurso.
- **Algodão** e **Borracha** não apresentam correlação significativa entre si.
- A distribuição das variações mensais é aproximadamente **normal e centrada em 0%**.

---

## 📁 Estrutura do Repositório

```
analise-materias-primas/
│
├── ANÁLISE MATÉRIAS PRIMAS .ipynb   # Notebook principal com toda a análise
├── agricultural_raw_material.csv.csv # Dataset utilizado
└── README.md                         # Este arquivo
```

---

## ▶️ Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/vianakaique12/analise-materias-primas.git
```

2. Instale as dependências:
```bash
pip install pandas numpy matplotlib seaborn
```

3. Abra o notebook:
```bash
jupyter notebook "ANÁLISE MATÉRIAS PRIMAS .ipynb"
```

---

## 👤 Autor

**Kaique Viana**
[GitHub](https://github.com/vianakaique12)

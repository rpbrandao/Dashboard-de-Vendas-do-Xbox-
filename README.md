# 📊 Dashboard de Vendas 2024

Dashboard interativo de vendas criado em Excel com dados fictícios representativos de uma empresa de tecnologia ao longo de 2024.

---

## 📁 Estrutura do Arquivo

| Aba | Descrição |
|-----|-----------|
| **Dashboard** | Painel visual com KPIs, tabelas e gráficos |
| **Dados** | Base de dados bruta com ~280 registros de vendas |
| **Resumos** | Tabela auxiliar com totais por mês, produto, região e vendedor (oculta) |

---

## 📌 Conteúdo do Dashboard

### 🔢 KPIs (Indicadores-chave)
- **Receita Total** — soma de todas as vendas do ano
- **Lucro Total** — receita descontada do custo
- **Margem Geral** — percentual de lucro sobre receita
- **Nº de Pedidos** — total de transações registradas

### 📅 Receita e Lucro Mensal
Tabela com breakdown mês a mês incluindo margem percentual + **gráfico de linha comparativo Receita × Lucro**.

### 📦 Receita por Produto
8 produtos analisados com receita, quantidade vendida e participação percentual + **gráfico de barras horizontal**.

### 🏆 Ranking de Vendedores
6 vendedores ranqueados por receita e lucro gerado.

### 🗺️ Receita por Região
5 regiões brasileiras com receita, lucro e margem + **gráfico de pizza com percentuais**.

### 📊 Receita por Vendedor
Gráfico de colunas comparativo entre vendedores.

---

## 🗃️ Dados Utilizados

Os dados são **fictícios**, gerados via script Python para fins demonstrativos:

| Campo | Detalhe |
|-------|---------|
| Período | Janeiro a Dezembro de 2024 |
| Produtos | 8 (Notebook, Smartphone, Tablet, Monitor, etc.) |
| Regiões | Sul, Sudeste, Norte, Nordeste, Centro-Oeste |
| Vendedores | 6 representantes de vendas |
| Volume | ~280 transações no ano |

---

## 🔄 Como Reproduzir

### Pré-requisitos
- Python 3.8+
- Bibliotecas: `openpyxl`
- LibreOffice (para recalcular fórmulas)

### Instalação
```bash
pip install openpyxl
```

### Executar
```bash
python create_dashboard.py
```

O arquivo `Dashboard_Vendas_2024.xlsx` será gerado no diretório atual.

---

## 🛠️ Tecnologias

- **Python** + `openpyxl` — geração do arquivo Excel
- **LibreOffice** — recalculação das fórmulas
- **Excel** — visualização e exploração dos dados

---

## 📷 Preview

O dashboard inclui:
- Header azul escuro com título
- 4 cartões KPI coloridos
- 4 tabelas dinâmicas com formatação zebra
- 4 gráficos (linha, barras, pizza, colunas)
- 469 fórmulas Excel ativas sem erros

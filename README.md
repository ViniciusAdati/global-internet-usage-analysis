# Análise do Uso Global da Internet com Python e Plotly

Coleta dados públicos da Wikipédia (usuários de internet e população por país), une as duas bases, calcula a **taxa de penetração da internet** em cada país e gera gráficos interativos com Plotly.

| Top 20 países em usuários de internet | População × usuários × penetração (3D) |
|:---:|:---:|
| ![Gráfico de barras 2D](assets/graph-2D.png) | ![Gráfico de dispersão 3D](assets/graph-3D.png) |

## Como funciona

1. **Coleta (web scraping):** `get_internet_data.py` e `get_population_data.py` leem as tabelas da Wikipédia com `pandas.read_html` e salvam CSVs em `data/`.
   - [List of countries by number of Internet users](https://en.wikipedia.org/wiki/List_of_countries_by_number_of_Internet_users)
   - [List of countries and dependencies by population](https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population)
2. **Tratamento:** `src/main.py` une as bases por país e calcula `Penetration_Rate = Internet_Users / Population × 100`.
3. **Visualização:** gera dois gráficos HTML interativos em `output/`:
   - barras com os 20 países com mais usuários de internet;
   - dispersão 3D com população, usuários e taxa de penetração.

## Tecnologias

Python · pandas · Plotly Express · lxml (usado pelo `pandas.read_html`)

## Estrutura

```
get_internet_data.py     # coleta usuários de internet por país
get_population_data.py   # coleta população por país
src/main.py              # une os dados e gera os gráficos
create_data_file.py      # exemplo auxiliar: gera uma planilha de vendas fictícia
assets/                  # capturas dos gráficos
```

## Como rodar

```bash
python -m venv venv
.\venv\Scripts\activate        # Windows (no macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt

python get_internet_data.py
python get_population_data.py
python src/main.py             # gráficos em output/
```

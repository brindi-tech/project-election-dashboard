# Elections Dashboard

Dashboard interativo dos resultados eleitorais, desenvolvido em Quarto e
Observable JavaScript. Inclui mapas Leaflet, estatísticas, tabelas dinâmicas e
um gráfico Sunburst em D3.js.

## Requisitos

- [Quarto](https://quarto.org/docs/get-started/)
- Ligação à Internet para renderizar as bibliotecas CDN e carregar os tiles do
  OpenStreetMap

Não são necessárias dependências JavaScript instaladas localmente. As
bibliotecas são declaradas por CDN no `dashboard.qmd` e incorporadas no HTML
gerado pelo Quarto.

## Ficheiros

- `dashboard.qmd`: documento principal e implementação do dashboard.
- `data/resultados.json`: resultados eleitorais preparados, usados diretamente
  pelo dashboard e sem alterações.
- `data/ContinenteDistritos_geo.geojson`: limites dos 18 distritos continentais.
- `dashboard.html`: saída HTML gerada pelo Quarto.

O `dashboard.html` incorpora os recursos locais (`embed-resources: true`), por
isso não é necessário distribuir a pasta `dashboard_files`. Esta opção aumenta
o HTML para cerca de 30 MB. Os tiles do OpenStreetMap continuam a requerer
ligação à Internet.

Os nomes dos distritos são associados entre o JSON e o GeoJSON através de
normalização de maiúsculas, espaços e acentos. Açores e Madeira têm resultados
no JSON, mas não aparecem nos mapas porque o GeoJSON fornecido contém apenas o
continente. As tabelas incluem esses territórios quando aplicável.

## Executar

Abra um terminal nesta pasta e execute:

```powershell
quarto preview dashboard.qmd
```

O preview serve a página localmente e atualiza-a após alterações. Não abra
`dashboard.html` diretamente com `file://`: os módulos Observable e os dados
anexados são servidos pelo Quarto.

Para gerar apenas o HTML:

```powershell
quarto render dashboard.qmd
```

## Funcionalidades

- **Stats:** taxa de abstenção, inscritos, votantes, distritos com maior e menor
  abstenção e partido mais votado; mapa de partido vencedor; mapa de intensidade
  por partido; tabelas ordenáveis por votos.
- **Piechart:** Sunburst hierárquico por partido e território, com zoom e
  tooltips.
- Os mapas incluem tooltips, realce ao passar o rato e atualização interativa.

O título do dashboard mantém “Legislativas 2026”, conforme o enunciado. Os
ficheiros de resultados fornecidos referem-se a 2025; o título não altera nem
confirma o ano dos valores apresentados.

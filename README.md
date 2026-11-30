# Morfometria da bacia do rio Curuá-Una (PA)

Estudo em QGIS sobre a forma da bacia do rio Curuá-Una, sua rede de drenagem e o relevo no oeste do Pará, na Amazônia brasileira. O repositório reúne os mapas finais e a tabela de resultados.

[English summary](#english-summary)

![Mapa de delimitação da bacia do rio Curuá-Una com rede de drenagem, rio principal e exutório](maps/bacia_delimitada.png)

## Resultados

A tabela registra **16.519,87 km² de área de drenagem**, **1.439,98 km de perímetro** e **412,61 km de extensão do canal principal**.

| Produto | Arquivo |
| --- | --- |
| Localização e delimitação | [Mapa de localização](maps/mapa_localizacao.png) · [Bacia e rede de drenagem](maps/bacia_delimitada.png) |
| Relevo | [Hipsometria](maps/hipsometria.png) · [Declividade](maps/declividade.png) |
| Cobertura da terra e solos | [Uso e cobertura da terra](maps/mapbiomas.png) · [Tipos de solo](maps/tipo_solo.png) |
| Indicadores morfométricos | [Tabela original](results/tabela_morfometria.png) |

**Densidade de drenagem.** O valor dessa linha da tabela precisa de conferência. A razão entre o comprimento total dos canais (4.801,14 km) e a área de drenagem (16.519,87 km²) é aproximadamente 0,29 km/km². A tabela mostra 18,62 km/km². Consulte as camadas de origem antes de usar esse indicador.

## Método e fontes

O fluxo descrito para o estudo inclui preenchimento de depressões no modelo digital de elevação (MDE), cálculo da direção e da acumulação do fluxo, extração da drenagem, delimitação a partir do exutório e cálculo dos indicadores morfométricos.

- As legendas cartográficas citam MERIT DEM para a delimitação e SRTM para os mapas de hipsometria e declividade.
- O mapa de cobertura da terra cita a Coleção 10 do MapBiomas, e o mapa de solos credita a Embrapa. As legendas também indicam as bases do IBGE.
- A [nota de fontes](data/readme.md) lista ainda ANA e INMET.

Os mapas e a tabela estão disponíveis como imagens. A reprodução da análise requer os MDEs, as camadas vetoriais, o ponto de exutório e os parâmetros de processamento. Esses insumos e o projeto QGIS ficam fora deste repositório.

## English summary

This QGIS case study documents the Curuá-Una watershed in Pará, Brazil. It includes final maps of the basin, drainage network, terrain, land cover and soils, plus a morphometric summary. The table reports a drainage area of 16,519.87 km². Its drainage-density entry needs verification against the source layers. The maps and table can be inspected here. Reproducing the analysis requires the original inputs and processing settings.

**Autor / Author** · Paulo Esquerdo

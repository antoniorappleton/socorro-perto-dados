# Socorro Perto: dados

Mapas de chegada da app Socorro Perto (Garmin Connect IQ), servidos pelo GitHub Pages:
`https://antoniorappleton.github.io/socorro-perto-dados/`

| Caminho | Conteúdo |
|---|---|
| `index.json` | Lista dos mapas: id OSM, categoria, nome, posição e tamanho |
| `m/<id>.txt` | Mapa de chegada (500 m à volta do destino) no formato SPM1, em base64 |
| `c/<iy>_<ix>.json` | Locais mais próximos por categoria para cada quadrado de 0,02° (iy = floor(lat/0,02), ix = floor(lon/0,02)): até 8 por categoria, `[lat×1e5, lon×1e5, nome]` |
| `r/<iy>_<ix>.txt` | Ruas de cada quadrado de 0,01° (iy = floor(lat/0,01), ix = floor(lon/0,01)), formato SPR1 em base64 (ver tools/ruas.py) |
| `n/<iy>_<ix>.json` | Natureza para "À minha volta", por quadrado de 0,1° (iy = floor(lat/0,1)): picos `p` `[lat×1e5, lon×1e5, altitude, nome]`, água `w` e rios `r` `[nome, lat×1e5, lon×1e5, ...]`, nascentes `s` `[lat×1e5, lon×1e5, nome]`, até 25 km (ver tools/natcelulas.py) |
| `gp/<iy>_<ix>.txt` | Caminhos a pé (viragem a viragem) de cada quadrado de 0,01°: 4 linhas (sudoeste, sudeste, noroeste, nordeste), uma por quadrado de 0,005°; cada linha é o grafo no formato SG1 em base64, vazia, ou "4:" e 4 quartos de 0,0025° separados por vírgulas (ver tools/grafos.py). O relógio pede um quadrado de cada vez ao serviço |
| `t/<bytes>.txt` | Ficheiros de teste, para medir o tamanho máximo de uma resposta no relógio |

Os ficheiros são gerados automaticamente. Não os edites à mão.

## Licença e atribuição

Os mapas são uma base de dados derivada do **OpenStreetMap**:
© Contribuidores do OpenStreetMap (https://www.openstreetmap.org/copyright).

Estão disponíveis nos termos da **Open Database License (ODbL) 1.0**:
https://opendatacommons.org/licenses/odbl/1-0/

Podes copiar, distribuir e adaptar estes dados, desde que cites o OpenStreetMap e partilhes
as bases derivadas nas mesmas condições.

---

# Socorro Perto: data

Arrival maps for the Socorro Perto Garmin Connect IQ app, derived from OpenStreetMap
(© OpenStreetMap contributors) and available under the Open Database License (ODbL) 1.0.

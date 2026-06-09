# Conversor CAT3D Mevis → DICOM Eclipse Varian

Converte planejamentos do sistema proprietário **CAT3D Mevis** para conjuntos DICOM
compatíveis com o **Eclipse Varian TPS**, preservando geometria CT, estruturas
contornadas e colimação por blocos cerrobend.

---

## Conteúdo da pasta

```
cat3d_converter/
  dashboard.py          - Aplicação Streamlit (conversor principal)
  requirements.txt      - Dependências Python
  test_convert.py       - Script de teste/conversão em lote (linha de comando)
  analyze_roi_final.py  - Utilitário de engenharia reversa do formato .ROI
  README.md             - Este arquivo
```

---

## Como executar

### Pré-requisitos

```bash
pip install -r requirements.txt
```

### Interface gráfica (Streamlit)

```bash
cd F:\CAT3D_dosimetrista\cat3d_converter
streamlit run dashboard.py
```

Abre no navegador em `http://localhost:8501`. Selecione o paciente predefinido
(ou informe caminhos manuais) e clique em **Executar conversão**.

### Linha de comando

```bash
cd F:\CAT3D_dosimetrista
python cat3d_converter/test_convert.py
```

Edite os caminhos `src_dir_value` e `dst_dir_value` dentro do script conforme necessário.

---

## O que é gerado

Para cada pasta de paciente, a conversão produz três subpastas de saída:

| Subpasta | Conteúdo |
|---|---|
| `CT/` | Slices CT em DICOM (CT Image Storage), um arquivo por slice |
| `RTSTRUCT/` | RT Structure Set com todas as estruturas contornadas |
| `RTPLAN/` | RT Plan atualizado com isocentro, máquina e blocos cerrobend |
| `conversao_info.json` | Metadados da conversão (UIDs, pixel spacing, etc.) |

---

## Parâmetros de bloco cerrobend (RTPLAN)

Dois parâmetros críticos para importação no Eclipse são configuráveis via dashboard
ou como argumentos de `converter_cat3d()`:

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `block_tray_id` | `"Bandeja"` | ID da bandeja no Eclipse — **deve corresponder ao Tray ID configurado na máquina** |
| `source_block_tray_dist_override` | `None` | Distância física fonte→bandeja em mm. `None` = usa valor do `.PB` (1000 mm = plano isocentro) |

**Diagnóstico de falha de importação do bloco:**
- Se o Eclipse rejeita o bloco com erro sobre tray: verifique o `BlockTrayID` na configuração da máquina `Primus_Caridade_6MV` no Eclipse e informe o valor correto no campo "BlockTrayID" do dashboard.
- `BlockTransmission` = 1 − Shield (ex: 1 − 0.969 = 0.031 para cerrobend) — lido automaticamente do `.PB`.
- `TotalBlockTrayFactor` = TrayFactor do `.PPF` (ex: 0.945) — lido automaticamente.
- `SourceToBlockTrayDistance` = `SourceShieldDistance` do `.PB` (padrão 1000 mm, plano isocentro CAT3D). Para distância física real (~500–650 mm no Primus), use o override.

---

## Pacientes convertidos

### JOSE MARTINHO DA SILVEIRA

- **Pasta origem:** `F:\CAT3D_dosimetrista\Dicom\JOSE_MARTINHO_DA_SIL`
- **Pasta destino:** `F:\CAT3D_dosimetrista\Dicom\convertido_jose`
- PatientID: `41273/18`
- CT: 111 slices, pixel spacing 0.9766 mm, espessura 3.0 mm
- Planos: FASE1 (5 campos) e FASE2
- Máquina: `Primus_Caridade_6MV`
- Isocentro estimado: X=-5.7, Y=23.8, Z=159.0 mm

### PAULO AFONSO SANFORT LINS

- **Pasta origem:** `F:\CAT3D_dosimetrista\Dicom\PAULO_AFONSO_SANFORT`
- **Pasta destino:** `F:\CAT3D_dosimetrista\Dicom\convertido_paulo`
- PatientID: `41363/19`
- CT: 105 slices, pixel spacing 0.9766 mm, espessura 3.0 mm
- Planos: 1FASE (4 campos, gantry 0/90/180/270°) e BOOST (7 campos, gantry 0/40/90/140/220/270/320°)
- Máquina: `Primus_Caridade_6MV`
- Isocentro estimado: X=-2.5, Y=14.6, Z=133.5 mm

### ADENIR DE SOUZA RIBEIRO

- **Pasta origem:** `F:\CAT3D_dosimetrista\Dicom\ADENIR_DE_SOUZA_RIBE`
- **Pasta destino:** `F:\CAT3D_dosimetrista\Dicom\convertido_adenir`
- PatientID: `41441/19`
- CT: 115 slices
- Plano: 1 fase (4 campos, gantry 0°/90°/180°/270°)
- Máquina: `Primus_Caridade_6MV`
- Arquivos PB: 17 arquivos (plan ativo usa f8651, f8658, f8659, f8676, f8677, f8687, f8697 — ver PPF)
- TrayFactor: 0.945 | BlockTransmission: 0.031 (cerrobend)

### ALBENI SPONHOLZ (140505)

- **Pasta origem:** `F:\CAT3D_dosimetrista\Dicom\ALBENI_SPONHOLZ_140505_53744`
- **Pasta destino:** `F:\CAT3D_dosimetrista\Dicom\convertido_albeni_140505`
- PatientID: `39623/14`
- CT: 138 slices
- **Sem PPF/PB** — apenas CT e RTSTRUCT convertidos (sem RTPLAN)

### ALBENI SPONHOLZ (140508)

- **Pasta origem:** `F:\CAT3D_dosimetrista\Dicom\ALBENI_SPONHOLZ_140508_53744`
- **Pasta destino:** `F:\CAT3D_dosimetrista\Dicom\convertido_albeni_140508`
- PatientID: `39623/14`
- CT: 138 slices
- Plano: 7 campos (gantry 0°/40°/90°/135°/225°/270°/320°), 35 frações
- Máquina: `Primus_Caridade_6MV`
- **RTPLAN criado do zero** a partir do PPF (sem `.dcm` pré-existente)
- TrayFactor: 0.945 | BlockTransmission: 0.031 | Isocentro: (-3.1, 54.7, 199.5) mm

---

## Formatos de arquivo CAT3D (engenharia reversa)

### .img — Fatia CT

Header binário de **270 bytes** seguido de pixels `int16 LE` (rows × cols × 2 bytes).

| Offset | Tipo | Conteúdo |
|---|---|---|
| 0x05 | string | Nome do paciente (26 bytes, null-terminated) |
| 0x24 | string | Data do scan — formato `DDMMYYYY` |
| 0x48 | string | Hora — formato `HH:MM:SS` |
| 0x52 | string | Nome da instituição (20 bytes) |
| 0x62 | string | Modelo do scanner (10 bytes) |
| 0xF8 | float32 LE | Posição X do canto superior esquerdo (mm) |
| 0xFC | float32 LE | Posição Y do canto superior esquerdo (mm) |
| 0x100 | float32 LE | Posição Z do slice (mm) — único campo que varia entre slices |
| 0x104 | uint16 LE | Número de linhas (rows) |
| 0x106 | uint16 LE | Número de colunas (cols) |

- **Pixel spacing:** `|img_y| / (cols / 2)` — ex: img_y=-250, cols=512 → ps=0.9766 mm
- **Offset HU:** os valores CAT3D têm +1000 em relação ao HU real; subtrair 1000 ao converter

### .ROI — Estruturas contornadas

Header binário de **0x0408 bytes** seguido de registros de contorno.

**Tabela de nomes** no header:
- Offset `0x0008 + roi_id × 16 + 1`: nome da ROI (roi_id = 1–32), null-terminated, 15 bytes max
- Offset `0x0208 + k × 16 + 1`: nome do Shield (roi_id = k+32, k = 1–32)

**Registros de contorno** a partir de offset `0x0409`:

```
Header 12 bytes:
  [0]     roi_id  (uint8)
  [1]     reservado (uint8)
  [2:4]   npts    (uint16 LE) — número de pontos
  [4:8]   area    (float32 LE, mm²)
  [8:12]  extra   (uint32 LE)
Seguido de npts × 12 bytes: X, Y, Z (float32 LE, mm)
```

**Transformação de coordenadas CAT3D → DICOM HFS:**
```
x_dicom = -x_cat3d   (CAT3D X+ = direita do paciente; DICOM X+ = esquerda)
y_dicom = -y_cat3d   (CAT3D Y+ = anterior; DICOM Y+ = posterior)
z_dicom =  z_cat3d   (ambos Z+ = superior — sem alteração)
```

### .PPF — Parâmetros do plano (ASCII)

Formato de texto com seções `[Header]`, `[GenData]`, `[Titles]` e `[FIELD_N]`.

A seção `[Titles]` define a ordem das colunas; cada `[FIELD_N]` lista um valor por linha
na mesma ordem. Campos relevantes por feixe:

| Título | Conteúdo |
|---|---|
| `Gantry Ang` | Ângulo de gantry (graus) |
| `ShieldFile` | Nome base do arquivo `.PB` correspondente |
| `TrayFactor` | Fator de atenuação da bandeja (ex: 0.945) |
| `HEAD-JAW` / `FEET-JAW` / `RIGHT-JAW` / `LEFT-JAW` | Abertura de mandíbulas (mm) |
| `MON. UNITS` | Unidades monitoras (UM) |

### .PB — Bloco cerrobend / Colimação de campo (ASCII)

```
REM - COMMENT: field:NN, gantry angle: GGG <maquina>
SourceShieldDistance = 1000.0       ← distância fonte-bloco (mm)
Shield = 0.969000                   ← 1ª seção: contorno externo (jaw boundary)
  x1  y1                            ← 4 pontos de canto (descartados)
  ...
Shield = 0                          ← 2ª seção: abertura do campo (polígono)
  x1  y1
  x2  y2
  ...
END
```

- `block_transmission = 1 − 0.969 = 0.031` (3.1% — cerrobend a 6 MV)
- Coordenadas em mm no plano à distância `SourceShieldDistance` da fonte

**Transformação .PB → DICOM BlockData (IEC BEAM LIMITING DEVICE):**
```
x_dicom =  x_pb    (sem alteração)
y_dicom = -y_pb    (CAT3D Y+ = pés; DICOM IEC Y+ = cabeça)
```

### .DVH — Histograma dose-volume (binário)

Contém apenas dados estatísticos (histograma dose × volume por estrutura).
**Não contém grade de dose 3D** — não é possível gerar RTDOSE a partir deste arquivo.

---

## Decisões técnicas importantes

### RTplanGeometry

O CAT3D grava `RTplanGeometry = TREATMENT_DEVICE` nos arquivos RTPLAN DICOM.
O padrão DICOM proíbe `ReferencedStructureSetSequence` nesse modo. Ao adicionar
a referência ao RTSTRUCT gerado, o conversor altera esse campo para `PATIENT`.

### UID de RTSTRUCT por arquivo

Cada arquivo `.ROI` gera um RTSTRUCT com UID único. A correspondência
RTPLAN → RTSTRUCT é feita pelo nome base do arquivo (ex: `1FASE.dcm` → `1FASE.ROI`).

### Isocentro estimado

O CAT3D não armazena o isocentro de forma explícita no RTPLAN. O conversor
estima o isocentro como centro do bounding box da estrutura PTV principal
(prioridade: PTV50.4 > PTV70.4 > CTV50.4 > primeira estrutura disponível).

### Atributos do bloco cerrobend no DICOM

Baseados no arquivo `RP.201629.EXEMPLO.dcm` (plano real importado com sucesso no Eclipse):

| Atributo DICOM | Valor |
|---|---|
| `BlockType` | `APERTURE` |
| `BlockDivergence` | `PRESENT` |
| `BlockMountingPosition` | `SOURCE_SIDE` |
| `SourceToBlockTrayDistance` | valor de `SourceShieldDistance` do .PB (1000 mm) |
| `BlockTrayID` | `Bandeja` |
| `BlockThickness` | 80 mm |
| `BlockTransmission` | `1 − Shield` (0.031) |
| `TotalBlockTrayFactor` | valor de `TrayFactor` do .PPF (0.945) |

---

## Arquivo de exemplo de referência

`F:\CAT3D_dosimetrista\Dicom\convertido_paulo\201629\RP.201629.EXEMPLO.dcm`

Plano DICOM real com bloco cerrobend importado com sucesso no Eclipse, usado como
referência para validar os atributos `BlockSequence`.
# Conversor-CAT3D-Mevis-DICOM-Eclipse-Varian

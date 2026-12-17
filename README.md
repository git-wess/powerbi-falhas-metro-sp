# Falhas nos Trens e Metrô da Grande SP — Power BI

Migração do dashboard web **"Mais de uma falha por dia nos trilhos da Grande SP"**
(snapshot de 17/12/2026) para projeto **PBIP** (texto, versionável no Git),
alimentado por CSVs — sem `.pbix` binário no repositório. Mesmo padrão do
projeto `powerbi-tracker-candidaturas`.

**Números centrais:** 205 falhas no 1º semestre de 2026 contra 161 no mesmo
período de 2025 (+27,3%, média de 1,13/dia); 313 falhas em 2025 inteiro;
linhas 8-Diamante + 9-Esmeralda somaram 90 falhas em 2026 até 15/12, contra
60 em 2025 inteiro.

## Estrutura

```
.
├── data/
│   ├── fato_falhas.csv            # 1º sem 2025×2026 por linha + conjuntas/pátio + total rede 2025
│   ├── dim_linha.csv              # 14 linhas (operadora, grupo, modal, cor)
│   ├── dim_operadora.csv
│   ├── serie_linhas_8_9.csv       # série anual 2022–2026 das linhas 8 e 9
│   ├── janelas_12m_linhas_8_9.csv # janelas de 12 meses antes/depois da concessão
│   ├── processos_artesp.csv       # processos/notificações Artesp × ViaMobilidade 2023–2026
│   └── matriz_cobertura.csv       # cobertura 2020–2026 por série (disponível/parcial/lacuna)
└── powerbi/
    ├── FalhasMetroSP.pbip
    ├── FalhasMetroSP.SemanticModel/  # modelo TMDL + Power Query (M) com parâmetro CaminhoDados
    ├── FalhasMetroSP.Report/         # relatório (páginas a montar — ver instruções)
    ├── medidas.dax
    └── instrucoes-powerbi.md
```

## Como abrir

Veja [powerbi/instrucoes-powerbi.md](powerbi/instrucoes-powerbi.md). Resumo:
abra `powerbi/FalhasMetroSP.pbip` no Power BI Desktop, ajuste o parâmetro
`CaminhoDados` para a pasta `data/` e clique em Atualizar.

## Fontes (consultadas em 17/12/2026)

Base: levantamento diário da produção da **TV Globo/g1** de falhas técnicas e
mecânicas com impacto na circulação (trilhos, equipamentos, rede aérea,
sinalização, descarrilamentos). Ocorrências externas (alagamentos,
atropelamentos, pessoas na via) ficam fora. Matérias originais acessadas via
reproduções:

1. Falhas 1º sem 2026×2025 por linha/operadora e total de 313 em 2025 —
   https://www.radioviramundo.com/news-falhas-nas-linhas-de-trens-e-metros-de-sp-crescem-27-em-2026-e-media-passa-de-uma-ocorrencia-por-dia
2. Série anual linhas 8/9 2022–2026, 453 falhas na concessão e processos Artesp —
   https://www.mmnews.com.br/cidades/id-748987/trens_da_viamobilidade_falharam_453_vezes_em_menos_de_5_anos_de_concessao_em_sp__veja_numeros
3. Intervenção de 180 dias na ViaMobilidade (15/12/2026) —
   https://noticias.uol.com.br/cotidiano/ultimas-noticias/2026/12/15/viamobilidade-governo-sp-intervencao.ghtm
4. Janelas de 12 meses das linhas 8/9 antes/depois da concessão (45·7·19·132) —
   https://sts.al.sp.gov.br/noticia/?id=448087

## Dicionário de dados

### `data/fato_falhas.csv`
`ano`, `semestre`, `periodo` (`2025-S1`, `2026-S1`, `2025 (ano)`), `linha_id`,
`linha`, `operadora`, `grupo` (Concedida / Estatal (Metrô) / Estatal (CPTM) /
Conjuntas e outras / Rede), `tipo_registro` (Linha / Conjunta / Pátio /
Total rede ano), `falhas`, `fonte`.

Reconciliação: as 14 linhas somam 160 (2025-S1) e 200 (2026-S1); +1 falha em
pátio (2025) e +5 conjuntas (2026) = **161** e **205**. A conjunta das linhas
8/9 está alocada ao grupo Concedida (88+1=89). A reportagem cita 36 falhas da
CPTM incluindo 2 conjuntas das linhas 11/12; aqui elas ficam em "Conjuntas e
outras" (CPTM = 34) para os grupos somarem o total sem dupla contagem.

### `data/dim_linha.csv`
`linha_id`, `linha`, `operadora`, `grupo`, `modal`, `cor_hex` (identidade
visual da linha no dashboard). Linhas 11/12/13 estavam em transição
CPTM → Trivia Trens em 2026; a 7-Rubi foi concedida à TIC Trens em nov/2025;
a 17-Ouro não existia no 1º sem/2025 (0 → 4, variação não calculável).

### `data/serie_linhas_8_9.csv`
`ano`, `linha_id`, `linha`, `operadora`, `falhas`, `recorte`, `fonte`.
Totais anuais: 2022=122, 2023=95, 2024=86, 2025=60, 2026=90 (até 15/12,
parcial). Acumulado da concessão: 453 (177 na 8 + 276 na 9).

### `data/janelas_12m_linhas_8_9.csv`
Janelas de 12 meses ancoradas em 27/jan (transferência à ViaMobilidade):
2019-20=45, 2020-21=7, 2021-22=19 (gestão CPTM), 2022-23=132 (1º ano
ViaMobilidade). **Não misturar com ano civil** (2022 civil = 122).
2020-21 coincide com a pandemia (demanda muito menor).

### `data/processos_artesp.csv`
Processos e notificações de infração da Artesp contra a ViaMobilidade:
2023=72, 2024=37, 2025=27, 2026=108 (até dezembro, parcial). Total 244.
Multas possíveis superam R$ 500 milhões, segundo a agência.

### `data/matriz_cobertura.csv`
Cobertura 2020–2026 de 5 séries × 7 anos: `disponivel`, `parcial` ou
`lacuna`. **Não existe série pública única e comparável de falhas de toda a
rede desde 2020** — lacuna é ausência de dado, nunca zero nem estimativa.

## Medidas DAX

`Total Falhas`, `Falhas 1º Sem 2026`, `Falhas 1º Sem 2025`,
`Variação % Semestre`, `Média Falhas por Dia (1º sem)`,
`Participação % do Total`, `Ranking Linha`, `Falhas Série 8/9` e
`Processos Artesp` — definições em [powerbi/medidas.dax](powerbi/medidas.dax)
e já embutidas no modelo.

## Limitações e metodologia (leia antes de interpretar)

- **Contagem bruta não é impacto:** falha de 5 min e paralisação de 4h contam
  igual. Sem duração, passageiros afetados e regularidade, o ranking pune
  linhas longas e carregadas (a 3-Vermelha lidera em absoluto mesmo caindo
  31,7%).
- **Contraponto do Metrô:** a companhia contesta a metodologia e afirma que,
  pelo critério de "impacto relevante", foram 28 ocorrências na rede dela no
  1º sem/2026 (só 4 na 3-Vermelha), contra 31 no 1º sem/2025 — bem abaixo das
  78 do levantamento jornalístico. Os dois números medem coisas diferentes.
- **Bases pequenas:** 7-Rubi 3→21 = +600% parte de patamar muito baixo.
- **Períodos parciais não anualizados:** 2026 das linhas 8/9 vai até 15/12;
  Artesp 2026, até dezembro; rede 2026 é só o 1º semestre.
- **Transição de operadora:** correlação não prova causa — frota e
  infraestrutura herdadas entram na conta.
- Snapshot fixo de 17/12/2026; os números não se atualizam sozinhos.
- Sem dados pessoais: apenas estatísticas públicas agregadas.

# Instruções — abrir e montar no Power BI Desktop (~15 min)

Projeto em formato **PBIP** (arquivos de texto versionáveis). Não há `.pbix`
gerado — o PBIP é o formato recomendado para Git/GitHub.

## Pré-requisitos

- Power BI Desktop atualizado (Windows), com o recurso de pré-visualização
  **"Power BI Project (.pbip) save option"** ativado em
  Arquivo > Opções e configurações > Opções > Recursos de visualização.

## Abrir o projeto

1. Clone/baixe este repositório e abra `powerbi/FalhasMetroSP.pbip`.
2. Se aparecer erro de fonte de dados, ajuste o parâmetro **CaminhoDados**:
   Transformar dados > Gerenciar parâmetros > `CaminhoDados` = caminho da
   pasta `data/`, com barra no final.
   Exemplo: `C:\Users\seu-usuario\powerbi-falhas-metro-sp\data\`
   (o padrão `..\data\` é relativo e pode não resolver em todas as máquinas).
3. Clique em **Atualizar**. As 7 tabelas devem carregar dos CSVs.
4. Confira os relacionamentos na exibição de modelo:
   `fato_falhas[linha_id]` → `dim_linha[linha_id]`,
   `serie_linhas_8_9[linha_id]` → `dim_linha[linha_id]` e
   `fato_falhas[operadora]` → `dim_operadora[operadora]`.
5. As medidas DAX já estão no modelo (ver `medidas.dax`).

> Se o Desktop recusar o PBIP, monte manualmente: Obter dados > Texto/CSV
> para cada arquivo de `data/`, crie os relacionamentos acima e cole as
> medidas de `medidas.dax` uma a uma (Modelagem > Nova medida).

## Páginas sugeridas

### 1. Visão Geral
- Cartões: **Falhas 1º Sem 2026** (205), **Falhas 1º Sem 2025** (161),
  **Variação % Semestre** (+27,3%), **Média Falhas por Dia (1º sem)** (1,13).
- Barras agrupadas: `fato_falhas[grupo]` × **Total Falhas**, série
  `fato_falhas[periodo]` (filtrar `tipo_registro` ≠ "Total rede ano").
- Matriz: `matriz_cobertura[escopo]` × `ano`, valores = `status`
  (formatação condicional: lacuna em cinza/vermelho).

### 2. Por Linha e Operadora
- Barras horizontais: `fato_falhas[linha]` × **Total Falhas** (2026-S1),
  ordenado desc; use `dim_linha[cor_hex]` como cor por categoria.
- Tabela ranking: linha, operadora, 2025-S1, 2026-S1, variação %,
  **Participação % do Total**, **Ranking Linha**.
- Segmentações: `grupo`, `operadora`, `periodo`.
- Atenção: 17-Ouro 0→4 tem variação não calculável; bases pequenas
  (7-Rubi +600%) pedem nota de rodapé.

### 3. Série Linhas 8/9 e Artesp
- Colunas empilhadas: `serie_linhas_8_9[ano]` × **Falhas Série 8/9**,
  legenda `linha` (2026 é parcial até 15/12 — rotular).
- Colunas: `janelas_12m_linhas_8_9[janela]` × falhas, cor por `gestao`
  (não misturar com ano civil).
- Colunas: `processos_artesp[ano]` × **Processos Artesp** (2026 parcial).
- Caixa de texto: intervenção de 180 dias na ViaMobilidade (15/12/2026) e
  contraponto do Metrô (28 vs 31 pelo critério de impacto relevante).

## Atualizar os dados

Edite os CSVs em `data/` mantendo as reconciliações (linhas + conjuntas +
pátio = total do período), clique em **Atualizar** e faça commit + push.
Registre fonte e data de corte de cada nova carga no README.

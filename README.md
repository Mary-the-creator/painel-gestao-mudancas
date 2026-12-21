# Painel de Gestão de Mudanças (GMUD)

Visão de fluxo, risco, atraso e qualidade das mudanças, apoiada em práticas ITIL e DORA.

**Situação:** Em DEV · **Área:** Painéis e analytics

![Protótipo](tela.png)

## Problema
O painel tinha filtros apontando para a tabela errada, data fixa e indicadores sem filtro de equipe.

## Solução
- 16 indicadores de situação, envelhecimento e falhas
- Correção de filtros, datas e agrupamentos dos widgets originais
- Pontos de atenção: atrasadas e emergenciais
- Backup do layout antes da mudança

## Como funciona
```mermaid
flowchart LR
  C[(change_request)] --> F[Filtros de equipe e filial] --> I[Indicadores] --> A[Pontos de atenção]
```

## Tecnologias
Platform Analytics · change_request · ITIL 4 · DORA

## Neste repositório
- `prototipo.html`: protótipo navegável no navegador (baixe e abra)
- `filtros.txt`: trecho resumido da técnica

> Projeto desenvolvido na Agro Amazônia. Telas recriadas para portfólio no padrão visual do ConectAA, com dados fictícios; trechos de código, quando há, foram reescritos e resumidos e não são o código de produção.

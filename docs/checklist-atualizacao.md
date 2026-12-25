# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 25/12/2026, 13:33:25.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **13.02 m** em 2026-12-25 13:15:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=22/08/2026&dataFim=25/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **1.00 m** em 2026-12-25 13:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=22/08/2026&dataFim=25/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 25/12/2026 12:34 — [Defesa Civil alerta: condição de ALERTA para tempestade c/ granizo e vento atuando em Porto Alegre e Viamão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuam-nas-proximidades-de-bage-6b2e78bfa4-6b2e8c7051012)
- 25/12/2026 12:08 — [Defesa Civil alerta: condição de ALERTA para tempestade c/ granizo e vento atuam nas proximidades de Barra do Ribeiro](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuam-nas-proximidades-de-bage-6b2e78bfa4-6b2e8592d160c)
- 25/12/2026 11:42 — [Defesa Civil alerta SEVERO/CELL BROADCAST para CHUVA VOLUMOSA nas proximidades de Rosário do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-severo-cell-broadcast-para-tempestade-com-granizo-grande-atuam-nas-proximidades-de-julio-de-ca-6b2e803667490)
- 15/12/2026 13:50 — [Defesa Civil do RS recebe viaturas através de convênio com o Ministério Público](https://www.defesacivil.rs.gov.br/defesa-civil-do-rs-recebe-viaturas-atraves-de-convenio-com-o-ministerio-publico)
- 25/12/2026 11:22 — [Defesa Civil alerta: condição de ALERTA para tempestade c/ granizo e vento, atuam nas proximidades de Rio Pardo](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuam-nas-proximidades-de-bage-6b2e78bfa463b)
- 25/12/2026 11:21 — [Defesa Civil alerta: condição de ALERTA para tempestade c/ granizo e vento, atuam nas proximidades de Santa Maria](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuam-nas-proximidades-de-bage-6b2e78bfa4-6b2e7b9a7524f)
- 25/12/2026 03:27 — [Defesa Civil alerta SEVERO/CELL BROADCAST para tempestade com GRANIZO GRANDE em Candelária](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-severo-cell-broadcast-para-tempestade-com-granizo-grande-atuam-nas-proximidades-de-julio-de-ca-6b2e0c441005e)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

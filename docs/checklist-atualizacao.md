# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 02/12/2026, 03:53:07.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **12.64 m** em 2026-12-02 03:30:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=30/07/2026&dataFim=02/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **0.75 m** em 2026-12-01 23:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=30/07/2026&dataFim=02/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 01/12/2026 22:18 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Santo Antônio da Patrulha](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-santo-antonio-da-patrulha)
- 01/12/2026 20:55 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Osório](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-osorio)
- 01/12/2026 20:41 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Tapes](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-tapes)
- 23/11/2026 00:00 — [Defesa Civil mobiliza voluntários e reforça assistência a famílias atingidas em Tupanciretã](https://www.defesacivil.rs.gov.br/defesa-civil-mobiliza-voluntarios-e-reforca-assistencia-a-familias-atingidas-em-tupancireta)
- 01/12/2026 20:14 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Viamão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-viamao)
- 01/12/2026 20:12 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Taquara](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-taquara)
- 01/12/2026 20:03 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Gravataí](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-gravatai)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 16/12/2026, 16:26:50.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **13.76 m** em 2026-12-16 16:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=13/08/2026&dataFim=16/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **1.08 m** em 2026-12-16 16:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=13/08/2026&dataFim=16/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 16/12/2026 08:54 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Uruguai. Risco MUITO ALTO em São Borja](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-uruguai-risco-muito-alto-em-sao-borja-6b227b8d3c630)
- 04/12/2026 15:31 — [Defesa Civil promove curso comunitário de voluntariado e Nupdecs em Santo &Acirc;ngelo](https://www.defesacivil.rs.gov.br/defesa-civil-promove-curso-comunitario-de-voluntariado-e-nupdecs-em-santo-angelo)
- 15/12/2026 09:36 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Uruguai. Risco MUITO ALTO em Porto Mauá](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-uruguai-risco-muito-alto-em-porto-maua)
- 15/12/2026 09:19 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Uruguai. Risco MUITO ALTO em São Borja](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-uruguai-risco-muito-alto-em-sao-borja)
- 15/12/2026 07:57 — [Defesa Civil alerta: ELEVAÇ&Atilde;O no Rio Uruguai. Risco ALTO de inundação em São Borja](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-elevacao-do-rio-uruguai-risco-alto-de-inundacao-entre-barra-do-guarita-e-porto-maua-6b211cc1341f7)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

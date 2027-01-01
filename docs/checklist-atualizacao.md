# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 01/01/2027, 14:21:54.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **14.29 m** em 2027-01-01 14:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=29/08/2026&dataFim=01/01/2027))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **1.58 m** em 2027-01-01 11:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=29/08/2026&dataFim=01/01/2027))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 31/12/2026 15:27 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Quaraí. Risco MUITO ALTO em Quaraí](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-quarai-risco-muito-alto-em-quarai-6b369e7d16eca)
- 31/12/2026 10:16 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Ibicui. Risco MUITO ALTO em Manoel Viana](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-ibicui-risco-muito-alto-em-manoel-viana)
- 31/12/2026 10:16 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Jacuí. Risco MUITO ALTO em Cachoeira do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-ibicui-risco-muito-alto-em-manoel-viana-6b365ececa556)
- 17/12/2026 18:32 — [Defesa Civil do Rio Grande do Sul participa de encontro de integração de forças de segurança no Tribunal de Justiça-RS](https://www.defesacivil.rs.gov.br/defesa-civil-do-rio-grande-do-sul-participa-de-encontro-de-integracao-de-forcas-de-seguranca-no-tribunal-de-justica-rs)
- 30/12/2026 16:23 — [Defesa Civil alerta: condição de ALERTA para chuva e vento que atuam nas proximidades de Capão da Canoa, Torres e Caraá](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-e-vento-que-atuam-nas-proximidades-de-capao-da-canoa-torres-e-caraa)
- 30/12/2026 16:15 — [Defesa Civil alerta: elevação do rio Ibicuí. Risco ALTO de inundação em Manoel Viana](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-elevacao-do-rio-ibicui-risco-alto-de-inundacao-em-manoel-viana-6b36550f0edf3)
- 30/12/2026 16:15 — [Defesa Civil alerta: elevação do rio Ibicuí. Risco ALTO de inundação em Manoel Viana](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-elevacao-do-rio-ibicui-risco-alto-de-inundacao-em-manoel-viana-6b36550f0edf3-6b365e9d9a008)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

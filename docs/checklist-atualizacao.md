# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 29/12/2026, 14:14:02.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **13.10 m** em 2026-12-29 14:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=26/08/2026&dataFim=29/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **0.99 m** em 2026-12-29 13:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=26/08/2026&dataFim=29/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 28/12/2026 18:14 — [Defesa Civil alerta: inundação do rio Santa Maria. Risco MUITO ALTO em Rosário do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-santa-maria-risco-muito-alto-em-rosario-do-sul)
- 17/12/2026 18:32 — [Defesa Civil do Rio Grande do Sul participa de encontro de integração de forças de segurança no Tribunal de Justiça-RS](https://www.defesacivil.rs.gov.br/defesa-civil-do-rio-grande-do-sul-participa-de-encontro-de-integracao-de-forcas-de-seguranca-no-tribunal-de-justica-rs)
- 15/12/2026 13:50 — [Defesa Civil do RS recebe viaturas através de convênio com o Ministério Público](https://www.defesacivil.rs.gov.br/defesa-civil-do-rs-recebe-viaturas-atraves-de-convenio-com-o-ministerio-publico)
- 26/12/2026 19:27 — [Defesa Civil alerta: elevação do rio Jaguarão. Risco ALTO de inundação em Jaguarão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-elevacao-do-rio-quarai-risco-alto-de-inundacao-em-quarai-6b2c3f6d4ed39-6b2f2f36586e7-6b303eb8ca10e)
- 26/12/2026 18:41 — [Defesa Civil alerta: condição de ALERTA para tempestade c/ granizo e vento, atuam nas proximidades de Santa Maria](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuam-nas-proximidades-de-bage-6b2e78bfa4-6b2e7b9a7524f)
- 26/12/2026 18:38 — [Defesa Civil alerta: condição de ALERTA para chuvas com granizo e vento atuando próximo a Erechim](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-c-granizo-e-vento-atuando-proximo-a-encruzilhada-do-sul-6b2-6b3001b8319ce)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

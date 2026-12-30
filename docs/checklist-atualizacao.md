# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 30/12/2026, 13:59:11.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **14.88 m** em 2026-12-30 13:30:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=27/08/2026&dataFim=30/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **1.07 m** em 2026-12-30 13:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=27/08/2026&dataFim=30/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 30/12/2026 13:51 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atua nas proximidades de Giruá](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atua-nas-proximidades-de-girua)
- 30/12/2026 13:30 — [Defesa Civil alerta: elevação do rio Quaraí. Risco ALTO de inundação em Quaraí](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-elevacao-do-rio-quarai-risco-alto-de-inundacao-em-quarai-6b3531b20a67a)
- 17/12/2026 18:32 — [Defesa Civil do Rio Grande do Sul participa de encontro de integração de forças de segurança no Tribunal de Justiça-RS](https://www.defesacivil.rs.gov.br/defesa-civil-do-rio-grande-do-sul-participa-de-encontro-de-integracao-de-forcas-de-seguranca-no-tribunal-de-justica-rs)
- 15/12/2026 13:50 — [Defesa Civil do RS recebe viaturas através de convênio com o Ministério Público](https://www.defesacivil.rs.gov.br/defesa-civil-do-rs-recebe-viaturas-atraves-de-convenio-com-o-ministerio-publico)
- 30/12/2026 13:06 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atua nas proximidades de Caçapava do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atua-nas-proximidades-de-cacapava-do-sul)
- 30/12/2026 13:00 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atua nas proximidades de São Sepé](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atua-nas-proximidades-de-sao-sepe)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

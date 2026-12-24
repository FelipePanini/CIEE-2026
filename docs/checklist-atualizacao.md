# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 24/12/2026, 13:27:56.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **13.01 m** em 2026-12-24 13:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=21/08/2026&dataFim=24/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **0.91 m** em 2026-12-24 13:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=21/08/2026&dataFim=24/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 24/12/2026 12:20 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a Rio Pardo, Camaquã e Mostardas](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d35f863a8d)
- 24/12/2026 11:33 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a São Lourenço do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d2d0cc647b)
- 24/12/2026 11:32 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a Camaquã e Santa Cruz do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d27e70571e)
- 15/12/2026 13:50 — [Defesa Civil do RS recebe viaturas através de convênio com o Ministério Público](https://www.defesacivil.rs.gov.br/defesa-civil-do-rs-recebe-viaturas-atraves-de-convenio-com-o-ministerio-publico)
- 24/12/2026 11:00 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a Cachoeira do Sul](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d250883344)
- 24/12/2026 10:51 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a Santa Maria](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d22f2d1916)
- 24/12/2026 10:41 — [Defesa Civil alerta: condição de ALERTA para tempestades c/ granizo e ventos atuando próximo a São Sepé](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atua-nas-proximidades-de-santa-vito-6b2d20c2a345e)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 12/12/2026, 22:09:02.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **12.95 m** em 2026-12-12 21:45:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=10/08/2026&dataFim=13/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **0.86 m** em 2026-12-12 21:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=10/08/2026&dataFim=13/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 10/12/2026 22:54 — [Defesa Civil alerta: Condição de ATENÇ&Atilde;O para tempestades com granizo e vento que devem atuar ao longo da madrugada](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-atencao-para-tempestades-com-granizo-e-vento-que-devem-atuar-ao-longo-da-madrugada-6b1b57bbe4fea)
- 09/12/2026 17:16 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atuam nas proximidades de Candelária.](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atuam-nas-proximidades-de-candelaria)
- 09/12/2026 17:03 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atuam nas proximidades de Alegrete.](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atuam-nas-proximidades-de-alegrete-6b19b4214eee2)
- 09/12/2026 14:54 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atuam nas proximidades de Uruguaiana.](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atuam-nas-proximidades-de-uruguaian-6b1995c989a7f)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

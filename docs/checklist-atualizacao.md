# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 07/12/2026, 19:49:57.

## Automático (feito pelo script)

- [x] Nível atual — Rio Taquari — Estrela/Lajeado (86879300): **12.96 m** em 2026-12-07 19:15:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=86879300&dataInicio=04/08/2026&dataFim=07/12/2026))
- [x] Nível atual — Guaíba — Cais Mauá C6 (87450004): **0.93 m** em 2026-12-07 18:00:00 ([fonte](https://telemetriaws1.ana.gov.br/ServiceANA.asmx/DadosHidrometeorologicos?codEstacao=87450004&dataInicio=04/08/2026&dataFim=07/12/2026))

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 07/12/2026 19:33 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Viamão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-viamao-6b1734301bc72)
- 07/12/2026 19:14 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Guaíba](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-guaiba)
- 07/12/2026 18:33 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Canguçu](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-cangucu)
- 07/12/2026 18:24 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Viamão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-viamao)
- 06/12/2026 00:56 — [Defesa Civil alerta: Condição de ATENÇ&Atilde;O para chuva, granizo e vento que devem atuar ao longo da madrugada](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-atencao-para-chuva-granizo-e-vento-que-devem-atuar-ao-longo-da-madrugada-6b14dd00b8320)
- 01/12/2026 22:18 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Santo Antônio da Patrulha](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-santo-antonio-da-patrulha)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

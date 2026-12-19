# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 19/12/2026, 11:58:39.

## Automático (feito pelo script)

- [ ] Telemetria da ANA indisponível nesta execução — o app usa o último JSON salvo.

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 18/12/2026 22:55 — [Defesa Civil alerta: Condição de ATENÇ&Atilde;O para tempestades com granizo e vento que devem atuar nas próximas horas](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-atencao-para-tempestades-com-granizo-e-vento-que-devem-atuar-nas-proximas-horas)
- 18/12/2026 20:52 — [Defesa Civil alerta: INUNDAÇ&Atilde;O do rio Uruguai. Risco MUITO ALTO em Uruguaiana](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-inundacao-do-rio-uruguai-risco-muito-alto-em-uruguaiana)
- 18/12/2026 17:23 — [Defesa Civil alerta: condição de ALERTA para tempestade com granizo e vento que atuam nas proximidades de Independência](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atuam-nas-proximidades-de-independencia)
- 18/12/2026 17:16 — [Defesa Civil alerta: condição de ALERTA para tempestade com granizo e vento que atuam nas proximidades de Jaguari](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-granizo-e-vento-que-atuam-nas-proximidades-de-jaguari)
- 18/12/2026 16:32 — [Defesa Civil alerta: condição SEVERA para tempestade com granizo grande que atua nas proximidades de Jari](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-severa-para-tempestade-com-granizo-grande-que-atua-nas-proximidades-de-jari)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

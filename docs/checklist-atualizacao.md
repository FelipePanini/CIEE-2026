# Checklist de atualização dos dados

Gerado por `npm run atualizar-dados` em 08/12/2026, 18:20:51.

## Automático (feito pelo script)

- [ ] Telemetria da ANA indisponível nesta execução — o app usa o último JSON salvo.

## Avisos e alertas recentes da Defesa Civil RS (conferir se há cheia ativa)

- 08/12/2026 17:39 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atuam nas proximidades de Quaraí](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atuam-nas-proximidades-de-quarai-6b186af1c74e7)
- 08/12/2026 17:05 — [Defesa Civil alerta: condição de ALERTA para tempestade com vento e granizo que atua nas proximidades de Sant&rsquo;Ana do Livramento](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestade-com-vento-e-granizo-que-atuam-nas-proximidades-de-sant-ana--6b18631e0f160)
- 07/12/2026 21:35 — [Defesa Civil alerta: condição de ALERTA para chuva, vento e granizo que atuam nas proximidades de Taquara](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-chuva-vento-e-granizo-que-atuam-nas-proximidades-de-taquara-6b1750b652575)
- 07/12/2026 19:33 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Viamão](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-viamao-6b1734301bc72)
- 07/12/2026 19:14 — [Defesa Civil alerta: condição de ALERTA para tempestades com vento e granizo que atuam nas proximidades de Guaíba](https://www.defesacivil.rs.gov.br/defesa-civil-alerta-condicao-de-alerta-para-tempestades-com-vento-e-granizo-que-atuam-nas-proximidades-de-guaiba)

## Manual (fontes sem API — conferir e editar o JSON correspondente)

- [ ] **Boletim mais recente da Defesa Civil RS** (PDF/notícia): municípios afetados, desabrigados, desalojados, abrigos, rodovias bloqueadas → `data/eventos.json`. Último evento registrado: _Cheias de setembro de 2026 no Vale do Taquari_ (municípios afetados com referência 2026-09-22). https://www.defesacivil.rs.gov.br/avisos-e-boletins
- [ ] **Abrigos oficiais** com endereço e pessoas abrigadas → `data/abrigos.json` (prefeituras / Painel de Abrigos do RS).
- [ ] **Rodovias bloqueadas** citadas no boletim → `data/rede-viaria.json` (`bloqueios_reais`). https://www.daer.rs.gov.br/ · https://www.prf.gov.br/
- [ ] **DIEESE — cesta básica de Porto Alegre** (mês mais recente; atual: 2026-09) → `data/precos.json`. https://www.dieese.org.br/cesta/
- [ ] **ANTT — piso mínimo de frete** (conferir portaria/resolução mais recente) → `data/frete.json`. https://www.gov.br/antt/
- [ ] **INMET/Cemaden — prognóstico climático** (nota técnica do trimestre) → `data/previsao.json`. https://portal.inmet.gov.br/notasTecnicas
- [ ] **SES-RS — leptospirose** após cheias → `data/saude.json`.
- [ ] Rodar `npm run validar-dados` e revisar `docs/a-confirmar.md`.

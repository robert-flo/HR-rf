# HR-rf

Home Repo central del ecosistema **rf** (el verbo `rf`, centro de control de la estación con `dot`, `fork`, `sync`, `desk`, `tools` y `sys`) y meta-repo del trío PM/WK/RV-HR-rf: el PM de acá es la única puerta de entrada a todos los repos del proyecto. Hijo de `robert-flo/pj-template` en modo dependencia: acá viven solo `proyecto.yml`, `onboarding.yml`, este README, `AGENTS.md`, `.gitignore`, `./pj`, el `Makefile` de atajos, el workflow `pj-template.yml`, `.trio/` y los extras de `proyecto.yml`.

```bash
make agy-pm     # el de todos los días: git pull + ./pj listo y abre PM-HR-rf en agy vía mise (make agy-wk / agy-rv; ARGS="…")
./pj listo      # todo de una tras clonar: pull, template, genera, hooks, onboarding (si falta), agy, clonar, check (--abrir arranca el PM)
./pj onboard    # entrevista del PM (onboarding.yml + repos); la 2ª vez muestra los datos y pregunta qué cambiar
./pj clean      # deshace ./pj listo para repetirlo (--onboarding: también el onboarding); no borra clones con trabajo sin subir
./pj            # solo trae pj-template al template_ref y genera .agents/ y .cursor/
./pj check      # esquema de proyecto.yml, idempotencia y prueba de humo
./pj clonar     # clona los repos de proyecto.yml adentro
./pj enlazar    # solo enlaza las fichas en agy (./pj listo ya lo hace)
make            # lista los atajos (agy-pm, agy-wk, agy-rv, listo, onboard, clean, check)
./pj humo       # prueba de humo; con agy instalado arranca PM-HR-rf sin interacción
code HR-rf.code-workspace   # o cursor HR-rf.code-workspace
```

Necesitás `python3`, `gh`, `git` y `make` (`./pj` arma su propio `.pj/venv` con PyYAML y jsonschema). Mapa de repos, punteros y reglas globales: `AGENTS.md`. Compatibilidad Claude Code: `CLAUDE.md`.

## El verbo rf

Un único verbo: rf.
$ rf
rf — Centro de control de la estación

  dot      dotfiles (chezmoi / rf-dotfiles)
  fork     forks y upstreams (forkhub)
  sync     sincronización y respaldos (synchub, sync-all)
  desk     escritorios (niri, clavis, nyxuri)
  tools    herdr, ravn-*, hunk, oxfmt
  sys      convergencia y onboarding

  rf doctor          salud global de todo
  rf where <tema>    ¿dónde vive y qué opciones tiene?
  rf commands        registro completo
Y lo que te falta hoy se resuelve con un solo comando:
$ rf where forkhub
forkhub
  uso:     forkhub status | update --all | sync-upstream <repo> | audit
  binario: /usr/local/bin/forkhub
  configs: /etc/forkhub/repos.d/*.conf
  fuente:  /z/vaults/.../assets/system/usr/local/bin/forkhub
  docs:    vault/proyectos/forkhub.md, 07.5 Manual de CLIs
  salud:   rf doctor fork 

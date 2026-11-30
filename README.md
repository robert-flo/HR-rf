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

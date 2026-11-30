# ADR 0001: HR-rf es un hijo de pj-template en modo dependencia

- Estado: aceptado
- Fecha: 2026-11-30
- Decidido con: Luis (grill de la T001)

## Contexto

HR-rf nació como README suelto del verbo `rf` y necesitaba entrar al fleet de `pj-template` para que `ravn-trio` lo opere como proyecto meta. Existían dos caminos: copiar el andamiaje a mano (modo copia) o volverse hijo en modo dependencia como `HR-CLAVIS`, `HR-GIT-SETUP` y `HR-KODIGO`.

## Decisión

HR-rf entra como hijo **completo** de `robert-flo/pj-template` en **modo dependencia**. Versiona solo `proyecto.yml`, `onboarding.yml`, `README.md`, `AGENTS.md`, `.gitignore`, `./pj`, el `Makefile` y `.github/workflows/pj-template.yml`, y fija `template_ref` al SHA actual de main de pj-template.

## Consecuencias

- Las reglas, skills y scripts no se copian a mano: los trae `./pj` al SHA de `template_ref`, y un cambio del template llega por `notify-children` y se sincroniza por PR.
- El patrón de referencia vivo son los tres home repos ya integrados; cualquier duda de forma se resuelve copiando lo que ellos hacen.
- A cambio de la dependencia, la deriva es imposible: `deriva.sh` regenera cada hijo contra el template y el check de CI lo detecta.

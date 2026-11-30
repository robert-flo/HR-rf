# ADR 0002: los issues del spec y los tickets viven en el meta-repo (HR-rf)

- Estado: aceptado
- Fecha: 2026-11-30
- Decidido con: Luis (grill de la T001)

## Contexto

`pj-trio` (ravn-trio) acepta un home repo `HR-*` como proyecto meta y resuelve sus fichas contra las raíces `/z-drive/tries /z-home-repos /z/repos`. Para proyectos meta, el issue que lanza el trío debe existir en el meta-repo.

## Decisión

El spec y los tickets de HR-rf se publican como issues en `robert-flo/HR-rf` y se listan en `specs:` de su `proyecto.yml`. Cuando un ticket apunta a trabajo de un repo miembro (`rf`, `rf-arch`, `rf-vault`), el cuerpo del ticket referencia al repo y al issue de ese repo si existe, pero el ticket del trío vive acá.

## Consecuencias

- El PM de HR-rf es la única puerta de entrada: una sola cola de trabajo y un solo tablero por trío.
- `pj-trio start HR-rf <ticket>` resuelve el issue en el meta-repo sin adivinar en cuál repo hay que buscarlo.
- Los issues de los repos miembros siguen existiendo para su propio detalle; no se duplican como tickets del trío.

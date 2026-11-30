# Glosario — HR-rf

Términos del ecosistema pj/ravn que usa este Home Repo. Si un término nuevo aparece en un ticket, se agrega acá por PR.

## hijo

Repositorio registrado como descendiente de `robert-flo/pj-template`. El template le manda archivos y workflows canónicos (`notify-children.yml` avisa cuando el template cambia) y el hijo reporta qué versión usa vía `template_ref` en `proyecto.yml`.

## modo dependencia

La forma en que un hijo consume el template: no lleva copias de las skills, las reglas ni los scripts. Versiona solo sus datos (`proyecto.yml`, `onboarding.yml`) y unos pocos archivos a mano, y `./pj` baja `pj-template` al SHA fijo de `template_ref` para generar `.agents/` y `.cursor/`. Lo contrario sería "modo copia", donde cada repo tiene su propio retazo de skills y reglas que se desincroniza.

## fleet

El conjunto de hijos registrados en `family.yml` de `pj-template`. `vigilar-hijos.yml` corre diario y abre un issue cuando un hijo falta en `family.yml` o no tiene el secreto `PJ_TEMPLATE_TOKEN`.

## meta-repo

Repositorio que no guarda código de la app sino el andamiaje del trío PM/WK/RV: datos del proyecto, reglas compartidas, skills y la lista de repos que supervisa. En un home repo, además, es donde viven los issues del spec (ver ADR 0002).

## miembro

Repositorio listado en `repos:` de `proyecto.yml` de un meta-repo. Se clona adentro del home repo con `./pj clonar`, queda ignorado por git y su trabajo entra por PR desde ramas o worktrees.

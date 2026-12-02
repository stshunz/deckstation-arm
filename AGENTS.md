# AGENTS.md — DeckStation ARM

Proyecto independiente de `stshunz/deckstation-arm`; clon local en el portátil y en la Odin
vive en `/opt/deckstation/`.

## Arranque

- Lee `CAMBIOS-REALIZADOS.md` (secciones 8-11) y `docs/CORES.md`.
- El estado del sistema/Odin está en el soporte: `docs/MEMORY/STATE.md` + `NEXT.md`.

## Reglas

- No mezclar cambios de Pocknix con DeckStation; commits separados.
- No meter ROMs, BIOS, firmware ni AppImages de emuladores en git.
- Configs portables (`configs/`), sin rutas absolutas del usuario.
- Los wrappers `.sh` de `emulators/` y `updater/git.txt` deben quedar coherentes con el catálogo.
- Probar al menos el arranque del emulador o el script tocado antes de commit.
- Token: `rg`; no leer los `.so`/cores; no repetir el catálogo entero.
- Push a `stshunz/deckstation-arm` (`main`); no tocar remotos ajenos.

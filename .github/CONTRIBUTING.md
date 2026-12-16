# Contributing

Bug reports, suggestions, testing and pull requests are welcome. You can contribute in English or Spanish.

## Issues

Check open and closed issues before filing a new one. If possible, test the latest stable release or preview and include the version, system and steps to reproduce the problem. If something works differently in Quake Live, a comparison using the same settings is particularly useful.

For in-game problems, `/logfile 2` writes the console output to `baseqz/qconsole.log`. If the game crashes, include `baseqz/crash.txt` if available. Review logs and configs for passwords or other private information before posting them. Share crash dumps and full crash archives privately.

For help installing, configuring or playing the game, use the [Quake Club Discord](https://discord.gg/JKDWykm2Jy). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Pull requests

For larger changes, open an issue or discuss the idea on Discord first. Small fixes can go straight to a pull request.

- Target `main` and keep each PR focused on one change.
- Explain what changed and how you tested it. Include screenshots for visual changes when useful.
- Preserve retail compatibility. Changes to gameplay should be optional and off by default, and must not compromise competitive play.
- Do not add proprietary Quake Live files or assets extracted from them. Include the source and license of any third-party resources; they must allow redistribution under terms compatible with the project, including commercial redistribution.
- Follow the existing code style. Keep explanations in the PR rather than adding comments to the code.

Build instructions are in [BUILDING.md](../BUILDING.md). I review PRs personally and may adjust a patch before integrating it. If I apply it as a separate commit, GitHub may show the PR as closed rather than merged; the contribution retains its author and credit.

Code contributions are accepted under the project's [GPL v2 license](../COPYING.txt). Third-party resources retain their respective licenses.

## Español

<details>
<summary>Guía en español</summary>

Se agradecen los reportes de errores, las propuestas, las pruebas y los pull requests. Puedes contribuir en español o en inglés.

### Issues

Revisa los issues abiertos y cerrados antes de abrir uno nuevo. Si puedes, prueba la última versión estable o preview e indica la versión, el sistema y los pasos para reproducir el problema. Si algo funciona distinto en Quake Live, ayuda mucho comparar ambos clientes con la misma configuración.

Para problemas dentro del juego, `/logfile 2` guarda la salida de la consola en `baseqz/qconsole.log`. Si el juego se cierra, adjunta también `baseqz/crash.txt` si está disponible. Revisa los logs y las configs antes de publicarlos y elimina contraseñas u otros datos privados. Envía los volcados de memoria y los informes completos de crash por privado.

Si necesitas ayuda para instalar, configurar o jugar, utiliza el [Discord de Quake Club](https://discord.gg/JKDWykm2Jy). Para reportar vulnerabilidades, consulta [SECURITY.md](SECURITY.md).

### Pull requests

Si vas a trabajar en un cambio grande, coméntalo primero en un issue o en Discord. Para correcciones pequeñas, puedes abrir un PR directamente.

- Utiliza `main` como destino y limita cada PR a un cambio.
- Explica qué cambiaste y cómo lo probaste. Adjunta capturas si el cambio es visual y ayudan a entenderlo.
- Mantén la compatibilidad con retail. Los cambios en la jugabilidad deben ser opcionales, estar desactivados por defecto y no afectar al juego competitivo.
- No incluyas archivos propietarios de Quake Live ni recursos extraídos de ellos. Indica el origen y la licencia de los recursos de terceros; deben permitir su redistribución bajo términos compatibles con el proyecto, incluida la redistribución comercial.
- Sigue el estilo del código existente. Deja las explicaciones en el PR en lugar de añadir comentarios al código.

Las instrucciones de compilación están en [BUILDING.md](../BUILDING.md). Reviso los PR personalmente y a veces ajusto los cambios antes de integrarlos. Si aplico un cambio mediante un commit aparte, GitHub puede mostrar el PR como cerrado en lugar de integrado, pero se mantienen la autoría y los créditos.

Las contribuciones de código se aceptan bajo la [licencia GPL v2](../COPYING.txt) del proyecto. Los recursos de terceros conservan sus respectivas licencias.

</details>

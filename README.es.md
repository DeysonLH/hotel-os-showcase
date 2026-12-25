# Hotel OS

Aplicación de Windows para operar un hotel pequeño en una sola computadora y sin internet: reservas, recepción, limpieza, caja y reportes.

[English version](README.md)

> Es un producto comercial, por eso el código es privado. Esta página muestra qué hace y cómo está construido.

![Inicio](screenshots/dashboard.png)

## Qué hace

- **Calendario de habitaciones** de 7, 15 o 30 días que impide cruces de reservas y exceso de capacidad.
- **Recepción:** ingreso, salida, cambio de habitación y extensión de estadía.
- **Limpieza:** la habitación queda marcada como sucia al registrar la salida.
- **Cobros y caja:** pagos parciales, devoluciones y cierre que muestra las diferencias.
- **Reportes** en CSV y PDF, y respaldos que se verifican antes de restaurar.

![Recepción](screenshots/reception.png)

## Cómo está construido

Tauri 2 con núcleo en Rust, interfaz en React y TypeScript, y SQLite local con migraciones versionadas. Los cruces y la capacidad se validan dentro de una transacción, y el dinero se guarda en céntimos enteros.

## Estado

Versión 0.4.1. El instalador se genera y pasan 13 pruebas de Rust, según el informe del proyecto. Falta probarlo en un Windows limpio. No procesa tarjetas ni emite comprobantes tributarios. Los datos de las capturas son ficticios.

---
© 2026 Deyson Loroña. Publicado como portafolio. Todos los derechos reservados: no se autoriza copiar, vender ni redistribuir este trabajo.

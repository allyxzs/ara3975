# Planificador de División Justa · ARA 3975

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de División Justa logo">

**Planificador financiero de cuentas compartidas del hogar con metas, plazos y prioridades ajustables.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador financiero de cuentas compartidas del hogar con metas, plazos y prioridades ajustables. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Una meta con plazo se vuelve un número mensual: lo que falta dividido por los meses restantes.
- Las prioridades las ordenas tú: este planificador solo hace la cuenta que pides.
- Si el valor mensual no cabe, cambia el plazo o la meta, no la cuenta.
- Revisa cada mes: el porcentaje de progreso muestra si el ritmo aún coincide con el plan.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:39750> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Valor de la meta** = `9000.0`
- **Ya apartado** = `1500.0`
- **Aporte mensual** = `750.0`
- **Meses hasta el plazo** = `12.0`

Salidas:

- **Falta apartar**: `7500.0`
- **Valor mensual necesario**: `625.0`
- **Proyección al plazo (ritmo actual)**: `10500.0`
- **Progreso hasta aquí (%)**: `16.67`

```console
$ ./bin/ara3975 demo
Fair Split Planner
{"agent": "ara3975", "name": "Fair Split Planner", "inputs": [9000.0, 1500.0, 750.0, 12.0], "result": [7500.0, 625.0, 10500.0, 16.67]}
$ ./bin/ara3975 calculate 9000.0 1500.0 750.0 12.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3975","port":39750}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números financieros nunca salen de esta máquina; la exportación e importación son archivos JSON locales que tú controlas.

## Límites honestos

Herramienta educativa de organización solamente: sin recomendación financiera personalizada, sin conectar cuenta bancaria, sin promesa de retorno y sin recomendación de producto, inversión, préstamo, impuesto o seguro para tu caso. Cada número lo escribes tú, las tasas son supuestos que eliges y los escenarios son aritmética, no previsión. Las decisiones reales piden tu propia investigación y, cuando importa, un profesional cualificado y fuentes oficiales (extractos, contratos, hacienda, aseguradora).

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso financiero verificado a mano, variante, validación, límites educativos en los tres idiomas, exportación/importación locales, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).

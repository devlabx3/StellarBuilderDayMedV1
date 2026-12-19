# Stellar Builder Day Medellín · Edición 1
## Problemas Reales con Stellar

Soluciones complementarias para la comunidad de **Amapolas** · 18 de diciembre de 2026

## 🚀 Registro y gestión del proyecto

> **Plataforma oficial: [thebafnetwork.com/hackathons/co/medellin](https://www.thebafnetwork.com/hackathons/co/medellin)**
> Aquí los equipos **se registran**, ven el **leaderboard** y **gestionan su proyecto**.

### Reglas del repositorio
- **Un solo repositorio por equipo:** una persona del equipo crea el repo y agrega a los demás miembros como **colaboradores**.
- **No se permiten ráfagas de commits.** Haz commits pequeños y frecuentes a lo largo del evento, repartidos entre los miembros del equipo.

## Contexto

A partir del trabajo con la comunidad de Amapolas y la experiencia con **TuCOP**, se identificaron dos oportunidades para construir soluciones complementarias sobre **Stellar**. Las propuestas más destacadas podrán escalar: se abrirá una conversación con el desarrollador de la billetera TuCOP para explorar su integración.

> **Criterio clave:** no buscamos la app más compleja técnicamente, sino el prototipo que mejor resuelva un problema real: **fácil de entender, rápido de usar y que genere confianza.**

| Track | Necesidad de la comunidad | Enfoque con Stellar |
|---|---|---|
| 1. Liquidez complementaria | Disponer de dinero en montos pequeños, rápido y fácil, para mercar o pagar servicios | Puentes, liquidez P2P/Uniswap o salida ágil hacia Stellar, comercios locales o rieles en COP |
| 2. Educación financiera | Entender el proceso, ganar confianza y tener acompañamiento sencillo | App/portal gamificado con personaje guía y billetera invisible sobre Stellar |

---

## Track 1 · Liquidez Complementaria y Salida Ágil de Fondos

**Reto:** diseñar una herramienta que amplíe las opciones de liquidez y facilite disponer de dinero en montos pequeños (mercado, servicios), conectando el ecosistema actual en **Celo** (moneda **COPm**, antes cCOP, y la billetera [tucop.xyz](https://tucop.xyz)) con **Stellar**, comercios locales o rieles en pesos como **Nequi** y **Bre-B**.

### Punto de partida técnico
- Rampa actual de conversión: [ramp.tucop.xyz](https://ramp.tucop.xyz)
- ⭐ **Clave: [COPm en Uniswap (Celo)](https://app.uniswap.org/explore/tokens/celo/0x8a567e2ae79ca692bd748ab832081c45de4041ea)**: es la vía más directa para **convertir COPm a USDC sin mucho lío**. Contrato COPm: `0x8a567e2ae79ca692bd748ab832081c45de4041ea`. Úsalo como primer paso del flujo (COPm → USDC en Celo) y luego lleva el USDC a Stellar.
- Billeteras recomendadas en Stellar (USDC): [Meru](https://getmeru.com) y [Decaf](https://decaf.so). Para sacar el USDC a efectivo desde la billetera: [MoneyGram en Stellar](https://stellar.org/es/productos-y-herramientas/moneygram).

### Líneas de trabajo sugeridas
- Puentes, intercambio P2P o pools de liquidez comunitaria (aprovechando o complementando Uniswap) para cambiar montos pequeños.
- Integraciones que den salida y utilidad a los fondos hacia billeteras en Stellar.
- Pago directo o *cash-out* en tiendas y aliados del barrio.

### Ideas de flujo
`COPm (Celo) → swap en Uniswap → USDC (Celo) → puente → USDC (Stellar) → billetera (Meru/Decaf) → comercio / Nequi / Bre-B`

### Recursos de Stellar útiles para este track
| Necesidad | Recurso |
|---|---|
| Emitir/usar USDC y activos en Stellar | [Assets](https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/assets) · [USDC en Stellar (Circle)](https://www.circle.com/usdc/stellar) |
| Mover valor entre cuentas | [Payments](https://developers.stellar.org/docs/build/guides/transactions/classic-payment) · [Path payments](https://developers.stellar.org/docs/build/guides/transactions/path-payments) (convertir un activo a otro en un solo paso) |
| Liquidez on-chain | [SDEX (order book) y AMM / liquidity pools](https://developers.stellar.org/docs/learn/fundamentals/liquidity-on-stellar-sdex-liquidity-pools) |
| Puentes y rampas | [Allbridge](https://allbridge.io) (puente Celo/EVM ↔ Stellar) · [Stellar Anchors](https://developers.stellar.org/docs/learn/fundamentals/anchors) · [SEP-24 (depósito/retiro interactivo)](https://developers.stellar.org/docs/platforms/anchor-platform/sep-guides/sep24) · [SEP-6](https://stellar.org/protocol/sep-6) |
| Rampas y anchors ya existentes | [Directorio de anchors](https://anchors.stellar.org) · [MoneyGram Ramps](https://stellar.org/es/productos-y-herramientas/moneygram) |
| Liquidez DeFi/swaps con contratos | [Soroswap](https://soroswap.finance) · [Aquarius](https://aqua.network) |
| Pagos con código QR / links | [SEP-7 (URI de pago)](https://stellar.org/protocol/sep-7) |
| Contratos de escrow/P2P | [Soroban (smart contracts)](https://developers.stellar.org/docs/build/smart-contracts/overview) |

> Verifica en cada enlace que el activo/puente soporte Celo ↔ Stellar y COPm antes de depender de él en el prototipo.

---

## Track 2 · Educación Financiera Gamificada y Billetera Intuitiva

**Reto:** crear una experiencia práctica y amigable de educación financiera —con interfaz gamificada o un asistente virtual (personaje guía)— que use **Stellar de forma invisible** y ayude a las personas a entender, confiar y administrar mejor su dinero digital.

### La visión: una billetera que enseña mientras se usa
La meta es una **billetera cotidiana con gamificación y educación integradas**, donde aprender y usar el dinero sean la misma experiencia. Un personaje guía acompaña a la persona en cada paso: qué es su saldo, cómo recibir o enviar, cómo ahorrar un poco cada semana, cómo reconocer una estafa.

### ¿Para quién? Es lo más importante
La comunidad de Amapolas está formada en buena parte por **madres cabeza de familia, a veces en condiciones vulnerables**. Son personas **sin experiencia en cripto ni en inversiones**, con poco tiempo, que quizá usan un celular modesto y datos limitados, y para quienes **un error puede costar el mercado de la semana**. Esto cambia cómo se diseña:

- **Cero jerga:** nada de "blockchain", "gas", "seed phrase" o "wallet". Habla de *saldo*, *enviar*, *ahorrar*, *mi clave*. Stellar trabaja en silencio por debajo.
- **Confianza antes que funciones:** mostrar siempre cuánto tiene la persona **en pesos** (COP), confirmar antes de cada envío, mostrar el resultado claro ("Listo, le llegaron $20.000 a Doña Marta"), y nunca cobrar costos sorpresa.
- **Seguridad sin miedo:** recuperar la cuenta sin frases de 12 palabras (passkeys, huella o PIN), y mini-lecciones sobre estafas, enlaces falsos y a quién nunca darle la clave.
- **Aprender haciendo, en pasos de 2 minutos:** lecciones cortas, con voz o audio y lenguaje sencillo, que se pueden hacer entre tareas. Primero se practica en un **modo de práctica con dinero de juguete** y luego con dinero real y montos pequeños.
- **Gamificación amable, no manipuladora:** rachas, insignias y metas que celebran hábitos sanos (ahorrar $2.000 a la semana, presupuestar el mercado), **sin presión, sin castigos y sin incentivar el gasto o el riesgo**.
- **Accesible de verdad:** letra grande, alto contraste, pocos pasos por pantalla, funciona en celulares de gama baja y con conexión inestable, en español colombiano.
- **Acompañamiento humano:** enlace a un contacto de la comunidad cuando la persona se bloquea; la app no reemplaza a las personas de confianza.

### Ejemplo de recorrido
1. **Bienvenida:** el personaje se presenta, crea la cuenta en segundos (sin pedir llaves ni frases) y explica con un ejemplo qué es "su plata digital".
2. **Primer reto de práctica:** enviar $5.000 de juguete a un amigo y ver cómo llegan. Insignia "Primer envío".
3. **Presupuesto del mercado:** simulador visual con sobres (arriendo, comida, servicios, ahorro) para repartir un ingreso de ejemplo.
4. **Meta de ahorro:** "Quiero juntar $100.000 para útiles escolares"; la app muestra el avance y celebra cada aporte.
5. **Alerta antiestafas:** mini-juego de "¿mensaje real o falso?".
6. **Salida a la vida real:** conecta con el Track 1 para convertir el saldo y pagar o retirar en tiendas aliadas.

### Líneas de trabajo sugeridas
- Portal o app con un **compañero virtual** que guíe paso a paso conceptos de ahorro, presupuesto y seguridad.
- **Billetera cotidiana** donde llaves, *gas* y redes queden ocultos tras una interfaz intuitiva.
- **Micro-retos o simuladores** de metas que preparen a la comunidad para futuros productos como ahorro colectivo o rendimientos.

### Recursos de Stellar útiles para este track
| Necesidad | Recurso |
|---|---|
| Crear cuentas y firmar transacciones | [Stellar SDK de JavaScript](https://github.com/stellar/js-stellar-sdk) · [Stellar Laboratory](https://lab.stellar.org) |
| Ocultar el *gas* (fees) al usuario | [Fee-bump transactions](https://developers.stellar.org/docs/learn/fundamentals/transactions/fee-bump-transactions) · [Sponsored reserves](https://developers.stellar.org/docs/learn/encyclopedia/transactions-specialized/sponsored-reserves) (la app paga reservas y fees) |
| Ocultar las llaves (login sin seed phrase) | [Passkeys / smart wallets](https://developers.stellar.org/docs/build/apps/smart-wallets) (WebAuthn) · [Stellar Wallets Kit](https://stellarwalletskit.dev) |
| Autenticación con billeteras | [SEP-10 (Web Auth)](https://stellar.org/protocol/sep-10) · [SEP-30 (recuperación de cuenta)](https://stellar.org/protocol/sep-30) |
| Ahorro colectivo / metas on-chain | [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) · [Scaffold Stellar](https://scaffoldstellar.org) · [OpenZeppelin Stellar contracts](https://docs.openzeppelin.com/stellar-contracts) |
| Datos de cuenta/saldos para el simulador | [Horizon API](https://developers.stellar.org/docs/data/apis/horizon) · [Stellar RPC](https://developers.stellar.org/docs/data/apis/rpc) |
| Fondear cuentas de prueba | [Friendbot (testnet)](https://developers.stellar.org/docs/learn/fundamentals/networks#friendbot) |

> Para un prototipo de 1 día: el simulador y el personaje pueden funcionar sobre **testnet**, creando la cuenta Stellar en segundo plano y patrocinando sus fees.

---

## Recursos generales de Stellar

- ⭐ [Stellar Raven](https://raven.stellar.org) ([docs](https://raven.stellar.org/docs)): servidor MCP oficial que le da a tu asistente de IA (Claude, Cursor, VS Code, Codex…) la documentación y el contexto del ecosistema Stellar. Añade `https://raven.stellar.org/mcp` a tu cliente MCP (requiere streamable HTTP y OAuth). Expone `search` (buscar docs) y `execute` (consultar datos en vivo). Muy útil para prototipar rápido en ambos tracks.
- ⭐ [MoneyGram en Stellar](https://stellar.org/es/productos-y-herramientas/moneygram): depósito y retiro de efectivo con USDC
- **Varial** (antes Freighter): billetera oficial de la Stellar Development Foundation, no custodial y de código abierto ([ver en el directorio de billeteras de Stellar](https://developers.stellar.org/docs/tools/developer-tools/wallets)). Compatible con Stellar Wallets Kit.
- [Documentación para desarrolladores](https://developers.stellar.org)
- [Stellar Laboratory](https://lab.stellar.org): construir/firmar/enviar transacciones sin código
- [Stellar Expert](https://stellar.expert): explorador de red
- [Stellar Quest](https://quest.stellar.org): tutoriales prácticos
- [Stellar Discord](https://discord.gg/stellardev) y [Stellar Dev Meeting / foros](https://github.com/orgs/stellar/discussions)
- SDKs: [JavaScript](https://github.com/stellar/js-stellar-sdk) · [Python](https://github.com/StellarCN/py-stellar-base) · [Go](https://github.com/stellar/go) · [Rust (Soroban)](https://github.com/stellar/rs-soroban-sdk)
- Redes: **Testnet** para desarrollar, **Mainnet** solo para demos finales con montos mínimos.

## Cómo elegir

1. Define a **una persona** de Amapolas y un **problema concreto** (¿cómo mercar con $10.000 COP?, ¿cómo pierdo el miedo a mi billetera?).
2. Construye el flujo mínimo extremo a extremo (aunque sea simulado en testnet).
3. Demuestra: **¿se entiende? ¿es rápido? ¿genera confianza?**

---
*Fuente: guía de retos "Stellar Builder Day V1". Los enlaces de recursos son referencias generales de Stellar; confirma su vigencia antes de usarlos.*

# Centinela BTC

Panel de vigilancia de la red Bitcoin en tiempo real, en un único archivo HTML. Analiza las transacciones según llegan, les asigna un riesgo de 0 a 100 y explica qué regla ha saltado.

Es un prototipo inspirado en un SOC (centro de operaciones de seguridad). No sustituye a un SOC profesional, y una alerta no demuestra un delito.

## Uso

Descarga `centinela_btc.html` y ábrelo en Chrome. No necesita instalación, servidor ni claves.

El botón **Simulacro** lanza casos inventados para probar las reglas sin esperar a un incidente real.

## Ventanas

| Ventana | Qué vigila |
|---|---|
| Grandes movimientos | Importes altos, BTC dormidos durante años, monedas de la era Satoshi y wallets que se vacían |
| Patrones repetidos y blanqueo | Cadenas de pelado, repartos y concentraciones masivas, importes repetidos, direcciones hiperactivas y CoinJoin |
| Ataques y anomalías de red | Dobles gastos, polvo, direcciones imitadoras, comisiones excesivas y avalanchas. Incluye las 20 últimas wallets a cero que reciben 50 BTC o más |
| Top 20 wallets e incidentes | Saldo de las 20 direcciones con más BTC, sanciones de OFAC, direcciones vigiladas, contagio y alertas críticas |

En el centro, cada transacción es un punto que parpadea sobre una esfera en malla. El color, la altura y el ritmo indican el riesgo.

Los umbrales, la lista de vigilancia, la lista blanca y las etiquetas se cambian en **Ajustes** y se guardan en el navegador.

## Fuentes de datos

- [mempool.space](https://mempool.space/docs/api): transacciones, reemplazos, bloques, saldos y precio.
- [Blockchain.com](https://www.blockchain.com/api/api_websocket): respaldo del flujo de transacciones.
- [0xB10C/ofac-sanctioned-digital-currency-addresses](https://github.com/0xB10C/ofac-sanctioned-digital-currency-addresses): direcciones sancionadas por OFAC.

## Límites

- Solo vigila mientras la pestaña está abierta. No guarda un histórico completo.
- «BTC a terceros» puede incluir el cambio que vuelve al emisor por una dirección nueva.
- Las etiquetas de entidades son públicas y orientativas, no están confirmadas por sus dueños.
- Los umbrales son una estimación inicial, probada con casos simulados y pendiente de ajustar con tráfico real.
- No cubre Lightning ni los movimientos internos de los exchanges.

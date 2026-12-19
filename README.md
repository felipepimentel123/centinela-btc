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
| Wallets con más beneficio en BTC | Dos vistas: los 20 traders de Hyperliquid que más ganan con futuros de BTC, y una estimación de ganancias en la red Bitcoin |
| Ataques, patrones y anomalías | Dobles gastos, polvo, direcciones imitadoras, comisiones excesivas, cadenas de pelado, repartos y concentraciones masivas, importes repetidos y CoinJoin. Incluye las 20 últimas wallets a cero que reciben 50 BTC o más |
| Top 20 wallets e incidentes | Saldo de las 20 direcciones con más BTC, sanciones de OFAC, direcciones vigiladas, contagio y alertas críticas |

En el centro, cada transacción es un punto que parpadea sobre una esfera en malla. El color, la altura y el ritmo indican el riesgo.

Los umbrales, la lista de vigilancia, la lista blanca y las etiquetas se cambian en **Ajustes** y se guardan en el navegador.

## Estimación de dirección para BTC

Resume las posiciones abiertas en BTC de los 20 traders con más beneficio: volumen en largos, volumen en cortos y número de wallets en cada lado. Con eso calcula una señal de -100 (todo cortos) a +100 (todo largos). Entre -20 y +20 no da dirección.

El panel anota una señal cada 4 horas mientras está abierto y la compara con el precio 24 horas después, para medir si acierta.

Es un indicador experimental de posicionamiento, sin eficacia demostrada. No es una recomendación de inversión.

## Fuentes de datos

- [mempool.space](https://mempool.space/docs/api): transacciones, reemplazos, bloques, saldos y precio.
- [Blockchain.com](https://www.blockchain.com/api/api_websocket): respaldo del flujo de transacciones.
- [Hyperliquid](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint): clasificación, operaciones y posiciones de los traders.
- [0xB10C/ofac-sanctioned-digital-currency-addresses](https://github.com/0xB10C/ofac-sanctioned-digital-currency-addresses): direcciones sancionadas por OFAC.

## Límites

- Solo vigila mientras la pestaña está abierta. No guarda un histórico completo.
- «BTC a terceros» puede incluir el cambio que vuelve al emisor por una dirección nueva.
- Las etiquetas de entidades son públicas y orientativas, no están confirmadas por sus dueños.
- Los umbrales son una estimación inicial, probada con casos simulados y pendiente de ajustar con tráfico real.
- El ranking de Hyperliquid sale de los 120 traders activos con más beneficio general de la semana, no de todos.
- La ganancia en la red Bitcoin compara el precio al recibir y al mover las monedas. Mover no siempre es vender.
- Descarga unos 40 MB de la clasificación de Hyperliquid cada 3 horas.
- No cubre Lightning ni los movimientos internos de los exchanges.

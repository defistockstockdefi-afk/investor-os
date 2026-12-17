# APY en vivo de las pools (sin dirección de wallet)

La app consulta solo el **ID público** de cada pool. Tu dirección nunca sale del móvil.

| Fuente | Cómo llega a la app |
|---|---|
| **Beefy** (CLM y vaults) | Directo desde `api.beefy.finance` cada 30 min. No hay que hacer nada. |
| **DefiLlama** (Nest, Monetrix, HyperLend, Kamino…) | DefiLlama bloquea las peticiones desde navegadores, así que una GitHub Action copia cada hora los APY a `llama-apy.json` en este repo y la app lo lee de ahí. |
| **Manual** | El APY que escribas en la ficha de la pool (por ejemplo, Uniswap BNB/WETH al 1%, que DefiLlama no lista). |

## Instalación (una vez)

1. Copia a la raíz del repo de la app (junto a `index.html`):
   - `.github/workflows/llama-apy.yml`
   - `llama-projects.txt`
   - `llama-ids.txt`
2. En GitHub, ve a **Settings → Actions → General → Workflow permissions** y marca **Read and write permissions**.
3. Ve a **Actions → APY DefiLlama → Run workflow** para generar el primer `llama-apy.json`.

A partir de ahí se actualiza solo cada hora. La app lo busca en `llama-apy.json` (misma web de GitHub Pages) y, si no lo encuentra, en `raw.githubusercontent.com/<usuario>/<repo>/main/llama-apy.json`.

## Elegir la fuente de una pool en la app

Riesgo → pulsa la pool → **Fuente del APY y rango** → elige Beefy o DefiLlama → **Buscar** → toca el resultado → **Guardar**.

En el mismo panel puedes poner el **rango** (mín/máx):
- **Precio en $ de un token**: por ejemplo, las pools WHYPE de Nest (rango en precio de HYPE).
- **TokenB por TokenA**: por ejemplo, BNB/WETH (WETH por BNB).
- **Gestionado (Beefy CLM)**: Beefy recoloca el rango solo.

Con rango en $ o ratio, la app marca En Rango / Fuera de Rango sola con precios de CoinGecko y avisa al salirse.

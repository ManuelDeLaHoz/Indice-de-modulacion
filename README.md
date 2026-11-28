# Índice de modulación AM

Simulador web interactivo de **modulación de amplitud (AM)**. Mueve el índice de modulación μ y observa en tiempo real cómo cambian la señal modulada, su envolvente, lo que recupera un detector de envolvente y el espectro.

$$
s(t) = [A + m(t)]\cos(2\pi f_c t), \qquad \mu = \frac{|\min m(t)|}{A}
$$

**▶ Demo en línea:** https://manueldelahoz.github.io/Indice-de-modulacion/

![Captura del simulador en sobremodulación (μ = 1.5)](docs/captura.png)

## Casos que muestra

| Caso | Qué ocurre |
|---|---|
| **μ < 1, deseable** | La envolvente nunca cruza el cero; el detector de envolvente recupera m(t) sin distorsión. |
| **μ = 1, crítica** | La envolvente toca exactamente el cero: es el límite antes de sobremodular. |
| **μ > 1, sobremodulación** | La envolvente cruza el cero y la portadora se invierte de fase; la salida del detector se deforma. |
| **μ → ∞, DSB-SC** | A = 0: desaparece la portadora del espectro y el detector de envolvente entrega \|m(t)\|. Se necesita detección coherente. |

## Qué incluye

- **Señal modulada** s(t) con su envolvente ±[A + m(t)], con ejes de tiempo y amplitud.
- **Detector de envolvente:** compara el mensaje original m(t) con la salida de un detector ideal, |A + m(t)| − A. Con μ ≤ 1 coinciden; con μ > 1 aparece la distorsión.
- **Espectro de amplitud:** la portadora en f<sub>c</sub> (amplitud A) y las bandas laterales en f<sub>c</sub> ± f<sub>m</sub> (amplitud A<sub>m</sub>/2).
- **Valores en vivo:** amplitud de la portadora A, amplitud del mensaje A<sub>m</sub> y eficiencia de potencia

$$
\eta = \frac{P_{\text{bandas laterales}}}{P_{\text{total}}} = \frac{\mu^2}{2 + \mu^2}
$$

  que vale 33.3 % en el mejor caso sin distorsión (μ = 1) y 100 % en DSB-SC.
- **Tema claro y oscuro** con un botón. La elección se comparte con los simuladores de Euler.
- **Adaptable:**
  - En computador, todo cabe en la ventana.
  - En celular, la señal queda fija arriba mientras mueves los controles.
- **Sin dependencias:** un único archivo HTML que funciona sin internet.

### Parámetros fijos

- Mensaje: m(t) = A<sub>m</sub> cos(2π f<sub>m</sub> t), con A<sub>m</sub> = 1 y f<sub>m</sub> = 2 Hz.
- Portadora: f<sub>c</sub> = 40 Hz.
- La amplitud de la portadora se calcula como A = A<sub>m</sub>/μ.
- Se muestran 3 ciclos del mensaje (1.5 s).

## Cómo usarlo

### En línea
Abre la [demo en GitHub Pages](https://manueldelahoz.github.io/Indice-de-modulacion/).

### En local
```bash
git clone https://github.com/ManuelDeLaHoz/Indice-de-modulacion.git
cd Indice-de-modulacion
# Abre index.html con doble clic, o sirve la carpeta:
python -m http.server 8000   # y visita http://localhost:8000
```

### Publicar en GitHub Pages
1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Source: Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
3. Tras uno o dos minutos el sitio queda disponible en la URL de la demo.

## Otros simuladores

- [Fórmula de Euler interactiva](https://manueldelahoz.github.io/formula-de-euler-interactiva/): e^{jθ} en el círculo unitario, con sus partes real e imaginaria.
- [Euler: síntesis de sinusoides](https://manueldelahoz.github.io/euler-sintesis-de-sinusoides/): una sinusoide real como suma de dos exponenciales complejas conjugadas, con espectro bilateral.
- [Emisión estimulada interactiva](https://manueldelahoz.github.io/emision-estimulada-interactiva/): sistema láser de tres niveles con absorción, emisión espontánea y estimulada, inversión de población y umbral láser.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).

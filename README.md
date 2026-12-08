# Órbita Cero

Shooter de ciencia ficción en primera persona que se juega en el navegador. Es un solo archivo HTML con [three.js](https://threejs.org/): no hay que instalar ni compilar nada.

**Jugar:** https://andresfelipe077.github.io/orbita-cero/

![Combate en la plaza de Halden](docs/combate.png)

## Historia

Año 2214. La Colmena Sarn rompió el anillo orbital y tomó la Tierra en una sola noche. Desde la estación Lumen te lanzan, con el indicativo **Vanguardia 7**, a las ruinas de Halden: aguanta seis oleadas en la plaza hasta que baje el transbordador.

## Controles

| Tecla | Acción |
|---|---|
| `W A S D` | Moverse |
| Mouse | Apuntar |
| Clic izquierdo | Disparar |
| Clic derecho | Granada (carabina) / sobrecarga (plasma) |
| `1` `2` o rueda | Cambiar arma |
| `R` | Recargar |
| `Espacio` / `Shift` | Saltar / correr |
| `Q` | Domo de escudo: frena los disparos durante 5 s |
| `E` | Pulso cronal: ralentiza a los Sarn durante 5 s |
| `Esc` | Pausa |

Necesita teclado y mouse. En el menú se ajustan la sensibilidad y el volumen.

## Contenido

- **Armas:** carabina K-9 automática con granadas, y lanza de plasma con disparo de sobrecarga explosivo.
- **Enemigos:**
  - Rastreros, que atacan cuerpo a cuerpo.
  - Vigías, drones que disparan desde el aire.
  - Colosos (desde la oleada 3), con ráfagas triples.
- **Recogibles:** cajas verdes de munición (también dan granadas) y cruces naranjas de vida. La integridad se regenera si pasas 4 s sin recibir daño.
- **Puntos:** cada enemigo da puntos, y cada oleada superada da un bono. El récord se guarda en el navegador.

![Menú principal](docs/menu.png)

## Ejecutar en local

Abre `index.html` en el navegador. Si el navegador bloquea la captura del mouse al abrirlo como archivo, sírvelo con un servidor local:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Créditos

Juego original: nombres, personajes, historia y diseño propios. Motor 3D: three.js r128, cargado desde cdnjs. Fuentes: Chakra Petch y Barlow, de Google Fonts.

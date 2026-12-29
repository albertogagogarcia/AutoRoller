# AutoRoller

[English](README.md) · **Español**

Blueprint de Home Assistant para abrir y cerrar las persianas y/o los estores de casa de manera automática, eligiendo, **para cada mes del año**, si se usa un horario fijo, la altura solar o los minutos desde el alba/ocaso.

[![Importar el blueprint en tu Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Falbertogagogarcia%2FAutoRoller%2Fmain%2Fblueprints%2Fautomation%2Fautoroller.yaml)

## Funciones

- **Modo por mes**: horario fijo, altura solar, minutos desde el alba/ocaso o desactivado, configurable mes a mes.
- **Copiar la programación de un mes**: elige «Igual que <mes>» en el modo de cualquier otro mes y usará el mismo modo, porcentajes, horas, elevaciones y minutos. Si cambias el mes de origen, cambian todos los que lo copian.
- **Porcentaje de apertura y de cierre por mes**: hasta dónde se abren las persianas (100 % = abiertas del todo) y hasta dónde se cierran (100 % = cerradas del todo; 70 % = quedan abiertas un 30 %). Los valores inferiores al 100 % requieren persianas que admitan posición.
- **Horario fijo**: hora de apertura y de cierre para cada mes.
- **Altura solar**: abre cuando el sol, subiendo, supera la elevación de apertura y cierra cuando, bajando, cae por debajo de la de cierre (en grados; 0° = horizonte).
- **Minutos desde el alba/ocaso**: abre los minutos indicados después de la salida del sol y cierra los minutos indicados después de la puesta. Con valores negativos actúa antes del evento (p. ej. `-30` = media hora antes). Precisión de uno o dos minutos.
- **Límite por temperatura exterior** (opcional): solo cierra si la temperatura exterior es inferior a un umbral. Admite un sensor o una entidad `weather.*`.
- **Cierre aplazado a las 00:00** (opcional): si el cierre se bloquea por temperatura, la persiana se cierra a medianoche.
- **Interruptor global** (opcional): un ayudante `input_boolean` o `switch` que activa o desactiva la automatización para todas las persianas.
- **Bilingüe**: todos los textos del plano aparecen en español y en inglés.

## Requisitos

- Home Assistant 2024.6 o posterior.
- La integración **Sol** (`sun.sun`), activa por defecto.

## Instalación

**Con el botón**: pulsa «Importar el blueprint» de arriba.

**A mano**: copia [`blueprints/automation/autoroller.yaml`](blueprints/automation/autoroller.yaml) en `config/blueprints/automation/autoroller/autoroller.yaml` y, en Ajustes → Automatizaciones y escenas → Planos, pulsa «Recargar».

Después crea una automatización a partir del plano **AutoRoller**.

## Interruptor global

El plano no puede crear el ayudante; créalo antes:

- **Interfaz:** Ajustes → Dispositivos y servicios → Ayudantes → Crear ayudante → Interruptor.
- **YAML** (en `configuration.yaml` o en un paquete; después recarga los ayudantes o reinicia):

```yaml
input_boolean:
  automatizacion_persianas:
    name: Automatización persianas
    icon: mdi:window-shutter-auto
```

Si solo tienes una automatización de persianas, también puedes dejar el campo vacío y encender o apagar la propia entidad `automation.*`.

## Limitaciones conocidas

- Si Home Assistant se reinicia justo en el momento de abrir o cerrar, esa orden se pierde.
- Un cierre aplazado a las 00:00 se pierde si Home Assistant se reinicia o se recargan las automatizaciones antes de medianoche.
- Al volver a encender el interruptor global no se ejecuta lo que se saltó mientras estaba apagado.

## Licencia

[MIT](LICENSE) © 2026 Alberto Gago

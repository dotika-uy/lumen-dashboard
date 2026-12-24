# LUMEN

Dashboard de Home Assistant por Dotika. Se arma solo con los ambientes y dispositivos de cada casa.

## Instalación

1. En Home Assistant, abrir **Ajustes > Marketplace** y elegir **Agregar desde enlace**.
2. Pegar la dirección de este repositorio e instalar LUMEN.
3. Crear un tablero con esta configuración y recargar el navegador:

```yaml
strategy:
  type: custom:lumen
```

Requiere Home Assistant 2026.12.2 o posterior y una cuenta de GitHub conectada al Marketplace.

## Actualización semanal

El plano `blueprints/automation/lumen/actualizar_lumen.yaml` busca una versión nueva una vez por semana y la instala.

© Dotika. Todos los derechos reservados.

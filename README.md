# Calculadora de Cuota Nivelada

Calculadora PWA para préstamos con cuota nivelada (sistema francés de amortización). Genera tabla de amortización completa.

## Características

- Wizard paso a paso (monto → interés → período → resultado)
- Tabla de amortización completa
- Cuota mensual y quincenal
- Funciona offline (PWA)
- Compatible con móvil y PC
- Sin dependencias externas

## Uso local

Abrir `index.html` directamente en el navegador, o servir con cualquier servidor estático:

```bash
npx serve .
```

## Deploy en GitHub Pages

1. Crear repositorio en GitHub
2. Subir todos los archivos
3. Ir a Settings → Pages → Source: Deploy from branch → main → / (root)
4. El sitio estará disponible en `https://tuusuario.github.io/calculadora-cuota-nivelada`

## Fórmula

```
Cuota = Monto × (i × (1 + i)^n) / ((1 + i)^n - 1)

i = tasa anual / 12
n = número de meses
```

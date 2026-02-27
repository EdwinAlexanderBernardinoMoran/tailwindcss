# tailwindcss

## Que es Tailwindcss?

Tailwind CSS es un framework de CSS `utility-first` (prioridad a la utilidad) que permite diseñar sitios web modernos y personalizados directamente en el HTML mediante clases pequeñas y reutilizables (como `flex, pt-4, text-center, bg-gray-900`). A diferencia de frameworks como Bootstrap, no impone un diseño predefinido, facilitando la creación de interfaces únicas y eficientes

## Utility classes

Brindan muchas ventajas sobre los `inline styles`. por ejemplo:

- **Diseñar con restricciones**: Un sistema de diseño predefinido que elimina valores arbitrarios y mantiene la UI consistente.
- **Hover, focus y otros estados**: Controla estados interactivos con utilities sin escribir CSS adicional.
- **Media queries**: Construye interfaces responsivas directamente en el HTMl con variantes adaptativas.

- Frameworks como `Next.js` utiliza Tailwindcss con una instalacion por defecto en base. `Angular` permite seleccionarlo para ser configurado cuando se crea una aplicacion.

## Razones para trabajar con tailwindcss

- **Velocidad al construir**: No inventas nombres de clases ni saltas entre HTML / CSS.
- **Cambios seguros**: Modificar una `utility class` solo afecta ese elemento; sin miedo a romper otra parte del sitio.
- **Mantenimiento sencillo**: Revisa el HTML, cambia clases y listo; no dependes de CSS viejo imposible de recordar.
- **Código más portable**: Estructura y estilos juntos permiten copiar bloques completos a otros proyectos sin fricción.
- **CSS que deja de crecer**: Las `utility classes` se reutilizan; tu hoja de estilos no explota con cada nueva funcionalidad.

## Por qué no usar inline-styles?

Se parece mucho a tailwindcss y a parte lo es, pero los estilos los asignamos directamente en lugar de crear clases y perder con ellos sus beneficios.

```html
<div
    styles="
        background-color: #fff;
        border-radius: 8px;
        padding: 1.25rem;
        max-width: 28rem;
    "
>
    <h1>Hola mundo</h1>
    <p>Este es un ejemplo de texto</p>
</div>
```
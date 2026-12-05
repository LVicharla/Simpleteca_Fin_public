

# Simpleteca Fin

**Finanzas que se explican.** Aplicación web de análisis financiero para empresas, centrada en la cuenta de resultados (P&L) y en la contabilidad de gestión.

> Proyecto personal de portfolio, en desarrollo. Este repositorio contiene su presentación; el código es privado.
> Todas las cifras de la demo pertenecen a una empresa ficticia.

## Vídeo de la aplicación

[▶ Ver el vídeo de la aplicación](https://github.com/user-attachments/assets/00251168-0d7e-4106-9375-a1a7119c9b76)  

## El problema

Antes de analizar unas cuentas hay que responder a dos preguntas: **¿puedo fiarme de estas cifras?** y **¿qué me dicen?** La aplicación sigue ese orden: primero comprueba que los datos cuadran y después los explica.

## Funcionalidades

### Datos maestros
- Plan de cuentas de P&L y de Balance en árbol, editable.
- Departamentos y centros de coste jerárquicos; clientes y proveedores.
- Importación y exportación en CSV y Excel.

### Controles de carga
Siete comprobaciones con semáforo:
- Cada asiento suma cero (debe = haber).
- El resultado del P&L coincide con el del Balance.
- Activo = pasivo + patrimonio neto + resultado.
- Movimientos sin cuenta, sin departamento, duplicados o con fecha fuera del ejercicio.

Además, una lista de incidencias para localizarlas.

### P&L
- Tabla dinámica por meses, trimestres, años, departamentos o centros de coste.
- Vista por estructura de cuentas y vista en cascada, de ingresos a resultado neto.
- Desde cada cifra se llega a los movimientos que la componen.
- Filtros y exportación a CSV y Excel.

### Cuadro de mando
- **Ejecutivo:** ingresos, márgenes, tesorería, indicadores de salud y presupuesto.
- **Tendencias:** comparación entre años y evolución de márgenes.
- **Control:** desviaciones frente a presupuesto y cobros pendientes.

### Informe financiero
Informe en PDF con gráficos, semáforos, explicaciones redactadas a partir de los datos, puntos de atención y glosario.

📄 [Ver un informe de ejemplo (PDF, 5 páginas)](Reports/Informe_financiero_ejecutivo.pdf): empresa ficticia, enero – octubre de 2026.

### Privacidad
- Sin conexión bancaria.
- Cada usuario solo accede a sus propios datos.
- Los textos libres rechazan IBAN, tarjetas, DNI/NIE, teléfonos y correos.
- Botón para ocultar las cifras en pantalla.

## Tecnologías

| Área | Tecnología |
|---|---|
| Interfaz | JavaScript (sin framework), HTML y CSS con variables, tema claro y oscuro |
| Compilación | Vite |
| Base de datos | Supabase (PostgreSQL), vistas SQL y migraciones numeradas |
| Autenticación | Google, a través de Supabase Auth |
| Seguridad | Row Level Security (permisos por fila) |
| Gráficos | SVG propios, sin librería de gráficos |
| Excel y CSV | SheetJS (xlsx) y lectura de CSV propia |
| Despliegue | Vercel |
| Control de versiones | Git y GitHub |
| Asistencia por IA | Claude y Claude Code |

## Arquitectura

```mermaid
flowchart LR
  A[Navegador<br/>JavaScript + Vite] -->|Supabase Auth| B[Supabase]
  B --> C[(PostgreSQL<br/>seguridad por filas)]
  C --> D[Vistas SQL<br/>P&L y controles]
  D --> A
```

- **Partida doble:** cada movimiento es una línea de debe o haber, lo que permite comprobar que todo cuadra.
- **Cifras calculadas:** los indicadores se obtienen a partir de los movimientos, no se guardan.

## Cómo se ha construido

Desarrollo asistido por IA (Claude y Claude Code), a partir de la definición funcional y financiera del proyecto.

## Estado y próximos pasos

- [x] Datos maestros, controles de carga, P&L, cuadro de mando e informe PDF
- [ ] Pantalla de movimientos (importar y exportar el libro diario)
- [ ] Pantalla de Balance
- [ ] Perfiles para particulares, autónomos y grupos de sociedades

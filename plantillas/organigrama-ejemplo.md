# Organigrama de ejemplo

Persona ficticia: Clara, profesora de secundaria que además lleva una pequeña tienda online de material educativo. Su auditoría mostró tres áreas de peso (clases, tienda y administración del centro), una cuenta delicada (el correo y la plataforma del centro) y trabajo repetido en la preparación de materiales y en los pedidos de la tienda.

Los bots iniciales están en trazo continuo; los que se añadirían más adelante, en discontinuo.

```mermaid
flowchart TD
    C["Marina · Coordinadora<br/>Reparte el trabajo y atiende lo que no tiene dueño"]

    subgraph D1["Docencia"]
        A["Nora · Aula<br/>Guiones, actividades y ejercicios de 3.º ESO"]
        E["Pablo · Evaluación<br/>Corrección con rúbrica y comentarios breves"]
    end

    subgraph D2["Tienda online"]
        T["Sonia · Tienda<br/>Pedidos, clientes y respuestas para aprobar"]
        W["Iván · Contenidos<br/>Blog y redes de la tienda"]
    end

    subgraph D3["Centro educativo"]
        X["Álvaro · Acceso al centro<br/>Único bot con acceso al correo y la plataforma del centro"]
    end

    subgraph D4["Más adelante"]
        F["Bot de Administración<br/>Facturas y gastos de la tienda"]
        H["Bot de Hogar y familia<br/>Logística semanal y trámites"]
    end

    C --> A
    C --> E
    C --> T
    C --> W
    C --> X
    C -.-> F
    C -.-> H

    A -- "pasa lo que hay que publicar" --> X
    E -- "pasa las notas por subir" --> X

    classDef coord fill:#2f3e66,stroke:#1d2640,color:#ffffff;
    classDef doc fill:#d6e8d4,stroke:#6b9a67,color:#1b3a17;
    classDef shop fill:#ffe6cc,stroke:#d79b44,color:#4a2f06;
    classDef acc fill:#f8cecc,stroke:#b85450,color:#4d1210;
    classDef later fill:#eeeeee,stroke:#999999,color:#444444,stroke-dasharray: 5 5;

    class C coord;
    class A,E doc;
    class T,W shop;
    class X acc;
    class F,H later;
```

## Cómo se lee

| Bot | Trabajo único | Apps concedidas | Rutinas iniciales |
| --- | --- | --- | --- |
| Marina · Coordinadora | Repartir y atender lo que no tiene dueño | Calendario, documentos | Resumen semanal de la agenda (aviso, lunes) |
| Nora · Aula | Preparar materiales de clase | Documentos | Ninguna |
| Pablo · Evaluación | Corregir con rúbrica | Documentos | Ninguna |
| Sonia · Tienda | Gestionar pedidos y clientes | Tienda, pagos, correo de la tienda | Aviso diario de pedidos sin atender |
| Iván · Contenidos | Preparar contenidos de blog y redes | Documentos, búsqueda web | Propuesta semanal de temas |
| Álvaro · Acceso al centro | Ser el único con acceso a las cuentas del centro | Correo y plataforma del centro | Ninguna |

## Por qué sale así

- **Coordinadora arriba** y nada más. No corrige ni escribe materiales.
- **Un bot por trabajo.** Aula prepara; Evaluación corrige. No se mezclan porque tienen fuentes, ritmo y riesgos distintos.
- **Un único bot de acceso** a las cuentas del centro. Nora y Pablo no tienen esas apps: le pasan lo que haya que publicar o subir, y él lo prepara y Clara lo aprueba.
- **Dos departamentos para la tienda**, porque atender clientes y producir contenidos tienen ritmos y riesgos distintos (atender toca dinero y datos de clientes).
- **Cinco bots, no diez.** Administración y hogar esperan hasta que la revisión mensual muestre que pesan.
- **Colores por departamento**, para leerlo de un vistazo.

## Cómo adaptarlo

1. Sustituye los departamentos por las áreas de tu auditoría.
2. Deja entre tres y cinco bots en trazo continuo; el resto, discontinuo.
3. Marca con otro color el bot de acceso a sistemas delicados.
4. Dibuja la flecha de "pasa lo que hay que publicar" solo donde haya un bot de acceso.
5. Renderiza el diagrama en cualquier visor de Mermaid. GitHub lo dibuja directamente en la vista del archivo.

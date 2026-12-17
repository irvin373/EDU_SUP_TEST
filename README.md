# Módulo de gestión de socios con MVC en NestJS
 
Actividad de la clase de **Modelo-Vista-Controlador (MVC)**, Unidad 6 de Programación Avanzada (PAV-511), Ingeniería de Sistemas, Unifranz.
 
Duración: 180 minutos. Modalidad: equipos de 3 personas.
 
## El caso
 
La Asociación de Productores de Cochabamba, registra a sus socios y sus entregas en cuadernos y hojas de cálculo. Los datos se duplican y encontrar información toma mucho tiempo. Un primer prototipo web tiene todo el código mezclado en un solo archivo y ya no se puede ampliar sin romperlo.
 
**Reto:** ¿cómo estructurar un módulo web de gestión de socios para que sea ordenado, mantenible y fácil de ampliar por otras personas?
 
## Qué lograrás
 
Al terminar la clase, tu equipo habrá:
 
- Separado el prototipo en **modelo**, **vista** y **controlador**.
- Construido un módulo que **lista** y **registra** socios, con datos guardados en PostgreSQL.
- Explicado qué responsabilidad cumple cada capa y justificado al menos una decisión de diseño.
 
## Requisitos
 
- Node.js 20 o superior
- PostgreSQL 14 o superior, funcionando en tu equipo
- Git y una cuenta de GitHub
- Un editor (VS Code o Antigravity)
 
## Puesta en marcha
1. Crea un nuevo proyecto en Nest.js
2. Instala las dependencias:
 
   ```bash
   npm install
   ```
 
3. Crea tu archivo de variables de entorno a partir del ejemplo y completa los datos de tu base de datos:
 
   ```bash
   cp .env.example .env
   ```
 
4. Crea la base de datos en PostgreSQL con el nombre que indica `.env`.
5. Inicia el servidor en modo desarrollo:
 
   ```bash
   npm run start:dev
   ```
 
6. Abre `http://localhost:3000` y comprueba que el prototipo responde.
 
Si algo falla en este punto, avisa al docente antes de continuar.
 
## Estructura objetivo
 
Al final, el código de socios debe quedar organizado así:
 
```
src/
  socios/
    socio.entity.ts        # Modelo: qué es un socio y cómo se guarda
    socios.service.ts      # Lógica de negocio y acceso a datos
    socios.controller.ts   # Controlador: recibe la petición y decide qué hacer
    dto/
      crear-socio.dto.ts   # Datos y validaciones del formulario
    socios.module.ts
views/
  socios/
    listado.hbs            # Vista: lo que ve el usuario
    formulario.hbs
```
 
Regla de oro: **la vista no contiene lógica y el controlador es delgado.**
 
| Capa | Responsabilidad | Pregunta que responde |
| --- | --- | --- |
| Modelo | Datos y reglas del negocio | ¿Qué es un socio y cómo se guarda? |
| Vista | Presentación | ¿Qué ve la persona usuaria? |
| Controlador | Coordinación | ¿Qué hago con esta petición? |
 
## Cómo se desarrolla la clase
 
### 1. Experiencia (25 min)
 
En el prototipo mezclado, intenta agregar el campo **comunidad** al registro de socios. Anota en tu equipo qué líneas tocaste y qué se rompió. Todavía no arregles el código.
 
### 2. Reflexión (20 min)
 
Respondan en el documento colaborativo de equipo (carpeta Drive: `[agregar enlace]`):
 
- ¿Qué fue lo más difícil de cambiar y por qué?
- Si otra persona debe continuar este proyecto mañana, ¿qué le costaría más entender?
- ¿Qué tipos de tareas distintas hace el código?
- ¿Qué pasaría si cada tarea viviera en un lugar propio?
 
### 3. Generalización (35 min)
 
Con la demostración del docente, dibujen el **mapa MVC** de su proyecto: qué archivo es modelo, cuál es vista, cuál es controlador y por dónde viaja una petición (ruta, controlador, servicio, modelo, vista). Súbanlo a la carpeta del equipo.
 
### 4. Aplicación (70 min)
 
Trabajen en parejas dentro del equipo y roten los roles cada 10 minutos: **conductor** (escribe el código) y **navegante** (revisa y consulta la documentación).
 
**Parte A (30 min): separar en capas y listar**
 
1. Crea la entidad `Socio` y conéctala a PostgreSQL.
2. Crea el controlador con la ruta `GET /socios`.
3. Crea la vista del listado.
4. Comprueba que el listado se ve en el navegador.
 
**Parte B (30 min): registrar**
 
1. Agrega el formulario en la vista.
2. Crea la ruta `POST /socios` en el controlador.
3. Valida los datos con un DTO.
4. Guarda el socio en PostgreSQL y redirige al listado con un mensaje de confirmación.
 
**Repaso (10 min):** cuestionario en Kahoot: `[agregar enlace]`
 
Haz **un commit por paso**, con un mensaje que explique qué cambió. Por ejemplo: `Agrega entidad Socio y conexión a PostgreSQL`.
 
### 5. Cierre (15 min)
 
- Prueba el módulo de otro equipo y comparte **dos fortalezas y una mejora**, usando la rúbrica.
- Sube el enlace de tu repositorio a Moodle.
- Escribe tu compromiso individual: «En mi próximo proyecto separaré…».
 
## Uso de IA
 
Puedes usar un agente de código (Claude Code, Codex o Antigravity), pero eres responsable de lo que entregas.
 
Lleva una **bitácora** con una línea por cada uso:
 
| Prompt que usé | Qué generó la IA | Qué acepté | Qué modifiqué y por qué |
| --- | --- | --- | --- |
| | | | |
 
- Revisa y prueba todo el código generado antes de hacer commit.
- Contrasta lo que dice la IA con la documentación oficial: https://docs.nestjs.com
- Cita las fuentes que consultes.
- Si no puedes explicar una línea de tu código, vuelve a escribirla o pide ayuda.
 
## Qué se evalúa
 
| Criterio | Qué debe mostrar tu trabajo |
| --- | --- |
| Funcionamiento | El módulo lista y registra socios en vivo |
| Arquitectura | Respeta MVC: la vista sin lógica y el controlador delgado |
| Validación | Rechaza datos incompletos o inválidos |
| Calidad del código | Es legible y está organizado en archivos con un propósito claro |
| Proceso | Historial de commits descriptivos y bitácora de IA honesta y completa |
| Defensa | Cada integrante explica una decisión de diseño |
| Colaboración | Se rotan los roles y se respetan las ideas del equipo |
 
Se evalúa con rúbrica analítica, coevaluación entre equipos y autoevaluación.
 
## Entrega
 
En Moodle, el enlace a tu repositorio de GitHub, con:
 
- El código del módulo de socios
- El mapa MVC (en la carpeta `docs/`)
- La bitácora de IA (`docs/bitacora-ia.md`)
 
## Tarea autónoma
 
Completa el CRUD: agrega **editar** y **eliminar** socios, manteniendo la separación en capas. Es parte del Hito 4.
 
## Problemas frecuentes
 
| Problema | Qué revisar |
| --- | --- |
| No conecta a PostgreSQL | Que el servicio esté iniciado y que los datos de `.env` sean correctos |
| La vista no se encuentra | Que la carpeta `views` esté configurada en `main.ts` |
| El formulario no envía datos | Que el DTO y la validación estén activados |
| Conflictos al hacer `git push` | Hagan `git pull` antes y coordinen quién edita cada archivo |
 
## Recursos
 
- Documentación de NestJS: https://docs.nestjs.com
- Documentación de TypeORM: https://typeorm.io
- Tablero de lluvia de ideas (Miro): https://miro.com/app/board/uXjVEBguLDs=/
 

# EQUILIBRIO 8

**Smart Teacher Companion — Eight Academy**

EQUILIBRIO 8 es un prototipo web orientado al bienestar docente. Integra check-in emocional, planificación diaria, microexperiencias de bienestar, reflexión pedagógica, seguimiento personal, agenda de apoyo y un módulo institucional de indicadores agregados.

## Demo

https://8equilibrio.netlify.app/

## Objetivo

Ofrecer a docentes y personal educativo una herramienta digital breve y práctica para:

- Registrar una percepción diaria de bienestar.
- Identificar factores que influyen en el estado actual.
- Acceder a microintervenciones y ejercicios breves.
- Organizar las tres prioridades del día.
- Reflexionar sobre la experiencia de clase.
- Visualizar tendencias personales sin convertirlas en diagnóstico clínico.
- Facilitar la solicitud y gestión de apoyo profesional.
- Presentar a la institución tendencias grupales agregadas, sin exponer estados emocionales individuales.

## Funcionalidades principales

### Para docentes
- Check-in diario de bienestar.
- Registro de factores y necesidades actuales.
- Planificación **Top 3**.
- Laboratorio **E8 LAB** de microexperiencias.
- Diario de emociones y registro de síntomas.
- Recursos de psicoeducación.
- Reflexión pedagógica de tres minutos.
- Historial de reflexiones.
- Evolución personal y calendario de check-ins.
- Perfil personalizable y avatar Pixel Art.
- Preferencias de apariencia, idioma y notificaciones.
- Agenda de citas de apoyo.

### Para gestión institucional
- **E8 INSIGHTS** con datos agregados.
- Visualización por semana, mes, trimestre, quimestre y año.
- Indicadores de usuarios activos, citas, bienestar general y niveles de carga.
- Tendencias de bienestar y factores de carga.
- Insights organizacionales.
- Exportación de informes en Word y Excel.

## Privacidad

El prototipo declara que los registros se almacenan localmente en el navegador mediante **LocalStorage** y no se envían a un servidor externo.

La vista institucional está diseñada para trabajar con tendencias agregadas y no mostrar estados emocionales individuales.

> **Importante:** EQUILIBRIO 8 es una herramienta de apoyo y prevención. Sus registros no constituyen un diagnóstico clínico.

## Stack tecnológico

El prototipo utiliza una arquitectura web **frontend-first**, con almacenamiento local y capacidades nativas del navegador:

- **HTML5** — estructura de la aplicación.
- **CSS3** — estilos, diseño responsive y tematización visual.
- **JavaScript** — lógica de interacción y gestión de estados.
- **LocalStorage API** — persistencia local de datos del prototipo.
- **Web Speech API** — reproducción de las guías de meditación mediante la voz del navegador.
- **Wikipedia en español** — pasarela integrada para consultas informativas.
- **Netlify** — despliegue y hosting de la demo web.

## Arquitectura funcional

```text
EQUILIBRIO 8
│
├── Autenticación / perfiles
├── Check-in de bienestar
├── Mi Día — Top 3
├── E8 LAB
│   ├── Reset y respiración
│   ├── Diario de emociones
│   ├── Registro de síntomas
│   └── Psicoeducación
├── Reflexión de clase
├── Evolución personal
├── Ruta institucional de apoyo
├── Agenda de citas
├── Perfil y preferencias
├── E8 INSIGHTS
│   ├── Indicadores agregados
│   ├── Tendencias
│   └── Informes
└── Asistente E8
    └── Meditación guiada
```

## Público objetivo

- Docentes.
- Personal educativo.
- Equipos de bienestar institucional.
- Instituciones educativas interesadas en prevención y promoción del bienestar docente.

## Alcance del prototipo

EQUILIBRIO 8 se presenta como un **MVP/prototipo funcional para hackathon**. La versión actual prioriza la demostración de la experiencia de usuario, los flujos de bienestar y el modelo de indicadores.

Para una versión productiva sería necesario incorporar, entre otros elementos:

- Backend seguro y base de datos.
- Autenticación robusta.
- Gestión de roles y permisos.
- Cifrado y políticas de protección de datos.
- Auditoría y trazabilidad.
- Integración con servicios institucionales.
- Validación clínica y UX con usuarios reales.
- Infraestructura de analítica y reportes escalable.

## Demo de administrador

El prototipo publicado muestra un acceso de demostración para administrador institucional. Las credenciales visibles en la demo son únicamente de prueba y **no deben utilizarse como credenciales reales en producción**.

## Estado

**Prototipo funcional — Hackathon Equilibrio 8**

## Enlace del proyecto

**Demo:** https://8equilibrio.netlify.app/

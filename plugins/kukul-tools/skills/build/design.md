# <Nombre del cambio>

**Fuentes:** <historia y casos de uso, con enlace> · **Tamaño:** <chico, mediano o grande> · **Rama:** `<rama>`

## Estado

- [ ] Preguntas respondidas
- [ ] Diseño revisado
- [ ] Paso 1: <nombre> (`<commit>`)
- [ ] Revisión del código
- [ ] Diseño y código coinciden
- [ ] Pendientes en cero

| Pendiente | Cómo se cierra (esta rama, MR aparte, pregunta, automatizar o tercero) | Cerrado en |
| --------- | ---------------------------------------------------------------------- | ---------- |
|           |                                                                        |            |

Siguiente acción: <una línea>

## Qué cambia

<De 3 a 6 líneas: quién, qué puede hacer ahora y para qué.>

## Escenarios

Cada uno se vuelve al menos una prueba con su ID en el nombre. Cubre lo que aplique: camino feliz, error, límite, permisos, dos usuarios a la vez y datos que ya existen.

| ID  | Dado | Cuando | Entonces | Fuente |
| --- | ---- | ------ | -------- | ------ |
| E1  |      |        |          |        |

## Cobertura del caso de uso

Solo lo que no cubre un escenario: lo demás ya está en su columna «Fuente».

| Punto del caso de uso | Ya existe (`archivo:línea`) o fuera de alcance, y por qué |
| --------------------- | --------------------------------------------------------- |
|                       |                                                           |

## Pantallas

Solo si se usó Figma como referencia. Mandan la historia y el caso de uso.

| Marco (enlace) | Elemento | Campo u operación | Difiere de la fuente de verdad en |
| -------------- | -------- | ----------------- | --------------------------------- |
|                |          |                   |                                   |

## Decisiones

| ID  | Decisión | Por qué, y qué se descartó | Origen                                      |
| --- | -------- | -------------------------- | ------------------------------------------- |
| D-1 |          |                            | fuente citada, usuario, técnica o supuesto  |

## Contrato y datos

<Solo lo que cambia: endpoints, eventos, errores, tablas, índices, permisos.>

## Plan

Cada paso compila, pasa sus pruebas y es un commit.

1. **<Paso>**: archivos que se crean (C), modifican (M) o borran (B), otros llamadores afectados y escenarios que cubre.

## Riesgos y despliegue

| Riesgo | Qué se hace |
| ------ | ----------- |
|        |             |

<Orden de despliegue y vuelta atrás, si hay migración o cambio de contrato.>

## Fuera de alcance

<Qué, por qué y qué historia o iteración ya escrita lo toma. Sin destino no puede estar aquí.>

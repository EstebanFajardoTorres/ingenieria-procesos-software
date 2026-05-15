# 📋 Plataforma Inteligente de Productividad

**Autor:** Juan Esteban Fajardo Torres — Ingeniería de Procesos de Software  
**Docente:** Brayan Stiven Torres — Ingeniería de Sistemas y Computación  
**Institución:** Universitaria Agustiniana, Bogotá D.C. · 2026  
**Repositorio:** [EstebanFajardoTorres/ingenieria-procesos-software](https://github.com/EstebanFajardoTorres/ingenieria-procesos-software)

---

## 1. Introducción

Actualmente las personas utilizan múltiples aplicaciones para organizar tareas, notas y recordatorios, lo que genera:

- Desorganización
- Pérdida de tiempo
- Dependencia de escritura manual
- Falta de automatización inteligente
- Baja productividad

Además, muchas aplicaciones no permiten interacción natural mediante voz ni ofrecen asistencia inteligente personalizada.

---

## 2. Solución Propuesta

La propuesta consiste en desarrollar una **plataforma inteligente de productividad** que combine:

- Gestión de tareas
- Agenda personalizada
- Notas inteligentes
- Inteligencia Artificial
- Conversión de voz ↔ texto
- Lectura automática de notas mediante IA

La plataforma permitirá crear tareas mediante comandos de voz, escuchar pendientes, organizar actividades automáticamente y administrar recordatorios desde una interfaz moderna y simple.

---

## 3. Descripción General del Sistema

El sistema funcionará como una **agenda inteligente impulsada por IA**. El usuario podrá:

- Crear tareas manualmente o mediante voz
- Organizar notas y actividades
- Escuchar tareas pendientes mediante voz IA
- Recibir recomendaciones inteligentes
- Gestionar horarios y prioridades
- Visualizar productividad y actividades diarias

---

## 4. Requisitos Funcionales (RF)

| ID | Descripción |
|----|-------------|
| RF01 | El sistema deberá permitir registro e inicio de sesión de usuarios. |
| RF02 | El usuario podrá crear, editar y eliminar tareas. |
| RF03 | El sistema deberá permitir crear tareas mediante comandos de voz. |
| RF04 | La plataforma deberá convertir voz a texto en tiempo real. |
| RF05 | El sistema deberá convertir texto a voz para lectura de notas y tareas. |
| RF06 | El usuario podrá asignar prioridades y fechas límite. |
| RF07 | El sistema deberá enviar recordatorios automáticos en notificaciones. |
| RF08 | La IA deberá sugerir la organización automática de tareas. |
| RF09 | El sistema deberá permitir clasificación mediante etiquetas y categorías. |
| RF10 | El usuario podrá visualizar tareas en calendario y listas. |
| RF11 | El usuario podrá marcar tareas como completadas. |
| RF12 | La IA deberá reconocer fechas y horarios desde voz o texto. |

> **Ejemplo RF12:** *"Recuérdame mañana a las 4 PM llamar al cliente."*

---

## 5. Requisitos No Funcionales (RNF)

| ID | Categoría | Descripción |
|----|-----------|-------------|
| RNF01 | Rendimiento | La aplicación deberá responder en menos de 2 segundos. |
| RNF02 | Seguridad | Toda la información deberá almacenarse mediante conexión segura y cifrada. |
| RNF03 | Disponibilidad | La plataforma deberá tener una disponibilidad mínima del 99.9%. |
| RNF04 | Compatibilidad | El sistema deberá funcionar en Web, Android e iOS. |
| RNF05 | Escalabilidad | La plataforma deberá soportar crecimiento de usuarios sin afectar el rendimiento. |
| RNF06 | Usabilidad | La interfaz deberá ser intuitiva, moderna y fácil de usar. |
| RNF07 | Accesibilidad | El sistema deberá incluir funciones de accesibilidad mediante voz y lectura automática. |
| RNF08 | Mantenibilidad | La aplicación deberá desarrollarse bajo arquitectura modular. |
| RNF09 | Privacidad | Los datos del usuario no podrán compartirse sin autorización. |
| RNF10 | Integración | La plataforma deberá permitir integración futura con calendarios y asistentes virtuales. |

---

## 6. Reglas de Negocio

| ID | Regla |
|----|-------|
| RN01 | Una tarea no podrá tener una fecha final menor a la fecha inicial. |
| RN02 | Las tareas vencidas pasarán automáticamente a estado **"Pendiente"**. |
| RN03 | La IA no podrá reorganizar tareas sin autorización del usuario. |
| RN04 | Las tareas prioritarias deberán generar recordatorios más frecuentes. |
| RN05 | Los usuarios gratuitos tendrán almacenamiento limitado. |

---

## 7. Tecnologías Propuestas

| Capa | Tecnología |
|------|------------|
| **Frontend** | React, Flutter |
| **Backend** | Node.js |
| **Base de Datos** | PostgreSQL, Supabase |
| **Inteligencia Artificial** | API Key, Speech-to-Text, Text-to-Speech |

---

## 8. Conclusión

La propuesta consiste en una plataforma enfocada en mejorar la **organización y productividad personal** mediante Inteligencia Artificial e interacción por voz, ofreciendo una experiencia moderna, automatizada y accesible para la gestión diaria de tareas y notas.

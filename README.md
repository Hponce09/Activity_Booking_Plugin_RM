# Activity_Booking_Plugin_RM

# 🛒 Proyecto de Prácticas — Plataforma de Venta de Entradas (WordPress)

> Desarrollo de nuevas funcionalidades sobre una plataforma de gestión y venta de entradas basada en WordPress, realizado durante las prácticas de DAW.

---

## 📌 Contexto

Proyecto desarrollado en equipo durante las prácticas de empresa. El tutor de la empresa proporcionó la base de código (WordPress), y cada colaborador fue asignado a funcionalidades específicas. Mi rol fue implementar dos módulos independientes sobre el sistema existente.

---

## 🧩 Funcionalidades implementadas

### 📄 Módulo de Facturación en PDF

Desarrollo de un módulo que genera automáticamente una factura en PDF cuando se completa una compra:

- Generación del PDF con los datos del pedido y del colaborador
- Botón de descarga visible **únicamente para administradores** desde el tablero de pedidos
- Integración con el flujo de compra existente sin romper la lógica previa

**Tecnologías usadas:** PHP, WordPress (WooCommerce), generación de PDF

---

### 🎟️ Mejoras en el Módulo de Gestión de Entradas

Adaptación y mejora del sistema de entradas en dos frentes:

**1. Campo de entradas personalizable**
- Sustitución del campo original por un campo de texto editable con mayor flexibilidad
- Mantenimiento de compatibilidad con la validación y el flujo de compra existente

**2. Reglas dinámicas de precios por cantidad**
- Investigación e implementación de un sistema de precios dinámicos según cantidad o tipo de entrada
- Ejemplo: a partir de la 4ª entrada individual, el precio total se ajusta automáticamente (ej. de 65€ a 60€)
- Sistema extensible para añadir nuevas reglas sin intervención técnica

**Tecnologías usadas:** PHP, WordPress, WooCommerce

---

## 🛠️ Stack del proyecto

| Capa | Tecnología |
|---|---|
| CMS | WordPress |
| Backend | PHP |
| E-commerce | WooCommerce |
| Generación PDF | Librería PHP (FPDF / TCPDF / Dompdf) |

---

## 👥 Equipo

Proyecto desarrollado en colaboración con un compañero de prácticas bajo la supervisión del tutor de empresa. Repositorio compartido con control de versiones mediante Git y revisión de código.

---

## 👤 Mi perfil

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [linkedin.com/in/tu-perfil](https://linkedin.com/in/tu-perfil)

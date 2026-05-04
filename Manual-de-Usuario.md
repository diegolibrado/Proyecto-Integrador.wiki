# 📖 Manual de Usuario - Sistema de Sastrería

Bienvenido al manual de uso de la aplicación. Aquí encontrarás los pasos necesarios para operar el sistema según tu nivel de acceso.

---

## 1. Primeros Pasos

### Inicio de Sesión
Para acceder al sistema, debes identificarte con tus credenciales asignadas.

1. Introduce tu **ID de Usuario**.
2. Escribe tu **Contraseña**.
3. Pulsa el botón **Acceder** o presiona la tecla `Enter`.

> [!TIP]
> 💡 **Consejo:** El sistema detecta automáticamente tu rango (Maestro, Oficial o Aprendiz) para mostrarte solo las opciones que te corresponden.

*(INSERTA AQUÍ CAPTURA DE PANTALLA: VentanaLogin)*

---

## 2. Funcionalidades Principales

Dependiendo de tu rol, tendrás acceso a diferentes módulos de gestión.

### 👔 Gestión de Citas (Vista General)
Es el panel central donde se visualizan los trabajos programados.

*   **Visualización:** Lista de citas con fecha, hora, cliente, taller y responsable.
*   **Creación:** Formulario para dar de alta nuevos encargos de trajes.
*   **Modificación:** Permite editar los detalles de una cita existente.
*   **Eliminación:** Borrado de registros del sistema.

*(INSERTA AQUÍ CAPTURA DE PANTALLA: VentanaGestionCita)*

---

### ➕ Crear y Editar Citas
Al pulsar en "Crear" o "Modificar", accederás al formulario de detalles.

*   **Selección de Cliente y Traje:** Menús desplegables para vincular la cita al trabajo correcto.
*   **Asignación de Taller:** Selección del lugar de confección.
*   **Fecha y Hora:** Calendario y horario para evitar solapamientos.

> [!WARNING]
> ⚠️ **Restricción:** El sistema validará que los campos no estén vacíos y que no existan conflictos de horario en el mismo taller.

*(INSERTA AQUÍ CAPTURA DE PANTALLA: VentanaCrearCita)*

---

## 3. Guía según tu Rango (Roles)

| Rol | Capacidades Principales |
| :--- | :--- |
| **Maestro** | Control total. Puede ver, crear, editar y borrar cualquier cita de la sastrería. |
| **Oficial** | Puede ver todas las citas, pero **solo puede editar o eliminar las que tiene asignadas** como responsable. |
| **Aprendiz** | Solo puede consultar su propia agenda de trabajo. |

---

## 💡 Consejos y Restricciones adicionales

*   💡 **Consejo:** Utiliza el botón de "Cerrar Sesión" al finalizar tu jornada para proteger la privacidad de los datos de los clientes.
*   ⚠️ **Restricción:** Si eres **Oficial**, al intentar borrar una cita ajena, el sistema mostrará un mensaje de aviso impidiendo la acción.
*   💡 **Consejo:** Puedes usar la tecla `Enter` en el login para un acceso mucho más rápido.

---
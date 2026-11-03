De acuerdo con los requerimientos institucionales de las Evidencias de Aprendizaje, se detalla a continuación el uso de herramientas de asistencia durante el desarrollo del proyecto:

### 🛠️ Herramientas Utilizadas
*   **GitHub Copilot (Suscripción GitHub Student):** Utilizado bajo supervisión estricta como un codificador de alta velocidad (*Fast-Coder*) para agilizar la escritura de estructuras repetitivas, decoradores y boilerplate, manteniendo el control lógico y arquitectónico en manos del equipo.

### 📈 Etapas de Aplicación y Soporte en el Proyecto

1.  **Validación de Consistencia en el Modelo de Datos (Evidencia 4 y 6):**  
    Una vez diseñado el Modelo Relacional por el equipo, se utilizó el asistente para codificar de forma ágil la sintaxis de las restricciones de clave foránea (`ForeignKey`) en el ORM de Django, asegurando la correcta implementación de las reglas de integridad referencial planteadas (`CASCADE` y `SET_NULL`).

2.  **Optimización de Ciclos de Vida en el Frontend (Evidencia 5 y 6):**  
    Identificado por el equipo un comportamiento ineficiente de peticiones duplicadas en Angular, la herramienta se empleó para implementar rápidamente la lógica de desuscripción asíncrona mediante operadores de RxJS en los servicios del Dashboard.

3.  **Codificación Ágil en la Refactorización a `APIView` (Evidencia 6):**  
    Para cumplir con el requerimiento de control total de la lógica HTTP, se reescribió la capa de controladores desde cero. El asistente actuó como un acelerador de escritura para estructurar de manera rápida los bloques manuales de validación, manejo de excepciones (`DoesNotExist`) y respuestas de `Response` explícitas (`200`, `201`, `400`, `404`) cuyo flujo lógico ya estaba definido previamente por el equipo.

4.  **Agilización de Esquemas en Swagger (Evidencia 6):**  
    Dado que el desarrollo manual con `APIView` requiere documentar cada endpoint de forma explícita, se utilizó el asistente para automatizar el tipeado repetitivo de los metadatos y decoradores de esquema (`@extend_schema`), agilizando el mapeo de los formatos de entrada y salida requeridos.

# Security-by-design-IAC-ansible
Formulario SbD – Clasificación de criticidad Ansible
1. Confidencialidad
Objetivo: identificar qué información puede consultar, gestionar, almacenar o exponer la automatización.

C1. ¿Qué tipo de información accederán, consultarán o gestionarán los Playbooks de Ansible en los servidores o sistemas destino?
- A. Únicamente configuraciones técnicas sin información sensible.
- B. Información interna u operativa de la organización.
- C. Información confidencial, comercial, datos personales o financieros.
- D. Información sensible, regulada, credenciales, secretos o claves criptográficas.
C2. ¿Qué tipo de credenciales o secretos utilizará Ansible para conectarse y ejecutar las automatizaciones?
- A. No utiliza credenciales ni secretos.
- B. Credenciales técnicas de bajo privilegio y alcance limitado.
- C. Credenciales de servicio con permisos sobre servidores o recursos internos.
- D. Credenciales privilegiadas (root, Administrator, sudo), claves SSH, tokens, claves API o secretos con acceso a información crítica.
C3. ¿Sobre qué tipo de entornos y recursos tendrá capacidad de acceso la automatización?
- A. Entornos aislados de desarrollo o pruebas, sin acceso a información real.
- B. Servidores internos no críticos.
- C. Servidores productivos o sistemas que procesan información confidencial.
- D. Múltiples servidores, infraestructura compartida o sistemas que contienen información sensible o regulada.
C4. ¿Los Playbooks podrán extraer, copiar, transmitir o registrar información de los servidores destino?
- A. No, solamente realizan configuraciones técnicas.
- B. Sí, consultan información técnica no sensible (estado de servicios, versiones, configuraciones).
- C. Sí, recopilan archivos, logs o información operativa que puede contener datos confidenciales.
- D. Sí, pueden extraer o transmitir credenciales, secretos, datos personales o información sensible.
2. Integridad
Objetivo: identificar qué capacidad tiene la automatización para modificar, alterar o eliminar información, configuraciones y controles de los sistemas destino.

I1. ¿Qué tipo de recursos o componentes podrá modificar la automatización de Ansible?
- A. Configuraciones técnicas menores, sin impacto sobre servicios o información.
- B. Configuraciones de aplicaciones, parámetros operativos o archivos de configuración.
- C. Configuraciones de sistemas operativos, bases de datos, aplicaciones productivas o servicios de negocio.
- D. Controles de seguridad, políticas IAM, permisos privilegiados, reglas de red, configuraciones críticas o mecanismos de protección.
I2. ¿Qué impacto podría generar una modificación incorrecta o no autorizada realizada por el Playbook?
- A. Errores menores, fácilmente reversibles y sin impacto operativo.
- B. Alteraciones que afectan funcionalidades secundarias o procesos internos.
- C. Alteraciones que afectan aplicaciones, bases de datos o procesos productivos.
- D. Alteraciones que comprometen controles de seguridad, transacciones, información crítica o procesos esenciales del negocio.
I3. ¿Sobre cuántos sistemas o entornos podrá ejecutar modificaciones la automatización?
- A. Un entorno aislado de desarrollo o pruebas.
- B. Un conjunto limitado de servidores no críticos.
- C. Servidores productivos o múltiples sistemas de un mismo servicio.
- D. Infraestructura compartida, múltiples ambientes o sistemas críticos de la organización.
I4. ¿La automatización podrá modificar, deshabilitar o alterar mecanismos de seguridad de los sistemas destino?
- A. No, no modifica controles de seguridad.
- B. Modifica configuraciones de seguridad no críticas, bajo parámetros previamente definidos.
- C. Modifica permisos, usuarios, políticas de acceso, firewall o configuraciones de seguridad.
- D. Puede deshabilitar controles de seguridad, modificar privilegios administrativos, alterar auditoría o cambiar mecanismos de protección críticos.
3. Disponibilidad
Objetivo: identificar qué capacidad tiene la automatización para interrumpir, degradar o dejar fuera de servicio sistemas y procesos de negocio.

D1. ¿Qué tipo de servicios o sistemas podrían verse afectados si la automatización de Ansible falla o se ejecuta incorrectamente?
- A. Servicios auxiliares o entornos de desarrollo sin impacto operativo.
- B. Aplicaciones o servicios internos no críticos.
- C. Aplicaciones productivas o servicios que soportan procesos importantes del negocio.
- D. Servicios críticos para la operación, atención a clientes, procesos financieros o servicios esenciales.
D2. ¿Qué consecuencias tendría que los sistemas afectados por la automatización queden temporalmente fuera de servicio?
- A. Sin impacto significativo; la interrupción puede tolerarse.
- B. Demoras o inconvenientes operativos menores.
- C. Interrupción de procesos relevantes, afectación de usuarios o pérdidas económicas.
- D. Paralización de operaciones críticas, afectación significativa a clientes o incumplimientos regulatorios.
D3. ¿Sobre cuántos sistemas o servicios podrá actuar simultáneamente la automatización?
- A. Un único servidor o entorno aislado.
- B. Un grupo reducido de servidores no críticos.
- C. Múltiples servidores productivos o componentes de un mismo servicio.
- D. Infraestructura compartida, múltiples servicios o plataformas críticas de la organización.
D4. Si la automatización provoca una interrupción, ¿qué capacidad existe para recuperar los servicios afectados?
- A. Recuperación inmediata y sencilla, sin dependencias relevantes.
- B. Recuperación mediante procedimientos conocidos, con impacto limitado.
- C. Requiere intervención técnica especializada y puede generar tiempos de indisponibilidad relevantes.
- D. No existe un mecanismo de recuperación probado o la recuperación requiere procedimientos complejos, dependencias externas o intervención de múltiples equipos.

4. Preguntas complementarias de control
Estas preguntas no deberían intervenir directamente en el cálculo de criticidad inherente. Las utilizaría para evaluar la madurez de los controles y determinar exigencias adicionales.
Código	Pregunta
CT1	¿Cómo se controlan y validan los cambios antes de ejecutarlos sobre los sistemas destino?
CT2	¿La automatización ejecutará acciones que puedan detener, reiniciar, eliminar o modificar servicios y recursos productivos?

CT1 – Opciones:
- A. No existen validaciones previas.
- B. Se realizan pruebas en desarrollo.
- C. Se revisan los cambios y se ejecutan pruebas antes de producción.
- D. Existe revisión independiente, aprobación formal, trazabilidad y mecanismo de reversión.
CT2 – Opciones:
- A. No, solamente realiza consultas o verificaciones.
- B. Sí, realiza modificaciones sin interrumpir servicios.
- C. Sí, puede reiniciar servicios o componentes individuales.
- D. Sí, puede detener servicios, reiniciar múltiples servidores o eliminar recursos productivos.



5. Matriz de cálculo propuesta para Power Automate
Para los tres ejes utilizaría la siguiente escala interna:
Respuesta	Valor
A	1
B	2
C	3
D	4

No sumaría ni promediaría los resultados.
Dimensión	Regla de clasificación
Confidencialidad	Mayor impacto identificado en C1-C4.
Integridad	Mayor impacto identificado en I1-I4.
Disponibilidad	Mayor impacto identificado en D1-D3, considerando el impacto del servicio. D4 alimenta la evaluación de recuperación.

Resultado final:
\[
Criticidad = MAX(C,I,D)
\]

- 1 = Baja.
- 2 = Media.
- 3 o 4 = Alta.
Los casos que requieran interpretación (por ejemplo, credenciales privilegiadas sin acceso a información sensible) deben tener reglas específicas de revisión, en lugar de elevarse automáticamente sin contexto.
6. Resultado que debería quedar registrado en el inventario
Campo	Ejemplo
Nombre del activo	Automatización Ansible - Gestión de servidores
Tipo	Playbooks / Roles
Confidencialidad	Alta
Integridad	Alta
Disponibilidad	Media
Criticidad general	Alta
Controles requeridos	Según clasificación
Responsable	Líder técnico
Validación	Seguridad / DevSecOps


La fórmula conceptual sería:
\[
C = MAX(C1,C2,C3,C4)
\]

\[
I = MAX(I1,I2,I3,I4)
\]

\[
D = MAX(D1,D2,D3)
\]

Y finalmente:
\[
Criticidad = MAX(C,I,D)
\]

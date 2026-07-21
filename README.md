# Diario del Gestor de Incidentes
**Curso:** Fundamentos de Ciberseguridad — Detección y Respuesta ante Incidentes  
**Analista:** Brandon  
**Nivel:** Analista de Ciberseguridad

---

## Instrucciones de uso

Este diario registra hallazgos de actividades prácticas, herramientas utilizadas y reflexiones técnicas a lo largo del curso. Cada entrada sigue el estándar de documentación forense **5 W's** (*Who, What, When, Where, Why*), alineado con el Marco de Respuesta ante Incidentes del **NIST SP 800-61 Rev. 2**.

---

## Entrada 1

| Campo | Detalle |
|---|---|
| **Fecha** | 2025-01-10 |
| **Entrada #** | 001 |

### Descripción
Investigación de un ataque de **ransomware** dirigido a una pequeña empresa de atención médica. Un empleado abrió un adjunto malicioso en un correo de phishing, lo que resultó en el cifrado de archivos críticos en servidores compartidos y la exfiltración de datos de pacientes. Se activó el plan de respuesta ante incidentes según la fase de **Detección y Análisis** del ciclo NIST.

### Herramienta(s) utilizada(s)
- **Ninguna herramienta específica en esta entrada** — fase de triage inicial y recopilación de evidencia verbal/documental.

### Las 5 W's

| W | Respuesta |
|---|---|
| **Who (Quién)** | Un actor de amenaza externo no identificado, posiblemente un grupo de ransomware-as-a-service (RaaS). El vector inicial fue un empleado del departamento de facturación que ejecutó el adjunto. |
| **What (Qué)** | Infección por ransomware que cifró 200+ GB de archivos en tres servidores de red compartidos. Se detectó comunicación C2 (Command & Control) saliente hacia una IP en rangos TOR. |
| **When (Cuándo)** | El incidente comenzó el 2025-01-09 a las 02:17 AM (hora local), fuera del horario laboral habitual. Las alertas se dispararon a las 02:31 AM por el sistema de monitoreo de endpoints. |
| **Where (Dónde)** | Infraestructura on-premises de la empresa: tres servidores Windows Server 2019 en el segmento de red interno `192.168.10.0/24`. El correo de phishing fue recibido en la cuenta corporativa del empleado. |
| **Why (Por qué)** | La empresa carecía de filtrado de correo con análisis de adjuntos (sandbox). El empleado no había recibido capacitación reciente en concienciación sobre phishing. No existía segmentación de red entre workstations y servidores de archivos. |

### Notas adicionales
- Se activó inmediatamente el aislamiento de red de los sistemas afectados mediante la deshabilitación de puertos en el switch administrado.
- Se notificó al equipo legal dado el potencial impacto regulatorio (HIPAA) por datos de pacientes.
- **Fase NIST:** Detección y Análisis → inicio de Contención.
- Lección clave: la ausencia de MFA en las cuentas de servicio facilitó el movimiento lateral del ransomware antes de ser detectado.

---

## Entrada 2

| Campo | Detalle |
|---|---|
| **Fecha** | 2025-01-18 |
| **Entrada #** | 002 |

### Descripción
Análisis de tráfico de red capturado durante un ejercicio de **detección de intrusiones** usando **Wireshark** y **tcpdump**. Se identificó tráfico anómalo de reconocimiento interno (*internal network scanning*) originado desde un host comprometido. Esta actividad corresponde a la fase de **Detección y Análisis** del ciclo NIST.

### Herramienta(s) utilizada(s)

**Wireshark (v4.x)**
- Herramienta de análisis de protocolos de red de código abierto con interfaz gráfica.
- Se utilizaron filtros de visualización (`tcp.flags.syn == 1 && tcp.flags.ack == 0`) para identificar barridos de puertos SYN.
- Se aplicó la función *Follow TCP Stream* para reconstruir sesiones sospechosas y visualizar payloads en texto plano.

**tcpdump**
- Analizador de paquetes de línea de comandos para captura en tiempo real.
- Comando utilizado: `tcpdump -i eth0 -nn -w captura.pcap 'src 192.168.10.45'` para aislar tráfico del host sospechoso.
- Las capturas `.pcap` se exportaron a Wireshark para análisis forense posterior.

### Las 5 W's

| W | Respuesta |
|---|---|
| **Who (Quién)** | Host interno `192.168.10.45` (workstation del departamento de RRHH) actuando como origen del escaneo. Evidencia sugiere que el host fue comprometido previamente. |
| **What (Qué)** | Escaneo SYN activo (*half-open scan*) hacia 254 hosts en el rango `192.168.10.0/24`, con intentos de conexión en puertos 22, 23, 80, 443, 445, 3389. Patrón consistente con herramientas como nmap o masscan. |
| **When (Cuándo)** | Actividad detectada el 2025-01-17 entre 23:45 PM y 00:10 AM. Volumen de paquetes: ~4,200 paquetes SYN en 25 minutos. |
| **Where (Dónde)** | Red interna corporativa. El tráfico fue capturado en el segmento `192.168.10.0/24` mediante un tap de red conectado al switch de core. |
| **Why (Por qué)** | El host de RRHH fue utilizado como pivote post-compromiso para realizar reconocimiento interno. El atacante buscaba identificar servicios accesibles para escalada de privilegios o movimiento lateral. |

### Notas adicionales
- Se encontraron 3 intentos exitosos de conexión SSH al servidor `192.168.10.100` desde el host comprometido.
- Los filtros de Wireshark más útiles en esta investigación:
  - `ip.src == 192.168.10.45` — todo el tráfico del host sospechoso
  - `tcp.flags == 0x002` — solo paquetes SYN (inicio de conexiones)
  - `dns` — consultas DNS para identificar resolución de nombres internos
- **Fase NIST:** Detección y Análisis.
- Recomendación: implementar Network Behavior Analysis (NBA) para detectar barridos de puertos automáticamente en tiempo real.

---

## Entrada 3

| Campo | Detalle |
|---|---|
| **Fecha** | 2025-02-03 |
| **Entrada #** | 003 |

### Descripción
Investigación de un **ataque de fuerza bruta** contra el portal de administración web de un servidor expuesto a internet. Se utilizó **Splunk** para correlacionar eventos de autenticación fallida en los logs de acceso del servidor web y del SIEM, identificando el patrón del ataque y la IP atacante. Fase NIST involucrada: **Detección y Análisis** y **Contención, Erradicación y Recuperación**.

### Herramienta(s) utilizada(s)

**Splunk Enterprise Security**
- Plataforma SIEM (Security Information and Event Management) utilizada para ingestión, correlación y búsqueda de logs en tiempo real.
- Se ejecutó la siguiente consulta SPL (*Splunk Processing Language*) para identificar el ataque:

```spl
index=web_logs sourcetype=access_combined
| stats count by src_ip, uri_path, status
| where count > 100 AND status=401
| sort -count
| table src_ip, uri_path, count
```

- El resultado mostró que la IP `185.220.101.47` realizó **1,247 intentos** contra `/wp-admin/` en un período de 8 minutos.
- Se crearon alertas correlacionadas con umbrales de autenticación fallida (>50 intentos / 5 minutos / IP única).

### Las 5 W's

| W | Respuesta |
|---|---|
| **Who (Quién)** | IP de origen `185.220.101.47`, identificada como nodo de salida TOR mediante consulta a Threat Intelligence feeds (AbuseIPDB, VirusTotal). Atacante externo anónimo. |
| **What (Qué)** | Ataque de fuerza bruta por diccionario (*credential stuffing*) contra el panel administrativo WordPress (`/wp-admin/`). Se probaron credenciales de listas filtradas de brechas anteriores (combo lists). |
| **When (Cuándo)** | 2025-02-02, entre las 03:22 AM y 03:30 AM UTC. Duración: 8 minutos. Tasa de ataque: ~156 intentos/minuto. |
| **Where (Dónde)** | Servidor web público con IP `203.0.113.25` (DMZ), corriendo WordPress 6.3 sobre Apache 2.4 / Ubuntu 22.04. Puerto 443 (HTTPS) expuesto a internet. |
| **Why (Por qué)** | El portal no tenía implementado rate limiting ni CAPTCHA en la página de login. Tampoco existía bloqueo por IP tras múltiples intentos fallidos. La cuenta de administrador usaba un nombre de usuario predecible (`admin`). |

### Notas adicionales
- El ataque NO tuvo éxito — ninguna credencial válida fue encontrada durante el período analizado.
- Acciones de contención tomadas:
  1. Bloqueo inmediato de la IP atacante en el WAF (Web Application Firewall).
  2. Implementación de regla de rate limiting: máximo 5 intentos de login por IP cada 5 minutos.
  3. Habilitación de MFA para todas las cuentas administrativas.
  4. Cambio del nombre de usuario administrador a un valor no predecible.
- **Fase NIST:** Detección y Análisis → Contención, Erradicación y Recuperación.
- Splunk demostró ser fundamental para correlacionar 50,000+ eventos de log en menos de 3 segundos.

---

## Entrada 4

| Campo | Detalle |
|---|---|
| **Fecha** | 2025-02-14 |
| **Entrada #** | 004 |

### Descripción
Análisis de un archivo sospechoso reportado por un usuario que recibió un ejecutable disfrazado de factura en PDF (`factura_febrero_2025.pdf.exe`). Se utilizó **VirusTotal** y análisis de hash SHA-256 para verificar si el archivo era malware conocido. Esta actividad forma parte de la fase de **Detección y Análisis** del ciclo de vida NIST, específicamente en la subfase de identificación y clasificación de amenazas.

### Herramienta(s) utilizada(s)

**VirusTotal (plataforma web y API v3)**
- Servicio de análisis de archivos y URLs que agrega resultados de más de 70 motores antivirus.
- Procedimiento:
  1. Se generó el hash SHA-256 del archivo: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` *(valor de ejemplo representativo)*.
  2. Se buscó el hash en VirusTotal antes de subir el archivo (para evitar contaminar la muestra).
  3. El archivo fue detectado por **61/72 motores** como `Trojan.GenericKD.47231456` (variante de AgentTesla RAT).

**sha256sum / PowerShell Get-FileHash**
- Herramientas de línea de comandos para calcular hashes criptográficos sin necesidad de ejecutar el archivo.
- Comando Linux: `sha256sum factura_febrero_2025.pdf.exe`
- Comando PowerShell: `Get-FileHash .\factura_febrero_2025.pdf.exe -Algorithm SHA256`
- El hash es la huella digital inmutable del archivo, permitiendo identificar malware sin ejecutarlo.

### Las 5 W's

| W | Respuesta |
|---|---|
| **Who (Quién)** | El archivo fue enviado por un remitente externo falsificando la identidad de un proveedor legítimo (email spoofing). El destinatario fue un empleado del departamento de contabilidad. |
| **What (Qué)** | Archivo ejecutable `.exe` con doble extensión para aparentar ser un PDF. Identificado como **AgentTesla RAT** (Remote Access Trojan), capaz de capturar keystrokes, screenshots y credenciales almacenadas en navegadores. |
| **When (Cuándo)** | El archivo fue recibido el 2025-02-13 a las 09:45 AM. El empleado lo reportó al SOC 20 minutos después sin haberlo ejecutado. |
| **Where (Dónde)** | Correo electrónico corporativo del empleado. El archivo adjunto fue bloqueado por el gateway de email antes de llegar a la bandeja de entrada, pero el empleado lo descargó desde un enlace en el cuerpo del correo. |
| **Why (Por qué)** | El atacante aprovechó la urgencia fabricada del correo ("Factura vencida — pago inmediato requerido") para presionar al empleado a abrir el archivo. La ausencia de extensiones de archivo visibles en Windows facilitó el engaño de la doble extensión. |

### Notas adicionales
- **Indicadores de Compromiso (IOCs) identificados:**
  - Hash SHA-256 del archivo: reportado a plataformas de TI (Threat Intelligence) internas.
  - Dominio de C2 identificado en el análisis dinámico de VirusTotal: `update-service[.]ru` — bloqueado en el proxy corporativo y DNS sinkhole.
  - IP de C2: `91.243.44.12` — bloqueada en el firewall perimetral.
- El archivo **NO fue ejecutado** — incidente contenido exitosamente en la fase de detección.
- Acción de mejora: habilitar la visualización de extensiones de archivo en todos los equipos Windows de la organización mediante GPO.
- **Fase NIST:** Detección y Análisis → el incidente no requirió activación de fases posteriores.

---

## Reflexiones y Notas del Analista

### Pregunta 1: ¿Hubo alguna actividad específica que supusiera un reto para ti? ¿Por qué?

La actividad más desafiante fue el análisis de tráfico de red con Wireshark (Entrada 2). La dificultad radicó en la cantidad masiva de paquetes capturados y en la necesidad de construir filtros precisos para aislar el tráfico malicioso del legítimo sin descartar evidencia relevante. Dominar la sintaxis de los filtros de visualización y la reconstrucción de streams TCP requirió práctica iterativa, pero resultó ser la habilidad más valiosa desarrollada en el curso.

### Pregunta 2: ¿Ha cambiado tu comprensión de la detección y respuesta ante incidentes desde que realizaste este curso?

Sí, significativamente. Antes del curso, entendía la respuesta ante incidentes como un proceso reactivo y lineal. Ahora comprendo que es un ciclo continuo y estructurado donde la fase de Preparación es igual de crítica que la Detección, ya que sin playbooks actualizados, herramientas correctamente configuradas y personal capacitado, las fases reactivas pierden efectividad. El marco NIST SP 800-61 proporcionó un lenguaje técnico común que facilita la coordinación entre equipos durante una crisis real.

### Pregunta 3: ¿Ha habido alguna herramienta o concepto específico que te haya gustado más? ¿Por qué?

Splunk fue la herramienta que más impacto tuvo en mi perspectiva profesional. La capacidad de correlacionar millones de eventos en segundos mediante consultas SPL y transformar datos no estructurados en inteligencia accionable demuestra por qué los SIEMs son el núcleo operativo de cualquier SOC moderno. Adicionalmente, el concepto de las **5 W's** como marco de documentación me resultó elegante en su simplicidad: obliga al analista a estructurar el pensamiento forense de forma completa y reproducible, garantizando que cualquier colega pueda retomar la investigación con contexto completo.

---

## Resumen Ejecutivo de Incidentes

| # Entrada | Fecha | Tipo de Incidente | Fase NIST | Herramienta(s) | Resultado |
|---|---|---|---|---|---|
| 001 | 2025-01-10 | Ransomware + Phishing | Detección/Análisis → Contención | — | Contenido. Sistemas aislados. |
| 002 | 2025-01-18 | Reconocimiento interno (post-compromise) | Detección/Análisis | Wireshark, tcpdump | Identificado. Host aislado. |
| 003 | 2025-02-03 | Fuerza bruta / Credential Stuffing | Detección/Análisis → Contención/Erradicación | Splunk | Bloqueado. Sin éxito del atacante. |
| 004 | 2025-02-14 | Malware (AgentTesla RAT) vía Email | Detección/Análisis | VirusTotal, sha256sum | Contenido. No ejecutado. |

---

*Documento generado conforme a los estándares de documentación forense del NIST SP 800-61 Rev. 2 y las mejores prácticas de la industria para portafolios de ciberseguridad.*  
*Última actualización: 2025-02-14*

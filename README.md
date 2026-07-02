
# 🌐 Laboratorio Avanzado GNS3: DMVPN Fase 3 con IKEv2 y EIGRP

Este repositorio contiene la arquitectura de red y el código de configuración explícito para implementar una solución corporativa de **DMVPN (Dynamic Multipoint VPN) Fase 3** protegida mediante el protocolo de seguridad de última generación **IKEv2** y enrutada dinámicamente con **EIGRP**.

---

## 🎯 Objetivos del Proyecto

1. **Optimización del Plano de Datos (Fase 3):** Superar las limitaciones de la Fase 1 permitiendo la comunicación directa de *Spoke a Spoke* mediante mecanismos dinámicos de redirección, reduciendo la latencia y el cuello de botella en el Hub.
2. **Modernización Criptográfica (IKEv2):** Reemplazar el protocolo heredado IKEv1 (ISAKMP) por IKEv2, utilizando cifrado simétrico avanzado **AES-GCM-256** y **Curvas Elípticas (Grupo DH 19)** para garantizar máxima confidencialidad e integridad con baja sobrecarga de CPU.
3. **Convergencia Dinámica:** Utilizar **EIGRP** para la propagación automática de prefijos LAN internos sin necesidad de mantenimiento de rutas estáticas complejas.

---

## 🗺️ Topología de Red y Direccionamiento

La topología emula un entorno empresarial con una sede central (Hub) y dos sucursales remotas (Spokes). Cada sucursal cuenta con un segmento LAN interno para usuarios finales (VPCS).

### Cuadro de Direccionamiento Lógico

| Dispositivo | Interfaz | IP WAN (Underlay) | IP Túnel DMVPN (Overlay) | Segmento LAN Interno |
| :--- | :--- | :--- | :--- | :--- |
| **R1 (Hub)** | Gi1/0 <br> Tunnel0 | 192.8.39.1 /30 <br> — | — <br> 172.16.0.1 /24 | No aplica (Nodo Central) |
| **R2 (Spoke 1)** | Gi1/0 <br> Gi2/0 <br> Tunnel0 | 192.8.39.2 /30 <br> — <br> — | — <br> — <br> 172.16.0.2 /24 | 192.8.39.16 /28 <br> *(Gateway: 192.8.39.17)* |
| **R3 (Spoke 2)** | Gi1/0 <br> Gi2/0 <br> Tunnel0 | 192.8.39.6 /30 <br> — <br> — | — <br> — <br> 172.16.0.3 /24 | 192.8.39.32 /28 <br> *(Gateway: 192.8.39.33)* |
| **PC1 (LAN 1)** | veth | — | — | 192.8.39.18 /28 |
| **PC2 (LAN 2)** | veth | — | — | 192.8.39.34 /28 |

---

## 🛠️ Explicación Tecnológica de la Configuración

### 1. El Núcleo de la Fase 3: Redirección y Atajos
A diferencia de configuraciones previas, la magia de la Fase 3 radica en dos comandos críticos ejecutados a nivel de la interfaz `Tunnel0`:

* **En el HUB (`ip nhrp redirect`):** Le indica al Hub que cuando reciba un paquete proveniente de un Spoke cuyo destino sea otro Spoke, procese el paquete pero envíe inmediatamente un mensaje de redirección (*NHRP Redirect*) al Spoke de origen, avisándole que existe un camino más corto.
* **En los Spokes (`ip nhrp shortcut`):** Le permite a los enrutadores de las sucursales modificar dinámicamente su tabla de enrutamiento CEF (*Cisco Express Forwarding*) al recibir la redirección del Hub, aprendiendo e instalando la IP del Spoke vecino como el siguiente salto directo.

### 2. Seguridad Avanzada con IKEv2 y AES-GCM
La suite criptográfica utiliza **AES-GCM (Galois/Counter Mode)**, el cual combina el cifrado simétrico y la autenticación del paquete en un solo paso matemático. Esto reduce drásticamente el uso de memoria comparado con las combinaciones tradicionales de `esp-aes` + `esp-sha-hmac`. Adicionalmente, el **Grupo Diffie-Hellman 19** provee seguridad basada en curvas elípticas de 256 bits, superando la resistencia de los grupos tradicionales basados en RSA de 2048 bits.

---

## 🚀 Instrucciones de Despliegue en GNS3

1. **Construir la Topología:** Conecte los routers utilizando las interfaces indicadas en el cuadro de direccionamiento.
2. **Configurar Endpoints (VPCS):**
   En la consola de las PCs asignadas en GNS3, ejecute:
   ```bash
   PC1> ip 192.8.39.18 255.255.255.240 192.8.39.17
   PC2> ip 192.8.39.34 255.255.255.240 192.8.39.33

```

3. **Cargar Configuraciones:** Copie de manera explícita los scripts de configuración provistos en los archivos del repositorio (`R1.txt`, `R2.txt`, `R3.txt`) dentro de la CLI de configuración global (`configure terminal`) de cada enrutador Cisco.

---

## 🔍 Protocolo de Verificación (¿Cómo saber si es Fase 3?)

Para comprobar que el laboratorio se ha desplegado con éxito y que opera en **Fase 3 real**, siga estos pasos:

### Paso 1: Verificar el Canal Seguro (IKEv2)

En el Hub o en cualquier Spoke, ejecute el comando para comprobar que la Fase 1 criptográfica está establecida bajo el nuevo estándar:

```scr
R1# show crypto ikev2 sa

```

*Deberá observar las sesiones en estado `READY` utilizando la propuesta `PROP-DMVPN-V2`.*

### Paso 2: Ejecutar la Prueba de Tráfico e Inyección de Atajos

1. Vaya a la consola de la **PC1** y genere tráfico hacia la **PC2**:
```bash
PC1> ping 192.8.39.34

```


2. Mientras el ping se ejecuta, abra la CLI del **Router 2 (Spoke 1)** y ejecute:
```scr
R2# show ip nhrp

```



### Paso 3: Analizar los Flags de Éxito

En la salida del comando `show ip nhrp` en los Spokes, busque la presencia de la letra **`S`** (que significa **Shortcut**) junto a la letra **`D`** (Dynamic).

Si observa una entrada apuntando a la IP de túnel de **R3** (`172.16.0.3`) con el flag `routerrib` o `NBMA` apuntando directamente a la IP pública de R3 (`192.8.39.6`), la **Fase 3 está funcionando perfectamente**. El tráfico subsecuente viajará directamente entre sucursales sin tocar la CPU del Hub.

---

## 📝 Licencia y Uso

Este repositorio tiene fines estrictamente académicos y de entrenamiento para certificaciones de nivel profesional en redes y ciberseguridad. Siéntete libre de clonarlo y adaptarlo para tus laboratorios de Packet Tracer, GNS3 o PNETLab.

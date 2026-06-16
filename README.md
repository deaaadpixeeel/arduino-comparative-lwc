# Proyecto final de Criptografía: Réplica parcial UEMCON 2023

## 1. Nombre del proyecto

**Réplica parcial del artículo “Performance and Energy Evaluation of Lightweight Cryptography for Small IoT Devices”.**

El proyecto evalúa el rendimiento de algoritmos criptográficos tradicionales y ligeros en plataformas con diferentes capacidades de cómputo: una laptop con Windows 11 / WSL Debian y un Arduino Uno R3 con sensor DHT11.

---

## 2. Artículo replicado

**Artículo principal:**

David Weng, *Performance and Energy Evaluation of Lightweight Cryptography for Small IoT Devices*, IEEE UEMCON 2023.

**Objetivo del artículo:** evaluar la latencia, el consumo energético y el comportamiento de algoritmos criptográficos tradicionales y ligeros en dispositivos IoT pequeños.

**Tipo de réplica realizada:** réplica parcial de implementación y comparación. Se reconstruyó una parte verificable del experimento usando recursos disponibles del equipo.

---

## 3. Integrantes del equipo


> Ajustar nombres completos si el docente lo solicita.

---

## 4. Lenguajes, herramientas y bibliotecas utilizadas

### 4.1 Laptop / PC

- Sistema operativo: Windows 11 con WSL Debian.
- Lenguaje: C++.
- Compilador: `g++`.
- Biblioteca criptográfica: OpenSSL.
- Bibliotecas usadas en el código:
  - `<openssl/evp.h>`
  - `<openssl/rsa.h>`
  - `<openssl/pem.h>`
  - `<openssl/rand.h>`
  - `<x86intrin.h>`
  - `<sys/resource.h>`
  - `<unistd.h>`
- Algoritmos evaluados en el código PC entregado:
  - AES-128-CBC.
  - RSA-512.
  - RSA-1024.
  - RSA-2048.
- Métricas registradas:
  - latencia de cifrado y descifrado,
  - ciclos de CPU con `__rdtsc()`,
  - energía estimada en Joules,
  - memoria RAM máxima con `getrusage()`.

### 4.2 Arduino

- Plataforma: Arduino Uno R3.
- Microcontrolador: ATmega328P, 16 MHz.
- Sensor: DHT11.
- Lenguaje: Arduino C/C++.
- Puerto del sensor: A1.
- Monitor Serial: 115200 baudios.
- Bibliotecas usadas:
  - `DHT.h`
  - `Crypto.h`
  - `AES.h`
  - `CBC.h`
  - `GCM.h`
  - `Ascon128.h`
  - `Acorn128.h`
  - `Speck.h`
- Algoritmos evaluados:
  - AES-128-CBC.
  - AES-128-GCM.
  - ASCON-128.
  - ACORN-128.
  - SPECK-128-ECB.
- Métricas registradas:
  - key setup,
  - tiempo de cifrado,
  - tiempo de descifrado,
  - tiempo de autenticación,
  - energía estimada,
  - memoria SRAM libre aproximada.

---

## 5. Versiones relevantes

Antes de revisar o ejecutar la réplica, registrar las versiones del entorno.

### 5.1 Laptop / WSL Debian

Ejecutar:

```bash
openssl version
g++ --version
lsb_release -a
uname -a
```

Opcionalmente, registrar información del procesador:

```bash
lscpu
```

### 5.2 Arduino

Registrar manualmente:

```text
Arduino IDE: colocar versión utilizada
Placa: Arduino Uno R3
Microcontrolador: ATmega328P
Frecuencia: 16 MHz
Biblioteca DHT: colocar versión instalada
Biblioteca Crypto: colocar versión instalada
```

Si se usa Arduino CLI:

```bash
arduino-cli version
arduino-cli core list
arduino-cli lib list
```

---

## 6. Instrucciones de instalación

### 6.1 Instalación en laptop / WSL Debian

Actualizar paquetes e instalar compilador y OpenSSL de desarrollo:

```bash
sudo apt update
sudo apt install -y g++ libssl-dev
```

Verificar instalación:

```bash
openssl version
g++ --version
```

### 6.2 Instalación para Arduino

1. Instalar Arduino IDE.
2. Seleccionar la placa:

```text
Tools > Board > Arduino AVR Boards > Arduino Uno
```

3. Instalar las bibliotecas requeridas desde el Library Manager:

```text
DHT sensor library
Crypto
AES
CBC
GCM
Ascon128
Acorn128
Speck
```

4. Conectar el sensor DHT11 de acuerdo con el código:

```text
DHT11 DATA -> A1
DHT11 VCC  -> A0 configurado en HIGH por el código
DHT11 GND  -> A3 configurado en LOW por el código
```

---

## 7. Comandos de ejecución

### 7.1 Ejecución en laptop / WSL Debian

Entrar a la carpeta donde está el código:

```bash
cd proyecto-criptografia-uemcon/codigo
```

Compilar:

```bash
g++ replica_pc.cpp -O2 -o replica_pc -lcrypto
```

Ejecutar:

```bash
./replica_pc
```

Guardar la salida de ejecución:

```bash
./replica_pc | tee ../resultados/salida_pc_wsl.txt
```

### 7.2 Ejecución en Arduino

1. Abrir el archivo:

```text
codigo/replica_arduino.ino
```

2. Conectar Arduino por USB.
3. Seleccionar placa y puerto en Arduino IDE.
4. Compilar y subir el programa.
5. Abrir el Monitor Serial a:

```text
115200 baudios
```

6. Guardar la salida del Monitor Serial en:

```text
resultados/salida_arduino_serial_monitor.txt
```

---

## 8. Descripción de archivos incluidos

```text
proyecto-criptografia-uemcon/
│
├── README.md
├── articulo/
│   └── articulo_principal.pdf
│
├── reporte/
│   ├── Reporte_Criptografia_UEMCON_Replica.pdf
│   └── Reporte_Criptografia_UEMCON_Replica.docx
│
├── presentacion/
│   ├── Presentacion_Criptografia_UEMCON_Replica.pdf
│   └── Presentacion_Criptografia_UEMCON_Replica.tex
│
├── codigo/
│   ├── replica_pc.cpp
│   └── replica_arduino.ino
│
├── datos_sinteticos/
│   ├── payload_pc_1MB.txt
│   ├── lecturas_dht11_sinteticas.csv
│   └── parametros_criptograficos_prueba.txt
│
├── resultados/
│   ├── salida_pc_wsl.txt
│   ├── salida_arduino_serial_monitor.txt
│   ├── pc_resultados.csv
│   ├── arduino_resultados_iteraciones.csv
│   └── arduino_promedios.csv
│
├── graficas/
│   ├── pc_latencia_cifrado.png
│   ├── arduino_latencia_cifrado_promedio.png
│   └── comparacion_articulo_vs_replica_latencia.png
│
└── capturas/
    ├── captura_terminal_pc_wsl.png
    └── captura_monitor_serial_arduino.png
```

---

## 9. Explicación breve del código PC

El código `replica_pc.cpp` genera un payload sintético de 1 MB en memoria:

```cpp
vector<unsigned char> payload(MEGABYTE, 'A');
```

Después ejecuta AES-128-CBC y RSA con llaves de 512, 1024 y 2048 bits:

```cpp
test_aes_128_cbc(payload);
test_rsa(512, payload);
test_rsa(1024, payload);
test_rsa(2048, payload);
```

Para AES se usa OpenSSL EVP:

```cpp
EVP_EncryptInit_ex(ctx, EVP_aes_128_cbc(), NULL, key, iv);
EVP_EncryptUpdate(ctx, ciphertext.data(), &len, plaintext.data(), plaintext.size());
EVP_EncryptFinal_ex(ctx, ciphertext.data() + len, &len);
```

Para RSA se genera una llave del tamaño indicado y se cifra por bloques, porque RSA no puede cifrar 1 MB en una sola operación:

```cpp
int max_encrypt_size = (key_bits / 8) - 11;
```

Las mediciones se realizan con:

```cpp
high_resolution_clock::now();
__rdtsc();
getrusage();
```

La energía en PC se estima con:

```text
Energía = 45 W × tiempo en segundos
```

---

## 10. Explicación breve del código Arduino

El código `replica_arduino.ino` lee temperatura y humedad con un sensor DHT11:

```cpp
float h = dht.readHumidity();
float t = dht.readTemperature();
```

Después forma un payload de 16 bytes:

```cpp
snprintf(payload, sizeof(payload), "T:%02dC H:%02d%%    ", (int)t, (int)h);
```

Ejemplo de payload:

```text
T:28C H:74%    
```

Luego cifra y descifra ese bloque con:

```text
AES-128-CBC
AES-128-GCM
ASCON-128
ACORN-128
SPECK-128-ECB
```

El tiempo se mide con:

```cpp
t_start = micros();
operacion_criptografica();
t_end = micros();
resultado = t_end - t_start;
```

La latencia a 1 MB se estima usando:

```cpp
const unsigned long BLOQUES_POR_MB = 62500;
```

Esto se debe a que:

```text
1,000,000 bytes / 16 bytes = 62,500 bloques
```

La energía en Arduino se estima con:

```text
45,000 pJ por microsegundo
```

---

## 11. Resultados esperados

### 11.1 Resultados esperados en laptop / PC

La salida debe mostrar bloques similares a este:

```text
--- AES-128-CBC ---
Latencia a 1MB (Segundos) -> Enc: 0.00053 s | Dec: 0.00008 s
Ciclos de CPU (Coste)     -> Enc: 1330560 ciclos | Dec: 209746 ciclos
Energia Consumida (J)     -> Enc: 0.02370 Joules | Dec: 0.00375 Joules
```

Tendencias esperadas:

- AES-128-CBC debe ser el algoritmo más rápido.
- RSA debe aumentar su costo conforme crece la llave.
- RSA-2048 debe ser más costoso que RSA-512 y RSA-1024.
- El programa debe imprimir la memoria RAM máxima usada.

> Nota: el código PC corregido que se incluye aquí ejecuta RSA hasta 2048 bits. Si se desea evaluar RSA-4096, debe agregarse `test_rsa(4096, payload);` en `main()`.

### 11.2 Resultados esperados en Arduino

La salida debe mostrar el payload leído del DHT11 y resultados por algoritmo:

```text
[+] Payload DHT11 (16 bytes): 'T:28C H:74%    '

--- AES-128-CBC (Heavyweight) ---
Memoria SRAM Libre (Coste Computacional): 24901 bytes
Latencia a 1MB (Segundos) -> Enc: 49.0000 | Dec: 84.0000
Tiempos (uS) -> Kset: 156 | Enc: 784 | Dec: 1344 | Auth: 0
Energia (pJ) -> Kset: 7020000 | Enc: 35280000
```

Tendencias esperadas:

- SPECK-128-ECB debe ser de los más rápidos, pero no autentica.
- AES-128-GCM debe ser de los más costosos en Arduino.
- ASCON-128 debe mostrar comportamiento equilibrado porque cifra y autentica.
- AES-128-CBC cifra, pero no autentica.
- ACORN-128 cifra y autentica, pero puede presentar mayor costo de autenticación.

---

## 12. Datos sintéticos utilizados

### 12.1 Laptop / PC

Se usa un payload sintético de 1 MB:

```text
1,000,000 bytes con el carácter A
```

Este dato no contiene información real ni sensible. Solo sirve para medir rendimiento.

### 12.2 Arduino

Se usa un payload de 16 bytes generado a partir de temperatura y humedad:

```text
T:28C H:74%    
```

El tamaño de 16 bytes permite probar cifrado por bloques y después estimar el tiempo equivalente para 1 MB.

### 12.3 Llave e IV de prueba

Llave de 128 bits:

```text
01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10
```

IV de 128 bits:

```text
11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F 20
```

Estas llaves son solo de laboratorio. No deben usarse en un sistema real.

---

## 13. Notas sobre limitaciones y errores conocidos

1. La réplica es parcial. No se reprodujo todo el artículo original.
2. No se ejecutaron pruebas en Raspberry Pi.
3. El código PC corregido ejecuta RSA-512, RSA-1024 y RSA-2048. No ejecuta RSA-4096 salvo que se agregue manualmente.
4. RSA no se ejecutó en Arduino por limitaciones de biblioteca, memoria y costo computacional.
5. La energía no fue medida con un instrumento físico; fue estimada a partir del tiempo.
6. En laptop, la medición puede verse afectada por Windows, WSL, procesos en segundo plano y frecuencia dinámica del CPU.
7. En Arduino, la medición es más directa, pero puede verse afectada por interrupciones internas y precisión de `micros()`.
8. La función `getFreeMemory()` puede arrojar valores inestables o negativos; por eso la memoria SRAM se considera evidencia secundaria.
9. SPECK-128-ECB fue usado solo para comparación de rendimiento. ECB no se recomienda para proteger datos reales porque puede revelar patrones.
10. AES-CBC cifra, pero no autentica. Para integridad se requiere un mecanismo adicional.
11. Las llaves e IV usados son fijos y de laboratorio. En producción deben generarse de forma segura.
12. La latencia de Arduino para 1 MB es una estimación basada en bloques de 16 bytes, no una carga real completa de 1 MB en memoria.
13. Los resultados pueden cambiar según versión de bibliotecas, compilador, placa, sensor, sistema operativo y condiciones de ejecución.

---

## 14. Interpretación general de la réplica

La réplica permite comprobar la tendencia principal del artículo: los algoritmos criptográficos tradicionales no siempre son adecuados para dispositivos IoT pequeños. En laptop, AES y RSA pueden ejecutarse con mejor rendimiento gracias a mayor capacidad de cómputo y bibliotecas optimizadas. En Arduino, los costos de tiempo y energía se vuelven más relevantes.

La comparación entre AES-GCM, ASCON, ACORN y SPECK muestra que en IoT no basta con medir velocidad. También deben considerarse autenticación, energía, memoria, tamaño de datos y contexto de uso.

---

## 15. Comandos rápidos de revisión

Verificar OpenSSL:

```bash
openssl version
```

Compilar PC:

```bash
g++ codigo/replica_pc.cpp -O2 -o replica_pc -lcrypto
```

Ejecutar PC:

```bash
./replica_pc
```

Guardar salida PC:

```bash
./replica_pc | tee resultados/salida_pc_wsl.txt
```

Revisar Arduino:

```text
1. Abrir codigo/replica_arduino.ino
2. Seleccionar Arduino Uno
3. Subir código
4. Abrir Monitor Serial a 115200 baudios
5. Guardar resultados
```

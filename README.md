# Proyecto: Protección de la Capa de Aplicación en Linux  

## 🎯 Objetivo  
Implementar un entorno aislado (*chroot jail*) para reforzar la seguridad en la capa de aplicación, limitando el acceso de procesos y usuarios a recursos críticos del sistema.

---

## 1. Creación del entorno aislado  
Se define el directorio que funcionará como raíz del entorno seguro:  
```bash
sudo mkdir -p /home/chroot_jail/bin
```  
**Explicación:** Este directorio contendrá los binarios y librerías necesarias para ejecutar comandos dentro de la jaula.

---

## 2. Inclusión del intérprete de comandos  
Se copia el binario de `bash` al entorno:  
```bash
sudo cp /bin/bash /home/chroot_jail/bin/
```  
**Explicación:** Permite ejecutar comandos básicos dentro del entorno aislado.

---

## 3. Identificación de dependencias  
Se listan las librerías compartidas requeridas por `bash`:  
```bash
ldd /bin/bash
```  
**Explicación:** Este paso asegura que todas las dependencias necesarias sean copiadas al entorno.

---

## 4. Copia de librerías esenciales  
Se crean los directorios de librerías y se copian las dependencias:  
```bash
sudo mkdir -p /home/chroot_jail/lib64

sudo cp /lib64/libselinux.so.1 /home/chroot_jail/lib64/
sudo cp /lib64/libcap.so.2 /home/chroot_jail/lib64/
sudo cp /lib64/libc.so.6 /home/chroot_jail/lib64/
sudo cp /lib64/libpcre2-8.so.0 /home/chroot_jail/lib64/
sudo cp /lib64/ld-linux-x86-64.so.2 /home/chroot_jail/lib64/
```  
**Explicación:** Estas librerías permiten que `bash` funcione correctamente dentro del entorno aislado.

---

## 5. Acceso al entorno *chroot*  
Se ingresa al entorno seguro:  
```bash
sudo chroot /home/chroot_jail /bin/bash
```  
**Explicación:** El sistema cambia la raíz al directorio definido, limitando la visibilidad y acceso a recursos externos.

---

## 6. Verificación del aislamiento  
Dentro de la jaula:  
```bash
ls /
```  
**Resultado esperado:** Solo se muestran los directorios `bin` y `lib64`, confirmando el aislamiento del entorno.

---

## 7. Evidencias  

| Acción realizada | Evidencia | Resultado esperado | Resultado obtenido |
|------------------|-----------|--------------------|--------------------|
| Creación del entorno aislado con `mkdir -p /home/chroot_jail/bin` | ![alt text](docs/img/image.png) | Directorio `/home/chroot_jail/bin` existe | ✅ Directorio creado correctamente |
| Copia del binario `bash` al entorno | ![alt text](docs/img/image-1.png) | Binario disponible dentro de la jaula | ✅ `bash` copiado y ejecutable |
| Identificación de dependencias con `ldd /bin/bash` | ```bash\nldd /bin/bash\n    linux-vdso.so.1 (0x00007ffc2befd000)\n    libc.so.6 => /lib64/libc.so.6 (0x00007fa678a00000)\n    /lib64/ld-linux-x86-64.so.2 (0x00007fa678ec9000)\n``` | Listado de librerías requeridas | ✅ Librerías identificadas |
| Copia de librerías esenciales a `/home/chroot_jail/lib64/` | ```bash\nsudo cp /lib64/libtinfo.so.6 /home/chroot_jail/lib64/\nsudo cp /lib64/libc.so.6 /home/chroot_jail/lib64/\nsudo cp /lib64/ld-linux-x86-64.so.2 /home/chroot_jail/lib64/\n``` | Librerías disponibles dentro de la jaula | ✅ Librerías copiadas correctamente |
| Acceso al entorno con `chroot /home/chroot_jail /bin/bash` | ```bash\nsudo chroot /home/chroot_jail /bin/bash\nbash-5.1#\n``` | Acceso limitado al entorno aislado | ✅ Acceso exitoso |
| Verificación del aislamiento con `ls /` | ![alt text](docs/img/image-2.png) | Solo se muestran `bin` y `lib64` | ✅ Aislamiento confirmado |

---


## 🛠️ Tecnologías Utilizadas  
- Oracle VirtualBox  
- Linux (Rocky)  
- Bash  
- Librerías dinámicas (glibc, libcap, libselinux, etc.)  
- Herramientas de administración (`ldd`, `chroot`)  
- Control de versiones: Git + GitHub  
- Documentación técnica: Markdown

---

## 🧠 Autor  
**Mauricio Vera**  
🧪 QA Automation Specialist | 💻 Full-Stack Developer | 🎮 Indie Game Publisher  
🧪 Especialista en Automatización QA | 💻 Desarrollador Full-Stack | 🎮 Editor Independiente de Videojuegos

---


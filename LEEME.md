# RadioKit: programador de radios Baofeng para Android

RadioKit programa por cable USB-OTG los radios **Baofeng UV-82** (familia UV-5R) y **BF-888S**.

## Funciones

**Las mismas que Walkie Toolkit**
- Leer y escribir el radio por cable USB-OTG (chips PL2303, CH340, CP210x y FTDI).
- Editar canales: frecuencia, desplazamiento de repetidora, subtonos CTCSS/DCS, potencia, ancho de banda, escaneo y nombre (UV-82).
- Ajustes del radio: silenciador, VOX, TOT, ahorro de batería, pitido, voz, etc.

**Mejoras**
- Toda la interfaz está en español, con modo oscuro automático.
- **Respaldos automáticos** en cada lectura y antes de cada escritura, con historial para abrir, exportar o borrar.
- **Compatible con CHIRP**: abre archivos `.img` de CHIRP e importa y exporta su formato CSV.
- **Copiar canales entre radios** (UV-82 → BF-888S y al revés) mediante CSV. Los canales fuera de banda se omiten con un aviso.
- **Listas de frecuencias** precargadas: PMR446, FRS/GMRS, llamada y símplex de radioaficionados, marina VHF y clima NOAA (estas dos, solo RX). También puede guardar sus propias listas.
- Lista de canales con copiar y pegar, insertar, mover, ordenar por frecuencia y quitar huecos.
- **Herramientas**: largo de antena, desplazamiento de repetidora, alcance en línea de vista, W ↔ dBm, ROE (SWR), pérdida en espacio libre y tabla de subtonos.
- **Seguridad**: valida las bandas antes de escribir, nunca escribe la zona de calibración del UV-82 y la pantalla se mantiene encendida durante el proceso.

## Cómo obtener el APK (gratis, sin instalar nada en el PC)

1. Cree una cuenta en **github.com** (si no la tiene) e inicie sesión desde un computador.
2. Toque **New repository**, póngale el nombre `RadioKit`, déjelo como *Public* o *Private* y toque **Create repository**.
3. En el repositorio nuevo, toque **uploading an existing file**.
4. Descomprima `RadioKit.zip` en el PC. Abra la carpeta `RadioKit` y **arrastre todo su contenido** (incluida la carpeta `.github`) a la página. Luego toque **Commit changes**.
   - Si Windows no muestra `.github`, active *Vista → Elementos ocultos*.
5. Abra la pestaña **Actions**. Verá «Compilar APK» en curso; tarda unos 4–6 minutos. Cuando termine con ✅, pase al paso 6.
6. En la página principal del repositorio, a la derecha, abra **Releases** → la versión más reciente → **RadioKit.apk**. Puede abrir ese enlace directamente desde el celular.
7. Instale el APK en el celular. Si aparece el aviso, permita *instalar apps de fuentes desconocidas* para el navegador o el gestor de archivos.

Cada vez que suba cambios se compila un APK nuevo, que se instala encima del anterior sin perder datos.

**Alternativa:** abra la carpeta en **Android Studio** y use *Build → Build APK(s)*.

## Uso

1. Conecte el cable de programación al celular con un adaptador **USB-OTG**.
2. Inserte el conector en el radio hasta el fondo y enciéndalo con el volumen a la mitad.
3. Elija el modelo y toque **Leer del radio**. Acepte el permiso USB.
4. Toque un canal para editarlo. Si lo mantiene presionado, verá más opciones. En el menú ⋮ están los ajustes, las listas, las herramientas, los archivos y los respaldos.
5. Toque **Escribir al radio**.

Si el radio no responde, apáguelo y vuelva a encenderlo, presione bien el conector y confirme el modelo. Los cables con chip PL2303 falsificado suelen fallar en Windows, pero en Android normalmente funcionan.

## Notas técnicas

- Los protocolos y mapas de memoria siguen los controladores de CHIRP (`uv5r` y `h777`).
- En el UV-82 solo se escribe la memoria principal (0x0000–0x17FF). El bloque de calibración (0x1EC0–0x1FFF) se lee pero nunca se escribe.
- `app/src/test` contiene pruebas con radios simulados. Se ejecutan en cada compilación.
- La llave de firma (`app/radiokit.jks`) va incluida para que las actualizaciones se instalen encima. Si publica la app, genere una llave propia.

Transmita solo en frecuencias para las que tenga autorización (en Colombia, del MinTIC).

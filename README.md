Contacto.php
<!DOCTYPE html>
<html lang="es">
<cabeza>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contacto</title>
    <link rel="hoja de estilo" href="estylos.css">
</head>
<cuerpo>

    <div class="form-container">
        <h1>Formulario de Contacto</h1>

        <form action="procesar.php" method="POST">

            <label>Nombre:</label>
            <input type="text" name="nombre" 
                   longitud mínima requerida="3" longitud máxima="50"
                   patrón="[A-Za-zÁÉÍÓÚáéíóúñÑ ]+">

            <label>Correo electrónico:</label>
            <input type="email" name="correo" required maxlength="150">

            <label>Mensaje:</label>
            <textarea name="mensaje" required minlength="5" maxlength="500"></textarea>

            Enviar
        </form>
    </div>

</body>
</html>

index.html
<!DOCTYPE html>
<html lang="es">
<cabeza>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi página</title>
    <link rel="hoja de estilo" href="estylos.css">
</head>
<cuerpo>
    <h1>Bienvenidos a mi sitio web</h1>

    <div style="ancho:50%; margen:automático; fondo:blanco; relleno:20px; radio del borde:10px; alineación del texto:izquierda;">

        <!-- FOTO -->
        <img src="fotos/foto 1.jpg"
             alt="Foto personal"
             estilo="
                ancho: 140 píxeles;
                altura: 140 píxeles;
                objeto-ajuste:cubierta;
                radio de borde: 50%;
                borde:4px sólido #4c6ef5;
                caja-sombra:0px 8px 20px rgba(0,0,0,0.25);
                margen inferior:20px;
            "
        >

        <h2>Te cuento sobre mí</h2>
        <p>
            Hola, mi nombre es Juan Borja. Soy una persona comprometida, responsable y con una gran disposición para aprender y mejorar constantemente. Me caracterizo por mi actitud positiva, mi capacidad para trabajar en equipo y mi interés por desarrollar nuevas habilidades que aporten valor a los proyectos en los que participo.
        </p>

        Mis aficiones
        <p>
            • Escuchar música <br>
            • Jugar videojuegos <br>
            • Aprender sobre tecnología <br>
            • Salir a caminar y hacer deporte <br>
            • Ver documentales o series
        </p>

        <a href="contacto.php">
            <button>Ir al formulario de contacto</button>
        </a>
    </div>

</body>
</html>

procesar.php 
<?php
// Conexión directa a la base de datos
$conexión = new mysqli(
    "sql303.infinityfree.com",
    "if0_40460672",
    "UK2U57yQTyJC",
    "if0_40460672_prácticas"
);

// Verificar
if ($conexion->connect_error) {
    die("❌ Error de conexión: " . $conexión->connect_error);
}

// Validar que llegaron los datos
si (
    !isset($_POST['nombre']) ||
    !isset($_POST['correo']) ||
    !isset($_POST['mensaje'])
) {
    die("Error: faltan datos.");
}

// Desinfectar
$nombre = trim($_POST['nombre']);
$correo = trim($_POST['correo']);
$mensaje = trim($_POST['mensaje']);

// Validaciones
if (strlen($nombre) < 3) die("Nombre demasiado corto.");
if (!filter_var($correo, FILTER_VALIDATE_EMAIL)) die("Correo inválido.");
if (strlen($mensaje) < 5) die("Mensaje demasiado corto.");

// Insertar en la BD
$sql = "INSERTAR EN mensajes (nombre, correo, mensaje)
        VALUES ('$nombre', '$correo', '$mensaje')";

si (!$conexión->consulta($sql)) {
    die("Error al guardar: " . $conexión->error);
}
?>
<!DOCTYPE html>
<html lang="es">
<cabeza>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mensaje enviado</title>
    <link rel="hoja de estilo" href="estylos.css">
</head>
<body class="confirm-body">

    <div class="confirm-card">
        <h1>✔ ¡Mensaje enviado y guardado!</h1>

        <p>Gracias <strong><?php echo htmlspecialchars($nombre); ?></strong>.</p>
        
        <a href="index.html" class="confirm-btn">Volver al inicio</a>
    </div>

</body>
</html>

stylos.css
cuerpo {
    margen: 0;
    relleno: 0;
    familia de fuentes: "Poppins", Arial, sans-serif;
    fondo: gradiente lineal (135 grados, #4c6ef5, #6a89ff);
    altura: 100vh;
    pantalla: flexible;
    alinear elementos: centro;
    justificar-contenido: centro;
}

/* --- CONTENEDOR DEL FORMULARIO --- */
.contenedor-de-formulario {
    fondo: #ffffff;
    ancho: 450px;
    relleno: 30px 40px;
    radio del borde: 20px;
    caja-sombra: 0px 10px 30px rgba(0, 0, 0, 0.25);
    animación: fadeIn 0.8s ease-in-out;
}

/* Animación suave al cargar */
@keyframes se desvanecen {
    desde { opacidad: 0; transformar: translateY(15px); }
    a { opacidad: 1; transformación: traslaciónY(0); }
}

/* --- TÍTULO --- */
.contenedor-de-formulario h1 {
    alineación del texto: centro;
    margen inferior: 20px;
    color: #2c3e50;
    tamaño de fuente: 26px;
}

/* --- ETIQUETAS --- */
etiqueta {
    grosor de la fuente: 600;
    color: #333;
    margen superior: 10px;
    pantalla: bloque;
}

/* --- CAMPOS DE TEXTO --- */
entrada, área de texto {
    ancho: 100%;
    relleno: 12px;
    margen superior: 5px;
    borde: 2px sólido #d1d9e6;
    borde-radio: 10px;
    tamaño de fuente: 15px;
    transición: 0,2 s;
    esquema: ninguno;
}

/* Efecto al seleccionar */
entrada:enfoque, área de texto:enfoque {
    color del borde: #4c6ef5;
    caja-sombra: 0px 0px 4px rgba(76, 110, 245, 0.5);
}

/* Área del mensaje */
área de texto {
    altura: 120 píxeles;
    redimensionar: ninguno;
}

/* --- BOTÓN --- */
botón {
    ancho: 100%;
    margen superior: 20px;
    fondo: #4c6ef5;
    relleno: 14px;
    tamaño de fuente: 17px;
    grosor de fuente: negrita;
    color: blanco;
    borde: ninguno;
    borde-radio: 12px;
    cursor: puntero;
    transición: 0,3 s;
}

/* Pasar el ratón */
botón:hover {
    fondo: #3b5bdb;
    transformar: traslaciónY(-2px);
}

/* Clic */
botón:activo {
    transformar: escala(0.98);
}

/* --- PÁGINA DE CONFIRMACIÓN --- */
.confirmar-cuerpo {
    margen: 0;
    relleno: 0;
    fondo: gradiente lineal (135 grados, #4c6ef5, #6a89ff);
    familia tipográfica: 'Poppins', sans-serif;
    pantalla: flexible;
    justificar-contenido: centro;
    alinear elementos: centro;
    altura: 100vh;
}

.confirmar-tarjeta {
    fondo: blanco;
    ancho: 90%;
    ancho máximo: 450px;
    relleno: 30px;
    radio del borde: 20px;
    caja-sombra: 0 10px 30px rgba(0,0,0,0.25);
    alineación del texto: centro;
    animación: fadeIn 0,7s facilidad;
}

.confirmar-tarjeta h1 {
    color: #2d2d2d;
    tamaño de fuente: 26px;
    margen inferior: 10px;
}

.confirm-tarjeta p {
    color: #444;
    tamaño de fuente: 16px;
}

.confirmar-btn {
    mostrar: bloque en línea;
    margen superior: 20px;
    fondo: #4c6ef5;
    relleno: 12px 20px;
    color: blanco;
    tamaño de fuente: 16px;
    borde-radio: 12px;
    decoración de texto: ninguna;
    grosor de fuente: negrita;
    transición: 0,3 s;
}

.confirm-btn:hover {
    fondo: #3b5bdb;
    transformar: traslaciónY(-2px);
}

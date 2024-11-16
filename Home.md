<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Profile | Consultoría y Soluciones Empresariales</title>
    <link rel="stylesheet" href="styles.css">
</head>
<style>
    /* Reset CSS */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body */
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #333;
    background-color: #f4f4f4;
}

/* Header */
header {
    background: #007BFF;
    color: #fff;
    padding: 20px 0;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 20px;
}

nav .logo h1 {
    font-size: 2rem;
}

nav .menu {
    list-style-type: none;
}

nav .menu li {
    display: inline;
    margin-left: 20px;
}

nav .menu li a {
    color: #fff;
    text-decoration: none;
}

/* Hero Section */
#hero {
    background: #007BFF;
    color: #fff;
    padding: 100px 20px;
    text-align: center;
}

#hero .btn {
    background: #fff;
    color: #007BFF;
    padding: 10px 20px;
    text-decoration: none;
    border-radius: 5px;
    margin-top: 20px;
}

#hero .btn:hover {
    background: #0056b3;
    color: #fff;
}

/* About Section */
#about {
    background: #fff;
    padding: 60px 20px;
    text-align: center;
}

#about p {
    max-width: 800px;
    margin: 20px auto;
    font-size: 1.1rem;
}

/* Services Section */
#services {
    padding: 60px 20px;
    text-align: center;
    background: #f9f9f9;
}

#services .services-list {
    display: flex;
    justify-content: space-around;
    margin-top: 30px;
}

#services .service-item {
    width: 30%;
}

#services h2 {
    margin-bottom: 20px;
}

#services .service-item h3 {
    font-size: 1.5rem;
    color: #007BFF;
}

/* Contact Section */
#contact {
    background: #fff;
    padding: 60px 20px;
    text-align: center;
}

#contact form {
    max-width: 600px;
    margin: 0 auto;
    text-align: left;
}

#contact form input,
#contact form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

#contact form .btn {
    background: #007BFF;
    color: #fff;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
}

#contact form .btn:hover {
    background: #0056b3;
}

/* Footer */
footer {
    background: black;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

footer .social-links a {
    margin: 0 10px;
    color: #fff;
    text-decoration: none;
}

footer .social-links a:hover {
    color: #007BFF;
}

</style>

<body>

    <!-- Header -->
    <header>
        <nav>
            <div class="logo">
                <h1><img src="profile/profile sin fondo copia.png" alt=""></h1>
                
            </div>
            <ul class="menu">
                <li><a href="#home">Inicio</a></li>
                <li><a href="#about">Nosotros</a></li>
                <li><a href="#services">Servicios</a></li>
                <li><a href="#contact">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="hero">
        <div class="hero-content">
            <h2>Impulsa tu Empresa al Éxito</h2>
            <p>En Profile, ofrecemos soluciones de consultoría y estrategias personalizadas para tu negocio.</p>
            <br>
            <a href="#contact" class="btn">Consigue tu TEST</a>
        </div>
    </section>

    <!-- About Us Section -->
    <section id="about">
        <div class="container">
            <h2>Sobre Nosotros</h2>
            <p>En Profile, ofrecemos test para evaluar las habilidades y analizar las competencias sociales de cada uno.</p>
            
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <h2>Servicios</h2>
            <div class="services-list">
                <div class="service-item">
                    <h3>Consultoría Estratégica</h3>
                    <p>Te ayudamos a definir estrategias de negocio que te permitan crecer de manera sostenible y competitiva.</p>
                </div>
                <div class="service-item">
                    <h3>Transformación Digital</h3>
                    <p>Impulsa tu negocio con soluciones tecnológicas que optimicen tus operaciones y mejoren la experiencia del cliente.</p>
                </div>
                <div class="service-item">
                    <h3>Optimización de Procesos</h3>
                    <p>Analizamos tus procesos internos para mejorar la eficiencia, reducir costos y aumentar la productividad.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <h2>Contacto</h2>
            <p>¿Listo para llevar tu empresa al siguiente nivel? Contáctanos hoy mismo y descubre cómo podemos ayudarte a alcanzar tus metas.</p>
            <form action="#" method="POST">
                <input type="text" name="name" placeholder="Tu nombre" required>
                <input type="email" name="email" placeholder="Tu correo" required>
                <textarea name="message" placeholder="Tu mensaje" required></textarea>
                <button type="submit" class="btn">Enviar</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p><a href="mailto:contacto@profile.com">contacto@profile.com</a></p>
            <div class="social-links">
                <br>
              <img src="profile/Linkeding.png" alt="" width="30px" height="30px"> 
             <img src="profile/instagram1.avif" alt="" width="30px" height="30px">
             <p>&copy; 2024 Profile. Todos los derechos reservados.</p>
                
                
            </div>
        </div>
    </footer>

</body>

</html>

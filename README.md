<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Diente de León | Herbario Digital</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Playfair+Display:wght@500;600;700&display=swap');

:root {
    --green: #304b38;
    --light-green: #e7eddf;
    --yellow: #e8bc50;
    --cream: #f8f7ef;
    --text: #39463b;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    line-height: 1.7;
}

header {
    background: var(--green);
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 14px;
}

nav a:hover { color: var(--yellow); }

.hero {
    min-height: 520px;
    display: flex;
    align-items: center;
    padding: 65px 10%;
    gap: 45px;
    background: linear-gradient(110deg, #e8eddf, #f8f7ef);
}

.hero-text { flex: 1; }

.tag {
    color: #78894f;
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 12px;
    font-weight: bold;
}

h1, h2, h3 {
    font-family: 'Playfair Display', serif;
}

h1 {
    color: var(--green);
    font-size: clamp(42px, 6vw, 68px);
    line-height: 1.1;
    margin: 15px 0;
}

.hero p {
    max-width: 500px;
    margin-bottom: 25px;
}

.hero img {
    width: 43%;
    height: 370px;
    object-fit: cover;
    border-radius: 180px 180px 15px 15px;
    box-shadow: 15px 15px 0 #d8dfca;
}

.btn {
    display: inline-block;
    padding: 12px 25px;
    background: var(--green);
    color: white;
    border-radius: 30px;
    text-decoration: none;
    transition: .3s;
}

.btn:hover {
    background: #526e4e;
    transform: translateY(-3px);
}

section { padding: 75px 10%; }

.section-title {
    text-align: center;
    margin-bottom: 40px;
}

.section-title h2 {
    color: var(--green);
    font-size: 35px;
}

.section-title p { color: #788477; }

.about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 45px;
    align-items: center;
}

.about img {
    width: 100%;
    height: 330px;
    object-fit: cover;
    border-radius: 12px;
}

.about h2 {
    color: var(--green);
    font-size: 32px;
    margin-bottom: 15px;
}

.info { background: var(--light-green); }

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.card {
    background: white;
    padding: 27px;
    border-radius: 15px;
    transition: .3s;
    border-bottom: 4px solid #d5dfc9;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 10px 25px #304b3815;
}

.card .icon {
    font-size: 32px;
    margin-bottom: 12px;
}

.card h3 {
    color: var(--green);
    margin-bottom: 10px;
    font-size: 21px;
}

.uses { background: #f1f0e6; }

.uses-content {
    max-width: 850px;
    margin: auto;
}

.uses-content h3 {
    color: var(--green);
    margin: 20px 0 8px;
}

.warning {
    margin-top: 25px;
    padding: 20px;
    background: #fff5d9;
    border-left: 5px solid var(--yellow);
    border-radius: 8px;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}

.gallery img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 12px;
    transition: .3s;
}

.gallery img:hover { transform: scale(1.03); }

footer {
    background: var(--green);
    color: white;
    text-align: center;
    padding: 35px 15px;
}

footer h2 {
    color: #e8d59b;
    margin-bottom: 10px;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 12px;
    }

    nav a {
        margin: 0 7px;
        font-size: 12px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
    }

    .hero img {
        width: 90%;
        height: 300px;
    }

    .about { grid-template-columns: 1fr; }
    .cards, .gallery { grid-template-columns: 1fr; }
    section { padding: 55px 7%; }
}
</style>
</head>

<body>

<header>
    <div class="logo">🌿 Herbario Digital</div>
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#conocela">Conócela</a>
        <a href="#propiedades">Propiedades</a>
        <a href="#cuidados">Cuidados</a>
    </nav>
</header>

<main>

<section class="hero" id="inicio">
    <div class="hero-text">
        <span class="tag">Flora medicinal · Planta 02</span>
        <h1>Diente de León</h1>
        <p>
            Una pequeña planta silvestre que destaca por sus
            flores amarillas y sus semillas que vuelan con el
            viento. Su historia está llena de tradición,
            naturaleza y conocimiento.
        </p>
        <a href="#conocela" class="btn">Descubrir planta →</a>
    </div>

    <img
    src="https://upload.wikimedia.org/wikipedia/commons/4/4b/Taraxacum_officinale_002.JPG"
    alt="Flor amarilla de diente de león">
</section>

<section id="conocela">
    <div class="about">
        <img
        src="https://upload.wikimedia.org/wikipedia/commons/8/8b/Taraxacum_officinale_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-196.jpg"
        alt="Ilustración botánica del diente de león">

        <div>
            <span class="tag">Conocimiento botánico</span>
            <h2>¿Qué es el diente de león?</h2>
            <p>
                El diente de león, cuyo nombre científico es
                <i>Taraxacum officinale</i>, es una planta
                herbácea perteneciente a la familia Asteraceae.
            </p>
            <p>
                Se encuentra en diferentes regiones del mundo,
                especialmente en praderas, jardines y terrenos
                donde crece de manera silvestre.
            </p>
            <p>
                Es reconocida por sus flores amarillas, sus hojas
                dentadas y sus semillas que forman una esfera
                blanca y ligera.
            </p>
        </div>
    </div>
</section>

<section class="info" id="propiedades">
    <div class="section-title">
        <span class="tag">Características principales</span>
        <h2>Conoce sus propiedades</h2>
        <p>Una planta con diversas características naturales.</p>
    </div>

    <div class="cards">

        <article class="card">
            <div class="icon">🌼</div>
            <h3>Flor</h3>
            <p>
                Presenta flores amarillas agrupadas en capítulos
                que se cierran durante la noche y se abren con
                la luz del sol.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌱</div>
            <h3>Hojas</h3>
            <p>
                Son verdes, alargadas y tienen bordes dentados.
                Crecen desde la base de la planta.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌿</div>
            <h3>Raíz</h3>
            <p>
                Posee una raíz principal alargada y resistente,
                que le permite obtener agua y nutrientes
                del suelo.
            </p>
        </article>

        <article class="card">
            <div class="icon">🧪</div>
            <h3>Componentes</h3>
            <p>
                Contiene flavonoides, compuestos fenólicos,
                carotenoides e inulina, entre otras sustancias.
            </p>
        </article>

        <article class="card">
            <div class="icon">🍃</div>
            <h3>Hábitat</h3>
            <p>
                Crece en jardines, campos, praderas y otros
                espacios abiertos con suficiente luz solar.
            </p>
        </article>

        <article class="card">
            <div class="icon">🌍</div>
            <h3>Importancia</h3>
            <p>
                Sus flores proporcionan recursos alimenticios
                para distintos insectos polinizadores.
            </p>
        </article>

    </div>
</section>

<section class="uses" id="cuidados">
    <div class="section-title">
        <span class="tag">Tradición y naturaleza</span>
        <h2>Usos medicinales tradicionales</h2>
    </div>

    <div class="uses-content">
        <p>
            El diente de león ha sido utilizado tradicionalmente
            en diferentes culturas como parte de la medicina
            herbal. Sus hojas y raíces se emplean en distintas
            preparaciones.
        </p>

        <h3>🍵 Preparaciones tradicionales</h3>
        <p>
            Sus hojas y raíces se utilizan para preparar
            infusiones. También se incorporan sus hojas
            en algunas preparaciones alimenticias.
        </p>

        <h3>🌿 Usos populares</h3>
        <p>
            Tradicionalmente se ha relacionado con el bienestar
            digestivo y la eliminación de líquidos. Sin embargo,
            estos usos no significan que su eficacia para tratar
            enfermedades esté comprobada clínicamente.
        </p>

        <h3>🌱 Cuidados y conservación</h3>
        <p>
            Es una planta resistente que puede desarrollarse
            en suelos bien drenados. Necesita luz solar y
            disponibilidad de agua para crecer adecuadamente.
        </p>

        <div class="warning">
            <strong>⚠️ Importante:</strong>
            Aunque se utiliza en la medicina tradicional,
            no debe sustituir tratamientos médicos.
            Puede causar reacciones alérgicas y presentar
            interacciones con algunos medicamentos.
            Consulta a un profesional de salud antes de
            consumirla con fines medicinales.
        </div>
    </div>
</section>

<section>
    <div class="section-title">
        <span class="tag">Galería natural</span>
        <h2>La belleza del diente de león</h2>
        <p>Pequeños detalles que hacen especial a esta planta.</p>
    </div>

    <div class="gallery">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/4b/Taraxacum_officinale_002.JPG"
        alt="Flor de diente de león">

        <img src="https://upload.wikimedia.org/wikipedia/commons/3/3b/Taraxacum_officinale_001.JPG"
        alt="Semillas de diente de león">

        <img src="https://upload.wikimedia.org/wikipedia/commons/8/8b/Taraxacum_officinale_-_K%C3%B6hler%E2%80%93s_Medizinal-Pflanzen-196.jpg"
        alt="Ilustración de la planta">
    </div>
</section>

</main>

<footer>
    <h2>Herbario Digital 🌿</h2>
    <p>Conocer la naturaleza es aprender a valorar la vida.</p>
    <p>Proyecto Invernadero Digital · 2026</p>
    <p>Planta: Diente de León · Taraxacum officinale</p>
</footer>

</body>
</html>

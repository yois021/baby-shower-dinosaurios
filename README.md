Estructura del proyecto
BabyShower/
│
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── audio/
│   │   └── jurassic.mp3
│   └── img/
│       ├── fondo.webp
│       ├── huevo.webp
│       ├── dino.webp
│       └── volcan.webp
index.html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Baby Shower - Miguel y Abby</title>

<link rel="stylesheet" href="style.css">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>
</head>

<body>

<audio id="music" loop>
    <source src="assets/audio/jurassic.mp3">
</audio>

<!-- Pantalla inicial -->
<section id="intro">

    <div class="overlay"></div>

    <h2>Toca el huevo para descubrir una sorpresa...</h2>

    <img
        src="assets/img/huevo.webp"
        id="egg"
        alt="Huevo"
    >

</section>

<!-- Invitación -->
<section id="invitation">

    <div class="glass">

        <h1>🦖</h1>

        <h2>Un pequeño dinosaurio está en camino...</h2>

        <p>
            ¡La gran sorpresa está por llegar!
        </p>

        <p>
            Aún no sabemos si será niño o niña,
            y queremos que descubras la sorpresa junto a nosotros.
        </p>

        <p>
            Acompáñanos a darle la bienvenida
            en este Baby Shower.
        </p>

        <div class="info">

            <div>
                📅
                <span>Martes 21 de julio de 2026</span>
            </div>

            <div>
                🕙
                <span>10:00 AM</span>
            </div>

            <div>
                📍
                <span>Asadera Toro Loco<br>San Antonio Suchitepéquez</span>
            </div>

            <div>
                💚
                <span>Miguel y Abby</span>
            </div>

        </div>

        <h3>Faltan</h3>

        <div id="countdown">

            <div>
                <span id="days">0</span>
                Días
            </div>

            <div>
                <span id="hours">0</span>
                Horas
            </div>

            <div>
                <span id="minutes">0</span>
                Minutos
            </div>

            <div>
                <span id="seconds">0</span>
                Segundos
            </div>

        </div>

        <div class="gift">

            <h3>💌 Lluvia de sobres</h3>

            <p>
                El mejor regalo será compartir este momento tan especial con ustedes.
            </p>

            <p>
                Si desean tener un detalle con nuestro bebé,
                agradeceremos una lluvia de sobres,
                ya que pronto regresaremos a Estados Unidos
                y nos será más fácil llevar ese cariño con nosotros.
            </p>

        </div>

        <div class="buttons">

            <a
            href="https://wa.me/50256937578?text=Hola Miguel y Abby.%20Confirmo%20mi%20asistencia%20al%20Baby%20Shower.%20¡Nos%20vemos%20el%2021%20de%20julio!%20🦖💚"
            target="_blank">
            Confirmar asistencia
            </a>

            <a href="#">
            Cómo llegar
            </a>

            <a id="calendar">
            Agregar al calendario
            </a>

        </div>

        <div class="footer">

            <h2>
                ¡Gracias por ser parte de esta aventura!
            </h2>

            <p>
                Nos llena de alegría compartir este momento con ustedes.
            </p>

            <p>
                Los esperamos para descubrir juntos
                si nuestro pequeño dinosaurio será niño o niña.
            </p>

            🦖💚

        </div>

    </div>

</section>

<script src="script.js"></script>

</body>
</html>
style.css
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    background:#f6f0e3;
    color:#324b2d;
}

/* INTRO */

#intro{
    height:100vh;
    background:url('assets/img/fondo.webp') center/cover;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    position:relative;
}

.overlay{
    position:absolute;
    inset:0;
    background:rgba(0,0,0,.35);
}

#intro h2{
    z-index:2;
    color:white;
    margin-bottom:30px;
    text-align:center;
}

#egg{
    width:260px;
    cursor:pointer;
    z-index:2;
    animation:pulse 2s infinite;
}

@keyframes pulse{
    0%{transform:scale(1);}
    50%{transform:scale(1.05);}
    100%{transform:scale(1);}
}

/* INVITACION */

#invitation{
    display:none;
    padding:40px 20px;
    background:
    linear-gradient(
    rgba(255,255,255,.75),
    rgba(255,255,255,.75)),
    url('assets/img/fondo.webp');
    background-size:cover;
}

.glass{
    max-width:900px;
    margin:auto;
    padding:40px;
    border-radius:30px;
    background:rgba(255,255,255,.25);
    backdrop-filter:blur(15px);
    box-shadow:0 10px 35px rgba(0,0,0,.15);
}

h1,h2,h3{
    font-family:'Playfair Display',serif;
    text-align:center;
}

p{
    text-align:center;
    margin:15px 0;
    line-height:1.8;
}

.info{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:20px;
    margin:40px 0;
}

.info div{
    background:white;
    padding:25px;
    border-radius:20px;
    text-align:center;
}

#countdown{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:15px;
    margin:30px 0;
}

#countdown div{
    background:#486b39;
    color:white;
    border-radius:20px;
    padding:20px;
    text-align:center;
}

#countdown span{
    font-size:2rem;
    display:block;
}

.gift{
    margin-top:50px;
}

.buttons{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    margin-top:50px;
}

.buttons a{
    text-decoration:none;
    background:#5c8d4b;
    color:white;
    padding:18px 30px;
    border-radius:50px;
    transition:.3s;
}

.buttons a:hover{
    transform:translateY(-4px);
}

.footer{
    margin-top:70px;
}

@media(max-width:768px){

#countdown{
    grid-template-columns:repeat(2,1fr);
}

.glass{
    padding:25px;
}

#egg{
    width:190px;
}

}
script.js
const egg = document.getElementById("egg");
const intro = document.getElementById("intro");
const invitation = document.getElementById("invitation");
const music = document.getElementById("music");

egg.addEventListener("click", () => {

    if(navigator.vibrate){
        navigator.vibrate([150,100,150]);
    }

    egg.style.transform="scale(1.15) rotate(8deg)";

    setTimeout(()=>{

        egg.src="assets/img/dino.webp";

        confetti({
            particleCount:250,
            spread:180,
            origin:{y:0.6}
        });

        music.play();

        setTimeout(()=>{

            intro.style.display="none";
            invitation.style.display="block";

            window.scrollTo({
                top:0,
                behavior:"smooth"
            });

        },1800);

    },800);

});


/* Cuenta regresiva */

const eventDate =
new Date("July 21, 2026 10:00:00").getTime();

setInterval(()=>{

    const now = new Date().getTime();

    const diff = eventDate - now;

    const days =
    Math.floor(diff/(1000*60*60*24));

    const hours =
    Math.floor(
    (diff%(1000*60*60*24))
    /(1000*60*60)
    );

    const minutes =
    Math.floor(
    (diff%(1000*60*60))
    /(1000*60)
    );

    const seconds =
    Math.floor(
    (diff%(1000*60))
    /1000
    );

    document.getElementById("days").innerHTML=days;
    document.getElementById("hours").innerHTML=hours;
    document.getElementById("minutes").innerHTML=minutes;
    document.getElementById("seconds").innerHTML=seconds;

},1000);


/* Calendario */

document
.getElementById("calendar")
.addEventListener("click",()=>{

const start =
"20260721T100000";

const end =
"20260721T130000";

window.open(
`https://calendar.google.com/calendar/render?action=TEMPLATE&text=Baby+Shower+Miguel+y+Abby&dates=${start}/${end}&location=Asadera+Toro+Loco+San+Antonio+Suchitepéquez`
);

});
Para publicar gratis
Crear un repositorio en GitHub llamado:
baby-shower-dinosaurios
Subir todos los archivos.
Ir a:
Settings → Pages
Seleccionar:
Deploy from Branch
Elegir:
main / root

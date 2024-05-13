

<div id="preloader">
    Carregando...
    <div id="loading-bar"></div> <!-- Barra de progresso -->
</div>


<style>
body.no-scroll {
    overflow: hidden; /* Impede o scroll */
}

#preloader {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: white;
    color: black;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 9999;
    font-size: 24px;
}

#loading-bar {
    position: absolute;
    top: 0;
    left: 0;
    height: 4px;
    background-color: grey; /* Cor inicial da barra */
    transition: width 0.5s, background-color 0.5s;
}

</style>




<script>
document.body.classList.add('no-scroll'); // Desativa o scroll ao carregar a página

function updateProgressBar(progress) {
    const loadingBar = document.getElementById('loading-bar');
    loadingBar.style.width = progress + '%'; // Ajusta a largura da barra de progresso
    if(progress >= 50) {
        loadingBar.style.backgroundColor = 'red'; // Muda a cor para vermelho após 50%
    }
}

// Simula o carregamento
let progress = 0;
const interval = setInterval(() => {
    if (progress >= 100) {
        clearInterval(interval);
        const preloader = document.getElementById('preloader');
        document.body.classList.remove('no-scroll'); // Reabilita o scroll
        preloader.style.display = 'none';
    } else {
        progress += 5;
        updateProgressBar(progress);
    }
}, 100);

</script>





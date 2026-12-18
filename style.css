// PLAYDROP SIMULATOR UNIVERSAL
// Versão 1.0.0

const resultado = document.getElementById("resultado");
const seletorArquivos = document.getElementById("seletorArquivos");

function mostrarMensagem(titulo, mensagem) {
    resultado.innerHTML = `
        <h3>${titulo}</h3>
        <p>${mensagem}</p>
    `;
}

// ABRIR SIMULADOR
function abrirSimulador() {
    mostrarMensagem(
        "🎮 Simulador PlayDrop",
        "O ambiente de simulação visual está aberto. Os módulos de simulação avançada ainda precisam ser implementados."
    );
}

// ABRIR SELETOR DE ARQUIVOS
function abrirArquivos() {
    seletorArquivos.click();
}

// MOSTRAR ARQUIVOS SELECIONADOS
seletorArquivos.addEventListener("change", function(event) {
    const arquivos = Array.from(event.target.files);

    if (arquivos.length === 0) {
        mostrarMensagem(
            "📁 Arquivos",
            "Nenhum arquivo foi selecionado."
        );
        return;
    }

    const lista = arquivos.map(arquivo => {
        return `
            <li>
                ${escaparHTML(arquivo.name)}
                — ${formatarTamanho(arquivo.size)}
            </li>
        `;
    }).join("");

    resultado.innerHTML = `
        <h3>📁 Arquivos selecionados</h3>
        <ul>${lista}</ul>
    `;
});

// CONFIGURAÇÕES
function abrirConfiguracoes() {
    mostrarMensagem(
        "⚙️ Configurações",
        "PlayDrop Simulator Universal<br>" +
        "Versão: 1.0.0<br>" +
        "Plataforma: " + detectarPlataforma() + "<br>" +
        "Idioma: Português (Brasil)"
    );
}

// IDENTIFICAR PLATAFORMA
function detectarPlataforma() {
    const sistema = navigator.userAgent;

    if (/Android/i.test(sistema)) {
        return "Android";
    }

    if (/iPhone|iPad|iPod/i.test(sistema)) {
        return "iOS";
    }

    if (/Windows/i.test(sistema)) {
        return "Windows";
    }

    if (/Linux/i.test(sistema)) {
        return "Linux";
    }

    if (/Mac/i.test(sistema)) {
        return "macOS";
    }

    return "Plataforma não identificada";
}

// FORMATAR TAMANHO DOS ARQUIVOS
function formatarTamanho(bytes) {
    if (bytes < 1024) {
        return bytes + " bytes";
    }

    if (bytes < 1024 * 1024) {
        return (bytes / 1024).toFixed(2) + " KB";
    }

    return (bytes / (1024 * 1024)).toFixed(2) + " MB";
}

// PROTEGER TEXTO EXIBIDO NA INTERFACE
function escaparHTML(texto) {
    return texto.replace(/[&<>"']/g, caractere => {
        const entidades = {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        };

        return entidades[caractere];
    });
}

// MENSAGEM INICIAL
mostrarMensagem(
    "🎮 Bem-vindo ao PlayDrop!",
    "O painel inicial foi carregado com sucesso."
);
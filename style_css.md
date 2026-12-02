/* ==========================================================================
   VARIÁVEIS DE DESIGN E ACESSIBILIDADE (PALETA ROSADA ACOLHEDORA)
   ========================================================================== */
:root {
    --bg-principal: #FFF5F7;      /* Rosa pastel bem clarinho para conforto visual */
    --bg-cartao: #FFFFFF;
    --texto-principal: #2D0A18;   /* Vinho muito escuro (melhor leitura que preto puro) */
    --texto-secundario: #59253A;  /* Ameixa suave */
    --cor-primaria: #BE185D;      /* Rosa-pink profundo (ótimo contraste com branco) */
    --cor-primaria-hover: #9D174D;
    --cor-destaque: #9A3412;      /* Terracota/âmbar escuro para alertas */
    --bg-destaque: #FFEDD5;
    --cor-sucesso: #831843;       /* Framboesa escuro para dicas positivas */
    --bg-sucesso: #FCE7F3;        /* Fundo rosado suave */
    --borda-suave: #FBCFE8;       /* Borda rosa delicada */
    --tamanho-base: 20px;         /* Tamanho de fonte inicial confortável */
    --raio-borda: 16px;
}

/* Reset básico e box-sizing */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Atkinson Hyperlegible', 'Inter', sans-serif;
    background-color: var(--bg-principal);
    color: var(--texto-principal);
    font-size: var(--tamanho-base);
    line-height: 1.65;
    transition: all 0.2s ease-in-out;
}

/* ==========================================================================
   CONTROLES DE ACESSIBILIDADE SEM JAVASCRIPT (USANDO CHECKBOX HACK)
   ========================================================================== */
.acessibilidade-input {
    position: absolute;
    opacity: 0;
    pointer-events: none;
}

/* Quando "Letra Extra Grande" está marcado */
#toggle-fonte:checked ~ .app-wrapper {
    font-size: 24px;
}
#toggle-fonte:checked ~ .app-wrapper h1 { font-size: 2.3rem; }
#toggle-fonte:checked ~ .app-wrapper h2 { font-size: 1.9rem; }
#toggle-fonte:checked ~ .app-wrapper h3 { font-size: 1.5rem; }

/* Quando "Alto Contraste Escuro" está marcado */
#toggle-contraste:checked ~ .app-wrapper {
    --bg-principal: #0D0208;
    --bg-cartao: #1C0A13;
    --texto-principal: #FFF0F5;
    --texto-secundario: #FBCFE8;
    --cor-primaria: #F472B6;      /* Rosa claro vibrante no fundo escuro */
    --cor-primaria-hover: #F9A8D4;
    --cor-destaque: #FBBF24;
    --bg-destaque: #291D18;
    --cor-sucesso: #F9A8D4;
    --bg-sucesso: #3B0722;
    --borda-suave: #831843;
    background-color: #0D0208;
    color: #FFF0F5;
}

/* ==========================================================================
   LAYOUT PRINCIPAL E CABEÇALHO
   ========================================================================== */
.app-wrapper {
    min-height: 100vh;
    background-color: var(--bg-principal);
    color: var(--texto-principal);
    padding-bottom: 4rem;
}

.barra-acessibilidade {
    background-color: var(--bg-cartao);
    border-bottom: 3px solid var(--borda-suave);
    padding: 1rem 5%;
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    justify-content: center;
    align-items: center;
}

.btn-acessibilidade {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    background-color: var(--bg-principal);
    color: var(--texto-principal);
    border: 3px solid var(--cor-primaria);
    padding: 0.75rem 1.25rem;
    border-radius: 12px;
    font-weight: 700;
    font-size: 1rem;
    cursor: pointer;
    user-select: none;
    transition: transform 0.15s, background-color 0.2s;
}

.btn-acessibilidade:hover {
    background-color: var(--cor-primaria);
    color: #FFFFFF;
}

#toggle-contraste:checked ~ .app-wrapper .btn-acessibilidade:hover {
    color: #000000;
}

/* Destaque visual nos botões quando ativos */
#toggle-fonte:checked ~ .app-wrapper label[for="toggle-fonte"],
#toggle-contraste:checked ~ .app-wrapper label[for="toggle-contraste"] {
    background-color: var(--cor-primaria);
    color: #FFFFFF;
}
#toggle-contraste:checked ~ .app-wrapper label[for="toggle-contraste"] {
    color: #000000;
}

.cabecalho {
    text-align: center;
    padding: 2.5rem 5% 1.5rem;
    max-width: 1000px;
    margin: 0 auto;
}

.selo-tema {
    display: inline-block;
    background-color: var(--bg-sucesso);
    color: var(--cor-sucesso);
    border: 2px solid var(--cor-sucesso);
    padding: 0.4rem 1rem;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.95rem;
    margin-bottom: 1rem;
}

h1 {
    font-size: 2rem;
    line-height: 1.25;
    margin-bottom: 0.75rem;
    color: var(--cor-primaria);
}

.subtitulo {
    color: var(--texto-secundario);
    max-width: 750px;
    margin: 0 auto;
}

/* ==========================================================================
   SISTEMA DE NAVEGAÇÃO POR ABAS (100% CSS)
   ========================================================================== */
.container-principal {
    max-width: 1000px;
    margin: 0 auto;
    padding: 0 5%;
}

.radio-aba {
    position: absolute;
    opacity: 0;
    pointer-events: none;
}

.menu-abas {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
    margin: 2rem 0;
}

.aba-label {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    background-color: var(--bg-cartao);
    border: 3px solid var(--borda-suave);
    border-radius: var(--raio-borda);
    padding: 1.25rem 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s ease;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.aba-label:hover {
    border-color: var(--cor-primaria);
    transform: translateY(-2px);
}

.aba-icone {
    font-size: 2.2rem;
    margin-bottom: 0.4rem;
}

/* Estilo da aba selecionada */
#aba-1:checked ~ .menu-abas label[for="aba-1"],
#aba-2:checked ~ .menu-abas label[for="aba-2"],
#aba-3:checked ~ .menu-abas label[for="aba-3"] {
    background-color: var(--cor-primaria);
    color: #FFFFFF;
    border-color: var(--cor-primaria);
    box-shadow: 0 8px 15px -3px rgba(190, 24, 93, 0.3);
}

#toggle-contraste:checked ~ .app-wrapper #aba-1:checked ~ .menu-abas label[for="aba-1"],
#toggle-contraste:checked ~ .app-wrapper #aba-2:checked ~ .menu-abas label[for="aba-2"],
#toggle-contraste:checked ~ .app-wrapper #aba-3:checked ~ .menu-abas label[for="aba-3"] {
    color: #000000;
}

/* Controle de exibição dos painéis */
.painel-conteudo {
    display: none;
    animation: aparecerSuave 0.35s ease;
}

#aba-1:checked ~ .conteudo-abas #painel-1,
#aba-2:checked ~ .conteudo-abas #painel-2,
#aba-3:checked ~ .conteudo-abas #painel-3 {
    display: block;
}

@keyframes aparecerSuave {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
}

/* ==========================================================================
   CARTÕES DE CONTEÚDO (FÍSICA + SEGURANÇA DIGITAL)
   ========================================================================== */
.cartao {
    background-color: var(--bg-cartao);
    border: 3px solid var(--borda-suave);
    border-radius: var(--raio-borda);
    padding: 2rem;
    margin-bottom: 2rem;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

.cartao h2 {
    color: var(--cor-primaria);
    font-size: 1.65rem;
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
}

.cartao p {
    margin-bottom: 1.25rem;
}

/* Ilustração SVG responsiva */
.ilustracao-box {
    background-color: var(--bg-principal);
    border: 2px dashed var(--borda-suave);
    border-radius: 12px;
    padding: 1.5rem;
    margin: 1.5rem 0;
    text-align: center;
}

.ilustracao-box svg {
    max-width: 100%;
    height: auto;
    max-height: 180px;
}

.legenda-ilustracao {
    font-size: 0.95rem;
    color: var(--texto-secundario);
    margin-top: 0.75rem;
    font-weight: 600;
}

/* Caixa de Ponte com Segurança Digital */
.alerta-seguranca {
    background-color: var(--bg-destaque);
    border-left: 8px solid var(--cor-destaque);
    border-radius: 12px;
    padding: 1.5rem;
    margin-top: 1.5rem;
}

.alerta-seguranca h3 {
    color: var(--cor-destaque);
    font-size: 1.35rem;
    margin-bottom: 0.6rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.dica-pratica {
    background-color: var(--bg-sucesso);
    border-left: 8px solid var(--cor-sucesso);
    border-radius: 12px;
    padding: 1.5rem;
    margin-top: 1.25rem;
}

.dica-pratica h3 {
    color: var(--cor-sucesso);
    font-size: 1.3rem;
    margin-bottom: 0.5rem;
}

.lista-passos {
    padding-left: 1.5rem;
    margin-top: 0.75rem;
}

.lista-passos li {
    margin-bottom: 0.75rem;
}

/* ==========================================================================
   QUIZ INTERATIVO SEM JAVASCRIPT (USANDO DETAILS / SUMMARY)
   ========================================================================== */
details.quiz-item {
    background-color: var(--bg-principal);
    border: 3px solid var(--cor-primaria);
    border-radius: 12px;
    padding: 1.25rem;
    margin-bottom: 1.25rem;
}

details.quiz-item summary {
    font-weight: 700;
    cursor: pointer;
    list-style: none;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
}

details.quiz-item summary::-webkit-details-marker {
    display: none;
}

.btn-ver-resposta {
    background-color: var(--cor-primaria);
    color: #FFFFFF;
    padding: 0.5rem 1rem;
    border-radius: 8px;
    font-size: 0.95rem;
    white-space: nowrap;
}

#toggle-contraste:checked ~ .app-wrapper .btn-ver-resposta {
    color: #000000;
}

.resposta-quiz {
    margin-top: 1.25rem;
    padding-top: 1.25rem;
    border-top: 2px solid var(--borda-suave);
    color: var(--cor-sucesso);
    font-weight: 700;
}

/* ==========================================================================
   RODAPÉ
   ========================================================================== */
.rodape {
    text-align: center;
    margin-top: 3rem;
    padding: 1.5rem 5%;
    border-top: 2px solid var(--borda-suave);
    color: var(--texto-secundario);
    font-size: 0.95rem;
}

/* Ajustes para telas pequenas */
@media (max-width: 600px) {
    .cartao {
        padding: 1.35rem;
    }
    details.quiz-item summary {
        flex-direction: column;
        align-items: flex-start;
    }
}
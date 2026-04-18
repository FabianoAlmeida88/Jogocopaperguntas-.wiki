<meta name="description" content="Quiz ultra-difícil sobre Copas do Mundo! Teste seus conhecimentos com perguntas de especialista.">
<meta name="keywords" content="quiz, copa do mundo, futebol, perguntas difíceis, especialista">
<meta name="author" content="Quiz Copa">
<meta name="version" content="2.1.2">

<!-- Google AdSense -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5555223308090320534"
 crossorigin="anonymous"></script>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: 'Poppins', 'Segoe UI', system-ui, sans-serif;
    }

    body {
        min-height: 100vh;
        background: linear-gradient(135deg, #009c3b 0%, #002776 100%);
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 20px;
    }

    .container {
        max-width: 950px;
        width: 100%;
        background: white;
        border-radius: 50px;
        box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        overflow: hidden;
        border: 3px solid #ffdf00;
    }

    .ad-top {
        background: linear-gradient(135deg, #f8f9fa, #e9ecef);
        text-align: center;
        padding: 12px;
        border-bottom: 1px solid #dee2e6;
    }
    .ad-top small { color: #6c757d; font-size: 10px; display: block; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 1px; }
    .ad-top .adsbygoogle { display: inline-block; width: 728px; height: 90px; }

    .ad-bottom {
        background: linear-gradient(135deg, #f8f9fa, #e9ecef);
        text-align: center;
        padding: 12px;
        border-top: 1px solid #dee2e6;
    }
    .ad-bottom small { color: #6c757d; font-size: 10px; display: block; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 1px; }
    .ad-bottom .adsbygoogle { display: inline-block; width: 728px; height: 90px; }

    .header {
        background: linear-gradient(135deg, #009c3b 0%, #002776 100%);
        padding: 25px 20px;
        text-align: center;
        position: relative;
    }

    .header::before { content: "🏆"; position: absolute; left: 20px; top: 50%; transform: translateY(-50%); font-size: 35px; animation: balanca 2s infinite; }
    .header::after { content: "⚽"; position: absolute; right: 20px; top: 50%; transform: translateY(-50%); font-size: 35px; animation: balanca 2s infinite 1s; }

    @keyframes balanca { 0%, 100% { transform: translateY(-50%) rotate(0deg); } 50% { transform: translateY(-50%) rotate(15deg); } }

    .premio { font-size: 2rem; font-weight: 800; color: #ffdf00; text-shadow: 2px 2px 4px rgba(0,0,0,0.3); }
    .nivel-info { color: white; margin-top: 5px; font-size: 0.9rem; }
    .dificuldade { display: inline-block; background: rgba(0,0,0,0.3); padding: 3px 12px; border-radius: 20px; margin-top: 8px; font-size: 0.8rem; }
    .dificuldade.facil { background: #4caf50; }
    .dificuldade.medio { background: #ff9800; }
    .dificuldade.dificil { background: #f44336; }
    .dificuldade.especialista { background: #9c27b0; }

    .progresso { height: 8px; background: #e0e0e0; }
    .progresso-bar { width: 0%; height: 100%; background: linear-gradient(90deg, #ffdf00, #009c3b); transition: width 0.3s; }

    .quiz-content { padding: 30px; }
    .pergunta { font-size: 1.2rem; font-weight: 700; color: #002776; background: #f8f9fa; padding: 20px; border-radius: 20px; margin-bottom: 30px; text-align: center; border-left: 5px solid #ffdf00; }

    .opcoes { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin-bottom: 30px; }
    .opcao { background: white; border: 2px solid #dee2e6; border-radius: 15px; padding: 15px; display: flex; align-items: center; gap: 15px; cursor: pointer; transition: all 0.3s; }
    .opcao:hover { transform: translateY(-3px); border-color: #ffdf00; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
    .opcao.expulsa { opacity: 0.3; pointer-events: none; text-decoration: line-through; background: #ccc; }
    .letra { width: 45px; height: 45px; background: linear-gradient(135deg, #ffdf00, #ffc107); border-radius: 12px; display: flex; align-items: center; justify-content: center; font-weight: 800; font-size: 1.1rem; color: #002776; }
    .texto-opcao { flex: 1; font-size: 0.95rem; color: #333; }

    .opcao.correct { background: #4caf50; animation: pisca 0.5s 3; }
    .opcao.correct .letra, .opcao.correct .texto-opcao { color: white; }
    @keyframes pisca { 0%,100%{background:#4caf50} 50%{background:#81c784} }

    .opcao.wrong { background: #f44336; animation: treme 0.3s; }
    .opcao.wrong .letra, .opcao.wrong .texto-opcao { color: white; }
    @keyframes treme { 0%,100%{transform:translateX(0)} 25%{transform:translateX(-5px)} 75%{transform:translateX(5px)} }

    .recursos { display: flex; justify-content: center; gap: 15px; margin-bottom: 25px; flex-wrap: wrap; }
    .btn-recurso { background: #002776; border: none; border-radius: 50px; padding: 10px 20px; color: #ffdf00; font-weight: bold; cursor: pointer; transition: all 0.3s; font-size: 0.9rem; }
    .btn-recurso:hover:not(:disabled) { transform: translateY(-2px); background: #003399; }
    .btn-recurso:disabled { opacity: 0.5; cursor: not-allowed; }

    .feedback { background: #f0f0f0; padding: 15px; border-radius: 15px; margin-bottom: 25px; text-align: center; border-left: 5px solid #ffdf00; }

    .btn { display: block; width: 100%; margin-bottom: 10px; background: linear-gradient(135deg, #ffdf00, #ffc107); border: none; padding: 14px; border-radius: 50px; font-size: 1rem; font-weight: bold; cursor: pointer; }
    .btn:disabled { opacity: 0.5; }
    .btn-desistir { background: #666; color: white; }
    .btn-reiniciar { background: #6c757d; color: white; }

    .footer {
        background: linear-gradient(135deg, #1a1a2e, #16213e);
        padding: 20px;
        text-align: center;
        border-top: 2px solid #ffdf00;
    }
    .footer p { font-size: 11px; color: #aaa; margin: 5px 0; }
    .footer a { color: #ffdf00; text-decoration: none; cursor: pointer; }
    .footer a:hover { color: #ffc107; text-decoration: underline; }
    .footer .versao { color: #ffdf00; font-weight: bold; background: rgba(255,223,0,0.1); display: inline-block; padding: 2px 10px; border-radius: 20px; font-size: 10px; }

    /* MODAIS */
    .modal-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.95);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 2000;
        animation: fadeIn 0.3s;
    }
    .modal-content {
        background: white;
        border-radius: 40px;
        max-width: 600px;
        width: 90%;
        max-height: 80vh;
        overflow-y: auto;
        padding: 30px;
        position: relative;
        animation: slideUp 0.3s;
    }
    @keyframes slideUp { from { transform: translateY(50px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
    .modal-content h2 { color: #002776; border-left: 4px solid #ffdf00; padding-left: 15px; margin-bottom: 20px; }
    .modal-content h3 { color: #009c3b; margin: 20px 0 10px; }
    .modal-content p { color: #333; line-height: 1.6; margin-bottom: 10px; }
    .close-modal { position: absolute; top: 15px; right: 20px; font-size: 28px; cursor: pointer; color: #999; }
    .close-modal:hover { color: #f44336; }
    .modal-btn { background: linear-gradient(135deg, #ffdf00, #ffc107); border: none; padding: 10px 20px; border-radius: 30px; font-weight: bold; cursor: pointer; margin-top: 20px; }

    /* MODAIS DO JOGO */
    .modal-var, .modal-juiz, .modal-trofeu {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.95);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 1000;
        animation: fadeIn 0.3s;
    }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

    .var-box {
        background: linear-gradient(135deg, #009c3b, #002776);
        border-radius: 60px;
        padding: 40px;
        max-width: 500px;
        width: 90%;
        text-align: center;
        border: 4px solid #ffdf00;
        animation: varPop 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
    }
    @keyframes varPop { 0% { transform: scale(0.2) rotate(-180deg); opacity: 0; } 50% { transform: scale(1.1) rotate(5deg); } 100% { transform: scale(1) rotate(0); opacity: 1; } }
    .var-box h2 { color: #ffdf00; margin-bottom: 15px; font-size: 1.8rem; }
    .var-bola { font-size: 3rem; margin: 10px 0; animation: giraBola 1s linear infinite; }
    @keyframes giraBola { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    .var-tempo { font-size: 3rem; color: #ffdf00; margin: 20px; background: rgba(0,0,0,0.5); display: inline-block; padding: 10px 25px; border-radius: 30px; animation: pulseTempo 1s infinite; }
    @keyframes pulseTempo { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }
    .var-scan { width: 100%; height: 3px; background: linear-gradient(90deg, transparent, #ffdf00, transparent); margin: 20px 0; animation: scan 1s linear infinite; }
    @keyframes scan { 0% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }
    .var-dica { font-size: 1.2rem; color: #ffdf00; margin: 20px; padding: 15px; background: rgba(0,0,0,0.4); border-radius: 30px; animation: revelaDica 0.5s ease-out; }
    @keyframes revelaDica { from { opacity: 0; transform: scale(0.8); letter-spacing: 5px; } to { opacity: 1; transform: scale(1); letter-spacing: normal; } }
    .fechar-var { background: #ffdf00; border: none; padding: 12px 35px; border-radius: 50px; font-weight: bold; cursor: pointer; margin-top: 15px; }

    .cartao-box {
        background: linear-gradient(135deg, #1a1a2e, #16213e);
        border-radius: 30px;
        padding: 40px;
        text-align: center;
        border: 4px solid #ffdf00;
        animation: cartaoEntrada 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
    }
    @keyframes cartaoEntrada { 0% { transform: scale(0.2) rotate(-10deg) translateY(-100px); opacity: 0; } 60% { transform: scale(1.1) rotate(2deg); } 100% { transform: scale(1) rotate(0) translateY(0); opacity: 1; } }
    .cartao-titulo { font-size: 1.5rem; font-weight: bold; color: white; text-transform: uppercase; letter-spacing: 3px; margin-bottom: 20px; }
    .cartoes { display: flex; justify-content: center; gap: 30px; margin: 20px 0; }
    .cartao { width: 120px; padding: 20px; border-radius: 15px; text-align: center; animation: cartaoAparece 0.4s ease-out forwards; opacity: 0; transform: scale(0); }
    .cartao:nth-child(1) { animation-delay: 0.2s; }
    .cartao:nth-child(2) { animation-delay: 0.4s; }
    @keyframes cartaoAparece { 0% { opacity: 0; transform: scale(0) rotate(-180deg); } 100% { opacity: 1; transform: scale(1) rotate(0); } }
    .cartao-amarelo { background: #ffc107; border: 3px solid #ff8f00; }
    .cartao-vermelho { background: #f44336; border: 3px solid #c62828; }
    .cartao-numero { font-size: 4rem; font-weight: 800; color: #1a1a2e; }
    .cartao-legenda { font-size: 0.8rem; color: #1a1a2e; font-weight: bold; margin-top: 10px; }
    .cartao-mensagem { color: white; font-size: 1rem; margin: 20px 0; }
    .fechar-juiz { background: #ffdf00; border: none; padding: 10px 30px; border-radius: 50px; font-weight: bold; cursor: pointer; margin-top: 15px; }

    .trofeu-box {
        background: linear-gradient(135deg, #009c3b, #002776);
        border-radius: 60px;
        padding: 50px;
        max-width: 500px;
        width: 90%;
        text-align: center;
        border: 4px solid #ffdf00;
        animation: trofeuPop 0.6s ease-out;
    }
    @keyframes trofeuPop { 0% { transform: scale(0.2) rotate(-180deg); opacity: 0; } 70% { transform: scale(1.1) rotate(5deg); } 100% { transform: scale(1) rotate(0); opacity: 1; } }
    .trofeu-icon { font-size: 5rem; margin: 20px; animation: trofeuBrilha 1s infinite; }
    @keyframes trofeuBrilha { 0%, 100% { text-shadow: 0 0 0px #ffdf00; transform: scale(1); } 50% { text-shadow: 0 0 30px #ffdf00; transform: scale(1.1); } }
    .trofeu-box h2 { color: #ffdf00; font-size: 2rem; }
    .trofeu-box p { color: white; font-size: 1.2rem; margin: 15px; }

    @media (max-width: 800px) {
        .ad-top .adsbygoogle { width: 320px; height: 100px; }
        .ad-bottom .adsbygoogle { width: 320px; height: 100px; }
    }
    @media (max-width: 600px) {
        .opcoes { grid-template-columns: 1fr; }
        .pergunta { font-size: 1rem; }
        .premio { font-size: 1.3rem; }
        .recursos { gap: 10px; }
        .btn-recurso { padding: 8px 12px; font-size: 0.75rem; }
        .cartao { width: 80px; padding: 12px; }
        .cartao-numero { font-size: 2rem; }
    }
</style>
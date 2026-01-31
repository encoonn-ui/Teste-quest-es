<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulado 80/20 - Direito Administrativo</title>
    <style>
        :root {
            --primary-color: #2c3e50; /* Azul Petróleo Sóbrio */
            --accent-color: #3498db; /* Azul Claro para destaques */
            --success-color: #27ae60; /* Verde Suave */
            --error-color: #c0392b; /* Vermelho Suave */
            --bg-color: #f4f6f7;
            --card-bg: #ffffff;
            --text-color: #333333;
            --text-secondary: #7f8c8d;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background-color: var(--card-bg);
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 700px;
            overflow: hidden;
            position: relative;
        }

        /* Header */
        header {
            background-color: var(--primary-color);
            color: white;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 1.5rem;
            margin-bottom: 5px;
        }

        header p {
            font-size: 0.9rem;
            opacity: 0.8;
        }

        /* Content Areas */
        .screen {
            padding: 30px;
            display: none; /* Hidden by default */
            animation: fadeIn 0.4s ease-in-out;
        }

        .screen.active {
            display: block;
        }

        /* Start Screen */
        .start-content {
            text-align: center;
        }

        .start-content h2 {
            margin-bottom: 20px;
            color: var(--primary-color);
        }

        .btn {
            background-color: var(--accent-color);
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 1rem;
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.3s;
            width: 100%;
            max-width: 250px;
            margin-top: 20px;
        }

        .btn:hover {
            background-color: #2980b9;
        }

        /* Quiz Screen */
        .progress-bar {
            width: 100%;
            height: 6px;
            background-color: #eee;
            margin-bottom: 20px;
            border-radius: 3px;
        }

        .progress-fill {
            height: 100%;
            background-color: var(--accent-color);
            width: 0%;
            transition: width 0.3s ease;
            border-radius: 3px;
        }

        .question-meta {
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 10px;
            font-weight: bold;
        }

        .question-text {
            font-size: 1.2rem;
            margin-bottom: 25px;
            line-height: 1.5;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option {
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            font-size: 1rem;
        }

        .option:hover:not(.disabled) {
            border-color: var(--accent-color);
            background-color: #f0f8ff;
        }

        .option.correct {
            border-color: var(--success-color);
            background-color: rgba(39, 174, 96, 0.1);
            color: var(--success-color);
            font-weight: bold;
        }

        .option.wrong {
            border-color: var(--error-color);
            background-color: rgba(192, 57, 43, 0.1);
            color: var(--error-color);
        }

        .option.disabled {
            cursor: default;
            pointer-events: none;
        }

        /* Feedback Section */
        .feedback-section {
            margin-top: 25px;
            padding: 20px;
            background-color: #f8f9fa;
            border-left: 5px solid var(--accent-color);
            border-radius: 4px;
            display: none; /* Hidden initially */
        }

        .feedback-section h3 {
            font-size: 1rem;
            margin-bottom: 10px;
            color: var(--primary-color);
        }

        .feedback-text {
            font-size: 0.95rem;
            line-height: 1.5;
            color: #555;
        }

        .next-btn-container {
            margin-top: 20px;
            text-align: right;
            display: none;
        }

        /* Result Screen */
        .result-content {
            text-align: center;
        }

        .score-display {
            font-size: 3rem;
            font-weight: bold;
            color: var(--primary-color);
            margin: 20px 0;
        }

        .motivational-msg {
            font-size: 1.1rem;
            margin-bottom: 30px;
            color: var(--text-secondary);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Responsividade */
        @media (max-width: 480px) {
            header h1 { font-size: 1.2rem; }
            .screen { padding: 20px; }
            .question-text { font-size: 1.1rem; }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Foco Total: Adm. Pública</h1>
        <p>Bancas IBADE / IDECAN (Top Tópicos)</p>
    </header>

    <div id="start-screen" class="screen active">
        <div class="start-content">
            <h2>Simulado Estratégico</h2>
            <p>Este simulado contém 10 questões focadas no Princípio de Pareto (80/20) sobre Poderes Administrativos e Conceitos Básicos.</p>
            <br>
            <ul style="text-align: left; display: inline-block; color: #555;">
                <li>✅ Poder de Polícia (Atributos e Ciclos)</li>
                <li>✅ Poder Hierárquico vs. Disciplinar</li>
                <li>✅ Vinculação vs. Discricionariedade</li>
            </ul>
            <br>
            <button class="btn" onclick="startQuiz()">Iniciar Simulado</button>
        </div>
    </div>

    <div id="quiz-screen" class="screen">
        <div class="progress-bar">
            <div id="progress-fill" class="progress-fill"></div>
        </div>
        <div class="question-meta">Questão <span id="current-q-num">1</span> de 10</div>
        
        <div id="question-text" class="question-text">
            </div>

        <div id="options-container" class="options-container">
            </div>

        <div id="feedback-section" class="feedback-section">
            <h3>Explicação Detalhada:</h3>
            <p id="explanation-text" class="feedback-text"></p>
        </div>

        <div id="next-btn-container" class="next-btn-container">
            <button class="btn" onclick="nextQuestion()">Próxima Questão</button>
        </div>
    </div>

    <div id="result-screen" class="screen">
        <div class="result-content">
            <h2>Resultado Final</h2>
            <div id="final-score" class="score-display">0%</div>
            <p id="motivational-msg" class="motivational-msg"></p>
            <button class="btn" onclick="restartQuiz()">Refazer Simulado</button>
        </div>
    </div>
</div>

<script>
    // Banco de Questões (Baseado no perfil IBADE/IDECAN - Pareto 80/20)
    const questions = [
        {
            text: "No que tange aos Poderes Administrativos, a prerrogativa que a Administração Pública possui de restringir, frenar ou condicionar o uso e gozo de bens, atividades e direitos individuais em benefício da coletividade, refere-se ao Poder:",
            options: [
                "Hierárquico.",
                "Disciplinar.",
                "De Polícia.",
                "Regulamentar."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: Poder de Polícia.</strong><br>Essa é a definição clássica (Conceito de Hely Lopes Meirelles). O Poder de Polícia é o único que incide sobre bens, direitos e atividades de <strong>particulares</strong> em prol do interesse público. <br><em>Dica:</em> Poder Disciplinar pune vínculos internos (servidores/contratados). Poder de Polícia restringe particulares em geral."
        },
        {
            text: "A administração pública, ao verificar que um ato administrativo contém vício de legalidade insanável, deve anulá-lo. Já quando o ato é legal, mas não é mais conveniente ou oportuno, ela pode revogá-lo. Essa capacidade de rever seus próprios atos decorre do princípio da:",
            options: [
                "Autotutela.",
                "Especialidade.",
                "Continuidade.",
                "Hierarquia."
            ],
            correct: 0,
            explanation: "<strong>Gabarito: Autotutela.</strong><br>A Súmula 473 do STF consagra a Autotutela: a Administração pode anular seus próprios atos, quando eivados de vícios que os tornam ilegais, ou revogá-los, por motivo de conveniência ou oportunidade."
        },
        {
            text: "Sobre os atributos do Poder de Polícia, a característica que permite à Administração Pública executar diretamente as medidas de polícia, sem necessidade de prévia autorização judicial, denomina-se:",
            options: [
                "Discricionariedade.",
                "Coercibilidade.",
                "Autoexecutoriedade.",
                "Presunção de Legitimidade."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: Autoexecutoriedade.</strong><br>As bancas amam diferenciar os atributos:<br>1. <strong>Autoexecutoriedade:</strong> Agir sem precisar do juiz (ex: apreender mercadoria estragada).<br>2. <strong>Coercibilidade:</strong> Uso da força/imposição.<br>3. <strong>Discricionariedade:</strong> Margem de escolha."
        },
        {
            text: "Um servidor público cometeu uma infração funcional prevista no estatuto. A autoridade competente aplicou a devida punição após o processo administrativo. Tal ato é uma manifestação do Poder:",
            options: [
                "Hierárquico.",
                "De Polícia.",
                "Disciplinar.",
                "Vinculado."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: Disciplinar.</strong><br>Cuidado com a pegadinha! O Poder Hierárquico <em>organiza e fiscaliza</em>, mas quem <strong>PUNE</strong> é o Poder Disciplinar. O Poder Disciplinar decorre do Hierárquico, mas a punição em si é atributo disciplinar. Lembre-se: Punição de vínculo interno = Poder Disciplinar."
        },
        {
            text: "O ato administrativo de delegação de competência é uma expressão clara do Poder:",
            options: [
                "Disciplinar.",
                "Normativo.",
                "Hierárquico.",
                "De Polícia."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: Hierárquico.</strong><br>O Poder Hierárquico tem como faculdades: dar ordens, fiscalizar, <strong>delegar</strong> e avocar competências. A delegação transfere a execução (não a titularidade) para um subordinado ou órgão de mesma hierarquia (quando não há subordinação)."
        },
        {
            text: "Quando a lei não deixa margem de liberdade para o administrador público, determinando exatamente como ele deve agir diante de uma situação concreta, diz-se que estamos diante de um poder:",
            options: [
                "Discricionário.",
                "Vinculado.",
                "Arbitrário.",
                "Normativo."
            ],
            correct: 1,
            explanation: "<strong>Gabarito: Vinculado.</strong><br>No Poder Vinculado, a lei diz 'se acontecer X, faça Y'. Não há análise de conveniência e oportunidade (mérito administrativo). Exemplo: Aposentadoria compulsória aos 75 anos. O gestor não 'escolhe' se aposenta ou não, ele é obrigado."
        },
        {
            text: "O abuso de poder é um gênero que possui duas espécies. Quando o agente atua fora dos limites de sua competência, diz-se que houve:",
            options: [
                "Desvio de Finalidade.",
                "Excesso de Poder.",
                "Omissão Administrativa.",
                "Prevaricação."
            ],
            correct: 1,
            explanation: "<strong>Gabarito: Excesso de Poder.</strong><br>Macete para não esquecer:<br>- <strong>Excesso</strong> de Poder = Vício na <strong>Competência</strong> (agiu onde não podia).<br>- <strong>Desvio</strong> de Poder (ou Finalidade) = Vício na <strong>Finalidade</strong> (agiu visando interesse privado ou diverso do público)."
        },
        {
            text: "A licença para construir e a autorização para uso de bem público são atos administrativos que decorrem do Poder de Polícia. A principal diferença é que a licença é um ato ________ e a autorização é um ato ________.",
            options: [
                "Discricionário / Vinculado",
                "Vinculado / Discricionário",
                "Precário / Definitivo",
                "Normativo / Negocial"
            ],
            correct: 1,
            explanation: "<strong>Gabarito: Vinculado / Discricionário.</strong><br>Clássica questão IBADE/IDECAN.<br>- <strong>Licença:</strong> Direito subjetivo do cidadão. Se cumprir os requisitos, a adm TEM que dar (Vinculado).<br>- <strong>Autorização:</strong> Interesse predominante do particular, mas a adm dá se quiser (Discricionário e Precário)."
        },
        {
            text: "No exercício do Poder Regulamentar, o Chefe do Poder Executivo pode expedir decretos para:",
            options: [
                "Inovar na ordem jurídica, criando novos direitos.",
                "Alterar a lei para melhor adequá-la à realidade.",
                "Fiel execução da lei, detalhando sua aplicação.",
                "Criar órgãos públicos e aumentar despesas."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: Fiel execução da lei.</strong><br>O Poder Regulamentar é <strong>secundário</strong>. Ele não pode inovar na ordem jurídica (criar obrigações que a lei não criou). Ele serve para <em>explicar</em> como a lei será cumprida (Decreto de Execução)."
        },
        {
            text: "Considere que a Administração Pública aplicou uma multa a um restaurante por condições sanitárias inadequadas. Neste caso, a multa é uma sanção decorrente do Poder:",
            options: [
                "Disciplinar.",
                "Hierárquico.",
                "De Polícia.",
                "Normativo."
            ],
            correct: 2,
            explanation: "<strong>Gabarito: De Polícia.</strong><br>O restaurante é um particular sem vínculo funcional com a administração. Logo, a fiscalização sanitária (ANVISA, por exemplo) é exercício do Poder de Polícia. Se fosse um funcionário do restaurante público sendo punido, seria Disciplinar."
        }
    ];

    // Variáveis de Estado
    let currentQuestionIndex = 0;
    let score = 0;
    let isAnswered = false;

    // Elementos do DOM
    const startScreen = document.getElementById('start-screen');
    const quizScreen = document.getElementById('quiz-screen');
    const resultScreen = document.getElementById('result-screen');
    const questionText = document.getElementById('question-text');
    const optionsContainer = document.getElementById('options-container');
    const currentQNum = document.getElementById('current-q-num');
    const progressFill = document.getElementById('progress-fill');
    const feedbackSection = document.getElementById('feedback-section');
    const explanationText = document.getElementById('explanation-text');
    const nextBtnContainer = document.getElementById('next-btn-container');
    const finalScore = document.getElementById('final-score');
    const motivationalMsg = document.getElementById('motivational-msg');

    // Funções
    function startQuiz() {
        startScreen.classList.remove('active');
        quizScreen.classList.add('active');
        currentQuestionIndex = 0;
        score = 0;
        loadQuestion();
    }

    function loadQuestion() {
        isAnswered = false;
        feedbackSection.style.display = 'none';
        nextBtnContainer.style.display = 'none';
        
        const q = questions[currentQuestionIndex];
        
        // Atualizar textos e progresso
        questionText.textContent = q.text;
        currentQNum.textContent = currentQuestionIndex + 1;
        const progress = ((currentQuestionIndex) / questions.length) * 100;
        progressFill.style.width = `${progress}%`;

        // Gerar opções
        optionsContainer.innerHTML = '';
        q.options.forEach((opt, index) => {
            const btn = document.createElement('div');
            btn.className = 'option';
            btn.textContent = opt;
            btn.onclick = () => checkAnswer(index, btn);
            optionsContainer.appendChild(btn);
        });
    }

    function checkAnswer(selectedIndex, selectedElement) {
        if (isAnswered) return;
        isAnswered = true;

        const q = questions[currentQuestionIndex];
        const options = document.querySelectorAll('.option');

        // Desabilitar cliques
        options.forEach(opt => opt.classList.add('disabled'));

        // Verificar resposta
        if (selectedIndex === q.correct) {
            selectedElement.classList.add('correct');
            score++;
        } else {
            selectedElement.classList.add('wrong');
            // Mostrar a correta
            options[q.correct].classList.add('correct');
        }

        // Mostrar explicação e botão próximo
        explanationText.innerHTML = q.explanation;
        feedbackSection.style.display = 'block';
        nextBtnContainer.style.display = 'block';
        
        // Scroll suave para a explicação
        feedbackSection.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    function nextQuestion() {
        currentQuestionIndex++;
        if (currentQuestionIndex < questions.length) {
            loadQuestion();
        } else {
            showResult();
        }
    }

    function showResult() {
        quizScreen.classList.remove('active');
        resultScreen.classList.add('active');

        const percentage = Math.round((score / questions.length) * 100);
        finalScore.textContent = `${percentage}%`;

        // Mensagem motivacional baseada no desempenho
        if (percentage === 100) {
            motivationalMsg.textContent = "Excelente! Você dominou os conceitos. Está pronto para gabaritar Direito Administrativo!";
        } else if (percentage >= 80) {
            motivationalMsg.textContent = "Muito bom! Você está no caminho certo para a aprovação (dentro do Pareto 80/20!).";
        } else if (percentage >= 60) {
            motivationalMsg.textContent = "Bom resultado, mas atenção aos detalhes. Revise os comentários das questões erradas.";
        } else {
            motivationalMsg.textContent = "Não desanime. O erro faz parte do aprendizado. Refaça o teste e foque nas explicações!";
        }
    }

    function restartQuiz() {
        resultScreen.classList.remove('active');
        startScreen.classList.add('active');
    }
</script>

</body>
</html>

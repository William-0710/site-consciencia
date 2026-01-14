# Site Consciência

Site institucional desenvolvido para divulgação de serviços e informações.

## 🚀 Tecnologias
- HTML
- CSS
- JavaScript

<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- SEO Meta Tags -->
    <title>ConsciêncIA – Agência de Inteligência Artificial</title>
    <meta name="description" content="Automatize processos, aumente vendas e economize tempo com Inteligência Artificial. Descubra como a ConsciêncIA pode transformar seu negócio.">
    <meta name="keywords" content="Inteligência Artificial, Automação, Sites Inteligentes, Chatbots, IA para negócios, Aumentar Vendas, Reduzir Custos">
    <meta name="author" content="ConsciêncIA">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Roboto:wght@300;400;700&display=swap" rel="stylesheet">

    <!-- Custom Styles -->
    <style>
        :root {
            --bg-primary: #0a031a;
            --bg-secondary: #1a0a3a;
            --color-primary: #a855f7; /* Roxo principal */
            --color-secondary: #6366f1; /* Roxo/Azul secundário */
            --color-neon-blue: #0ea5e9;
            --color-neon-green: #22c55e;
            --text-primary: #e2e8f0;
            --text-secondary: #94a3b8;
            --border-color: rgba(168, 85, 247, 0.3);
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-primary);
            font-family: 'Roboto', sans-serif;
            overflow-x: hidden;
        }

        h1, h2, h3, h4, h5, h6, .font-tech {
            font-family: 'Orbitron', sans-serif;
        }

        #particles-js {
            position: fixed;
            width: 100%;
            height: 100%;
            z-index: 0;
            top: 0;
            left: 0;
        }

        main, footer {
            position: relative;
            z-index: 1;
        }
        
        header.solid-header {
             background-color: rgba(10, 3, 26, 0.8);
             backdrop-filter: blur(10px);
             -webkit-backdrop-filter: blur(10px);
             border-bottom: 1px solid var(--border-color);
             position: fixed;
             top: 0;
             left: 0;
             width: 100%;
             z-index: 50;
        }

        .glass-effect {
            background: rgba(26, 10, 58, 0.4);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid var(--border-color);
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 5px var(--color-primary), 0 0 10px var(--color-primary); }
            50% { transform: scale(1.03); box-shadow: 0 0 15px var(--color-primary), 0 0 30px var(--color-primary); }
        }

        .btn-primary {
            background-color: var(--color-primary);
            color: white;
            transition: all 0.3s ease;
        }
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 0 10px var(--color-primary), 0 0 20px var(--color-primary);
        }
        .btn-primary.pulsing {
            animation: pulse 2.5s infinite;
        }
        
        .nav-link.active {
            color: var(--color-primary);
            text-shadow: 0 0 5px var(--color-primary);
        }

        .fade-in-section {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease-out, transform 0.6s ease-out;
        }
        .fade-in-section.is-visible {
            opacity: 1;
            transform: translateY(0);
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-primary); }
        ::-webkit-scrollbar-thumb { background-color: var(--color-primary); border-radius: 10px; border: 2px solid var(--bg-primary); }

        .chat-option-button {
             background-color: var(--bg-secondary);
             border: 1px solid var(--border-color);
        }
        .chat-option-button:hover {
            border-color: var(--color-primary);
            color: var(--color-primary);
        }

        .interactive-card {
            transform-style: preserve-3d;
            transition: transform 0.4s ease-out;
        }
        .interactive-card:hover {
            transform: perspective(1000px) rotateX(5deg) rotateY(-5deg) scale(1.02);
        }

        .icon-glow:hover svg {
             filter: drop-shadow(0 0 8px var(--color-primary));
             transform: scale(1.1);
             transition: all 0.3s ease;
        }

        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(5px);
            z-index: 100;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1rem;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.3s ease, visibility 0.3s ease;
        }
        .modal-overlay.visible {
            opacity: 1;
            visibility: visible;
        }
        .gallery-thumbnail {
            cursor: pointer;
            border: 2px solid transparent;
            transition: border-color 0.3s ease;
            opacity: 0.6;
        }
        .gallery-thumbnail:hover, .gallery-thumbnail.active {
            border-color: var(--color-primary);
            opacity: 1;
        }
    </style>
</head>

<body class="antialiased">
    <div id="particles-js"></div>

    <header class="solid-header">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#home"><img src="logo_ia.png" alt="Logo ConsciêncIA" class="h-14 w-auto"></a>
            <div class="hidden md:flex space-x-8 items-center">
                <a href="#home" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Início</a>
                <a href="#sobre" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Sobre</a>
                <a href="#servicos" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Serviços</a>
                <a href="#portfolio" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Portfólio</a>
                <a href="#blog" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Blog</a>
                <a href="#contato" class="nav-link text-gray-300 hover:text-purple-400 transition duration-300">Contato</a>
            </div>
            <button id="mobile-menu-button" class="md:hidden text-white"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg></button>
        </nav>
        <div id="mobile-menu" class="hidden md:hidden bg-black bg-opacity-50">
            <a href="#home" class="block py-2 px-6 hover:bg-purple-900 transition">Início</a>
            <a href="#sobre" class="block py-2 px-6 hover:bg-purple-900 transition">Sobre</a>
            <a href="#servicos" class="block py-2 px-6 hover:bg-purple-900 transition">Serviços</a>
            <a href="#portfolio" class="block py-2 px-6 hover:bg-purple-900 transition">Portfólio</a>
            <a href="#blog" class="block py-2 px-6 hover:bg-purple-900 transition">Blog</a>
            <a href="#contato" class="block py-2 px-6 hover:bg-purple-900 transition">Contato</a>
        </div>
    </header>

    <main>
        <section id="home" class="page-section min-h-screen flex items-center pt-24 pb-12">
            <div class="container mx-auto px-6 text-center">
                <h1 class="text-4xl md:text-6xl font-bold font-tech tracking-wider leading-tight mb-4">
                    Automatize processos, <span class="text-purple-400">aumente vendas</span> e economize tempo com Inteligência Artificial.
                </h1>
                <p class="text-lg md:text-xl max-w-3xl mx-auto text-text-secondary mb-8">
                    Criamos soluções de IA sob medida que transformam sua operação, reduzem custos e impulsionam seu faturamento de forma inteligente.
                </p>
                <button id="open-chatbot-cta" class="btn-primary pulsing font-bold py-3 px-8 rounded-lg uppercase tracking-wider text-sm font-tech">
                    Solicitar demonstração gratuita
                </button>
                <div class="mt-20 grid grid-cols-2 md:grid-cols-4 gap-8 max-w-4xl mx-auto">
                    <div class="text-center icon-glow"><div class="mx-auto bg-purple-900 bg-opacity-50 rounded-full h-16 w-16 flex items-center justify-center mb-3 border border-purple-600"><svg class="w-8 h-8 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M12 6V4m0 16v-2M8 12a4 4 0 118 0 4 4 0 01-8 0z"></path></svg></div><h3 class="font-semibold font-tech">IA Aplicada</h3></div>
                    <div class="text-center icon-glow"><div class="mx-auto bg-purple-900 bg-opacity-50 rounded-full h-16 w-16 flex items-center justify-center mb-3 border border-purple-600"><svg class="w-8 h-8 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg></div><h3 class="font-semibold font-tech">Sites Modernos</h3></div>
                    <div class="text-center icon-glow"><div class="mx-auto bg-purple-900 bg-opacity-50 rounded-full h-16 w-16 flex items-center justify-center mb-3 border border-purple-600"><svg class="w-8 h-8 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path></svg></div><h3 class="font-semibold font-tech">Aumento de Lucro</h3></div>
                    <div class="text-center icon-glow"><div class="mx-auto bg-purple-900 bg-opacity-50 rounded-full h-16 w-16 flex items-center justify-center mb-3 border border-purple-600"><svg class="w-8 h-8 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg></div><h3 class="font-semibold font-tech">Eficiência</h3></div>
                </div>
            </div>
        </section>

        <section id="sobre" class="page-section py-24 fade-in-section">
            <div class="container mx-auto px-6">
                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div>
                        <h2 class="text-4xl font-bold font-tech mb-6">Por que escolher a <span class="text-purple-400">ConsciêncIA?</span></h2>
                        <p class="text-lg text-text-secondary leading-relaxed mb-8">Nossa missão é tornar a IA uma ferramenta prática e rentável para empresas de todos os portes. Unimos a automação inteligente à criação de sites que convertem para entregar uma solução completa de crescimento.</p>
                        <ul class="space-y-4 text-text-secondary">
                            <li class="flex items-start"><svg class="w-6 h-6 text-green-400 mr-3 mt-1 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg><span><b>Foco em Lucro:</b> Criamos tecnologia que gera resultados financeiros, não apenas automação.</span></li>
                            <li class="flex items-start"><svg class="w-6 h-6 text-green-400 mr-3 mt-1 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg><span><b>Transparência Total:</b> Você acompanha cada etapa e entende o valor do seu investimento.</span></li>
                            <li class="flex items-start"><svg class="w-6 h-6 text-green-400 mr-3 mt-1 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg><span><b>Soluções Escaláveis:</b> Nossas automações crescem junto com o seu negócio.</span></li>
                        </ul>
                    </div>
                    <div class="glass-effect p-8 rounded-xl interactive-card">
                       <h3 class="text-2xl font-bold font-tech text-purple-400 mb-4">Nosso Diferencial</h3>
                       <p class="text-text-secondary">Somos a única agência que integra a otimização de processos com IA à criação de uma presença digital de alta performance. O resultado é uma máquina de crescimento que trabalha para você 24/7.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- NOVA SEÇÃO DE DIAGNÓSTICO IA -->
        <section id="diagnostico-ia" class="page-section py-24 fade-in-section">
            <div class="container mx-auto px-6 text-center">
                <h2 class="text-4xl font-bold font-tech mb-6">Diagnóstico Rápido com <span class="text-purple-400">IA</span></h2>
                <p class="text-lg text-text-secondary max-w-3xl mx-auto mb-8">
                    Descreva o principal gargalo que impede seu negócio de crescer hoje. Nossa IA analisará sua dor e sugerirá uma solução sob medida.
                </p>
                <div class="max-w-2xl mx-auto glass-effect p-8 rounded-xl">
                    <textarea id="problema-usuario" class="w-full h-32 bg-purple-900/30 border border-purple-700 rounded-lg p-4 text-text-primary focus:outline-none focus:ring-2 focus:ring-purple-500 transition" placeholder="Ex: 'Perco muito tempo respondendo as mesmas perguntas no WhatsApp e acabo perdendo vendas.'"></textarea>
                    <button id="analisar-problema-btn" class="mt-6 btn-primary font-bold py-3 px-8 rounded-lg uppercase tracking-wider text-sm font-tech w-full">
                        Analisar meu Gargalo
                    </button>
                    <div id="resultado-ia" class="hidden mt-8 text-left bg-black/20 p-6 rounded-lg border border-purple-800">
                        <h3 class="font-tech text-xl text-purple-400 mb-4">Solução Recomendada:</h3>
                        <div id="loader-ia" class="hidden my-4 flex justify-center items-center">
                            <svg class="animate-spin h-8 w-8 text-purple-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                        </div>
                        <div id="conteudo-resultado-ia" class="text-text-secondary space-y-4"></div>
                    </div>
                </div>
            </div>
        </section>

        <section id="servicos" class="page-section py-24 bg-black bg-opacity-20 fade-in-section">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold font-tech text-center mb-16">Nossos <span class="text-purple-400">Serviços</span></h2>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="interactive-card glass-effect rounded-xl flex flex-col overflow-hidden h-full">
                        <div class="relative">
                            <img src="essencial_ia.png" alt="Ícone do plano Essencial" class="w-full h-64 object-cover">
                            <span class="absolute top-2 left-2 bg-black/50 text-white text-xs px-2 py-1 rounded-md">Plano Essencial</span>
                        </div>
                        <div class="p-8 flex flex-col flex-grow">
                            <div class="flex-grow">
                                <h3 class="text-2xl font-bold font-tech text-purple-400 mb-4 text-center">Essencial</h3>
                                <p class="text-text-secondary text-sm mb-6 text-center">Para iniciar sua jornada na automação e marcar uma presença online forte.</p>
                                <ul class="space-y-3 text-sm">
                                    <li>✓ Landing Page de Alta Conversão</li>
                                    <li>✓ Chatbot Básico para Site</li>
                                    <li>✓ Automação de 1 Tarefa Repetitiva</li>
                                </ul>
                            </div>
                            <button class="open-chatbot-cta mt-auto pt-6 block text-center bg-purple-500/50 text-white font-bold py-2 rounded-lg hover:bg-purple-500/80 transition w-full">Começar Agora</button>
                        </div>
                    </div>
                    <div class="interactive-card glass-effect rounded-xl flex flex-col border-2 border-purple-500 scale-105 overflow-hidden h-full">
                         <div class="relative">
                            <img src="avancado_ia.png" alt="Ícone do plano Avançado" class="w-full h-64 object-cover">
                            <span class="absolute top-2 left-2 bg-black/50 text-white text-xs px-2 py-1 rounded-md">Plano Avançado</span>
                        </div>
                        <div class="p-8 flex flex-col flex-grow">
                            <div class="flex-grow">
                                <h3 class="text-2xl font-bold font-tech text-purple-400 mb-4 text-center">Avançado</h3>
                                <p class="text-text-secondary text-sm mb-6 text-center">A solução completa para otimizar processos e capturar mais clientes.</p>
                                <ul class="space-y-3 text-sm">
                                    <li>✓ Site Institucional Inteligente (5 págs)</li>
                                    <li>✓ Chatbot para WhatsApp e Site</li>
                                    <li>✓ Integração com CRM</li>
                                    <li>✓ Dashboard de Resultados</li>
                                </ul>
                            </div>
                            <button class="open-chatbot-cta mt-auto pt-6 block text-center btn-primary font-bold py-2 rounded-lg transition w-full">Fale com um Especialista</button>
                        </div>
                    </div>
                    <div class="interactive-card glass-effect rounded-xl flex flex-col overflow-hidden h-full">
                        <div class="relative">
                            <img src="premium_ia.png" alt="Ícone do plano Premium" class="w-full h-64 object-cover">
                            <span class="absolute top-2 left-2 bg-black/50 text-white text-xs px-2 py-1 rounded-md">Plano Premium</span>
                        </div>
                        <div class="p-8 flex flex-col flex-grow">
                            <div class="flex-grow">
                                <h3 class="text-2xl font-bold font-tech text-purple-400 mb-4 text-center">Premium</h3>
                                <p class="text-text-secondary text-sm mb-6 text-center">Para empresas que buscam máxima performance e personalização.</p>
                                <ul class="space-y-3 text-sm">
                                    <li>✓ E-commerce com IA ou Plataforma Web</li>
                                    <li>✓ Automações Complexas e Múltiplas</li>
                                    <li>✓ Consultoria Estratégica Contínua</li>
                                </ul>
                            </div>
                            <button class="open-chatbot-cta mt-auto pt-6 block text-center bg-purple-500/50 text-white font-bold py-2 rounded-lg hover:bg-purple-500/80 transition w-full">Solicitar Contato</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- NOVA SEÇÃO DE PORTFÓLIO -->
        <section id="portfolio" class="page-section py-24 fade-in-section">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold font-tech text-center mb-16">Nosso <span class="text-purple-400">Portfólio</span></h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    
                    <!-- PROJETO 1: Bloco para copiar e colar -->
                    <div class="portfolio-card group relative rounded-lg overflow-hidden glass-effect cursor-pointer h-64 flex items-center justify-center"
                         data-title="PetMoretti"
                         data-description="Desenvolvemos um e-commerce completo para a PetMoretti, com um chatbot inteligente para agendamentos de banho e tosa e um sistema de recomendação de produtos, aumentando a fidelidade dos clientes."
                         data-images='["petmoretti.home.png", "petmoretti.servicos.png", "petmoretti.chatbot.png"]'>
                        <img src="logo.petmoretti.png" alt="E-commerce PetMoretti" class="max-h-full max-w-full object-contain p-6 transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 bg-black bg-opacity-70 flex flex-col items-center justify-center p-4 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                            <h3 class="text-xl font-bold font-tech text-purple-400 text-center">PetMoretti</h3>
                            <span class="mt-4 bg-purple-500 text-white text-sm py-2 px-4 rounded-md">Ver mais</span>
                        </div>
                    </div>

                    <!-- PROJETO 2: Bloco para copiar e colar -->
                    <div class="portfolio-card group relative rounded-lg overflow-hidden glass-effect cursor-pointer h-64 flex items-center justify-center"
                         data-title="Barbearia JC"
                         data-description="Desenvolvemos um sistema de agendamento online para a Barbearia JC, com um chatbot para tirar dúvidas e confirmar horários, reduzindo o tempo gasto ao telefone e melhorando a organização."
                         data-images='["jc.home.png", "jc.agendamentos.png", "jc.chatbot.png"]'>
                        <img src="logo.barbeariajc.jpg" alt="Sistema de Agendamento Barbearia JC" class="max-h-full max-w-full object-contain p-6 transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 bg-black bg-opacity-70 flex flex-col items-center justify-center p-4 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                            <h3 class="text-xl font-bold font-tech text-purple-400 text-center">Barbearia JC</h3>
                             <span class="mt-4 bg-purple-500 text-white text-sm py-2 px-4 rounded-md">Ver mais</span>
                        </div>
                    </div>
                    
                    <!-- PROJETO 3: Bloco para copiar e colar -->
                     <div class="portfolio-card group relative rounded-lg overflow-hidden glass-effect cursor-pointer h-64 flex items-center justify-center"
                         data-title="DarkWolf Segurança"
                         data-description="Criamos um portal completo para a DarkWolf, uma escola de vigilância e segurança, incluindo área de membros para alunos, inscrições online e um chatbot para informações sobre cursos."
                         data-images='["darkwolf.home.png", "darkwolf.operacoes.png", "darkwolf.chatbot.png"]'>
                        <img src="logo.darkwolf.png" alt="Portal da Escola de Segurança DarkWolf" class="max-h-full max-w-full object-contain p-6 transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 bg-black bg-opacity-70 flex flex-col items-center justify-center p-4 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                            <h3 class="text-xl font-bold font-tech text-purple-400 text-center">DarkWolf Segurança</h3>
                            <span class="mt-4 bg-purple-500 text-white text-sm py-2 px-4 rounded-md">Ver mais</span>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <section id="blog" class="page-section py-24 bg-black bg-opacity-20 fade-in-section">
                 <div class="container mx-auto px-6">
                    <h2 class="text-4xl font-bold font-tech text-center mb-16">Nosso <span class="text-purple-400">Blog</span></h2>
                    <div class="grid md:grid-cols-3 gap-8">
                        <div class="blog-card glass-effect rounded-lg overflow-hidden group flex flex-col" data-title="Como automação com IA aumenta seu lucro" data-content="A automação com Inteligência Artificial não é mais uma promessa distante, mas uma realidade que está remodelando o cenário empresarial. Ao implementar soluções de IA, as empresas podem otimizar processos, reduzir custos e, mais importante, descobrir novas fontes de receita. A IA pode analisar grandes volumes de dados de vendas para identificar padrões de consumo, permitindo campanhas de marketing ultrassegmentadas e precificação dinâmica que maximiza a margem de lucro. Além disso, a automação de tarefas repetitivas libera a equipe para se concentrar em atividades estratégicas, impulsionando a inovação e o crescimento.">
                            <img src="lucro_ia.png" alt="Inteligência Artificial gerando gráficos de lucro" class="w-full h-48 object-cover">
                            <div class="p-6 flex flex-col flex-grow"><h3 class="font-bold font-tech mb-3 flex-grow">Como automação com IA aumenta seu lucro</h3><p class="text-sm text-text-secondary mb-4">Descubra como a IA pode otimizar processos e identificar novas fontes de receita.</p><button class="read-more-btn text-purple-400 font-semibold text-sm hover:underline self-start mt-auto">Ler mais &rarr;</button></div>
                        </div>
                        <div class="blog-card glass-effect rounded-lg overflow-hidden group flex flex-col" data-title="Por que sites inteligentes convertem mais" data-content="Um site tradicional funciona como um cartão de visitas digital estático. Um site inteligente, por outro lado, é um vendedor ativo e incansável. Utilizando IA, ele pode personalizar a experiência do usuário em tempo real, exibindo produtos e conteúdos relevantes com base no comportamento de navegação. Chatbots integrados oferecem suporte 24/7, qualificam leads e até mesmo concluem vendas. Além disso, a capacidade de coletar e analisar dados de interação permite uma otimização contínua da jornada do cliente, resultando em taxas de conversão significativamente mais altas e uma vantagem competitiva inegável.">
                            <img src="sites_ia.png" alt="Interface de um site moderno e inteligente" class="w-full h-48 object-cover">
                            <div class="p-6 flex flex-col flex-grow"><h3 class="font-bold font-tech mb-3 flex-grow">Por que sites inteligentes convertem mais</h3><p class="text-sm text-text-secondary mb-4">Entenda a diferença entre um site comum e um que usa IA para vender por você.</p><button class="read-more-btn text-purple-400 font-semibold text-sm hover:underline self-start mt-auto">Ler mais &rarr;</button></div>
                        </div>
                        <div class="blog-card glass-effect rounded-lg overflow-hidden group flex flex-col" data-title="5 automações que reduzem custos operacionais" data-content="A redução de custos operacionais é um objetivo constante. Em 2025, a IA será a principal ferramenta para alcançar essa meta.<br><br><strong>1. Atendimento ao Cliente:</strong> Chatbots resolvem até 80% das dúvidas comuns.<br><strong>2. Processamento de Documentos:</strong> A IA extrai e organiza dados de faturas e contratos.<br><strong>3. Gestão de Estoque Preditiva:</strong> Algoritmos preveem a demanda, evitando perdas.<br><strong>4. Relatórios Financeiros:</strong> A IA gera relatórios precisos em segundos.<br><strong>5. Triagem de Candidatos:</strong> A automação no RH filtra currículos e identifica os melhores talentos.">
                            <img src="reducao_ia.png" alt="Gráfico mostrando redução de custos operacionais" class="w-full h-48 object-cover">
                            <div class="p-6 flex flex-col flex-grow"><h3 class="font-bold font-tech mb-3 flex-grow">5 automações que reduzem custos operacionais</h3><p class="text-sm text-text-secondary mb-4">Veja exemplos práticos de como a automação pode economizar o dinheiro da sua empresa.</p><button class="read-more-btn text-purple-400 font-semibold text-sm hover:underline self-start mt-auto">Ler mais &rarr;</button></div>
                        </div>
                    </div>
                </div>
        </section>

        <section id="contato" class="page-section py-24 fade-in-section">
                 <div class="container mx-auto px-6 text-center">
                    <h2 class="text-4xl font-bold font-tech text-center mb-6">Fale com um <span class="text-purple-400">Especialista</span></h2>
                    <p class="text-lg text-text-secondary max-w-2xl mx-auto mb-10">
                        Estamos prontos para te ajudar a automatizar e inovar. Utilize nosso assistente virtual ou nos chame diretamente no WhatsApp para começar.
                    </p>
                    <a href="https://wa.me/5511971485986?text=Olá!%20Visitei%20o%20site%20da%20ConsciêncIA%20e%20gostaria%20de%20falar%20com%20um%20especialista." target="_blank" class="inline-block btn-primary pulsing font-bold py-3 px-8 rounded-lg uppercase tracking-wider text-sm font-tech">
                        Iniciar Conversa no WhatsApp
                    </a>
                </div>
        </section>

        <section id="politicas" class="page-section py-24 fade-in-section">
                 <div class="container mx-auto px-6 max-w-4xl">
                       <h2 class="text-4xl font-bold font-tech text-center mb-12"><span class="text-purple-400">Políticas</span> e Termos</h2>
                       <div class="glass-effect p-8 rounded-lg text-text-secondary space-y-4">
                        <h3 class="text-xl font-bold font-tech text-white">Política de Privacidade, Termos de Uso e LGPD</h3>
                        <p class="text-sm">Nesta seção, seriam detalhadas as políticas de privacidade da ConsciêncIA, os termos de uso dos nossos serviços e site, e nosso compromisso com a conformidade com a Lei Geral de Proteção de Dados (LGPD). Garantimos a transparência sobre como coletamos, usamos e protegemos os dados de nossos clientes e visitantes, assegurando seus direitos e a segurança de suas informações.</p>
                       </div>
                </div>
        </section>
    </main>

    <footer class="pt-12 pb-8 border-t border-purple-900 border-opacity-50">
        <div class="container mx-auto px-6 text-center text-text-secondary">
             <p>&copy; 2025 ConsciêncIA. Todos os direitos reservados.</p>
        </div>
    </footer>
    
    <a href="https://wa.me/5511971485986" target="_blank" class="fixed bottom-6 right-6 bg-green-500 rounded-full p-3 text-white shadow-lg hover:bg-green-600 transition z-40">
        <svg class="w-8 h-8" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91C2.13 13.66 2.59 15.36 3.45 16.86L2.05 22L7.31 20.62C8.75 21.41 10.36 21.82 12.04 21.82C17.5 21.82 21.95 17.37 21.95 11.91C21.95 9.27 20.92 6.83 19.05 4.96C17.18 3.09 14.74 2 12.04 2ZM9.15 6.44L8.31 6.63C7.92 6.72 7.59 6.91 7.33 7.17C7.07 7.43 6.71 7.9 6.71 8.6C6.71 9.3 7.04 9.93 7.16 10.12C7.28 10.31 7.8 11.26 8.76 12.16C10.33 13.61 10.89 13.88 11.45 14.11C11.89 14.3 12.16 14.28 12.42 14.2C12.79 14.09 13.59 13.63 13.84 13.03C14.09 12.43 14.09 11.96 14.01 11.84C13.93 11.72 13.73 11.66 13.48 11.53C13.23 11.41 12.22 10.91 12 10.82C11.78 10.73 11.64 10.69 11.5 10.94C11.36 11.19 10.92 11.75 10.78 11.91C10.64 12.07 10.5 12.09 10.25 11.98C10 11.86 9.25 11.61 8.31 10.76C7.57 10.1 7.07 9.26 6.94 9C6.81 8.74 6.95 8.62 7.07 8.5C7.18 8.39 7.31 8.24 7.44 8.1C7.57 7.96 7.62 7.87 7.72 7.72C7.82 7.57 7.78 7.45 7.74 7.35C7.69 7.25 7.26 6.24 7.07 5.84C6.88 5.44 6.69 5.51 6.55 5.5S6.26 5.49 6.07 5.49C5.88 5.49 5.61 5.55 5.37 5.8C5.13 6.05 4.69 6.49 4.69 7.56C4.69 8.63 5.17 9.61 5.31 9.8C5.45 9.99 6.22 11.23 7.55 12.35C8.36 12.99 8.94 13.31 9.38 13.51C9.97 13.77 10.46 13.91 10.87 13.91C11.1 13.91 11.31 13.89 11.51 13.85C11.91 13.75 12.92 13.2 13.23 12.31C13.54 11.42 13.54 10.68 13.46 10.52C13.38 10.36 13.18 10.3 12.83 10.15C12.48 10 11.64 9.58 11.4 9.48C11.16 9.38 11.02 9.44 10.89 9.69C10.76 9.94 10.27 10.55 10.13 10.73C9.99 10.91 9.85 10.93 9.6 10.81C9.35 10.7 8.71 10.49 8.01 9.83C7.45 9.32 7.03 8.63 6.92 8.39C6.81 8.15 6.93 8.03 7.04 7.92Z"/></svg>
    </a>

    <div id="chatbot-container" class="fixed bottom-6 left-6 z-40">
        <button id="chatbot-toggle" class="bg-purple-600 rounded-full p-3 text-white shadow-lg hover:bg-purple-700 transition">
            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path></svg>
        </button>
        <div id="chatbot-window" class="hidden absolute bottom-20 left-0 w-80 glass-effect rounded-lg shadow-2xl flex flex-col">
            <div class="bg-purple-800 bg-opacity-50 p-3 rounded-t-lg font-bold font-tech text-white">Subconsciente</div>
            <div id="chatbot-messages" class="p-4 h-80 overflow-y-auto text-sm flex-grow"></div>
            <div id="chatbot-input-container" class="p-2 border-t border-purple-800 flex items-center"></div>
        </div>
    </div>
    
    <!-- Blog Post Modal -->
    <div id="blog-modal-overlay" class="modal-overlay">
        <div class="glass-effect rounded-lg w-full max-w-3xl relative max-h-[90vh] overflow-y-auto">
            <button id="blog-modal-close" class="absolute top-4 right-4 text-white hover:text-purple-400 transition z-20">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
            <div class="p-8">
                <h2 id="blog-modal-title" class="text-3xl font-bold font-tech text-purple-400 mb-6"></h2>
                <img id="blog-modal-img" src="" alt="Imagem do Artigo" class="rounded-lg w-full mb-6 hidden">
                <div id="blog-modal-content" class="text-text-secondary leading-relaxed space-y-4"></div>
            </div>
        </div>
    </div>

    <!-- MODAL DA GALERIA DO PORTFÓLIO -->
    <div id="gallery-modal-overlay" class="modal-overlay">
        <div class="glass-effect rounded-lg w-full max-w-5xl relative max-h-[90vh] flex flex-col">
            <button id="gallery-modal-close" class="absolute top-4 right-4 text-white hover:text-purple-400 transition z-20">
                 <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
            <div class="p-8 flex-grow flex flex-col min-h-0">
                <h2 id="gallery-modal-title" class="text-3xl font-bold font-tech text-purple-400 mb-4 flex-shrink-0"></h2>
                <p id="gallery-modal-description" class="text-text-secondary mb-6 flex-shrink-0"></p>
                <div class="flex-grow grid grid-rows-[auto,min-content] md:grid-rows-1 md:grid-cols-[3fr,1fr] gap-4 min-h-0">
                     <div class="bg-black/20 rounded-md flex items-center justify-center overflow-hidden order-1">
                        <img id="gallery-main-image" src="" alt="Imagem principal do projeto" class="max-w-full max-h-full object-contain">
                     </div>
                     <div id="gallery-thumbnails" class="flex flex-row md:flex-col items-center justify-start gap-3 overflow-auto p-1 order-2">
                         <!-- Thumbnails serão gerados via JS -->
                     </div>
                </div>
            </div>
        </div>
    </div>


    <script src="https://cdn.jsdelivr.net/npm/particles.js@2.0.0/particles.min.js"></script>
    <script>
    document.addEventListener('DOMContentLoaded', () => {
        // --- Configuração Geral (Menu, Animações) ---
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileMenuButton.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });
        
        particlesJS('particles-js', { particles: { number: { value: 60, density: { enable: true, value_area: 800 } }, color: { value: "#a855f7" }, shape: { type: "circle" }, opacity: { value: 0.5, random: true }, size: { value: 3, random: true }, line_linked: { enable: true, distance: 150, color: "#a855f7", opacity: 0.2, width: 1 }, move: { enable: true, speed: 1, direction: "none", random: false, straight: false, out_mode: "out", bounce: false } }, interactivity: { detect_on: "canvas", events: { onhover: { enable: true, mode: "grab" }, onclick: { enable: true, mode: "push" }, resize: true }, modes: { grab: { distance: 140, line_linked: { opacity: 0.5 } }, push: { particles_nb: 4 } } }, retina_detect: true });

        const sections = document.querySelectorAll('.fade-in-section');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('is-visible');
                }
            });
        }, { threshold: 0.1 });
        sections.forEach(section => observer.observe(section));
        
        document.querySelectorAll('.interactive-card').forEach(card => {
            card.addEventListener('mousemove', (e) => {
                const rect = card.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                const rotateY = -1 * ((x - rect.width / 2) / (rect.width / 2)) * 8; 
                const rotateX = ((y - rect.height / 2) / (rect.height / 2)) * 8;
                card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale(1.02)`;
            });
            card.addEventListener('mouseleave', () => {
                card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0)';
            });
        });

        // --- Lógica do Chatbot ---
        const chatbotToggle = document.getElementById('chatbot-toggle');
        const chatbotWindow = document.getElementById('chatbot-window');
        const chatbotMessages = document.getElementById('chatbot-messages');
        const chatbotInputContainer = document.getElementById('chatbot-input-container');
        const openChatbotCta = document.getElementById('open-chatbot-cta');
        
        const userData = {};
        let currentStep = 0;

        const conversationSteps = [
            { key: 'name', text: 'Olá! Para agilizar seu atendimento, qual o seu nome?', inputType: 'text', placeholder: 'Digite seu nome' },
            { key: 'email', text: 'Prazer, {name}! Agora, qual o seu melhor e-mail?', inputType: 'email', placeholder: 'Digite seu e-mail' },
            { key: 'company', text: 'Qual o ramo da sua empresa?', inputType: 'text', placeholder: 'Ex: Varejo, Saúde' },
            { key: 'service', text: 'Em qual dos nossos serviços você tem mais interesse?', inputType: 'options', options: ['Automação com IA', 'Criação de Sites', 'Ambos'] },
            { key: 'final', text: 'Excelente! Reuni suas informações. Clique no botão abaixo para me enviar tudo no WhatsApp e iniciar a conversa com um especialista.' }
        ];

        function addMessage(message, sender) {
            const messageWrapper = document.createElement('div');
            messageWrapper.className = `flex mb-3 max-w-full ${sender === 'user' ? 'justify-end' : 'justify-start'}`;
            const messageBubble = document.createElement('div');
            messageBubble.className = `rounded-lg p-2.5 inline-block max-w-xs break-words ${sender === 'user' ? 'bg-purple-600 text-white' : 'bg-gray-700'}`;
            messageBubble.innerHTML = message;
            messageWrapper.appendChild(messageBubble);
            chatbotMessages.appendChild(messageWrapper);
            chatbotMessages.scrollTop = chatbotMessages.scrollHeight;
        }

        function handleUserInput() {
            const step = conversationSteps[currentStep];
            const inputField = document.getElementById('chat-input-field');
            const response = inputField.value.trim();
            if (!response) return;

            userData[step.key] = response;
            addMessage(response, 'user');
            
            currentStep++;
            displayCurrentStep();
        }
        
        function displayCurrentStep() {
            chatbotInputContainer.innerHTML = '';
            const step = conversationSteps[currentStep];
            if(!step) return;

            let message = step.text.replace('{name}', userData.name || 'visitante');
            addMessage(message, 'bot');
            
            if (step.inputType === 'text' || step.inputType === 'email') {
                const input = document.createElement('input');
                input.id = 'chat-input-field';
                input.type = step.inputType;
                input.placeholder = step.placeholder;
                input.className = 'flex-grow bg-purple-900/30 border-none rounded-lg text-sm p-2 focus:outline-none focus:ring-1 focus:ring-purple-500 text-white';
                input.addEventListener('keypress', (e) => { if (e.key === 'Enter') handleUserInput(); });

                const sendButton = document.createElement('button');
                sendButton.innerHTML = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>`;
                sendButton.className = 'ml-2 bg-purple-600 rounded-full p-2 text-white hover:bg-purple-700 transition';
                sendButton.onclick = handleUserInput;

                chatbotInputContainer.appendChild(input);
                chatbotInputContainer.appendChild(sendButton);
                input.focus();
            } else if (step.inputType === 'options') {
                const optionsContainer = document.createElement('div');
                optionsContainer.className = 'flex flex-col space-y-2 mt-2';
                step.options.forEach(optionText => {
                    const button = document.createElement('button');
                    button.textContent = optionText;
                    button.className = 'w-full text-left p-2 rounded-lg transition chat-option-button text-sm';
                    button.onclick = () => {
                        userData[step.key] = optionText;
                        addMessage(optionText, 'user');
                        currentStep++;
                        displayCurrentStep();
                    };
                    optionsContainer.appendChild(button);
                });
                chatbotMessages.appendChild(optionsContainer);
                chatbotMessages.scrollTop = chatbotMessages.scrollHeight;
            } else if (step.key === 'final') {
                const whatsAppMessage = encodeURIComponent(`Olá! Meu nome é ${userData.name}, da empresa de ramo ${userData.company}.\nTenho interesse em: ${userData.service}.\n\nE-mail: ${userData.email}`);
                const whatsAppLink = `https://wa.me/5511971485986?text=${whatsAppMessage}`;
                
                const linkButton = document.createElement('a');
                linkButton.href = whatsAppLink;
                linkButton.target = '_blank';
                linkButton.className = 'block text-center w-full bg-green-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-green-600 transition mt-2';
                linkButton.textContent = 'Falar no WhatsApp';
                chatbotMessages.appendChild(linkButton);
                chatbotMessages.scrollTop = chatbotMessages.scrollHeight;
            }
        }
        
        const openChat = () => {
            chatbotWindow.classList.remove('hidden');
            if (currentStep === 0) {
                 chatbotMessages.innerHTML = '';
                 displayCurrentStep();
            }
        }
        
        chatbotToggle.addEventListener('click', () => {
             const isHidden = chatbotWindow.classList.contains('hidden');
             if(isHidden) {
                 openChat();
             } else {
                 chatbotWindow.classList.add('hidden');
             }
        });

        openChatbotCta.addEventListener('click', openChat);
        document.querySelectorAll('.open-chatbot-cta').forEach(btn => btn.addEventListener('click', openChat));


        // --- Lógica do Modal do Blog ---
        const blogModalOverlay = document.getElementById('blog-modal-overlay');
        const blogModalClose = document.getElementById('blog-modal-close');
        if(blogModalOverlay && blogModalClose) {
            document.querySelectorAll('.blog-card').forEach(card => {
                card.addEventListener('click', () => {
                    document.getElementById('blog-modal-title').textContent = card.dataset.title;
                    document.getElementById('blog-modal-content').innerHTML = card.dataset.content;
                    const blogImg = document.getElementById('blog-modal-img');
                    const cardImg = card.querySelector('img');
                    if(cardImg) {
                        blogImg.src = cardImg.src;
                        blogImg.classList.remove('hidden');
                    } else {
                        blogImg.classList.add('hidden');
                    }
                    blogModalOverlay.classList.add('visible');
                });
            });
            const closeBlogModal = () => blogModalOverlay.classList.remove('visible');
            blogModalClose.addEventListener('click', closeBlogModal);
            blogModalOverlay.addEventListener('click', (e) => { if (e.target === blogModalOverlay) closeBlogModal(); });
        }
        
        // --- Lógica do Diagnóstico com IA ---
        const analisarBtn = document.getElementById('analisar-problema-btn');
        const problemaUsuarioInput = document.getElementById('problema-usuario');
        const resultadoContainer = document.getElementById('resultado-ia');
        const loaderIA = document.getElementById('loader-ia');
        const conteudoResultadoIA = document.getElementById('conteudo-resultado-ia');

        analisarBtn.addEventListener('click', async () => {
            const userProblem = problemaUsuarioInput.value.trim();
            if (!userProblem) {
                conteudoResultadoIA.innerHTML = '<p class="text-red-400">Por favor, descreva seu problema para que a IA possa analisar.</p>';
                resultadoContainer.classList.remove('hidden');
                return;
            }

            // Setup para a chamada da API
            resultadoContainer.classList.remove('hidden');
            conteudoResultadoIA.innerHTML = '';
            loaderIA.classList.remove('hidden');
            analisarBtn.disabled = true;
            analisarBtn.textContent = 'Analisando...';

            const apiKey = "AIzaSyAZFxZLMWYIHMCPP5jVJX74FSE600MnIF8"; // Deixado em branco conforme as boas práticas de segurança.
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

            const systemPrompt = `
                Você é um consultor especialista da 'ConsciêncIA', uma agência de automação e desenvolvimento web com Inteligência Artificial.
                Seu objetivo é analisar o problema de negócio (gargalo/dor) de um cliente em potencial e recomendar a melhor solução usando os serviços da agência.

                Os serviços disponíveis são:
                1.  **Criação de Site Inteligente ou Landing Page:** Ideal para quem não tem presença online, quer capturar leads ou ter um portal profissional. Soluciona problemas de visibilidade, credibilidade e captação de clientes.
                2.  **Automação com Chatbot (WhatsApp/Site):** Perfeito para quem perde tempo com atendimento repetitivo, quer qualificar leads 24/7 ou agendar serviços automaticamente. Soluciona problemas de gargalo no atendimento, perda de vendas por demora e falta de organização.
                3.  **Automações Premium e Sistemas Web:** Para necessidades complexas, como integração com CRM, dashboards, sistemas de gestão, e-commerce com IA, etc. Soluciona problemas de processos manuais complexos, falta de dados para decisão e necessidade de sistemas personalizados.

                Regras para sua resposta:
                - Seja direto e conciso. A resposta deve ter no máximo 3 parágrafos curtos.
                - Comece identificando a raiz do problema do cliente.
                - Recomende CLARAMENTE UM dos três serviços acima como a solução principal.
                - Explique brevemente (1-2 frases) como o serviço recomendado resolverá o problema.
                - Termine com um call-to-action, incentivando o cliente a conhecer mais sobre o serviço recomendado na seção 'Serviços' do site ou a entrar em contato.
                - Use um tom profissional, mas encorajador.
                - Use markdown para negrito (**texto**) para destacar pontos importantes.
                - NÃO se apresente. Vá direto ao ponto.
            `;

            const payload = {
                contents: [{ parts: [{ text: userProblem }] }],
                systemInstruction: {
                    parts: [{ text: systemPrompt }]
                },
            };

            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    throw new Error(`Erro na API: ${response.statusText}`);
                }

                const result = await response.json();
                const candidate = result.candidates?.[0];

                if (candidate && candidate.content?.parts?.[0]?.text) {
                    let text = candidate.content.parts[0].text;
                    // Simple markdown to HTML conversion
                    text = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                    text = text.replace(/\n/g, '<br>');
                    conteudoResultadoIA.innerHTML = `<p>${text}</p>`;

                    // Criar e adicionar o botão do WhatsApp
                    const resolveBtn = document.createElement('a');
                    const preFilledText = encodeURIComponent(`Olá! Recebi um diagnóstico da IA e gostaria de resolver o meu problema:\n\n"${userProblem}"\n\nQuero saber mais sobre a solução recomendada.`);
                    resolveBtn.href = `https://wa.me/5511971485986?text=${preFilledText}`;
                    resolveBtn.target = '_blank';
                    resolveBtn.className = 'mt-6 block text-center btn-primary font-bold py-3 px-8 rounded-lg uppercase tracking-wider text-sm font-tech w-full';
                    resolveBtn.textContent = 'Resolver meu Problema';
                    conteudoResultadoIA.appendChild(resolveBtn);

                } else {
                    throw new Error("A resposta da IA está vazia ou em formato inválido.");
                }

            } catch (error) {
                console.error("Erro ao chamar a API Gemini:", error);
                conteudoResultadoIA.innerHTML = '<p class="text-red-400">Desculpe, não foi possível obter uma análise no momento. Por favor, tente novamente mais tarde ou entre em contato diretamente conosco.</p>';
            } finally {
                loaderIA.classList.add('hidden');
                analisarBtn.disabled = false;
                analisarBtn.textContent = 'Analisar meu Gargalo';
            }
        });
        
        // --- LÓGICA: Modal da Galeria do Portfólio ---
        const galleryModalOverlay = document.getElementById('gallery-modal-overlay');
        const galleryModalClose = document.getElementById('gallery-modal-close');
        const galleryModalTitle = document.getElementById('gallery-modal-title');
        const galleryModalDescription = document.getElementById('gallery-modal-description');
        const galleryMainImage = document.getElementById('gallery-main-image');
        const galleryThumbnailsContainer = document.getElementById('gallery-thumbnails');

        document.querySelectorAll('.portfolio-card').forEach(card => {
            card.addEventListener('click', () => {
                // 1. Coletar dados do card
                const title = card.dataset.title;
                const description = card.dataset.description;
                const images = JSON.parse(card.dataset.images);

                // 2. Preencher o modal com os dados
                galleryModalTitle.textContent = title;
                galleryModalDescription.textContent = description;
                galleryMainImage.src = images[0];
                
                // 3. Gerar as miniaturas (thumbnails)
                galleryThumbnailsContainer.innerHTML = ''; // Limpar miniaturas antigas
                images.forEach((imgSrc, index) => {
                    const thumb = document.createElement('img');
                    thumb.src = imgSrc;
                    thumb.alt = `${title} - Imagem ${index + 1}`;
                    thumb.className = 'gallery-thumbnail h-16 w-24 md:h-20 md:w-32 object-cover rounded-md';
                    
                    if (index === 0) {
                        thumb.classList.add('active');
                    }

                    // Adicionar evento de clique para trocar a imagem principal
                    thumb.addEventListener('click', () => {
                        galleryMainImage.src = imgSrc;
                        // Atualizar a classe 'active'
                        galleryThumbnailsContainer.querySelector('.active').classList.remove('active');
                        thumb.classList.add('active');
                    });

                    galleryThumbnailsContainer.appendChild(thumb);
                });

                // 4. Exibir o modal
                galleryModalOverlay.classList.add('visible');
            });
        });

        // Eventos para fechar o modal da galeria
        const closeGalleryModal = () => galleryModalOverlay.classList.remove('visible');
        galleryModalClose.addEventListener('click', closeGalleryModal);
        galleryModalOverlay.addEventListener('click', (e) => {
            if (e.target === galleryModalOverlay) {
                closeGalleryModal();
            }
        });

    });
    </script>
</body>
</html>



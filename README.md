<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AdminMater | Hub de Comunicaciones Integradas de Mercadeo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .chat-container { height: 500px; }
        .glass-effect {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
        .message-bubble {
            max-width: 85%;
            border-radius: 1.25rem;
            padding: 0.75rem 1.25rem;
            margin-bottom: 0.75rem;
            animation: slideUp 0.3s ease-out;
            line-height: 1.5;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .expert-card.active {
            border-color: #2563eb;
            background-color: #eff6ff;
        }
        .dot-pulse {
            display: inline-block;
            width: 6px; height: 6px;
            border-radius: 50%; background: #3b82f6;
            margin-right: 3px;
            animation: pulse 1.2s infinite ease-in-out;
        }
        @keyframes pulse {
            0%, 100% { transform: scale(0.8); opacity: 0.5; }
            50% { transform: scale(1.2); opacity: 1; }
        }
        /* Hide scrollbar for Chrome, Safari and Opera */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        /* Hide scrollbar for IE, Edge and Firefox */
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900">

    <nav class="fixed top-0 w-full z-50 glass-effect border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex items-center space-x-3">
                    <div class="bg-blue-600 text-white p-2.5 rounded-xl shadow-lg shadow-blue-200">
                        <i class="fas fa-layer-group text-xl"></i>
                    </div>
                    <span class="text-2xl font-bold tracking-tight text-slate-800">AdminMater</span>
                </div>
                <div class="hidden lg:flex space-x-10 font-semibold text-slate-600">
                    <a href="#soluciones" class="hover:text-blue-600 transition-colors">Soluciones</a>
                    <a href="#metodologia" class="hover:text-blue-600 transition-colors">Metodología</a>
                    <a href="#centro-asesoria" class="text-blue-600 border-b-2 border-blue-600">Centro de Asesoría</a>
                    <a href="#empresa" class="hover:text-blue-600 transition-colors">Empresa</a>
                </div>
                <div class="flex items-center space-x-4">
                    <button class="hidden sm:block text-slate-600 font-semibold hover:text-blue-600 transition">Iniciar sesión</button>
                    <button class="bg-blue-600 text-white px-6 py-2.5 rounded-xl hover:bg-blue-700 transition font-bold shadow-lg shadow-blue-100 transform active:scale-95">
                        Agendar Demo
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <header class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 bg-white overflow-hidden">
        <div class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-full opacity-5 pointer-events-none">
            <div class="absolute top-20 left-10 w-64 h-64 bg-blue-400 rounded-full blur-3xl"></div>
            <div class="absolute bottom-20 right-10 w-96 h-96 bg-indigo-400 rounded-full blur-3xl"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
            <span class="inline-block px-4 py-1.5 mb-6 text-sm font-bold tracking-wider text-blue-700 uppercase bg-blue-50 rounded-full border border-blue-100">
                Comunicación 360° Sin Fisuras
            </span>
            <h1 class="text-5xl md:text-7xl font-black text-slate-900 mb-8 leading-[1.1]">
                Conectamos cada <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-600 to-indigo-600">Punto de Contacto</span>
            </h1>
            <p class="text-xl text-slate-500 max-w-3xl mx-auto mb-12 leading-relaxed">
                AdminMater centraliza su estrategia de marketing para garantizar que el mensaje de su marca sea coherente, impactante y omnicanal.
            </p>
            <div class="flex flex-col sm:flex-row justify-center gap-5">
                <a href="#centro-asesoria" class="bg-slate-900 text-white px-10 py-4 rounded-2xl text-lg font-bold hover:bg-slate-800 transition shadow-2xl">
                    Consultar con Expertos
                </a>
                <a href="#soluciones" class="bg-white text-slate-900 border border-slate-200 px-10 py-4 rounded-2xl text-lg font-bold hover:bg-slate-50 transition">
                    Ver Soluciones IMC
                </a>
            </div>
        </div>
    </header>

    <section id="centro-asesoria" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-16">
                <h2 class="text-4xl font-extrabold text-slate-900 mb-4">Centro de Inteligencia Estratégica</h2>
                <p class="text-lg text-slate-600 max-w-2xl">Consulte con nuestra unidad de especialistas en tiempo real. Seleccione un consultor según su necesidad actual.</p>
            </div>

            <div class="grid lg:grid-cols-12 gap-8 items-start">
                
                <!-- Selector de Expertos -->
                <div class="lg:col-span-4 space-y-4">
                    <div id="expert-1" onclick="selectExpert(0)" class="expert-card active cursor-pointer p-5 rounded-2xl border-2 border-transparent bg-white shadow-sm transition-all hover:shadow-md">
                        <div class="flex items-center space-x-4">
                            <img src="https://placehold.co/100x100/2563eb/white?text=VS" alt="Valeria Sanz" class="w-14 h-14 rounded-full border-2 border-blue-100">
                            <div>
                                <h4 class="font-bold text-slate-900">Valeria Sanz</h4>
                                <p class="text-xs font-semibold text-blue-600 uppercase">Directora de Estrategia</p>
                            </div>
                        </div>
                        <p class="mt-3 text-sm text-slate-500 italic">"Especialista en coherencia de marca y posicionamiento estratégico global."</p>
                    </div>

                    <div id="expert-2" onclick="selectExpert(1)" class="expert-card cursor-pointer p-5 rounded-2xl border-2 border-transparent bg-white shadow-sm transition-all hover:shadow-md">
                        <div class="flex items-center space-x-4">
                            <img src="https://placehold.co/100x100/10b981/white?text=MP" alt="Marco Polo" class="w-14 h-14 rounded-full border-2 border-green-100">
                            <div>
                                <h4 class="font-bold text-slate-900">Marco Polo</h4>
                                <p class="text-xs font-semibold text-green-600 uppercase">Head de Medios Omnicanal</p>
                            </div>
                        </div>
                        <p class="mt-3 text-sm text-slate-500 italic">"Experto en mix de medios, optimización de pauta y ecosistemas digitales."</p>
                    </div>

                    <div id="expert-3" onclick="selectExpert(2)" class="expert-card cursor-pointer p-5 rounded-2xl border-2 border-transparent bg-white shadow-sm transition-all hover:shadow-md">
                        <div class="flex items-center space-x-4">
                            <img src="https://placehold.co/100x100/8b5cf6/white?text=EC" alt="Elena Cruz" class="w-14 h-14 rounded-full border-2 border-purple-100">
                            <div>
                                <h4 class="font-bold text-slate-900">Elena Cruz</h4>
                                <p class="text-xs font-semibold text-purple-600 uppercase">Relaciones Corporativas</p>
                            </div>
                        </div>
                        <p class="mt-3 text-sm text-slate-500 italic">"Líder en reputación, relaciones públicas y comunicación con stakeholders."</p>
                    </div>
                </div>

                <!-- Ventana de Chat Principal -->
                <div class="lg:col-span-8 bg-white rounded-[2.5rem] shadow-2xl border border-slate-100 overflow-hidden">
                    <div id="chat-header" class="bg-slate-900 p-6 flex items-center justify-between text-white">
                        <div class="flex items-center space-x-4">
                            <div class="relative">
                                <img id="active-avatar" src="https://placehold.co/100x100/2563eb/white?text=VS" class="w-12 h-12 rounded-full border-2 border-white/20">
                                <span class="absolute bottom-0 right-0 w-3.5 h-3.5 bg-green-500 border-2 border-slate-900 rounded-full"></span>
                            </div>
                            <div>
                                <h3 id="active-name" class="font-bold text-lg leading-tight">Valeria Sanz</h3>
                                <p id="active-role" class="text-xs text-slate-400 font-medium">Conectada | Consultoría Estratégica</p>
                            </div>
                        </div>
                        <div class="flex space-x-3">
                            <button class="p-2 hover:bg-slate-800 rounded-lg transition"><i class="fas fa-phone-alt opacity-70"></i></button>
                            <button class="p-2 hover:bg-slate-800 rounded-lg transition"><i class="fas fa-video opacity-70"></i></button>
                        </div>
                    </div>

                    <div id="chat-messages" class="chat-container p-8 overflow-y-auto bg-slate-50/50 flex flex-col no-scrollbar">
                        <!-- Mensaje Inicial -->
                        <div class="message-bubble bg-white text-slate-800 self-start shadow-sm border border-slate-200">
                            Estimado usuario, soy <strong>Valeria Sanz</strong>. Bienvenida a la plataforma AdminMater. ¿En qué aspecto de su estrategia de comunicación integrada puedo asistirle hoy para potenciar su marca?
                        </div>
                    </div>

                    <!-- Input Area -->
                    <div class="p-6 bg-white border-t border-slate-100">
                        <div class="flex items-center bg-slate-100 rounded-2xl px-4 py-2 ring-1 ring-inset ring-slate-200 focus-within:ring-2 focus-within:ring-blue-600 transition">
                            <button class="text-slate-400 hover:text-slate-600 p-2"><i class="fas fa-paperclip"></i></button>
                            <input type="text" id="user-input" placeholder="Escriba su consulta profesional..." 
                                   class="flex-1 bg-transparent border-none focus:ring-0 px-4 py-3 text-slate-900 placeholder:text-slate-400 font-medium">
                            <button id="send-btn" class="bg-blue-600 text-white w-12 h-12 rounded-xl flex items-center justify-center hover:bg-blue-700 transition shadow-lg transform active:scale-95">
                                <i class="fas fa-arrow-up text-lg"></i>
                            </button>
                        </div>
                        <p class="mt-3 text-[10px] text-center text-slate-400 uppercase tracking-widest font-bold">Respuesta asistida por IA AdminMater Enterprise</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer id="empresa" class="bg-slate-950 text-white py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-12 mb-16">
                <div class="col-span-1 md:col-span-2">
                    <div class="flex items-center space-x-3 mb-8">
                        <div class="bg-blue-600 p-2 rounded-lg"><i class="fas fa-layer-group"></i></div>
                        <span class="text-2xl font-bold tracking-tight">AdminMater</span>
                    </div>
                    <p class="text-slate-400 text-lg max-w-sm mb-8 leading-relaxed">
                        Lideramos la industria de la comunicación corporativa mediante soluciones tecnológicas que integran la visión creativa con la analítica de datos.
                    </p>
                    <div class="flex space-x-5">
                        <a href="#" class="w-12 h-12 bg-slate-900 rounded-xl flex items-center justify-center hover:bg-blue-600 transition border border-slate-800"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#" class="w-12 h-12 bg-slate-900 rounded-xl flex items-center justify-center hover:bg-blue-600 transition border border-slate-800"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="w-12 h-12 bg-slate-900 rounded-xl flex items-center justify-center hover:bg-blue-600 transition border border-slate-800"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
                <div>
                    <h4 class="font-bold text-white mb-6 uppercase tracking-wider text-sm">Servicios Especializados</h4>
                    <ul class="space-y-4 text-slate-400 font-medium">
                        <li><a href="#" class="hover:text-white transition">Auditoría de Marca</a></li>
                        <li><a href="#" class="hover:text-white transition">Estrategia Omnicanal</a></li>
                        <li><a href="#" class="hover:text-white transition">Gestión de Reputación</a></li>
                        <li><a href="#" class="hover:text-white transition">Analítica de ROI</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold text-white mb-6 uppercase tracking-wider text-sm">Corporativo</h4>
                    <ul class="space-y-4 text-slate-400 font-medium">
                        <li><a href="#" class="hover:text-white transition">Sobre AdminMater</a></li>
                        <li><a href="#" class="hover:text-white transition">Centro de Prensa</a></li>
                        <li><a href="#" class="hover:text-white transition">Carreras</a></li>
                        <li><a href="#" class="hover:text-white transition">Seguridad y Datos</a></li>
                    </ul>
                </div>
            </div>
            <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center text-slate-500 text-xs font-bold uppercase tracking-widest">
                <p>&copy; 2024 AdminMater Global. Todos los derechos reservados.</p>
                <div class="flex space-x-8 mt-4 md:mt-0">
                    <a href="#" class="hover:text-white">Términos</a>
                    <a href="#" class="hover:text-white">Privacidad</a>
                    <a href="#" class="hover:text-white">Cookies</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        const experts = [
            {
                name: "Valeria Sanz",
                role: "Directora de Estrategia",
                desc: "Conectada | Consultoría Estratégica",
                color: "2563eb",
                initialMsg: "Estimado usuario, soy Valeria Sanz. Bienvenido a la plataforma AdminMater. ¿En qué aspecto de su estrategia de comunicación integrada puedo asistirle hoy para potenciar su marca?",
                systemPrompt: "Eres Valeria Sanz, Directora de Estrategia en AdminMater. Tu lenguaje es corporativo, sofisticado y autoritario pero amable. Eres experta en la coherencia de marca, el valor del mensaje unificado y la estrategia a largo plazo de Comunicaciones Integradas de Mercadeo (IMC). Tus respuestas deben enfocarse en cómo la consistencia del mensaje construye equidad de marca."
            },
            {
                name: "Marco Polo",
                role: "Head de Medios Omnicanal",
                desc: "En línea | Optimización de Canales",
                color: "10b981",
                initialMsg: "Hola, soy Marco Polo. Estoy listo para analizar su mix de medios. ¿Desea optimizar su pauta digital o integrar sus canales tradicionales con el ecosistema online?",
                systemPrompt: "Eres Marco Polo, Head de Medios Omnicanal en AdminMater. Eres dinámico, enfocado en resultados y hablas con datos. Eres experto en canales de comunicación, desde publicidad programática hasta medios ATL. Tu enfoque es la sinergia entre canales y cómo maximizar el impacto del presupuesto mediante el IMC."
            },
            {
                name: "Elena Cruz",
                role: "Relaciones Corporativas",
                desc: "Disponible | Gestión de Reputación",
                color: "8b5cf6",
                initialMsg: "Un placer saludarle. Soy Elena Cruz. ¿Cómo podemos fortalecer la reputación de su organización frente a sus grupos de interés hoy?",
                systemPrompt: "Eres Elena Cruz, responsable de Relaciones Corporativas en AdminMater. Eres empática, cuidadosa con el lenguaje y estratégica. Experta en relaciones públicas, comunicación interna y gestión de stakeholders. Tu enfoque es cómo las Comunicaciones Integradas de Mercadeo (IMC) protegen la reputación y fortalecen los vínculos institucionales."
            }
        ];

        let currentExpertIndex = 0;
        const chatMessages = document.getElementById('chat-messages');
        const userInput = document.getElementById('user-input');
        const sendBtn = document.getElementById('send-btn');

        function selectExpert(index) {
            if (currentExpertIndex === index) return;
            
            // Actualizar UI de selección
            document.querySelectorAll('.expert-card').forEach((card, i) => {
                card.classList.toggle('active', i === index);
            });

            currentExpertIndex = index;
            const expert = experts[index];

            // Actualizar Cabecera de Chat
            document.getElementById('active-name').textContent = expert.name;
            document.getElementById('active-role').textContent = expert.desc;
            document.getElementById('active-avatar').src = `https://placehold.co/100x100/${expert.color}/white?text=${expert.name.split(' ').map(n=>n[0]).join('')}`;

            // Reiniciar chat con mensaje del experto seleccionado
            chatMessages.innerHTML = '';
            appendMessage(expert.initialMsg, 'bot');
        }

        async function generateAIResponse(query) {
            const apiKey = ""; // Automático por Canvas
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            
            const expert = experts[currentExpertIndex];

            const payload = {
                contents: [{ parts: [{ text: query }] }],
                systemInstruction: {
                    parts: [{ text: expert.systemPrompt }]
                }
            };

            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const result = await response.json();
                return result.candidates?.[0]?.content?.parts?.[0]?.text || "Lo siento, he tenido un problema procesando su solicitud. Por favor, reformule su consulta.";
            } catch (error) {
                console.error("Error API:", error);
                return "Error de conexión con la central de inteligencia. Por favor, verifique su red.";
            }
        }

        function appendMessage(text, sender) {
            const bubble = document.createElement('div');
            bubble.className = `message-bubble ${
                sender === 'user' 
                ? 'bg-blue-600 text-white self-end shadow-lg' 
                : 'bg-white text-slate-800 self-start shadow-sm border border-slate-200'
            }`;
            bubble.innerHTML = text.replace(/\n/g, '<br>');
            chatMessages.appendChild(bubble);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function showTypingIndicator() {
            const indicator = document.createElement('div');
            indicator.id = 'typing-indicator';
            indicator.className = 'message-bubble bg-slate-200/50 text-slate-500 self-start flex items-center space-x-1';
            indicator.innerHTML = '<span class="dot-pulse"></span><span class="dot-pulse" style="animation-delay: 0.2s"></span><span class="dot-pulse" style="animation-delay: 0.4s"></span>';
            chatMessages.appendChild(indicator);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function removeTypingIndicator() {
            const indicator = document.getElementById('typing-indicator');
            if (indicator) indicator.remove();
        }

        async function handleSend() {
            const text = userInput.value.trim();
            if (!text) return;

            userInput.value = '';
            appendMessage(text, 'user');
            showTypingIndicator();

            const aiResponse = await generateAIResponse(text);

            removeTypingIndicator();
            appendMessage(aiResponse, 'bot');
        }

        sendBtn.addEventListener('click', handleSend);
        userInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') handleSend();
        });
    </script>
</body>
</html>

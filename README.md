<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tabela de Preços Delmiro VDMK</title>
    <!-- Carregando Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuração do Font Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6; /* Fundo geral claro */
        }
    </style>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-dark': '#1e293b', // Slate-800 - Fundo principal escuro
                        'accent-gold': '#d97706',  // Amber-600 - Dourado sutil
                        'text-light': '#fefefe',    // Praticamente branco
                        'card-bg': '#334155',      // Slate-700 - Fundo dos cartões
                    }
                }
            }
        }
    </script>
</head>
<body>

    <!-- Main Container -->
    <div class="min-h-screen p-4 sm:p-8 flex items-center justify-center bg-primary-dark">

        <div class="w-full max-w-4xl bg-card-bg p-6 sm:p-10 rounded-xl shadow-2xl">

            <!-- Header e Título Principal -->
            <header class="text-center mb-10 border-b border-accent-gold/50 pb-6">
                <p class="text-xs sm:text-sm text-accent-gold uppercase tracking-widest font-bold">DELMIRO VDMK</p>
                <h1 class="text-3xl sm:text-5xl font-extrabold text-text-light mt-2 leading-tight">
                    TABELA DE PREÇOS
                </h1>
                <p class="text-sm sm:text-base text-gray-400 mt-2">
                    Soluções Profissionais de Vídeo para o seu Negócio.
                </p>
            </header>

            <!-- Grid de Pacotes (Cards) -->
            <div class="space-y-6">

                <!-- Pacote Avulso Simples -->
                <div class="bg-primary-dark p-6 rounded-lg shadow-lg border-t-4 border-accent-gold transition duration-300 hover:shadow-xl hover:scale-[1.01]">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-gray-600 pb-3 mb-4">
                        <h2 class="text-xl sm:text-2xl font-bold text-accent-gold">Avulso Simples</h2>
                        <span class="text-3xl sm:text-4xl font-extrabold text-text-light mt-2 sm:mt-0">
                            R$ 250 - 350
                        </span>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-gray-300">
                        <!-- Coluna: O que está incluso -->
                        <div class="sm:col-span-2">
                            <h3 class="font-semibold text-text-light mb-1">O Que Está Incluso:</h3>
                            <ul class="list-disc list-inside text-sm space-y-1">
                                <li>Vídeo curto (até ~1 min)</li>
                                <li>Gravação local simples (1 local)</li>
                                <li>Roteiro simples</li>
                                <li>Edição básica</li>
                            </ul>
                        </div>
                        <!-- Coluna: Prazos -->
                        <div class="sm:col-span-1">
                            <h3 class="font-semibold text-text-light mb-1">Prazo Típico:</h3>
                            <p class="text-sm font-medium">1-2 dias</p>
                        </div>
                    </div>
                    
                    <!-- Botão de Ação -->
                    <div class="mt-4 pt-4 border-t border-gray-700">
                        <!-- Substitua "#whatsapp-link" pelo seu link direto do WhatsApp, por exemplo: https://wa.me/SEUNUMERO?text=Ola%2C%20gostaria%20de%20um%20orcamento -->
                        <a href="#whatsapp-link" class="block w-full text-center py-3 rounded-lg font-bold text-primary-dark bg-accent-gold hover:bg-amber-700 transition duration-150 shadow-lg uppercase tracking-wider">
                            Solicitar Orçamento
                        </a>
                    </div>
                </div>

                <!-- Pacote Avulso Médio -->
                <div class="bg-primary-dark p-6 rounded-lg shadow-lg border-t-4 border-gray-400 transition duration-300 hover:shadow-xl hover:scale-[1.01]">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-gray-600 pb-3 mb-4">
                        <h2 class="text-xl sm:text-2xl font-bold text-gray-200">Avulso Médio</h2>
                        <span class="text-3xl sm:text-4xl font-extrabold text-text-light mt-2 sm:mt-0">
                            R$ 350 - 500
                        </span>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-gray-300">
                        <!-- Coluna: O que está incluso -->
                        <div class="sm:col-span-2">
                            <h3 class="font-semibold text-text-light mb-1">O Que Está Incluso:</h3>
                            <ul class="list-disc list-inside text-sm space-y-1">
                                <li>Vídeo de até 2-3 min ou para redes sociais</li>
                                <li>Foco institucional simples</li>
                                <li>Roteiros mais detalhados</li>
                            </ul>
                        </div>
                        <!-- Coluna: Prazos -->
                        <div class="sm:col-span-1">
                            <h3 class="font-semibold text-text-light mb-1">Prazo Típico:</h3>
                            <p class="text-sm font-medium">3-5 dias</p>
                        </div>
                    </div>

                    <!-- Botão de Ação -->
                    <div class="mt-4 pt-4 border-t border-gray-700">
                         <!-- Substitua "#whatsapp-link" pelo seu link direto do WhatsApp, por exemplo: https://wa.me/SEUNUMERO?text=Ola%2C%20gostaria%20de%20um%20orcamento -->
                        <a href="#whatsapp-link" class="block w-full text-center py-3 rounded-lg font-bold text-primary-dark bg-accent-gold hover:bg-amber-700 transition duration-150 shadow-lg uppercase tracking-wider">
                            Solicitar Orçamento
                        </a>
                    </div>
                </div>

                <!-- Pacote Avulso Elaborado -->
                <div class="bg-primary-dark p-6 rounded-lg shadow-lg border-t-4 border-gray-400 transition duration-300 hover:shadow-xl hover:scale-[1.01]">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-gray-600 pb-3 mb-4">
                        <h2 class="text-xl sm:text-2xl font-bold text-gray-200">Avulso Elaborado</h2>
                        <span class="text-3xl sm:text-4xl font-extrabold text-text-light mt-2 sm:mt-0">
                            R$ 500 - 600
                        </span>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-gray-300">
                        <!-- Coluna: O que está incluso -->
                        <div class="sm:col-span-2">
                            <h3 class="font-semibold text-text-light mb-1">O Que Está Incluso:</h3>
                            <ul class="list-disc list-inside text-sm space-y-1">
                                <li>Vídeo mais elaborado (pra complexo)</li>
                                <li>Maiores captações (vários locais ou ângulos diferentes)</li>
                                <li>Filmagens externas, edição mais trabalhosa</li>
                                <li>Animações simples, gráficos, motion/textos animados</li>
                            </ul>
                        </div>
                        <!-- Coluna: Prazos -->
                        <div class="sm:col-span-1">
                            <h3 class="font-semibold text-text-light mb-1">Prazo Típico:</h3>
                            <p class="text-sm font-medium">5 dias ou mais</p>
                        </div>
                    </div>
                    
                    <!-- Botão de Ação -->
                    <div class="mt-4 pt-4 border-t border-gray-700">
                        <!-- Substitua "#whatsapp-link" pelo seu link direto do WhatsApp, por exemplo: https://wa.me/SEUNUMERO?text=Ola%2C%20gostaria%20de%20um%20orcamento -->
                        <a href="#whatsapp-link" class="block w-full text-center py-3 rounded-lg font-bold text-primary-dark bg-accent-gold hover:bg-amber-700 transition duration-150 shadow-lg uppercase tracking-wider">
                            Solicitar Orçamento
                        </a>
                    </div>
                </div>

            </div>

            <!-- Footer e Informações Legais -->
            <footer class="mt-10 pt-6 border-t border-accent-gold/50 flex flex-col sm:flex-row justify-between items-center text-gray-400 text-xs sm:text-sm">
                
                <!-- Nota de Preço e CNPJ -->
                <div class="order-2 sm:order-1 text-center sm:text-left mt-4 sm:mt-0">
                    <p class="mb-2">
                        <span class="text-accent-gold font-bold">\*</span> FAIXA DE PREÇO SUGERIDA: Os valores são estimativas. O preço final é definido com base na complexidade e necessidades específicas do projeto.
                    </p>
                    <p class="mt-2 font-medium">
                        CNPJ: 62595045000103
                    </p>
                </div>

                <!-- QR Code (Placeholder) -->
                <div class="order-1 sm:order-2">
                    <div class="w-20 h-20 bg-text-light p-1 rounded-sm shadow-md flex items-center justify-center">
                        <!-- Placeholder visual para o QR Code -->
                        <span class="text-xs text-primary-dark font-bold text-center leading-none">QR CODE AQUI</span>
                    </div>
                </div>

            </footer>

        </div>
    </div>

</body>
</html>



<template>
  <div>
    <!-- Header -->
    <header class="bg-black text-white sticky top-0 z-50">
      <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
        <div class="flex items-center">
          <img src="/image/logotwo.png" alt="Salão Realce - Logo" class="h-10 mr-3">
          <h1 class="text-xl font-bold">Salão Realce</h1>
        </div>
        <ul class="hidden md:flex space-x-6">
          <li><a href="#inicio" class="hover:text-amber-400 transition-colors">Início</a></li>
          <li><a href="#servicos" class="hover:text-amber-400 transition-colors">Serviços</a></li>
          <li><a href="#depoimentos" class="hover:text-amber-400 transition-colors">Depoimentos</a></li>
          <li><a href="#contato" class="hover:text-amber-400 transition-colors">Contato</a></li>
        </ul>
        <button class="md:hidden text-white" @click="toggleMenu">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div v-show="mobileMenuOpen" class="md:hidden bg-black border-t border-gray-800">
        <ul class="px-4 py-4 space-y-3">
          <li><a href="#inicio" class="block hover:text-amber-400" @click="toggleMenu">Início</a></li>
          <li><a href="#servicos" class="block hover:text-amber-400" @click="toggleMenu">Serviços</a></li>
          <li><a href="#depoimentos" class="block hover:text-amber-400" @click="toggleMenu">Depoimentos</a></li>
          <li><a href="#contato" class="block hover:text-amber-400" @click="toggleMenu">Contato</a></li>
        </ul>
      </div>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="inicio" class="relative bg-gradient-to-r from-black to-gray-900 text-white min-h-screen flex items-center">
        <div class="absolute inset-0 bg-black bg-opacity-50 z-10"></div>
          <div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1678356163587-6bb3afb89679?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D')"></div>
            <div class="container mx-auto px-4 relative z-20">
            <div class="max-w-2xl">
              <h2 class="text-5xl md:text-6xl font-bold mb-6 leading-tight">
                Estilo e <span class="text-amber-400">Elegância</span> Masculina
              </h2>
              <p class="text-xl mb-8 text-gray-200">
                Cortes modernos, barba impecável e atendimento personalizado no coração de Samambaia. 
                Transforme seu visual com nossos profissionais especializados.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <a 
                  href="https://wa.me/556193622966" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="bg-amber-400 hover:bg-amber-500 text-black px-8 py-4 rounded-lg font-semibold text-lg transition-colors transform hover:scale-105 inline-block"
                >
                  Agendar Horário
                </a>
                <a href="#servicos" class="border-2 border-white hover:bg-white hover:text-black px-8 py-4 rounded-lg font-semibold text-lg transition-colors">
                  Ver Serviços
                </a>
              </div>
          </div>
        </div>
      </section>

      <!-- Serviços -->
      <section id="servicos" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-gray-800 mb-4">Nossos Serviços</h2>
            <p class="text-xl text-gray-600 max-w-2xl mx-auto">
              Oferecemos uma ampla gama de serviços masculinos com técnicas modernas e produtos premium
            </p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow">
              <div class="text-amber-400 text-5xl mb-6">✂️</div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Corte Masculino</h3>
              <p class="text-gray-600 mb-6">
                Cortes clássicos e modernos adaptados ao seu estilo e formato do rosto. 
                Utilizamos as melhores técnicas e equipamentos profissionais.
              </p>
              <div class="text-2xl font-bold text-amber-400">R$ 20</div>
            </div>
            
            <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow">
              <div class="text-amber-400 text-5xl mb-6">🧔</div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Design de Barba</h3>
              <p class="text-gray-600 mb-6">
                Aparar, modelar e desenhar sua barba com precisão. Inclui hidratação 
                e produtos específicos para manter a barba sempre impecável.
              </p>
              <div class="text-2xl font-bold text-amber-400">R$ 15</div>
            </div>
            
            <!-- <div class="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl transition-shadow">
              <div class="text-amber-400 text-5xl mb-6">💆‍♂️</div>
              <h3 class="text-2xl font-bold text-gray-800 mb-4">Tratamentos</h3>
              <p class="text-gray-600 mb-6">
                Limpeza de pele masculina, hidratação capilar e tratamentos especializados 
                para manter cabelo e pele sempre saudáveis.
              </p>
              <div class="text-2xl font-bold text-amber-400">R$ 60</div>
            </div> -->
          </div>
        </div>
      </section>

      <!-- Sobre a Barbearia -->
      <section id="sobre" class="py-20 bg-black text-white">
        <div class="container mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-4xl font-bold mb-6">Tradição e Modernidade</h2>
              <p class="text-xl text-gray-300 mb-6">
                O Salão Realce nasceu com o objetivo de resgatar a tradicional arte da barbearia, 
                combinando técnicas clássicas com as tendências mais modernas do mercado.
              </p>
              <p class="text-lg text-gray-400 mb-8">
                Nosso ambiente aconchegante e profissionais especializados garantem uma experiência única, 
                onde cada cliente sai com visual impecável.
              </p>
              <ul class="space-y-3">
                <li class="flex items-center">
                  <span class="text-amber-400 mr-3">✓</span>
                  <span>Profissionais experientes</span>
                </li>
                <li class="flex items-center">
                  <span class="text-amber-400 mr-3">✓</span>
                  <span>Produtos de qualidade e equipamentos modernos</span>
                </li>
                <li class="flex items-center">
                  <span class="text-amber-400 mr-3">✓</span>
                  <span>Wi-Fi gratuito</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Depoimentos -->
      <section id="depoimentos" class="py-20 bg-white">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-gray-800 mb-4">O Que Nossos Clientes Dizem</h2>
            <p class="text-xl text-gray-600">Avaliações reais de quem confia no Salão Realce</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-gray-50 p-8 rounded-xl">
              <div class="flex text-amber-400 text-xl mb-4">
                ⭐⭐⭐⭐⭐
              </div>
              <p class="text-gray-700 mb-6">
                "Excelente atendimento! O Renan pai é um profissional incrível, sempre acerta no corte. 
                Ambiente agradável e preço justo. Super recomendo!"
              </p>
              <div class="flex items-center">
                <div>
                  <h4 class="font-semibold text-gray-800">Marcos Lima</h4>
                  <p class="text-gray-500 text-sm">Cliente há 2 anos</p>
                </div>
              </div>
            </div>
            
            <div class="bg-gray-50 p-8 rounded-xl">
              <div class="flex text-amber-400 text-xl mb-4">
                ⭐⭐⭐⭐⭐
              </div>
              <p class="text-gray-700 mb-6">
                "A melhor barbearia da região! O Renan faz um trabalho impecável na barba. 
                Sempre saio de lá me sentindo renovado. Parabéns pela qualidade!"
              </p>
              <div class="flex items-center">
                <div>
                  <h4 class="font-semibold text-gray-800">Roberto Ferreira</h4>
                  <p class="text-gray-500 text-sm">Cliente há 3 anos</p>
                </div>
              </div>
            </div>
            
            <div class="bg-gray-50 p-8 rounded-xl">
              <div class="flex text-amber-400 text-xl mb-4">
                ⭐⭐⭐⭐⭐
              </div>
              <p class="text-gray-700 mb-6">
                "Profissionais competentes e ambiente muito acolhedor. Sempre consigo horário 
                rapidamente e o resultado é sempre perfeito. Indico para todos os amigos!"
              </p>
              <div class="flex items-center">
                <div>
                  <h4 class="font-semibold text-gray-800">André Oliveira</h4>
                  <p class="text-gray-500 text-sm">Cliente há 1 ano</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contato -->
      <section id="contato" class="py-20 bg-gray-900 text-white">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold mb-4">Fale Conosco</h2>
            <p class="text-xl text-gray-300">Entre em contato conosco e garante seu visual impecável</p>
          </div>
          
          <!-- Changed to flex container with center alignment -->
          <div class="flex justify-center">
            <!-- Added max-width to maintain reasonable content width -->
            <div class="space-y-8 max-w-2xl w-full">
              <div>
                <h3 class="text-2xl font-bold mb-6">Informações de Contato</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start">
                    <span class="text-amber-400 text-2xl mr-4">📍</span>
                    <div>
                      <h4 class="font-semibold mb-1">Endereço</h4>
                      <p class="text-gray-300">Qr 323, Conjunto 12, Casa 25<br>Samambaia Sul - DF</p>
                    </div>
                  </div>
                  
                  <div class="flex items-start">
                    <span class="text-amber-400 text-2xl mr-4">📞</span>
                    <div>
                      <h4 class="font-semibold mb-1">Telefone</h4>
                      <p class="text-gray-300">(61) 9362-2966</p>
                    </div>
                  </div>
                  
                  <div class="flex items-start">
                    <span class="text-amber-400 text-2xl mr-4">🕒</span>
                    <div>
                      <h4 class="font-semibold mb-1">Horário de Funcionamento</h4>
                      <p class="text-gray-300">
                        Segunda a Sexta: 9h às 19h<br>
                        Sábado: 8h às 17h<br>
                        Domingo: Fechado
                      </p>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- Mapa -->
              <div>
                <h4 class="font-semibold mb-4">Localização</h4>
                <div class="bg-gray-800 rounded-lg overflow-hidden">
                  <iframe 
                    src="https://www.google.com/maps/embed?pb=!4v1754868590430!6m8!1m7!1szhmf1qEXrcqv28sTsTxPNA!2m2!1d-15.89794723136601!2d-48.12155308085153!3f181.2791688386379!4f-13.55664697097059!5f0.7820865974627469" 
                    width="100%" 
                    height="250" 
                    style="border:0;" 
                    allowfullscreen="" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                    title="Localização do Salão Realce - Samambaia Sul, Distrito Federal">
                  </iframe>
                </div>
              </div>

              
              <div>
                <h4 class="font-semibold mb-4">Siga-nos nas Redes Sociais</h4>
                <div class="flex space-x-4">
                  <a href="https://instagram.com/renanxvier" target="_blank" rel="noopener" 
                     class="bg-gradient-to-r from-purple-500 to-pink-500 p-3 rounded-lg hover:scale-110 transition-transform">
                    <span class="text-white text-xl">📷</span>
                  </a>
                  <a href="https://wa.me/556193622966" target="_blank" rel="noopener"
                     class="bg-green-500 p-3 rounded-lg hover:scale-110 transition-transform">
                    <span class="text-white text-xl">💬</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-black text-white py-12">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-8">
          <div>
            <div class="flex items-center mb-4">
              <h3 class="text-xl font-bold">Salão Realce</h3>
            </div>
            <p class="text-gray-400 mb-4">
              Tradição e modernidade em cortes masculinos, barba e estilo. 
              Sua melhor versão começa aqui.
            </p>
          </div>
          
          <div>
            <h4 class="text-lg font-semibold mb-4">Serviços</h4>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#servicos" class="hover:text-amber-400">Corte Masculino</a></li>
              <li><a href="#servicos" class="hover:text-amber-400">Design de Barba</a></li>
             </ul>
          </div>
          
          <div>
            <h4 class="text-lg font-semibold mb-4">Links Úteis</h4>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#sobre" class="hover:text-amber-400">Sobre Nós</a></li>
              <li><a href="#depoimentos" class="hover:text-amber-400">Depoimentos</a></li>
              <li><a href="#contato" class="hover:text-amber-400">Contato</a></li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-lg font-semibold mb-4">Horário de Funcionamento</h4>
            <div class="text-gray-400 space-y-1">
              <p>Segunda a Sexta: 9h às 19h</p>
              <p>Sábado: 8h às 17h</p>
              <p>Domingo: Fechado</p>
            </div>
          </div>
        </div>
        
        <hr class="border-gray-800 my-8">
        
        <div class="flex flex-col md:flex-row justify-between items-center">
          <p class="text-gray-400 text-sm">
            © 2025 Salão Realce. Todos os direitos reservados.
          </p>
                <p class="text-gray-400 text-sm">Feito por <a href="https://www.linkedin.com/in/juliobcordeiro/" target="_blank">Júlio Cordeiro</a></p>

         <div class="flex space-x-4 mt-4 md:mt-0">
          <span class="text-gray-400 text-sm">Política de Privacidade</span>
          <span class="text-gray-400 text-sm">Termos de Uso</span>
        </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// SEO Meta Tags
useHead({
  title: 'Salão Realce | Corte Masculino, Barba e Estilo em Samambaia - DF',
  meta: [
    { name: 'description', content: 'O Salão Realce oferece cortes masculinos modernos, design de barba e atendimento personalizado em Samambaia, DF. Agende seu horário hoje!' },
    { name: 'keywords', content: 'salão de beleza samambaia, corte masculino, barba, samambaia, barbeiro, estilo masculino' },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: 'Salão Realce | Corte e Barba em Samambaia' },
    { property: 'og:description', content: 'A melhor barbearia de Samambaia. Cortes modernos, barba impecável e atendimento premium.' },
    { property: 'og:type', content: 'website' },
    { name: 'author', content: 'Salão Realce' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  script: [
    {
      type: 'application/ld+json',
      children: `
      {
        "@context": "https://schema.org",
        "@type": "Organization",
        "name": "Landing Pro",
        "url": "https://landing-pro-cordeiro.netlify.app",
        "logo": "https://landing-pro-cordeiro.netlify.app/logo.png",
        "contactPoint": {
          "@type": "ContactPoint",
          "telephone": "+55-11-95966-7976",
          "contactType": "sales",
          "areaServed": "BR",
          "availableLanguage": "Portuguese"
        }
      }
      `
    }
  ],
  link: [
    {
      rel: 'icon',
      type: 'image/png',
      href: 'image/logo.png'
    }
  ]
})

// Estado reativo
const mobileMenuOpen = ref(false)
const form = ref({
  name: '',
  phone: '',
  service: '',
  message: ''
})

// Métodos
const toggleMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}


</script>
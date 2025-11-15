<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portfólio - Yasmin Breguedo</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-gray-900 text-gray-200 font-sans scroll-smooth">

  <!-- Cabeçalho -->
  <header class="bg-gray-800 py-4 fixed top-0 w-full shadow-md z-50">
    <nav class="container mx-auto flex justify-between items-center px-6">
      <h1 class="text-pink-400 text-xl font-semibold">Yasmin Breguedo</h1>
      <div class="space-x-4 text-sm">
        <a href="#sobre" class="hover:text-pink-400">Sobre</a>
        <a href="#habilidades" class="hover:text-pink-400">Habilidades</a>
        <a href="#projetos" class="hover:text-pink-400">Projetos</a>
        <a href="#contato" class="hover:text-pink-400">Contato</a>
      </div>
    </nav>
  </header>

  <!-- Início -->
  <section class="min-h-screen flex flex-col justify-center items-center text-center px-6 pt-24">
    <h2 class="text-4xl font-bold text-pink-400 mb-3">Olá! Eu sou Yasmin Breguedo</h2>
    <p class="max-w-md text-gray-400">Desenvolvedora criativa apaixonada por design, tecnologia e experiências digitais que conectam pessoas.</p>
  </section>

  <!--Sobre -->
  <section id="sobre" class="py-20 bg-gray-800 px-6 text-center">
  <img src="https://i.pinimg.com/736x/45/64/8a/45648a850299fb203ac54287fd856441.jpg   " alt="Foto de perfil"
       class="w-32 h-32 mx-auto rounded-full border-4 border-pink-500 mb-6 object-cover">
  <p class="max-w-2xl mx-auto text-gray-300 leading-relaxed">
    Sou estudante de desenvolvimento web e adoro transformar ideias em projetos visuais.  
    Acredito que tecnologia é sobre criar algo que inspire e simplifique a vida das pessoas.
  </p>
</section>


  <!-- Habilidades -->
  <section id="habilidades" class="py-20 text-center px-6">
    <h3 class="text-3xl font-semibold text-pink-400 mb-8">Habilidades</h3>
    <div class="flex flex-wrap justify-center gap-4 text-gray-300">
      <span class="bg-gray-800 px-4 py-2 rounded-lg">HTML</span>
      <span class="bg-gray-800 px-4 py-2 rounded-lg">CSS</span>
      <span class="bg-gray-800 px-4 py-2 rounded-lg">Tailwind</span>
      <span class="bg-gray-800 px-4 py-2 rounded-lg">Git</span>
      <span class="bg-gray-800 px-4 py-2 rounded-lg">Comunicação</span>
    </div>
  </section>

  <!--Projetos -->
  <section id="projetos" class="py-20 bg-gray-800 px-6 text-center">
    <h3 class="text-3xl font-semibold text-pink-400 mb-10">Projetos</h3>
    <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
      <div class="bg-gray-900 p-6 rounded-lg shadow-lg hover:shadow-pink-500/30 transition">
        <h4 class="text-xl text-pink-300 mb-2"> Portfólio Pessoal</h4>
        <p class="text-gray-400">Meu primeiro site usando HTML e Tailwind, mostrando minha jornada na tecnologia.</p>
      </div>
      <div class="bg-gray-900 p-6 rounded-lg shadow-lg hover:shadow-pink-500/30 transition">
        <h4 class="text-xl text-pink-300 mb-2">Landing Page Criativa</h4>
        <p class="text-gray-400">Página com design minimalista, feita para mostrar produtos e ideias com elegância.</p>
      </div>
    </div>
  </section>
    <!-- Formação -->
  <section id="formacao" class="py-20 text-center px-6">
    <h3 class="text-3xl font-semibold text-pink-400 mb-10">Formação & Experiências</h3>
    <div class="max-w-4xl mx-auto text-gray-300 space-y-6">
      <div>
        <h4 class="text-xl text-pink-300 font-medium">💻 Curso de Excel básico</h4>
        <p>Instituição: Senar |16/07/2025</p>
         <h4 class="text-xl text-pink-300 font-medium">💻 Cursando ensino médio com técnico integrado no IFMS </h4>
         <p>Instituição: IFMS | 2025</p>
        <p>Aprendi HTML, CSS, JavaScript e Tailwind, construindo projetos práticos.</p>
      </div>
      <div>
        
      <div>
        <h4 class="text-xl text-pink-300 font-medium"> Projetos & Freelance</h4>
        <p>Desenvolvi sites </p>
      </div>
    </div>
  </section>


  <!-- Contato -->
  <section id="contato" class="py-20 text-center px-6">
    <h3 class="text-3xl font-semibold text-pink-400 mb-6">Contato</h3>
    <p class="text-gray-400 mb-4">Entre em contato comigo pelas redes abaixo :</p>
    <div class="flex justify-center gap-6 text-pink-400">
      <a href="mailto: breguedomin@gmail.com" class="hover:text-white">E-mail</a>
      <a href="https://github.com/bregueda" target="_blank" class="hover:text-white">GitHub</a>
      
    </div>
  </section>

  <footer class="bg-gray-900 py-6 text-center text-sm text-gray-500">
    © 2025 Feito com carinho por Yasmin Breguedo.
  </footer>

</body>
</html>

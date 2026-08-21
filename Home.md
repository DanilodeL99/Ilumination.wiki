<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto de Iluminação na Unity</h1>
<p>Bem-vindo(a) à wiki deste projeto. Aqui está documentado todo o processo de
criação de uma cena de quarto explorável em primeira pessoa, usada para
demonstrar os <strong>4 tipos de iluminação da Unity</strong> (Directional, Point, Spot e
Area Light), cada um com <strong>duas configurações distintas</strong> que alteram
significativamente o efeito visual da cena.</p>
<blockquote>
<p>Colaboradores:</p> 
<p>Danilo de Lima Sant'ana Campos</p>
<p>Maria Eduarda Rodrigues</p>
</blockquote>
<h2>Sobre o projeto</h2>
<p>A cena representa um quarto simples, com quatro objetos interativos ligados
a cada tipo de luz:</p>

Objeto | Tipo de luz | Interação
-- | -- | --
Janela / céu do quarto | Directional Light | Botão na cama alterna dia/noite
Abajur | Point Light | Interruptor liga/desliga e muda o tom da luz
Luminária de mesa | Spot Light | Interruptor muda o foco/abertura do facho
Tela da TV | Area Light | Ligar a TV muda a luz emitida pela tela


<p>O jogador se move pelo quarto usando um <strong>First Person Controller</strong>, olha
para cada objeto e pressiona <strong>E</strong> para interagir e alternar a configuração
de luz correspondente.</p>
<h2>Engine e versão</h2>
<ul>
<li><strong>Unity 6000.5.7f1</strong></li>
<li>Render Pipeline: <strong>URP (Universal Render Pipeline)</strong></li>
<li>Linguagem dos scripts: <strong>C#</strong></li>
</ul>
<h2>Índice da Wiki</h2>
<ol>
<li>[[Descrição da Cena|Descricao-da-Cena]]</li>
<li>[[Scripts e Código|Scripts-e-Codigo]]</li>
<li>[[Directional Light|Directional-Light]]</li>
<li>[[Point Light|Point-Light]]</li>
<li>[[Spot Light|Spot-Light]]</li>
<li>[[Area Light|Area-Light]]</li>
<li>[[Assets Utilizados|Assets-Utilizados]]</li>
</ol>
<h2>Como jogar / testar o projeto</h2>
<ul>
<li><strong>W A S D</strong> — mover o jogador</li>
<li><strong>Mouse</strong> — olhar ao redor</li>
<li><strong>E</strong> — interagir com o objeto que estiver no centro da tela (dentro do
alcance de interação)</li>
</ul>
<p>Cada interação alterna a luz correspondente entre a <strong>Configuração A</strong> e a
<strong>Configuração B</strong>, detalhadas nas páginas específicas de cada tipo de luz.</p></body></html><!--EndFragment-->
</body>
</html>
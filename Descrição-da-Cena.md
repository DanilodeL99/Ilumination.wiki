# Descrição da Cena

## Conceito

A cena escolhida foi um **quarto residencial**, explorável em primeira
pessoa. A escolha se deu porque um quarto naturalmente comporta múltiplas
fontes de luz diferentes e cotidianas — luz do sol pela janela, abajur,
luminária de mesa e a luz emitida pela tela da TV — o que se encaixa
perfeitamente nos quatro tipos de `Light` que a Unity oferece
(`Directional`, `Point`, `Spot` e `Area`), sem precisar forçar nenhuma
delas artificialmente na cena.

## Layout do quarto

O quarto é composto pelos seguintes elementos, todos posicionados dentro de
um espaço fechado (quatro paredes, piso e teto):

- **Cama** — encostada em uma das paredes; possui um botão/gatilho de
  interação que simula o jogador "apertando um botão" para alternar entre
  dia e noite (Directional Light).
- **Abajur** — sobre um criado-mudo ao lado da cama; contém a **Point
  Light**, com um `Collider` de interação (interruptor do abajur).
- **TV** — de frente para a cama, fixada em um móvel ou parede; a tela é a
  fonte da **Area Light**, simulando a luz que uma tela emite no ambiente
  ao redor quando ligada.
- **Luminária de mesa** — sobre uma escrivaninha, contém a **Spot Light**,
  representando uma luz de leitura/trabalho focada.
- **Janela** — permite a entrada da luz direcional (sol), reforçando
  visualmente a mudança entre a Configuração A (dia) e B (noite) da
  Directional Light.

## Objetos e mobílias

Os modelos 3D do quarto e das mobílias (cama, criado-mudo, TV, escrivaninha,
luminária, abajur, janela) são **assets gratuitos** importados via Unity
Asset Store / Package Manager. Os créditos e links de cada asset estão
listados na página [[Assets Utilizados|Assets-Utilizados]].

## Player

O jogador é controlado pelo **Mini First Person Controller**, um asset
gratuito que já resolve:

- Movimentação em primeira pessoa (W A S D)
- Rotação da câmera com o mouse
- Colisão básica com o cenário

Sobre o Player foi adicionado o script [`InteractableLightSwitch`](Scripts-e-Codigo)
via um `Raycast` disparado da câmera, permitindo detectar em qual objeto
interativo o jogador está olhando.

## Fluxo de interação do jogador

1. O jogador entra na cena dentro do quarto.
2. Ao olhar diretamente para um objeto interativo (abajur, luminária, TV ou
   botão da cama) dentro do alcance definido, o objeto pode ser ativado.
3. Pressionando **E**, a luz correspondente alterna entre a **Configuração
   A** e a **Configuração B**.
4. O jogador pode repetir a interação quantas vezes quiser, permitindo
   comparar visualmente o efeito de cada configuração em tempo real.

## Objetivo pedagógico da cena

Cada configuração de luz foi pensada para gerar uma **diferença perceptível
e justificável** no ambiente — não apenas uma pequena variação de
intensidade, mas mudanças que alteram a sensação transmitida pela cena
(exemplo: de "aconchegante" para "clínico", ou de "dia" para "noite"). Essa
lógica está detalhada individualmente em cada página de luz.
Acessibilidade no Site 

1- Conceitos de acessibilidade pesquisados

----------------------------------------------- HTML semântico --------------------------------------------------------------

O HTML semântico consiste em utilizar elementos de acordo com sua função e significado dentro da página.

Alguns exemplos utilizados no projeto:

- <main> para o conteúdo principal;
- <header> para o cabeçalho;
- <section> para organizar as informações em seções;
- <footer> para o rodapé;
- <h1>, <h2> e <h3> para organizar os títulos.

Essa estrutura facilita a compreensão da página por leitores de tela.

------------------------------------------------ ARIA ------------------------------------------------------------------------

ARIA (Accessible Rich Internet Applications) é um conjunto de atributos que pode ser utilizado para melhorar a acessibilidade de elementos HTML.

No projeto foram utilizados:

- aria-labelledby: relaciona uma seção ao seu título;
- aria-hidden="true": informa ao leitor de tela que determinados elementos visuais, como os círculos coloridos, não precisam ser lidos.

O ARIA foi utilizado apenas quando necessário, mantendo a preferência pelos elementos HTML semânticos.

----------------------------------------------- Navegação por teclado ---------------------------------------------------------

A navegação por teclado permite utilizar o site sem depender do mouse.

No projeto foi implementado um link para pular diretamente para o conteúdo principal

Também foi utilizado um destaque visual para indicar qual elemento está selecionado durante a navegação pelo teclado.

----------------------------------------------- Foco visível --------------------------------------------------------------------

O foco visível permite que o usuário saiba qual elemento da página está selecionado enquanto utiliza o teclado.

Foi utilizado um contorno amarelo nos elementos que recebem foco:

css
:focus-visible {
    outline: 3px solid var(--focus);
    outline-offset: 4px;
}

Dessa forma, o usuário consegue identificar visualmente onde está navegando.

-------------------------------------------- Contraste de cores -----------------------------------------------------------------

O contraste é importante para facilitar a leitura das informações.

No projeto, foram utilizadas cores com maior contraste entre o texto e o fundo.

As cores verde e vermelho também possuem descrições em texto, para que a informação não dependa somente da identificação pela cor.

Por exemplo:

- Verde: Materiais recicláveis
- Vermelho: Não descartar na coleta seletiva comum

Isso também ajuda pessoas com daltonismo ou outras dificuldades relacionadas à percepção das cores.

Leitores de tela

Leitores de tela são tecnologias assistivas que transformam o conteúdo da página em áudio ou outros formatos de leitura.

Para facilitar essa leitura, o projeto utiliza:

- HTML semântico;
- títulos organizados hierarquicamente;
- textos descritivos;
- atributos ARIA quando necessários;
- informações que não dependem apenas de cores.

3- Recursos de acessibilidade implementados

Link "Pular para o conteúdo"

Foi criado um link no início da página para permitir que usuários de teclado pulem diretamente para o conteúdo principal.

Identificação das seções

As seções possuem títulos e atributos aria-labelledby, facilitando a identificação de cada parte da página pelos leitores de tela.

---------------------------------------- Cores acompanhadas de texto --------------------------------------------------------

As cores verde e vermelho são utilizadas como recurso visual, mas não são a única forma de transmitir a informação.

Cada cor possui uma descrição textual:

- Verde: materiais recicláveis.
- Vermelho: materiais que não devem ser descartados na coleta seletiva comum.

--------------------------------------------- Foco do teclado ----------------------------------------------------------------

Os elementos recebem um destaque visual quando são selecionados pelo teclado.

-------------------------------------------- Texto legível --------------------------------------------------------------------

Foi evitado o uso de fontes muito pequenas e de baixo contraste, garantindo uma leitura mais confortável.

5- Conclusão

A implementação dos recursos de acessibilidade teve como objetivo tornar o site mais inclusivo e fácil de utilizar.

Os principais recursos aplicados foram o HTML semântico, ARIA, navegação por teclado, foco visível, contraste adequado e suporte à leitura por leitores de tela.

Com essas práticas, o site consegue apresentar suas informações de maneira mais clara, inclusive para usuários que utilizam tecnologias assistivas.
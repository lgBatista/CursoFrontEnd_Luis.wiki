### Problema apresentado:
Exibir abas em resoluções menores de forma performática e automática.

### Solução proposta:
Alterar a exibição para lista ao quebrar a exibição atual usando CSS + JS, provavelmente pode-se elaborar uma solução usando CSS grid, mas por falta de familiaridade com a tecnologia, a solução atual não a utiliza, porém fica o ponto de atenção para uma possível pesquisa futura. Com isso existem dois cenários possiveis: Caso o texto das abas seja algo fixo é possível fazer essa alteração via media query apenas no CSS. Caso seja dinamica é possível via JS verificar o momento de quebra verificando a altura do container (se a altura for maior do que a setada inicialmente é porque houve quebra), assim é só adicionar / remover uma classe e setar nessa classe as regras para exibição mobile.

Primeiro é necessário fazer os dois conjuntos de abas funcionarem consistentemente. Para isso eles devem ter um identificador referenciando o **ID** do container da aba, foi utilizado o atributo **href** para isso, também foi utilizado um **data-attr** para identificar o ID do container global da aba. Através de JS e CSS define-se quais abas devem mostrar ou esconder.

Após realizar essa parte é necessário adicionar ou remover a classe de controle dinamicamente. Para isso deve-se verificar qual máxima a altura que a aba deve ocupar e caso a altura for maior que a determinado, significa que a aba 'quebrou' por falta de espaço e portanto deve assumir o visual de lista. A verificação é feita pela função **resize** na janela.

Para invocar a função inicialmente para que logo no carregamento da página o script já verifique qual tipo de exibição deve ser executada. Para isso, é necessário apenas executar a função de resize da janela com **.resize()** após a criação da função.


### Código:
https://jsfiddle.net/shotei/0svn6gdh/2/
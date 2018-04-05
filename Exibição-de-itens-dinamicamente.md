### Problema apresentado:
Em um formulário existem alguns elementos que serão mostrados/escondidos de acordo com a opção selecionada em um selectbox. Esses elementos podem estar separados pelo formulário e não necessariamente estarão agrupados.

### Solução proposta:
Considerando que exitem blocos de ação para cada select (o select1 irá interagir com os elementos do bloco1, por exemplo) e que cada option mostrará um ou mais inputs do seu bloco correspondente, foi necessário criar uma 'ligação' entre os selects, blocos e inputs. A equivalência foi decidida através dos seguintes atributos:

**ID do select** - Referenciará o 'nome' do bloco <br>
**DATA-REF do option** - Referenciará o 'nome' do input que deve ser mostrado <br>
**CLASS da div** - Trará a referencia de bloco e input <br>

No script, foi declarado que toda vez que o select com a class 'changeSelect' fosse alterado (change) todos os inputs do bloco iriam sumir e o input referenciado pelo option selecionado

### Código:
https://jsfiddle.net/shotei/e0warw4n/1/
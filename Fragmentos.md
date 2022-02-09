# FRAGMENT
Um componente de interface do usuário reutilizável com seu próprio ciclo de vida

* Contém uma parte da interface do usuário e seu comportamento
* Tem seus próprios estados de ciclo de vida (como uma atividade)
  * Reutilizável — compartilhe em várias atividades
  * Cada instância de Fragmento exclusivamente vinculada à atividade de host
* Código de fragmento define layout e comportamento
* Representa seções de uma interface do usuário para diferentes layouts

## Vantagens 
* Reutilizar um fragmento em mais de uma atividade
* Adicionar ou remover dinamicamente conforme necessário
* Integrar uma mini-interface do usuário dentro de uma atividade
* Reter as instâncias de dados após uma alteração de configuração
* Representar seções de um layout para diferentes tamanhos de tela 

## Etapas para utilização:

* Criar uma subclasse de Fragmento
* Criar um layout para o Fragmento
* Adicionar fragmento a uma atividade de host
  * Estaticamente em layout
  * Usando transações dinâmicas de fragmentos

### Novo Fragmento

* Expandir **app > java**  no projeto e selecionar o nome do pacote
* Selecione **File > New > Fragment > Fragment (Blank)**
* Verifique a opção **Criar layout XML** para layout
* Outras opções:
  * Inclua métodos de fábrica de fragmentos para incluir um novo método newInstance()  para instanciar o Fragmento
  * Inclua retornos de chamada de interface (callbacks) para definir uma interface com retornos de chamada 

### Classes de Fragmento:

* DialogFragment: 
  * Elemento flutuante (examplos: date e time pickers)
* ListFragment: 
  * Lista de itens gerenciados pelo adapter
* PreferenceFragment: 
  * Hierarquia de Objetos





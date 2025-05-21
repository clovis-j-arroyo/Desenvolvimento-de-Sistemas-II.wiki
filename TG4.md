# Diagrama
##  Diagrama de sequência de projeto do caso de uso principal do sistema, seguindo Padrôes GRASP.

![image](https://github.com/user-attachments/assets/5dba0112-89f7-459a-9f1c-cac23e6fd19e)



#  Descrição
### Criador 
O padrão Criador é aplicado quando o `:Usuario` inicia a criação de projetos e tarefas (mensagens 2 e 9), bem como quando o `:ctlChamado` efetivamente instancia esses objetos (mensagens 6 e 13). Este padrão atribui a responsabilidade de criação a classes que possuem os dados necessários ou que usam diretamente as instâncias criadas, promovendo o encapsulamento e reduzindo o acoplamento.

### Controlador 
As classes `:ctlChamado` e `:telaChamado` implementam o padrão Controlador, atuando como intermediárias entre a interface do usuário e os objetos de domínio. O controlador recebe e coordena as operações solicitadas pela interface, separando claramente a lógica da apresentação da lógica de negócios e aumentando a coesão do sistema.

### Especialista em Informação
Este padrão é evidenciado nas mensagens 5 (informaçõesDoProjeto), 8 (setInformaçõesProjeto) e 12 (informaçõesDaTarefa), onde as classes que possuem as informações necessárias são responsáveis por fornecê-las ou manipulá-las. Tanto `:Projeto` quanto `:Tarefa` gerenciam seus próprios dados, mantendo o encapsulamento e garantindo que cada classe utilize suas próprias informações.

### Baixo Acoplamento 
A estrutura geral do diagrama demonstra baixo acoplamento, com interfaces bem definidas entre os componentes e claras separações entre as camadas de interface, controle e entidades. Isso minimiza dependências entre classes, facilitando a manutenção e aumentando a reusabilidade dos componentes.

### Alta Coesão 
Cada classe no diagrama mantém um conjunto focado e relacionado de responsabilidades. Por exemplo, `:Usuario` lida com ações do usuário, `:Projeto` gerencia informações de projetos e `:Tarefa` cuida de dados relacionados a tarefas. Esta clara separação de preocupações torna o sistema mais modular e compreensível.

### Indireção 
O uso do `:ctlChamado` como intermediário entre `:telaChamado` e os objetos de domínio exemplifica o padrão de Indireção. Esta camada adicional reduz o acoplamento direto entre componentes, facilitando futuras modificações e evitando que mudanças em uma parte do sistema afetem outras partes.

### Fabricação Pura 
O controlador `:ctlChamado` representa uma Fabricação Pura, sendo uma classe que não corresponde diretamente a um conceito do domínio do problema, mas foi criada especificamente para gerenciar a lógica de controle e coordenar as interações entre interface e objetos de domínio, contribuindo para a coesão e reduzindo o acoplamento.

### Variações Protegidas 
Este padrão é aplicado na forma como as interfaces isolam os componentes de possíveis mudanças em outras partes do sistema. O controlador protege os objetos de domínio de alterações na interface do usuário, criando um sistema mais estável e adaptável a modificações futuras.
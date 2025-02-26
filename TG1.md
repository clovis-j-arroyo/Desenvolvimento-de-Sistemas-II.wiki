# Cenário de negócio, concepção do sistema e modelo de caso de uso

## Cenário de negócio / Concepção:

A  concepção do negocio baseia-se em um sistema para gerenciamento de tarefas, onde os usuarios poderiam formar times, criar tarefas, atribuir laços entre elas, inserir em que momento e qual o progresso delas, atribuir elas para certas pessoas, entre outros...

### O problema ou oportunidade percebida:

Times podem acabar realizando tarefas de forma desconexa, sem todas as informações necessárias, sem ter acesso à tudo que a tarefa demanda, causando assim um atraso de entregas ou até a possivel perda de prazos.

### A razão ou justificativa para esta demanda:

Esse sistema atenderia a todos aqueles que querem ter com que suas tarefas sejam demonstradas claramente e de forma compreensivel, para que possa ser seguido e até , caso necessário, atribuir a cada pessoa o que foi feito no projeto.

### A descrição sucinta do produto de software que será produzido:

Um sistema  que permite aos usuários criar, atribuir, priorizar e acompanhar tarefas, com recursos como notificações, calendários e integração com outras ferramentas que possam ser usadas durante a realização destas tarefas. (bitbucket, confluence, figma...)

### Identifique os clientes, usuários e demais envolvidos/impactados com o produto;

Temos um leque grande para clientes, pois o sistema deveria atender desde a pessoa que tem seus projetos pessoais que trabalha sozinha e quer manter eles mais organizados até empresas de diversos portes que dentro de suas equipes querem ter um log de atividades e a manutenção das entregas.

### Identifique os principais critérios de qualidade para o produto.

Facilidade de uso, fácil integração, bom desempenho, sistema intuitivo, segurança e escalabilidade.

## Modelo de caso de uso:

### Identificar casos de uso de negócio por ator (cumprir metas do usuário);

**Atores: Lider de equipe, membro de equipe.**

**Casos de uso por ator:**

Lider de equipe:Criar tarefas, atribuir tarefas, remover tarefas, acessar tarefas, adicionar comentários nas tarefas, editar tarefas e acompanhar o progresso nas tarefas.

Membro de equipe: alterar progresso nas tarefas, acessar tarefas, acompanhar o progresso nas tarefas e adicionar comentários nas tarefas.

### Descrever os casos de uso de forma resumida;

**Criar tarefas (Lider de equipe)**
Lider de equipe seleciona a opção "Criar tarefa". Lider de equipe atribui nome e descrição para a tarefa. Lider de equipe atribui codigo de tarefa. Lider de equipe salva a tarefa. sistema registra e mostra na interface a tarefa criada.

**Atribuir Tarefas (Lider de equipe)**
Lider de equipe seleciona uma tarefa. O sistema faz o display da tarefa escolhida.Lider de equipe clica em atribuir tarefa. O sistema faz display de todos os membros da equipe. O lider de equipe seleciona o membro desejado. O sistema atribui a tarefa ao membro escolhido e faz o display da tarefa agora atribuida.

**Remover tarefa(Lider de equipe)**
O lider de equipe seleciona a tarefa que deseja. O sistema faz  o  display da tarefa escolhida. O lider de equipe seleciona a opção de "Remover tarefa". O sistema irá pedir confirmação se realmente deseja excluir a tarefa. O lider de equipe irá confirmar que deseja mesmo excluir. O sistema ira voltar a tela inicial tendo excluido a tarefa.

**Editar tarefas(Lider de equipe)**
O lider de equipe seleciona a tarefa que deseja. O sistema faz o display da tarefa escolhida. O lider de equipe  seleciona a opção "editar tarefa". O sistema abre o display de edição de tarefas. O lider de equipe faz as alterações desejadas e clica em salvar. O sistema irá salvar e fazer o display da tarefa alterada.

**Alterar progresso nas tarefas (Membro de equipe)**
Membro de equipe seleciona a tarefa. membro de equipe seleciona a opção "Alterar progresso". Membro de equipe atribui o progreeso desejado. membro de equipe salva a tarefa. sistema mostra na interface a tarefa atualizada.

**Acessar tarefas(usuarios)**
O usuario  clica na tarefa que deseja ver. O sistema faz o display da tarefa escolhida.

**Acompanhar progresso nas tarefas(usuarios)**
O usuario clica na tarefa que deseja. o sistema faz o display da tarefa escolhida. O usuario clica em progresso. o sistema faz display da barra de progresso da tarefa.

**Adicionar comentários nas tarefas(usuarios)**
O usuario clica na tarefa que deseja. o sistema faz o display da tarefa escolhida. O ususario insere no campo de comentarios seu texto e clica enviar. o sistema salva o comentario e recarrega a tarefa com o comentario a mostra.


### Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;

![image](https://github.com/user-attachments/assets/fbe37945-3af5-495b-ad5b-b3090e3aef56)
![image](https://github.com/user-attachments/assets/41d10660-9c29-4ea8-9538-0464ba976284)
![image](https://github.com/user-attachments/assets/10ef0aa3-60f3-4dbe-8c98-78ebf361339e)


### Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

![image](https://github.com/user-attachments/assets/a50bfc20-64b9-4c49-b929-3b05c9acd4d0)


OBS: Todos os itens devem estar disponibilizados em uma única página da Wiki do projeto.
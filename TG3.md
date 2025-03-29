#  Levantamento e especificação de requisitos

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|--------|------|-----------|-------|
| 1.0 | 26/03/2025 | Versão inicial da especificação de requisitos | Clovis |

## 1. Introdução

Este documento contém a especificação formal dos requisitos para um aplicativo de gerenciamento de tarefas o TaskGoblin O documento contém tanto os requisitos funcionais quanto os não funcionais, como também as regras de negócio aplicáveis ao sistema.

### 1.1 Propósito

O propósito deste aplicativo é fornecer uma ferramenta de gerenciamento de projetos e tarefas que permita aos usuários organizar suas atividades de forma visual, através de quadros, listas e tasks, para gerar maior efetividade e produtividade.

## 2. Requisitos Funcionais

### 2.1 Casos de Uso

#### CU01 - Gerenciamento de Quadros
- **CU01.1** - Criar projeto;
- **CU01.2** - Editar projeto;
- **CU01.3** - Excluir projeto;
- **CU01.4** - Compartilhar projeto;

#### CU02 - Gerenciamento de Listas
- **CU02.1** - Criar lista;
- **CU02.2** - Editar lista;
- **CU02.3** - Excluir lista;
- **CU02.4** - Reordenar listas;
- **CU02.5** - Arquivar lista;

#### CU03 - Gerenciamento de cartões de task
- **CU03.1** - Criar task;
- **CU03.2** - Editar task;
- **CU03.3** - Excluir task;
- **CU03.4** - Mover cartão entre listas;
- **CU03.5** - Adicionar tags ao cartão;
- **CU03.6** - Definir data de entrega da task;
- **CU03.7** - Adicionar anexos à task;;
- **CU03.8** - Adicionar checklist à task;
- **CU03.9** - Adicionar comentários à task;
- **CU03.10** - Arquivar task;

#### CU04 - Gerenciamento de Membros
- **CU04.1** - Convidar membro ao projeto;
- **CU04.2** - Atribuir membro a uma task;
- **CU04.3** - Remover membro do projeto;
- **CU04.4** - Definir função do membro no projeto;

#### CU05 - Notificações
- **CU05.2** - Receber notificações sobre tasks chegando ao fim;
- **CU05.2** - Receber notificações sobre tasks atribuidas à você;

#### CU06 - Pesquisa e Filtros
- **CU06.1** - tasks;
- **CU06.2** - Filtrar tasks por tag;
- **CU06.3** - Filtrar task por membro;
- **CU06.4** - Filtrar tasks por data de entrega;

## 3. Requisitos Não Funcionais

### 3.1 Segurança
- **RNF01** - Toda utilização do sistema requer autenticação do usuário;
- **RNF03** - Para usuários administradores, a autenticação deve ser realizada utilizando duplo fator de verificação;
- **RNF04** - As senhas devem ser armazenadas criptografadas no banco de dados;
- **RNF05** - As comunicações com o servidor devem ser realizadas através de conexão segura (HTTPS);
- **RNF06** - O sistema deve implementar proteção contra ataques comuns;

### 3.2 Usabilidade
- **RNF07** - A interface deve ser responsiva e se adaptar a diferentes tamanhos de tela;
- **RNF08** - O sistema deve possuir uma interface intuitiva, minimizando a curva de aprendizado;
- **RNF09** - O sistema deve haver a opção de alterar as cores de forma para usuários com daltonismos não serem prejudicados;
- **RNF10** - O sistema deve prover feedback visual e sonoro para ações importantes;
- **RNF11** - Deve haver atalhos de teclado para as principais funcionalidades;

### 3.3 Confiabilidade
- **RNF13** - O sistema deve possuir mecanismos para recuperação de dados em caso de falhas;
- **RNF14** - Em caso de falha de conectividade, o sistema deve armazenar localmente as alterações para sincronização posterior;
- **RNF15** - O sistema deve realizar backups automáticos periódicos dos dados dos usuários;

### 3.4 Desempenho
- **RNF18** - O tempo de resposta para operações básicas deve ser inferior a 2 segundos na grande maioria dos casos;
- **RNF19** - O sistema deve suportar uma grande quantidade de usuários simultâneos sem degradação significativa do desempenho;
- **RNF20** - As operações de sincronização de dados devem ocorrer em tempo real ou com atraso máximo de 5 segundos;
- **RNF21** - O consumo de recursos do sistema deve ser otimizado para dispositivos móveis;
- **RNF22** - O carregamento inicial da aplicação deve ocorrer em menos de 3 segundos em conexões de banda larga;

### 3.5 Suportabilidade
- **RNF23** - O sistema deve funcionar nos navegadores Chrome, Firefox, Safari, Edge, Brave e Opera em suas versões mais recentes.
- **RNF24** - O sistema deve possuir aplicativos nativos para Android e iOS;
- **RNF25** - O sistema deve permitir a exportação de dados em formatos padrão (JSON, CSV);
- **RNF26** - O sistema deve possuir uma API documentada para integração com outras aplicações;
- **RNF27** - O sistema deve suportar múltiplos idiomas;

### 3.6 Escalabilidade
- **RNF28** - A arquitetura deve permitir escalonamento horizontal para comportar crescimento no número de usuários.
- **RNF29** - O sistema deve suportar o armazenamento de até 10GB de anexos por usuário.
- **RNF30** - O sistema deve suportar até 50 quadros por usuário, 100 listas por quadro e 1000 tasks por lista;

## 4. Regras de Negócio

### 4.1 Regras Gerais
- **RN01** - Um usuário pode pertencer a múltiplos projetos simultaneamente;
- **RN02** - Um quadro deve ter pelo menos um administrador;
- **RN03** - Apenas o criador do quadro ou administradores podem excluir um quadro;
- **RN04** - Um quadro pode ser classificado como público ou privado.

### 4.2 Regras de Permissões
- **RN05** - As permissões de acesso aos quadros são: Administrador e membro;
- **RN06** - Administradores podem gerenciar todos os aspectos do quadro, incluindo adicionar/remover membros e definir permissões;
- **RN08** - Membros podem apenas ver o conteúdo do quadro, adicionando comentários e progresso somente;

### 4.3 Regras de Notificação
- **RN09** - Os usuários devem receber notificação quando forem adicionados a um projeto ou atribuídos a uma task;
- **RN10** - Os usuários devem receber notificação quando um cartão a eles atribuído estiver próximo da entrega;
- **RN11** - Os usuários podem optar por receber notificações por e-mail, notificações no aplicativo, ou ambos;

### 4.4 Regras de Cobrança (Versão Enterprise)
- **RN13** - A versão Enterprise remove limitações de quadros e membros, além de oferecer recursos adicionais;
- **RN14** - O pagamento da versão Enterprise pode ser mensal ou anual, com descontos realizados por meio de acordos;

### 4.5 Regras de Auditoria
- **RN16** - Todas as alterações em tasks e listas devem ser registradas em um histórico de atividades;
- **RN17** - O histórico de atividades deve ser visível para todos os membros do quadro;
- **RN18** - As atividades devem ser armazenadas por pelo menos 90 dias;


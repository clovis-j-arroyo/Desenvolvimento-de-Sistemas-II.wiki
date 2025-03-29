#  Levantamento e especificação de requisitos

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|--------|------|-----------|-------|
| 1.0 | 26/03/2025 | Versão inicial da especificação de requisitos | Clovis |

## 1. Introdução

Este documento contém a especificação formal dos requisitos para um aplicativo de gerenciamento de tarefas o TaskGoblin O documento contém tanto os requisitos funcionais quanto os não funcionais, como também as regras de negócio aplicáveis ao sistema.

### 1.1 Propósito

O propósito deste aplicativo é fornecer uma ferramenta de gerenciamento de projetos e tarefas que permita aos usuários organizar suas atividades de forma visual, através de quadros, listas e cartões, para gerar maior efetividade e produtividade.

### 1.2 Escopo

O sistema deve permitir a criação e gerenciamento de quadros de projetos, organização de tarefas em listas, atribuição de responsabilidades, definição de prazos, comentários e anexos em tarefas, além de funcionalidades de notificação e integração com outros serviços.

## 2. Requisitos Funcionais

### 2.1 Casos de Uso

#### CU01 - Gerenciamento de Usuários
- **CU01.1** - Cadastrar usuário
- **CU01.2** - Autenticar usuário
- **CU01.3** - Recuperar senha
- **CU01.4** - Editar perfil
- **CU01.5** - Alterar senha

#### CU02 - Gerenciamento de Quadros
- **CU02.1** - Criar quadro
- **CU02.2** - Editar quadro
- **CU02.3** - Excluir quadro
- **CU02.4** - Compartilhar quadro
- **CU02.5** - Definir permissões de acesso ao quadro

#### CU03 - Gerenciamento de Listas
- **CU03.1** - Criar lista
- **CU03.2** - Editar lista
- **CU03.3** - Excluir lista
- **CU03.4** - Reordenar listas
- **CU03.5** - Arquivar lista

#### CU04 - Gerenciamento de Cartões
- **CU04.1** - Criar cartão
- **CU04.2** - Editar cartão
- **CU04.3** - Excluir cartão
- **CU04.4** - Mover cartão entre listas
- **CU04.5** - Adicionar etiquetas ao cartão
- **CU04.6** - Adicionar data de vencimento ao cartão
- **CU04.7** - Adicionar anexos ao cartão
- **CU04.8** - Adicionar checklist ao cartão
- **CU04.9** - Adicionar comentários ao cartão
- **CU04.10** - Arquivar cartão

#### CU05 - Gerenciamento de Membros
- **CU05.1** - Convidar membro para o quadro
- **CU05.2** - Atribuir membro a um cartão
- **CU05.3** - Remover membro do quadro
- **CU05.4** - Definir função do membro no quadro

#### CU06 - Notificações
- **CU06.1** - Configurar preferências de notificação
- **CU06.2** - Receber notificações sobre atividades
- **CU06.3** - Marcar notificação como lida

#### CU07 - Pesquisa e Filtros
- **CU07.1** - Pesquisar cartões
- **CU07.2** - Filtrar cartões por etiqueta
- **CU07.3** - Filtrar cartões por membro
- **CU07.4** - Filtrar cartões por data de vencimento

## 3. Requisitos Não Funcionais

### 3.1 Segurança
- **RNF01** - Toda utilização do sistema requer autenticação do usuário.
- **RNF02** - Os usuários devem realizar a alteração da senha de acesso ao sistema a cada 90 dias.
- **RNF03** - Para usuários administradores, a autenticação deve ser realizada utilizando duplo fator de verificação.
- **RNF04** - As senhas devem ser armazenadas criptografadas no banco de dados.
- **RNF05** - As comunicações com o servidor devem ser realizadas através de conexão segura (HTTPS).
- **RNF06** - O sistema deve implementar proteção contra ataques comuns (SQL Injection, XSS, CSRF).

### 3.2 Usabilidade
- **RNF07** - A interface deve ser responsiva e se adaptar a diferentes tamanhos de tela.
- **RNF08** - O sistema deve possuir uma interface intuitiva, minimizando a curva de aprendizado.
- **RNF09** - O sistema deve utilizar cores que sejam acessíveis a pessoas com daltonismo.
- **RNF10** - O sistema deve prover feedback visual e sonoro para ações importantes.
- **RNF11** - Deve haver atalhos de teclado para as principais funcionalidades.
- **RNF12** - O aplicativo deve seguir os padrões de acessibilidade WCAG 2.1 nível AA.

### 3.3 Confiabilidade
- **RNF13** - O sistema deve possuir mecanismos para recuperação de dados em caso de falhas.
- **RNF14** - Em caso de falha de conectividade, o sistema deve armazenar localmente as alterações para sincronização posterior.
- **RNF15** - O sistema deve realizar backups automáticos periódicos dos dados dos usuários.
- **RNF16** - O tempo de recuperação após uma falha (RTO) deve ser inferior a 4 horas.
- **RNF17** - A perda de dados máxima aceitável (RPO) deve ser inferior a 1 hora.

### 3.4 Desempenho
- **RNF18** - O tempo de resposta para operações básicas deve ser inferior a 2 segundos em 95% dos casos.
- **RNF19** - O sistema deve suportar até 1000 usuários simultâneos sem degradação significativa do desempenho.
- **RNF20** - As operações de sincronização de dados devem ocorrer em tempo real ou com atraso máximo de 5 segundos.
- **RNF21** - O consumo de recursos do sistema deve ser otimizado para dispositivos móveis.
- **RNF22** - O carregamento inicial da aplicação deve ocorrer em menos de 3 segundos em conexões de banda larga.

### 3.5 Suportabilidade
- **RNF23** - O sistema deve funcionar nos navegadores Chrome, Firefox, Safari e Edge em suas versões mais recentes.
- **RNF24** - O sistema deve possuir aplicativos nativos para Android (versão 10 ou superior) e iOS (versão 14 ou superior).
- **RNF25** - O sistema deve permitir a exportação de dados em formatos padrão (JSON, CSV).
- **RNF26** - O sistema deve possuir uma API documentada para integração com outras aplicações.
- **RNF27** - O sistema deve suportar múltiplos idiomas, incluindo português, inglês e espanhol.

### 3.6 Escalabilidade
- **RNF28** - A arquitetura deve permitir escalonamento horizontal para comportar crescimento no número de usuários.
- **RNF29** - O sistema deve suportar o armazenamento de até 10GB de anexos por usuário.
- **RNF30** - O sistema deve suportar até 50 quadros por usuário, 100 listas por quadro e 1000 cartões por lista.

## 4. Regras de Negócio

### 4.1 Regras Gerais
- **RN01** - Um usuário pode pertencer a múltiplos quadros simultaneamente.
- **RN02** - Um quadro deve ter pelo menos um administrador.
- **RN03** - Apenas o criador do quadro ou administradores podem excluir um quadro.
- **RN04** - Um quadro pode ser classificado como público (visível para todos) ou privado (visível apenas para membros).

### 4.2 Regras de Permissões
- **RN05** - As permissões de acesso aos quadros são: Administrador, Editor e Visualizador.
- **RN06** - Administradores podem gerenciar todos os aspectos do quadro, incluindo adicionar/remover membros e definir permissões.
- **RN07** - Editores podem criar, editar e mover listas e cartões, mas não podem alterar configurações do quadro ou gerenciar membros.
- **RN08** - Visualizadores podem apenas ver o conteúdo do quadro, sem fazer alterações.

### 4.3 Regras de Notificação
- **RN09** - Os usuários devem receber notificação quando forem adicionados a um quadro ou atribuídos a um cartão.
- **RN10** - Os usuários devem receber notificação quando um cartão a eles atribuído estiver próximo do vencimento (24h antes).
- **RN11** - Os usuários podem optar por receber notificações por e-mail, notificações no aplicativo, ou ambos.

### 4.4 Regras de Cobrança (Versão Premium)
- **RN12** - A versão gratuita permite até 10 quadros por usuário e 5 membros por quadro.
- **RN13** - A versão premium remove limitações de quadros e membros, além de oferecer recursos adicionais.
- **RN14** - O pagamento da versão premium pode ser mensal ou anual, com desconto para pagamento anual.
- **RN15** - Deve haver um período de teste gratuito de 14 dias para a versão premium.

### 4.5 Regras de Auditoria
- **RN16** - Todas as alterações em cartões e listas devem ser registradas em um histórico de atividades.
- **RN17** - O histórico de atividades deve ser visível para todos os membros do quadro.
- **RN18** - As atividades devem ser armazenadas por pelo menos 90 dias.

## 5. Conclusão

Esta especificação de requisitos define as funcionalidades e características esperadas para o aplicativo de gerenciamento de tarefas tipo Trello. O documento serve como base para o desenvolvimento do sistema e deve ser atualizado conforme necessário para refletir mudanças nos requisitos ao longo do ciclo de desenvolvimento.

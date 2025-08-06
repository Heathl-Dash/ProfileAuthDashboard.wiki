# Documento de Requisitos – Heathl&Dash

## Histórico de Alterações

| Versão | Data       | Descrição                                                                 | Autor               |
|--------|------------|---------------------------------------------------------------------------|---------------------|
| 1.0    | 10/05/2025 | Cria o documento e adiciona informações e requisitos do 01 ao 04          | Maria Gabriella     |
| 1.1    | 11/05/2025 | Adiciona requisitos funcionais do 05 ao 08 e requisitos não funcionais 01 a 03 | Maria Gabriella |
| 1.2    | 12/05/2025 | Revisa e sugere correções ortográficas                                     | Luiz Fernando       |
| 1.3    | 12/05/2025 | Revisa e sugere requisito 09                                               | Lizandro Vieira     |
| 1.4    | 14/05/2025 | Remove requisitos 08 e 09                                                  | Maria Gabriella     |
| 1.5    | 28/05/2025 | Adiciona requisitos não funcionais de auditoria 04 e 05                    | Maria Gabriella     |

---

## Informações Gerais

| Item        | Descrição                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------|
| Projeto     | Sistema web de Saúde e Bem-estar                                                                   |
| Versão      | 1.0                                                                                                |
| Autores     | Maria Gabriella e Aquino Bobô, Luiz Fernando Lins de Aquino Silva, Lizandro Vieira de Souza       |
| Orientador  | Thiago Henrique Freire de Oliveira                                                                 |
| Curso       | Análise e Desenvolvimento de Sistemas                                                              |
| Instituição | Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte - Campus Pau dos Ferros |

---

## Glossário

| Termo          | Definição                                                                               |
|----------------|------------------------------------------------------------------------------------------|
| Meta de passos | Quantidade diária de passos a ser alcançada pelo usuário                               |
| To-do de hábito| Tarefa recorrente que ajuda o usuário a manter uma rotina saudável                     |

---

## Requisitos Funcionais (Histórias de Usuário)

| Código | Título                                      | Prioridade | Critérios de Aceitação                                                                                           |
|--------|---------------------------------------------|------------|------------------------------------------------------------------------------------------------------------------|
| HU-01  | Criação de To-do de Hábito                  | Alta       | Nome, descrição, repetição diária, editar/excluir, to-do permanece após ser feito                              |
| HU-02  | Monitoramento de Consumo de Água            | Baixa      | Meta baseada no peso, sistema exibe progresso                                                                   |
| HU-03  | Cadastro de Garrafa                         | Baixa      | Capacidade em ml ou litros, editar/excluir, armazenado como ml, possibilidade de garrafas pré-cadastradas      |
| HU-04  | Pesquisa de Alimentos                       | Alta       | Buscar alimento e exibir calorias, gordura, açúcar etc.; uso de IA                                              |
| HU-05  | Acompanhamento de Passos                    | Alta       | Definir meta, exibir passos diários e semanais                                                                  |
| HU-06  | Acompanhamento diário (Calorias/Passos/Km)  | Alta       | Exibir gasto calórico, passos e km diários                                                                      |
| HU-07  | Gráficos de Calorias e Passos               | Alta       | Visualização gráfica dos dados                                                                                  |
| HU-09  | Criação de To-do de Tarefas                 | Alta       | Nome e descrição, editar/excluir, to-do é excluído após ser realizado                                           |

> HU-08 foi removido na versão 1.4

---

## Requisitos Não Funcionais

| Código  | Categoria              | Descrição                                                                                                         | Critério de Aceitação                                                                                              | Prioridade |
|---------|------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|------------|
| RNF-01  | Usabilidade/Design     | Mobile First: foco na experiência em dispositivos móveis                                                          | Funcionalidades utilizáveis e legíveis em smartphones (320px a 480px)                                              | Alta       |
| RNF-02  | Usabilidade            | Interface intuitiva e clara                                                                                       | Cadastro de hábito, registro de água e acesso aos dados do dia em até 3 cliques                                    | Média      |
| RNF-03  | Persistência de Dados  | Armazenamento persistente dos dados do usuário                                                                    | Dados permanecem salvos após fechar ou reiniciar navegador                                                         | Alta       |
| RNF-04  | Auditoria              | Log de edições no perfil                                                                                          | Log com campo alterado, novo valor, data/hora e ID do usuário                                                      | Alta       |
| RNF-05  | Auditoria              | Log de pesquisas nutricionais                                                                                     | Registrar termo, resultado, data/hora e ID do usuário a cada pesquisa                                              | Média      |
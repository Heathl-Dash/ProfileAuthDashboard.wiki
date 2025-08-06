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


| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU01 | Como usuário, quero cadastrar metas diárias de ingestão de água para monitorar meu consumo diário. | - O usuário deve poder inserir uma meta diária em ml.<br>- A meta deve ser salva e exibida na tela principal.<br>- O sistema deve validar entradas inválidas (ex: texto ao invés de número). | Alta |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU02 | Como usuário, quero registrar quantos ml de água ingeri para acompanhar minha meta diária. | - O usuário deve poder adicionar valores ingeridos.<br>- A quantidade total ingerida deve ser atualizada em tempo real.<br>- Deve haver confirmação de registro. | Alta |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU03 | Como usuário, quero visualizar meu progresso diário de ingestão de água para saber o quanto falta para atingir a meta. | - Deve haver uma barra de progresso mostrando o percentual consumido.<br>- A barra deve atualizar automaticamente após cada registro.<br>- O valor total ingerido e a meta devem ser exibidos. | Alta |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU04 | Como usuário, quero acessar meu histórico de ingestão de água por dia para acompanhar meu comportamento ao longo do tempo. | - O usuário deve poder selecionar datas para ver o histórico.<br>- O sistema deve exibir os registros por data.<br>- Deve haver gráficos ou listas organizadas. | Média |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU05 | Como usuário, quero receber notificações para lembrar de beber água durante o dia para manter uma boa hidratação. | - O usuário deve poder ativar/desativar lembretes.<br>- Os lembretes devem ter horários personalizáveis.<br>- As notificações devem aparecer mesmo com o app em segundo plano. | Alta |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU06 | Como usuário, quero escolher entre diferentes unidades de medida (ml ou oz) para registrar minha ingestão de água. | - Deve haver uma opção nas configurações para trocar a unidade.<br>- A conversão deve ser feita automaticamente.<br>- Toda a interface deve refletir a unidade escolhida. | Baixa |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU07 | Como usuário, quero que o aplicativo se integre com dispositivos como smartwatches para registrar automaticamente a ingestão de água. | - O app deve se conectar via API com dispositivos compatíveis.<br>- Dados enviados devem ser registrados automaticamente.<br>- O usuário deve ver quais dispositivos estão conectados. | Média |



| Código | História | Critérios de Aceitação | Prioridade |
|--------|----------|------------------------|------------|
| HU08 | Como usuário, quero configurar meu perfil com nome, idade, peso e sexo para um cálculo mais preciso das metas de hidratação. | - O usuário deve poder editar esses dados a qualquer momento.<br>- O sistema deve sugerir uma meta com base nas informações inseridas.<br>- Os dados devem ser salvos com segurança. | Alta |
---

## Requisitos Não Funcionais

| Código  | Categoria              | Descrição                                                                                                         | Critério de Aceitação                                                                                              | Prioridade |
|---------|------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|------------|
| RNF-01  | Usabilidade/Design     | Mobile First: foco na experiência em dispositivos móveis                                                          | Funcionalidades utilizáveis e legíveis em smartphones (320px a 480px)                                              | Alta       |
| RNF-02  | Usabilidade            | Interface intuitiva e clara                                                                                       | Cadastro de hábito, registro de água e acesso aos dados do dia em até 3 cliques                                    | Média      |
| RNF-03  | Persistência de Dados  | Armazenamento persistente dos dados do usuário                                                                    | Dados permanecem salvos após fechar ou reiniciar navegador                                                         | Alta       |
| RNF-04  | Auditoria              | Log de edições no perfil                                                                                          | Log com campo alterado, novo valor, data/hora e ID do usuário                                                      | Alta       |
| RNF-05  | Auditoria              | Log de pesquisas nutricionais                                                                                     | Registrar termo, resultado, data/hora e ID do usuário a cada pesquisa                                              | Média      |
# Definição do processo de software 

O processo de desenvolvimento adotado neste projeto será o Scrum, por se tratar de um
projeto com requisitos mutáveis e necessidade de entregas incrementais. A equipe será
composta por três desenvolvedores full stack, que trabalharão de forma colaborativa.
O ciclo de desenvolvimento será organizado em sprints semanais, com a realização de
reuniões diárias para acompanhamento do progresso e resolução de impedimentos. O
controle de versão será realizado por meio do GitHub, garantindo o rastreamento e a
organização das alterações no código-fonte. Além disso, revisões de código (code reviews)
serão obrigatórias por meio de Pull Requests, assegurando a qualidade do código e o
compartilhamento de conhecimento entre os membros da equipe.
O deploy do projeto será realizado com o uso de conteinerização via Docker, facilitando a
replicação do ambiente de desenvolvimento e produção, além de promover maior
consistência e escalabilidade na entrega da aplicação.
Além disso, o sistema contará com a integração de serviços autorais com APIs externas,
que desempenharão funções específicas dentro da aplicação:
● FitDash: responsável por carregar dados do usuário e guardar dados das caminhadas feitas pelo usuário.
● ProfileDash: Responsável por realizar a autenticação e carregamento de credenciais
do usuário via Google OAuth2.
● NutriDash: Responsável por requisitar e processar dados nutricionais pré-
estabelecidos, com o apoio de Inteligência Artificial.
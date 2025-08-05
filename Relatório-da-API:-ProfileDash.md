# ProfileDash
## POST api/v1/profiles/createprofile/
### Descrição
Este endpoint é usado para criar um novo perfil de usuário. Ele recebe dados como email, senha, nome, etc., e cria uma nova conta no sistema. Se o registro for bem-sucedido, ele retorna imediatamente um par de tokens de acesso (access token) e de refresh (refresh token) para que o usuário possa fazer login automaticamente após o cadastro.
```
Teste
```

## POST api/v1/profiles/token/
### Descrição
Este é o endpoint de login. Ele aceita as credenciais de um usuário (geralmente email e senha) e, se válidas, retorna um novo par de tokens JWT (JSON Web Token). O access token é usado para autenticar as requisições subsequentes do usuário, e o refresh token é usado para obter um novo access token quando o atual expirar.

## POST api/v1/profiles/token/refresh/
### Descrição
Usado para renovar um token de acesso expirado. Este endpoint aceita um refresh token válido e, em troca, emite um novo access token. Isso permite que o usuário continue usando a API sem precisar fazer login novamente, mantendo a segurança, pois o access token tem uma vida útil curta.

## GET api/v1/profiles/retrieveprofile/
### Descrição
Este endpoint permite que um usuário recupere os detalhes do seu próprio perfil. Ele não precisa de um ID de usuário na URL, pois usa o token de autenticação fornecido na requisição para identificar o perfil do usuário logado.

## GET api/v1/profiles/checkprofile/{user_id}/
### Descrição
Esta rota é usada para verificar a existência e a permissão de acesso a um perfil de usuário específico. Ela aceita um user_id como parâmetro e retorna uma resposta indicando se o perfil existe. Além disso, ela verifica se o usuário que faz a requisição tem permissão para acessar os dados do perfil solicitado.

## DELETE api/v1/profiles/destroyprofile/
### Descrição
Permite que um usuário exclua seu próprio perfil. Assim como o endpoint de recuperação, ele usa o token de autenticação para identificar o usuário, garantindo que ninguém possa excluir o perfil de outra pessoa.

## PATCH api/v1/profiles/updateprofile/
### Descrição
Este endpoint é usado para atualizar as informações do perfil do usuário autenticado. Ele identifica o usuário por meio do token passado.
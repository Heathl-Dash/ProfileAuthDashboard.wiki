# ProfileDash
## POST api/v1/profiles/createprofile/
### Descrição
Este endpoint é usado para criar um novo perfil de usuário. Ele recebe dados como email, senha, nome, etc., e cria uma nova conta no sistema. Se o registro for bem-sucedido, ele retorna imediatamente um par de tokens de acesso (access token) e de refresh (refresh token) para que o usuário possa fazer login automaticamente após o cadastro.
### Exemplo de Entrada
```
{
	"name":"User",
	"email": "user@gmail.com",
	"password": "senhadousuario123@",
	"password2": "senhadousuario123@"
}
```
### Exemplo Saída
```
{
	"DashboardProfileAccess": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzU0MzY3MDI1LCJpYXQiOjE3NTQzNjM0MjUsImp0aSI6IjY0NTJjNjdmYjk0ZDQ1MDVhZDJmMmY2NzdhMDE4MjMyIiwidXNlcl9pZCI6OH0.tKMpFmQX07NTQfKd3BccEd-sZxPeEM4ULl8fC9XN98A",
	"DashboardProfileRefresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc1NTIyNzQyNSwiaWF0IjoxNzU0MzYzNDI1LCJqdGkiOiI4OTA2ZGEyN2RkMWY0MGZmOTZjM2I1N2IyMjU5MDljOSIsInVzZXJfaWQiOjh9.LKmfcRdp9lXQN8hCUEK5Pshxav7eeKcOO0KrqlE_rf8"
}
```
## POST api/v1/profiles/token/
### Descrição
Este é o endpoint de login. Ele aceita as credenciais de um usuário (geralmente email e senha) e, se válidas, retorna um novo par de tokens JWT (JSON Web Token). O access token é usado para autenticar as requisições subsequentes do usuário, e o refresh token é usado para obter um novo access token quando o atual expirar.
### Exemplo Entrada
```
{
	"email": "user@gmail.com",
	"password": "senhadousuario123@",
}
``` 
### Exemplo Saída
```
{
	"DashboardProfileAccess": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzU0MzY3MDI1LCJpYXQiOjE3NTQzNjM0MjUsImp0aSI6IjY0NTJjNjdmYjk0ZDQ1MDVhZDJmMmY2NzdhMDE4MjMyIiwidXNlcl9pZCI6OH0.tKMpFmQX07NTQfKd3BccEd-sZxPeEM4ULl8fC9XN98A",
	"DashboardProfileRefresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc1NTIyNzQyNSwiaWF0IjoxNzU0MzYzNDI1LCJqdGkiOiI4OTA2ZGEyN2RkMWY0MGZmOTZjM2I1N2IyMjU5MDljOSIsInVzZXJfaWQiOjh9.LKmfcRdp9lXQN8hCUEK5Pshxav7eeKcOO0KrqlE_rf8"
}
```
## POST api/v1/profiles/token/refresh/
### Descrição
Usado para renovar um token de acesso expirado. Este endpoint aceita um refresh token válido e, em troca, emite um novo access token. Isso permite que o usuário continue usando a API sem precisar fazer login novamente, mantendo a segurança, pois o access token tem uma vida útil curta.
### Exemplo de Entrada
```
	"DashboardProfileRefresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc1NTIyNzQyNSwiaWF0IjoxNzU0MzYzNDI1LCJqdGkiOiI4OTA2ZGEyN2RkMWY0MGZmOTZjM2I1N2IyMjU5MDljOSIsInVzZXJfaWQiOjh9.LKmfcRdp9lXQN8hCUEK5Pshxav7eeKcOO0KrqlE_rf8"
```
### Exemplo de Saída
```
{
	"DashboardProfileAccess": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzU0MzY3MDI1LCJpYXQiOjE3NTQzNjM0MjUsImp0aSI6IjY0NTJjNjdmYjk0ZDQ1MDVhZDJmMmY2NzdhMDE4MjMyIiwidXNlcl9pZCI6OH0.tKMpFmQX07NTQfKd3BccEd-sZxPeEM4ULl8fC9XN98A",
	"DashboardProfileRefresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc1NTIyNzQyNSwiaWF0IjoxNzU0MzYzNDI1LCJqdGkiOiI4OTA2ZGEyN2RkMWY0MGZmOTZjM2I1N2IyMjU5MDljOSIsInVzZXJfaWQiOjh9.LKmfcRdp9lXQN8hCUEK5Pshxav7eeKcOO0KrqlE_rf8"
}
```
## GET api/v1/profiles/retrieveprofile/
### Descrição
Este endpoint permite que um usuário recupere os detalhes do seu próprio perfil. Ele não precisa de um ID de usuário na URL, pois usa o token de autenticação fornecido na requisição para identificar o perfil do usuário logado.
### Exemplo de Saída
```
{
	"id": 1,
	"name": "User",
	"email": "user@gmail.com",
	"weigth": null,
	"heigth": "1.81",
	"age": 22,
	"calc_IMC": 18,
	"imc_classification": "Normal",
	"imc_degree": "0"
}
```
## GET api/v1/profiles/checkprofile/{user_id}/
### Descrição
Esta rota é usada para verificar a existência e a permissão de acesso a um perfil de usuário específico. Ela aceita um user_id como parâmetro e retorna uma resposta indicando se o perfil existe. Além disso, ela verifica se o usuário que faz a requisição tem permissão para acessar os dados do perfil solicitado.
#### Exemplo de Entrada
```
{
	"email": "user@gmail.com",
	"password": "senhadousuario123@",
}
``` 
### Exemplo de saída
```
{
	"exists": true
}
```
## DELETE api/v1/profiles/destroyprofile/
### Descrição
Permite que um usuário exclua seu próprio perfil. Assim como o endpoint de recuperação, ele usa o token de autenticação para identificar o usuário, garantindo que ninguém possa excluir o perfil de outra pessoa. Retorna 204 se funcionar corretamente.

## PATCH api/v1/profiles/updateprofile/
### Descrição
Este endpoint é usado para atualizar as informações do perfil do usuário autenticado. Ele identifica o usuário por meio do token passado.
#### Exemplo de Entrada
```
{
	"weigth": 72,
	"heigth": 1.78,
	"age": 21
}
```
### Exemplo de Saída
```
{
	"id": 1,
	"name": "User",
	"email": "user@gmail.com",
	"weigth": "72.00",
	"heigth": "1.78",
	"age": 21,
	"calc_IMC": 22.72,
	"imc_classification": "Normal",
	"imc_degree": "0"
}
```
## POST /api/v1/logout/
### Descrição
Faz o _logout_ da conta atual. A rota retorna 201 se correto.

## POST /api/v1/profiles/googlelogin/
### Descrição
Carrega o token fornecido pelo Google e traduz ele para o token da aplicação, podendo ser reutilizado na rota de criação do usuário.
### Exemplo de entrada 
```
{
"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzU0MzY3MDI1LCJpYXQiOjE3NTQzNjM0MjUsImp0aSI6IjY0NTJjNjdmYjk0ZDQ1MDVhZDJmMmY2NzdhMDE4MjMyIiwidXNlcl9pZCI6OH0.tKMpFmQX07NTQfKd3BccEd-sZxPeEM4ULl8fC9XN98A"
}
```
### Exemplo de saída
```
{
	"DashboardProfileRefresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc1NTE5NDY5OSwiaWF0IjoxNzU0MzMwNjk5LCJqdGkiOiI5NGJmMzUxMTk0OTQ0Nzc2OGFiMWQ1YTQzZTZiZGJiMyIsInVzZXJfaWQiOjF9.4wcjme8ifDv8N3bQenn3RJ1wNf6XyQ1dSzo-hhECv-0",
	"DashboardProfileAccess": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzU0MzM0Mjk5LCJpYXQiOjE3NTQzMzA2OTksImp0aSI6ImExYjA2MDZiYzAxNDQyZTBhNjU3NzRkMjNjNmQxNjc3IiwidXNlcl9pZCI6MX0.-CpzeP_Y64qheIm2uewoOLaMRN2yOrtvKdfNnFtoPvM"
}
```
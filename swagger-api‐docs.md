[<img width="40" height="40" alt="icons8-seta-responder-50" src="https://github.com/user-attachments/assets/f9b3fd7c-1679-43df-83e2-30d9d1713852" />
](https://github.com/cassiopatrizzi/monitor-cidadao-api/wiki/Home/)

# 📡 Monitor Cidadão API - Guia Swagger

Este documento serve como referência para o uso da documentação Swagger da Monitor Cidadão API. Ideal para adicionar ao Wiki do GitHub!

---

## 🚀 Como acessar a documentação Swagger

- Após iniciar o projeto (`npm start`), acesse:
<div>
<a href="http://localhost:3000/api-docs" target="_blank">http://localhost:3000/api-docs</a>
</div>
<div>
- A interface Swagger permite explorar, testar e visualizar todos os endpoints da API.
</div>

## 🛠️ Como usar o Swagger

1. Abra o link acima no navegador.
2. Navegue pelas seções (Usuários, Relatórios, Informações Urbanas, etc).
3. Clique em um endpoint para ver detalhes, parâmetros, exemplos e testar requisições.
4. Use o botão "Authorize" para autenticar rotas protegidas (JWT).

## 📚 Endpoints disponíveis

| Método | Rota                | Descrição                                 |
|--------|---------------------|-------------------------------------------|
| POST   | /users/register     | Cadastro de novo usuário                  |
| POST   | /users/login        | Login e obtenção de token JWT             |
| GET    | /users/profile      | Consulta perfil do usuário autenticado    |
| PUT    | /users/profile      | Atualização total do perfil               |
| PATCH  | /users/profile      | Atualização parcial do perfil             |
| DELETE | /users/profile      | Exclusão do perfil                        |
| POST   | /reports            | Adicionar relato urbano                   |
| GET    | /reports            | Listar relatos urbanos                    |
| GET    | /info/all           | Informações urbanas agregadas             |


## 🗂️ Esquemas principais (Schemas)

| Nome         | Campos principais                                                                 |
|--------------|-----------------------------------------------------------------------------------|
| UserInput    | name, email, password, city, state                                                |
| UserResponse | name, email, city, state                                                          |
| LoginInput   | email, password                                                                   |
| LoginResponse| token                                                                             |
| ReportInput  | type, description, location                                                       |
| Report       | type, description, location, createdAt                                            |
| AirQuality   | quality, source                                                                   |
| Prefeitura   | city, url                                                                         |
| Places       | info, url                                                                         |

## 💡 Dicas importantes

- Sempre preencha o campo Authorization com o token JWT para acessar rotas protegidas.
- Use exemplos fornecidos no Swagger para facilitar testes.
- Os campos obrigatórios estão destacados na interface.
- Para integração com APIs externas, configure corretamente o arquivo `.env`.
- Não compartilhe tokens, senhas ou dados sensíveis publicamente.
- Em caso de erro, consulte as mensagens de resposta e os códigos HTTP retornados.

---

Para dúvidas ou sugestões, consulte o README principal ou abra uma issue no GitHub!

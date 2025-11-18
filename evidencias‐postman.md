[<img width="40" height="40" alt="icons8-seta-responder-50" src="https://github.com/user-attachments/assets/f9b3fd7c-1679-43df-83e2-30d9d1713852" />
](https://github.com/cassiopatrizzi/monitor-cidadao-api/wiki/Home/)

🧪 Execução dos Testes e Relatório de Evidências
---
A ferramenta Postman foi utilizada para a execução dos testes, que seguiram o plano de teste pré-estabelecido para cada funcionalidade. O processo validou os cenários, garantindo que as requisições, as respostas e as regras de negócio da API se comportassem conforme o esperado. 

### Cadastro e Login

<details>
  <summary><strong>US01 - Testar seção de cadastro e login</strong></summary>
<ul>
<li>
  <p><strong>CT1 - Teste de cadastro de usuário com dados válidos - Retorna status 201 Usuário cadastrado (não validado). E-mail de validação enviado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_1.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT2 - Teste de cadastro com e-mail duplicado - Retorna status 409 mensagem de erro E-mail já cadastrado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_2.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT3 - Teste de cadastro com dados obrigatórios ausentes - Retorna status 400 mensagem de erro Dados obrigatórios ausentes</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_3.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT4 - Teste de login com dados válidos e e-mail validado - Retorna status 200 Token gerado e e-mail validado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_4.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT5 - Teste de login com dados incorretos - Retorna status 401 mensagem de erro de Credenciais inválidas</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_5.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT6 - Teste de login com e-mail não validado - Retorna status 403 mensagem de erro de E-mail não validado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/register-login/US01/US01_id_6.png"
<p>Status: ✅ PASSOU</p>
</details>

### Perfil

<details>
  <summary><strong>US02 - Testar seção do perfil do usuário</strong></summary>
<ul>
<li>
  <p><strong>CT1 - Teste de acesso ao perfil sem token - Retorna status 401 mensagem de Token não fornecido</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_1.png"
<p>Status: ❌ FALHOU</p>
<ul>
<li>
  <p><strong>CT2 - Teste de acesso ao perfil com token inválido - Teste de acesso ao perfil com token inválido</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_1.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT3 - Teste de consulta de perfil autenticado - Retorna status 200 Dados do usuário</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_3.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT4 - Teste de atualização total do perfil - PUT - Retorna status 200 Usuário atualizado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_4.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT5 - Teste de atualização parcial do perfil - PACTH - Retorna status 200 Usuário atualizado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_5.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT6 - Teste de atualização total do perfil com dados obrigatórios ausentes - PUT - Retorna status 400 Dados obrigatórios ausentes</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_6.png"
<p>Status: ❌ FALHOU</p>
<ul>
<li>
  <p><strong>CT7 - Teste de atualização parcial do perfil com dados obrigatórios ausentes - PATCH - Retorna status 400 Dados obrigatórios ausentes</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_7.png"
<p>Status: ❌ FALHOU</p>
<ul>
<li>
  <p><strong>CT8 -Teste de exclusão de perfil - Retorna status 204 nenhum conteúdo retornado</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/users/profile/US02/US02_id_8.png"
<p>Status: ✅ PASSOU</p>
</details>

### Relatórios / Informações

<details>
  <summary><strong>US03 - Testar seção de relatórios e informações</strong></summary>
<ul>
<li>
  <p><strong>CT1 - Teste de criação de relato válido - Retorna status 201 Relato criado com sucesso</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/reports/US03/US03_id_1.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT2 - Teste de criação de relato sem dados obrigatórios - Retorna status 400 Dados obrigatórios ausentes</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/reports/US03/US03_id_2.png"
<p>Status: ✅ PASSOU</p>
<ul>
<li>
  <p><strong>CT3 - Teste de listagem de relatos (vazio) - Retorna status 200 Não há relatos a serem exibidos</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/reports/US03/US03_id_3.png"
<p>Status: ❌ FALHOU</p>
<ul>
<li>
  <p><strong>CT4 - Teste de listagem de relatos (preenchido) - Retorna status 200 Lista de relatos</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/reports/US03/US03_id_4.png"
<p>Status: ✅ PASSOU</p>

### Informações

<ul>
<li>
  <p><strong>CT5 - Adicionar localização e tipo de estabelecimento - Retorna status 200 Informações agregadas retornadas com sucesso</strong></p>
</li>
</ul>
<img src="https://github.com/cassiopatrizzi/monitor-cidadao-api/blob/main/evidencias/postman/info/US03/US03_id_5.png"
<p>Status: ✅ PASSOU</p>

</details>







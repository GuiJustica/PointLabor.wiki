

| Identificação | UC-01 Realizar Cadastro |<br>
| --------------- | --------------- | 
| Função | Realizar o cadastro no sistema |<br>
| Atores | Clientes / Prestadores de Serviços |<br>
| Pré-Condição | Para o Prestador de Serviço é necessário uma comprovação de trabalho |<br>
| Pós-Condição | Salvar os dados informados pelos usuários, permitindo acesso aos serviços da Point Labor |<br>
| Fluxo Principal | 1. Usuário solicita o cadastro como Cliente ou Prestador.<br>
                 2. O Sistema solicita os dados(Nome, e-mail, CPF, endereço e senha).<br>
3. O usuário insere os dados requisitados.<br>
4. O sistema valida os dados inseridos.<br>
5. O sistema envia uma confirmação de cadastro via e-mail fornecido pelo usuário.<br>
6. O Usuário confirma a solicitação no e-mail.<br>
7. O sistema recebe e autoriza o uso do usuário ao software.|<br>
| Fluxo Alternativo | 3a1.1. O Usuário informa os dados a partir da conta Google <br>

3a1.2. Retorna ao passo 4 do Fluxo Principal<br>

| Fluxo de Exceção | 3e1.1. O Usuário não preenche todos os campos requisitado.<br>

3e1.2. O Sistema informa que os dados não foram completamente preenchidos.<br>

3.1.3. Retorna ao passo 2 do Fluxo Principal.<br>


4e1.1. O Usuário preenche os dados incorretamente (e-mail inexistente e/ou senha muito fraca).<br>

4e1.2. O Sistema informa que os dados do usuário não são permitidos.<br>

4e1.3. O Usuário corrige os dados.<br>

4e1.4. Retorna ao passo 4 do Fluxo Principal. |<br>

| Identificação |  |<br>
| Função | |<br>
| Atores |  |<br>
| Pré-Condição | |<br>
| Pós-Condição | |<br>
| Fluxo Principal | |<br>
| Fluxo Alternativo | |<br>
| Fluxo de Exceção | |<br>
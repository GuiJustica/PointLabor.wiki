UC-01 - Realizar Cadastro<br>
Identificaçao: UC-01 Realizar Cadastro<br>
Função: Realizar o cadastro no sistema.<br>
Atores: Clientes / Prestadores de Serviços<br>
Pré-condição: Para o Prestador de Serviço é necessário uma comprovação de trabalho<br>
Pós-condição: Salvar os dados informados pelos usuários, permitindo acesso aos serviços da Point Labor<br>
Fluxo Principal: 1. Usuário solicita o cadastro como Cliente ou Prestador.<br>
                 2. O Sistema solicita os dados(Nome, e-mail, CPF, endereço e senha).<br>
3. O usuário insere os dados requisitados.<br>
4. O sistema valida os dados inseridos.<br>
5. O sistema envia uma confirmação de cadastro via e-mail fornecido pelo usuário.<br>
6. O Usuário confirma a solicitação no e-mail.<br>
7. O sistema recebe e autoriza o uso do usuário ao software.<br>
Fluxo Alternativo: 3a1.1. O Usuário informa os dados a partir da conta Google <br>

3a1.2. Retorna ao passo 4 do Fluxo Principal<br>
Fluxo de Exceção: 3e1.1. O Usuário não preenche todos os campos requisitado<br>

3e1.2. O Sistema informa que os dados não foram completamente preenchidos<br>

3.1.3. Retorna ao passo 2 do Fluxo Principal<br>


4e1.1. O Usuário preenche os dados incorretamente (e-mail inexistente e/ou senha muito fraca)<br>

4e1.2. O Sistema informa que os dados do usuário não são permitidos<br>

4e1.3. O Usuário corrige os dados<br>

4e1.4. Retorna ao passo 4 do Fluxo Principal<br>














Identificaçao: UC-02 - Logar<br>
Função: Conceder acesso ao usuário ao site/aplicativo<br>
Atores: Cliente/Prestadores de Serviços<br>
Pré-condição: Não Há<br>
Pós-condição: O Usuário tem acesso aos seus dados<br>
Fluxo Principal: 1. O Usuário acessa a página de login<br>
2. O sistema pede as informações de acesso.<br>
3. O Usuário informa o e-mail ou cpf e sua senha.<br>
4. O Sistema verifica se os dados informados constam no sistema.<br>
5. O Sistema concede acesso ao Usuário.<br>
Fluxo Alternativo: 3a2.1. O Cliente acessa o sistema pela conta Google.<br>
3a2.2 Retorna ao passo 4 do Fluxo Principal.<br>
Fluxo de Exceção:4e1. O Sistema informa que as credenciais estão erradas<br>


4e1.1.1. O Usuário corrige os dados das credenciais<br>
4e1.1.2. Retornar ao passo 4 do Fluxo Principal<br>


Identificaçao: UC-03 - Consultar Serviços<br>
Função: Cliente consultar os serviços disponíveis pelos prestadores de serviço. <br>
Atores: Cliente<br>
Pré-condição: O Cliente deve estar logado.<br>
Pós-condição: Não há<br>
Fluxo Principal: 1. O Cliente entra na página de tipos de serviço da qual necessita.
2. O Cliente analisa os prestadores de serviço disponíveis.<br>
Fluxo Alternativo: Não há.<br>
Fluxo de Exceção: Não há.<br>

Identificaçao: UC-04 - Solicitar Serviço<br>
Função: Solicitar um serviço para o prestador.<br>
Atores: Cliente<br>
Pré-condição: O Cliente deve estar logado.<br>
Pós-condição: Não há.<br>
Fluxo Principal: 1. O Sistema requisita um formulário com as informações do serviço.<br>
2. O Cliente preenche o formulário com os detalhes do serviço.<br>
3. O Sistema verifica o formulário.<br>
4. O Cliente envia proposta ao Prestador de Serviço escolhido.<br>

Fluxo Alternativo: Não há<br>
Fluxo de Exceção: 2e1.1 O Cliente não preenche o formulário corretamente<br>

3e1.2. O Sistema impede o envio das especificações, informando ao cliente que o formulário está errado.<br>
3e1.2. O Cliente corrige o formulário.<br>
3.1.3. Retorna ao passo 4 do Fluxo Principal.<br>


Identificaçao:UC-05 - Negociar Serviço<br>
Função: Negociação do serviço entre Cliente e Prestador.<br>
Atores: Cliente e Prestador<br>
Pré-condição: Ambos estarem logados<br>
Pós-condição: Não Há<br>
Fluxo Principal: 1. Prestador recebe a proposta enviado pelo cliente (passo 4 do UC-04 - Solicitar Serviço)<br>
2. Prestador analisa e encaminha uma contraproposta ao Cliente.<br>
3. Cliente analisa e confirma a proposta do Prestador.<br>
4. O Sistema recebe a confirmação do serviço e cadastra no sistema.<br>
5. Cliente e Prestador realizam suas partes combinadas.<br>
Fluxo Alternativo: Não Há<br>
Fluxo de Exceção:2e.1. Prestador recusa proposta<br>
2e.1.2. Solicitação finalizada.<br>
3e.1 Cliente recusa proposta<br>
3e.1.2 Solicitação finalizada.<br>




Identificaçao: UC-06 - Realizar Avaliação<br>
Função: Avaliar o serviço realizado<br>
Atores: Cliente e Prestador de Serviço<br>
Pré-condição: Ambos devem estar logados<br>
Pós-condição:Não Há<br>
Fluxo Principal:1. O Sistema disponibiliza um formulário aos Usuário.<br>
2. Cliente e Prestador preenchem o formulário com suas devidas avaliações.<br>
2.1 Cliente e Prestador podem  realizar uma observação mais detalhada sobre o serviço em geral.<br>
3. Cliente e Prestador confirmam e enviam a avaliação ao Sistema.
Fluxo Alternativo:Não Há.<br>
Fluxo de Exceção: 2e.1 Ambos podem não avaliar o serviço realizado.<br>









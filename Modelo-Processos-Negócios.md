-----------------------------------
## Cadastro do Cliente<br>
![cadastroC](https://github.com/GuiJustica/PointLabor/assets/55902652/977dd945-48b5-4e99-8b5c-af0afb1673cd)
### Cliente
Insere os dados de cadastro<br>
-- Entrada: entrada para informações pessoais (nome, e-mail, telefone, etc... )<br>
-- Saída: preenchimento das informações pessoais (nome, e-mail, telefone, etc... )<br>
Confirmação no e-mail<br>
-- Entrada: Recebe e-mail para confirmar cadastro<br>
-- Saída: Confirmação do cadastro<br>
### Point Labor<br>
Recebe dados<br>
-- Entrada: Informações do cliente<br>
-- Saída: Análise das Informações<br>
Envia confirmação no e-mail<br>
-- Entrada: Cadastro sem erros do cliente<br>
-- Saída: Envia pelo e-mail uma confirmação do cadastro<br>
Registra dados<br>
-- Entrada: Informações do cliente e confirmação<br>
-- Saída: Registro do cliente no Banco de Dados<br>

-----------------------------------
## Cadastro do Prestador de Serviço
![cadastroP](https://github.com/GuiJustica/PointLabor/assets/55902652/621708e5-f518-4bc8-a968-7b04df6c8812)
### Prestador de Serviço
Insere os dados de cadastro <br>
-- Entrada: entrada para informações pessoais (nome, e-mail, telefone, etc... ) +  informações profissionais<br>
-- Saída: preenchimento das informações pessoais (nome, e-mail, telefone, etc... ) +  informações profissionais<br>
Confirmação no e-mail<br>
-- Entrada: Recebe e-mail para confirmar cadastro<br>
-- Saída: Confirmação do cadastro<br>
### Point Labor<br>
Recebe dados<br>
-- Entrada: Informações do prestador<br>
-- Saída: Análise das Informações<br>
Envia confirmação no e-mail<br>
-- Entrada: Cadastro sem erros do prestador<br>
-- Saída: Envia pelo e-mail uma confirmação do cadastro<br>
Registra dados<br>
-- Entrada: Informações do cliente e confirmação<br>
-- Saída: Registro do cliente no Banco de Dados<br>


-----------------------------------
## Login do Cliente / Prestador de Serviço.
![login](https://github.com/GuiJustica/PointLabor/assets/55902652/70fa259d-fc6e-4682-9e97-94f233113fb5)

### Cliente / Prestador de Serviço<br>
Insere os dados de Login<br>
-- Entrada: Preenchimento do e-mail e da senha<br>
-- Saída: Login do Cliente / Prestador de Serviço<br>

### Point Labor<br>
Recebe dados<br>
-- Entrada: Dados de e-mail e senha Cliente/Prestador de Serviço<br>
-- Saída: Permissão ou não para logar<br>

----------------------------------
## Sistema de agendamento do serviço entre Cliente e Prestador.
![agendamento](https://github.com/GuiJustica/PointLabor/assets/55902652/7a309e8a-73d8-4348-9af9-085e1efac6d7)
### Cliente<br>
Escolhe o tipo de serviço<br>
-- Entrada: opções variadas de tipos de serviço (jardineiro/enfermeiro/etc)<br>
-- Saída: serviço selecionado<br>
Escolhe o Prestador de Serviço<br>
-- Entrada: Prestadores de serviços disponíveis<br>
-- Saída: Prestador de Serviço escolhido<br>
Faz solicitação do Serviço<br>
-- Entrada: Preenchimento de informações sobre o serviço necessário<br>
-- Saída: Informações sobre o serviço<br>
Recebe Resposta<br>
-- Entrada: Proposta do serviço preenchida pelo prestador<br>
-- Saída: Se aceita ou não a proposta<br>

### Prestador de Serviço<br>
Recebe pedido de serviço<br>
-- Entrada: Informações sobre o serviço dada pelo cliente<br>
-- Saída: se aceita ou não o serviço<br>
Faz a proposta<br>
-- Entrada: Preenchimento de requisitos do serviço (orçamento/data)<br>
-- Saída: Envio dos requisitos do serviço para o cliente<br>
Registra o serviço<br>
-- Entrada: Recebe a confirmação do cliente<br>
-- Saída: Registra o serviço completo <br>
### Point Labor<br>
Faz a revisão e registro<br>
-- Entrada: Registro do serviço pelo Prestador<br>
-- Saída: Registro do serviço no sistema<br>





----------------------------------
## Sistema de avaliação do serviço entre Cliente e Prestador.
![avaliacao](https://github.com/GuiJustica/PointLabor/assets/55902652/41a93c70-5d45-446c-ac72-13b9f6b45f0c)

### Cliente<br>
Avaliação geral por rating de estrela<br>
-- Entrada: Opção para avaliar por sistema de estrela (0-5)<br>
-- Saída: Avaliação <br>
Insere observações adicionais<br>
-- Entrada: Preenchimento de avaliação adicional, se necessária<br>
-- Saída: Texto livre sobre a avaliação<br>

### Prestador de Serviço<br>
Avaliação geral por rating de estrela<br>
-- Entrada: Opção para avaliar por sistema de estrela (0-5)<br>
-- Saída: Avaliação <br>
Insere observações adicionais<br>
-- Entrada: Preenchimento de avaliação adicional, se necessária<br>
-- Saída: Texto livre sobre a avaliação<br>

### Point Labor<br>
Recebe avaliação e registra<br>
-- Entrada: Avaliação por rating do cliente e do prestador de serviço<br>
-- Saída: Registro no sistema<br>
Registro e análise da observação<br>
-- Entrada: Recebe as observações adicionais das avaliações do cliente ou prestador<br>
-- Saída: Análise de positividade/negatividade da observação e registro no sistema<br>



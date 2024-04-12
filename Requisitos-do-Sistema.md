# Requisitos Funcionais<br>
## O Sistema deve:<br>
RFO1 -> Cadastrar os dados do cliente/prestador de serviço.<br>
RFO2 -> Solicitar os dados para login e verifica-los.<br>
RFO3 -> Apresentar os Serviços disponibilizados pela Point Labor para os clientes.<br>
RFO4 -> Apresentar os Prestadores de Serviços do serviço selecionado pelo cliente.<br>
RFO5 -> Apresentar, com prioridade, os Prestadores de Serviços bem avaliados.<br>
RFO6 -> Acompanhar o agendamento de um serviço entre cliente e prestador.<br>
RFO7 -> Registrar os serviços marcados para os clientes e prestadores.<br>
RFO8 -> Solicitar uma avaliação para o cliente e para o prestador em relação ao serviço.<br>
RFO9 -> Modificar a avaliação geral do cliente e do prestador.<br>
<br>
# Requisitos não Funcionais<br>
## O Sistema deve:<br>
### -Restrições técnicas:<br>
RF01 -> Usar como base de dados o postgress<br>
RFO2 -> Ter uma implementação em html e css para organização e design em frontend e em javascript para backend.<br>
RFO3 -> Ser hospedado no Google Cloud Host.<br>
### -Restrições de qualidade:<br>
RFO1 -> Ser multiplataforma.<br>
RFO2 -> Todas as telas devem responder em até 7 segundos.<br>
RFO3 -> Permitir agendamento apenas com login feito.<br>
RFO4 -> Ter disponibilidade 24/7 com pausa para manutenção semanal, se necessário.<br>
<br>
# Stackholders<br>
-> Cliente.(Realizando o cadastro e solicitação do serviço)<br>
-> Prestador de serviço.(Realizando o cadastro e se registrando e realizando os serviços)<br>
-> Desenvolvedores.(Realizando a manutenção das plataformas e atualização do sistema)<br>
-> Google Cloud Host.(Realizando a hospedagem do site)<br>
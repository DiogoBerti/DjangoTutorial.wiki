Os Templates de e-mail foram criados baseando-se nos arquivos HTML enviados pela LexisNexis. 

Existem 3 templates para envio de e-mail nos casos de Free/Trial, sendo que um é enviado assim que o cliente cria seu login free/trial, outro será enviado após 15 dias de trial e o último após 25 dias de trial.

Os templates são: "Day1", "Day15" e "Day25".

# Ações Agendadas:

Para o funcionamento desses templates foi criada uma ação agendada que é chamada de 6 em 6 horas(pode ser alterado). Esta ação verifica todos os leads que estão disponíveis e, baseado no preenchimento do campo 'email_sent', selecione qual o template de e-mail será enviado para o cliente (e se deve ser enviado mesmo um e-mail).

Para verificar as ações agendadas e suas periodicidades, basta navegar até Configurações > Técnico > Automação > Ações agendadas.
Verificar qual a ação agendada que se quer alterar ou consultar(Nesse caso é o registro de nome "Envio de Email (crm.lead)").

Ao abrir o registro, é possível verificar todas as informações referentes à esta ação e editar algumas informações, como por exemplo se ela está ativa ou não (quando ativada, ela vai realizar a ação cada vez que o período setado for atingido).
Também é possível "rodar" a tarefa manualmente usando o botão "Rodar Manualmente".

[!myimage](https://www.google.com.br/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwiVt4yFsqzUAhVJQ5AKHXO3BEYQjRwIBw&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FNatalie_Dormer&psig=AFQjCNHaTa6S0h8bPTtF6qQLCy1_QFpVRQ&ust=1496947467224133)

# Templates:

Os templates de e-mail se encontram no seguinte caminho: Configurações > Técnico > E-mail > Modelos.
Podemos selecionar os modelos que queremos verificar ou alterar apenas procurando pelo Nome de referência.
No caso do E-mail de "Bem-vindo à LexisNexis", o template será encontrado pelo nome "Day1".
Ao abrir o Registro existem muitas opções à serem utilizadas, mas as principais são a Edição do corpo do e-mail e as configurações de e-mail(onde pode-se setar o destinatário, o cc, entre outras informações).

Para preenchimento desses campos deve-se seguir a formatação em jinja (${object.atributo}).

Inline image 2

Ação de envio de e-mail:
As ações descritas acima apenas criam um e-mail utilizando um template pré-definido. A Ação que envia os e-mails pelo servidor até o destinatário é a "Fetchmail Service", e ela deve constar como "Ativa" (flag no campo "Ativo"). Caso isso não ocorra, os e-mails ficaram dispostos na fila de E-mails (para verificar a fila de e-mail, seguir para Configurações > Técnico > E-mail > E-mails.
Nessa fila é possível verificar o e-mail, forçar o envio e até altera-lo antes do envio (lembrando que os e-mails que são criados baseados em templates são excluídos automaticamente quando enviados devido a esta opção estar marcada no próprio template).


OBS IMPORTANTE:

Para os casos que serão carregados na base e não houver interesse no envio de e-mail de "Bem vindo", é necessário carregar estes casos com o valor 1 no field "email_sent", caso contrário este valor será 0 por default, acarretando no envio do e-mail assim que a ação agendada for chamada.
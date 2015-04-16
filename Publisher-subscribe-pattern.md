#Publisher/Subscribe pattern

PPCA_SOA disponibiliza um módulo chamado **ppca_event_mq.erl** para implementar o pattern publisher/subscribe. Este módulo disponibiliza as seguintes funções:

1) adiciona_evento/1

2) registra_interesse/2

3) notifica_evento/2

4) lista_evento/0

5) lista_interesse/0


O exemplo abaixo demonstra o funcionamento do processo ppca_event_mq:

'''
erl
1> ppca_event_mq:start().
true

'''
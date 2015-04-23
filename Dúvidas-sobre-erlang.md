% EXPLICAÇÃO DO MODULO AFILE_SERVER

% modulo servidor, afile_server eh um atom para identifcar o modulo
-module(afile_server).

-export([start/1, loop/1]).

% aqui comeca o cliente vai chamar afile:server:start(“c:\”) por exemplo
% vai chamar spawn (cria processo) e executar loop
% o loop recebe o Diretório que o cliente passou

start(Dir) -> spawn(afile_server, loop, [Dir]).

loop(Dir) ->
	% aqui processa as mensagens
    receive
	{Client, list_dir} ->
	    Client ! {self(), file:list_dir(Dir)};
	{Client, {get_file, File}} ->
	    Full = filename:join(Dir, File),
	    Client ! {self(), file:read_file(Full)}
    end,
    loop(Dir).

ok
sempre quando compile dá um número diferente


agora vamos simular um cliente no prompt do erl

Servidor = afile_server:start(“c:\”).
executa isso
ta demorando
pronto?
nao
vai nao, como faço pra parar?


ctrl + c
depois pressione a

vai sair do erl
depois entra novamente


depois digita isso na sequencia
c(afile_server).
l(afile_server).
afile_server:start(".").






todo processo tem uma caixa de mensagem
o prompt erl tambm eh um processo
ento tb tem uma caixa de mensagem

quando declaramos uma variavel Servidor = afile_server:start(“c:”)
ns fizemos spawn dentro de start
ento criamos um processo
e guardamos o PID (identificador de processo) na varivel

at ai tudo bem?
tudo, agora to entendo melhor. o livro nao explica assim.


pois  o Argstron achou que todos sabiam 

vamos l

agora temos  dois processos
processo 1 -> o proprio prompt erl 
processo 2 -> o Servidor que eh do tipo afile_server 

agora 

cada um tem uma caixa de mensagem

quando enviamos mensagem com ! 

um processo envia uma carta para outro processo

Servidor ! { self(), list_dir}.

estamos mandando uma mensagem para Servidor
depois do !  a mensagem

e eh uma tupla
tuplas sao {  }

no pode esquecer disso


o primeiro parmetro da tupla  quem manda mensagem
self()  uma funcao que retorna o pid do processo atual

esse self() eh do prompt do erl
o segundo parametro  eh um atom

list_dir  


quando o processo Servidor ler a mensagem no seu loop

vai casar o padro  {  Cliente,  list_dir}

TODAS AS VARIAVEIS  SO MAIUSCULA

depois de processar a mensagem, o Servidor vai querer mandar resposta


Cliente eh o pid de quem enviou  a mensagem

dai ele envia uma mensagem

vai cair na caixa de mensagem do prompt erl
que como falei tambm eh um processo


ele vai processar


nos usamos flush() para descarregar  o buffer do prompt


entendeu?
sim


eh assim para todos os servidores
fiquei feliz agora.
estava desde cedo tentando entender esse trecho.
o livro nao é bom.

ao enviar mensagem, geralmente o primeiro parâmetro  self()
porque?
explica resumido.
lhe fiz uma pergunta, sabe responder?
sim..é uma resposta do servidor

noop
assim,  eh como se fosse uma carta na vida real
se voc no se identificar na carta, como oquem recebe a mensagem vai saber responder


vai haver casos que no precisa retorno, dai nem precisa passar self()

vc vai ver isso no ppca_soa

entendeu?
agora sim. no livro fala que o client e o identificador.


ok


outra coisa eu posso enviar qualquer coisa na mesngem aps o !

nao precisa ser tupla

Eliene ! ola


estou mandando uma mensagem do tipo atom ola para Eliene

eh isso

everton, te agradeço muito.
agora vou ler novamente esse trecho. pra fixar melhor. e ler todo o seu comentário.
não apaga.
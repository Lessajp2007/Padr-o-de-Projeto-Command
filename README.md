# Padrão De Projeto Command


Padrão de Projeto — Command

Disciplina: Engenharia de Software II
Acadêmico: João Pedro Lessa
Padrão escolhido: Command (Comando)
Categoria: Comportamental

1. Introdução

O Command é um padrão de projeto comportamental que transforma um pedido em um objeto independente, contendo todas as informações sobre ele. Com isso, é possível separar quem faz o pedido de quem o executa, além de desfazer, enfileirar, agendar e registrar ações.

2. História — O Zeca e os bilhetes da final

Slide 1 — A final Zeca é técnico do time de futsal da firma. O time chegou à final do campeonato, e ele sonha em ganhar o título antes de se aposentar. Ao lado dele está o Zé, seu auxiliar. O ginásio está lotado.

Slide 2 — Domingo No começo do campeonato, tudo era simples. Havia poucas ordens, o ginásio estava vazio, e quando o Zeca falava todo mundo ouvia.

Slide 3 — O barulho da final Na final, o ginásio vira um barulho só, com torcida e tambor, e os jogadores precisam levar a mão ao ouvido para tentar escutar. Além disso, o jogo muda a cada minuto: "marca o 10", "sobe a linha", "goleiro na linha", "volta todo mundo".

Slide 4 — Gritos no ar Zeca grita cada ordem direto para um jogador: "Beto, marca o 10!". O Beto não ouve. Quando ouve, é substituído, e a ordem some junto com ele.

Slide 5 — 20 ordens São 5 jogadores em quadra, com 4 ordens cada: 20 ordens para lembrar. Cada substituição obriga o Zeca a repetir tudo para quem entrou.

Ele não consegue desfazer uma ordem errada, nem deixar uma sequência combinada para os dois últimos minutos. No fim, ninguém sabe o que ele mandou.

Slide 6 — Bilhete Zeca percebe que a ordem só existe no ar. Então passa a escrever cada ordem num bilhete com três coisas: quem faz, o que fazer e como desfazer.

Slide 7 — O Zé entrega O Zeca escreve, e o Zé apenas entrega o papel dobrado e diz "executa", sem precisar entender de futsal. O jogador lê e faz a jogada.

Os bilhetes usados vão para uma pilha. Se uma ideia deu errado, o Zé pega o último e executa o "como desfazer". Para os dois últimos minutos, o Zeca deixa uma fila de bilhetes pronta.

Slide 8 — Novo Surge uma situação nova na final. Basta escrever um bilhete novo, e nenhum dos que já existiam precisou mudar.

Slide 9 — Command Isso é exatamente o padrão de projeto comportamental chamado Command, ou Comando.

Slide 10 — Aplicação no software Na programação, encontramos o mesmo cenário. O Ctrl+Z dos editores guarda cada ação como um objeto numa pilha. Filas de tarefas guardam o pedido para executar depois. O botão de um menu não sabe o que faz, só dispara o comando que recebeu.

Slide 11 — Quando? Vale usar o Command quando é preciso separar quem pede de quem executa, ou desfazer, enfileirar, agendar e registrar ações.

Ele atrapalha quando a ação é simples e chamar o método direto já resolve. Cada comando vira uma classe, o bilhete vira burocracia, e nem tudo se desfaz: gol sofrido não volta.

Slide 12 — Créditos Integrante e link do repositório.

3. Relação entre a história e o padrão
Na história	No padrão
A ordem em forma de bilhete	Command (objeto que representa um pedido)
"Executa" e "como desfazer" em todo bilhete	Interface Command (execute() e undo())
Bilhete "Beto marca o 10", "goleiro na linha"	Commands concretos
O jogador que lê o bilhete e faz a jogada	Receiver (quem realmente executa)
O Zé, que entrega o bilhete sem entender de futsal	Invoker (dispara sem saber o que o comando faz)
O Zeca escrevendo e escolhendo o bilhete	Client (cria o comando e liga ao Receiver)
A pilha de bilhetes usados	Histórico de comandos (base do desfazer)
A fila de bilhetes para os últimos minutos	Fila de comandos (execução adiada)
O grito direto para cada jogador	Chamada direta ao Receiver (solução sem o padrão)
4. Comparação com e sem Command
Sem Command

Cada ordem fica amarrada a um jogador e a um momento. Se o jogador sai ou não ouve, a ordem se perde. Não dá para desfazer, enfileirar nem lembrar o que foi mandado.

No software, quem pede chama diretamente o método de quem executa. O pedido não existe como objeto, então não há como desfazer, agendar ou registrar a ação, e o solicitante fica acoplado ao executor.

Com Command

A ordem é um objeto que o técnico cria, o auxiliar entrega e o jogador executa. Quem pede não depende de quem executa, e dá para desfazer, enfileirar e registrar.

No software, o pedido vira um objeto com execute() e undo(). O Invoker apenas dispara o comando, e o Receiver realiza o trabalho de fato.

5. Pontos fortes
Separa quem pede de quem executa.
Permite desfazer e refazer.
Permite enfileirar, agendar e registrar ações.
Permite montar macros (comandos compostos).
Dá para criar comandos novos sem alterar os existentes.
6. Pontos fracos
Aumenta o número de classes, uma por comando.
Adiciona uma camada que é exagero para ações simples.
Desfazer exige guardar o estado anterior.
Algumas ações não têm volta (como e-mail enviado).
O histórico ocupa memória.
7. Quando utilizar o Command?
Quando é preciso separar quem pede de quem executa.
Quando é preciso desfazer e refazer ações.
Quando é preciso enfileirar, agendar ou registrar operações.
Quando se deseja montar sequências de ações (macros).
8. Quando não utilizar o Command?
Quando a ação é simples e chamar o método direto já resolve.
Quando não há necessidade de desfazer, enfileirar, agendar ou registrar.
Quando a criação de uma classe por comando só adiciona burocracia.
Quando a ação é irreversível e o desfazer não faz sentido (como enviar e-mail ou cobrar cartão).
9. Perguntas prováveis

Command × Strategy? O Strategy troca como algo é feito (algoritmos alternativos para o mesmo objetivo). O Command guarda um pedido específico para executar, desfazer, enfileirar ou registrar.

Por que não chamar o método direto? Para ação simples, chamar direto é melhor. O Command compensa quando é preciso desfazer, enfileirar, agendar ou registrar.

Como funciona o desfazer? Cada comando sabe reverter o que fez. O sistema guarda os executados numa pilha e, para desfazer, pega o último e chama undo().

Dá para desfazer tudo? Não. Ações irreversíveis, como enviar e-mail ou cobrar cartão, não têm volta simples.

Quem é o Invoker na história? O Zé: entrega o bilhete e manda executar sem saber o que está escrito.

10. Slides da apresentação

A apresentação foi desenvolvida em formato storytelling na plataforma Gamma, com uma imagem e uma única palavra em destaque por slide. O nome "Command" só aparece no slide 9.

Slide	Palavra	O que aparece
1	Final	Zeca de costas, com as mãos juntas, olhando o ginásio lotado; um bilhete no bolso
2	Simplicidade	Zeca com prancheta e bilhete conversando com os jogadores numa quadra tranquila
3	Caos	Zeca gritando com as mãos na boca, jogadores correndo, torcida ao fundo; um bilhete no chão
4	Ruído	Dois jogadores disputando a bola enquanto Zeca gesticula ao fundo; um bilhete caído
5	Sobrecarga	Zeca suado com o apito, cercado de cronômetros e setas, prancheta com um bilhete
6	Bilhete	Mãos escrevendo bilhetes, com uma fila de bilhetes dobrados ao lado
7	Execução	Zeca entregando o bilhete ao jogador, que passa adiante e o outro executa
8	Novidade	Zeca escrevendo um bilhete novo, placar em 00:48 e prancheta com bolsos de bilhetes
9	Command	Zeca erguendo o bilhete certo, com os jogadores em posição
10	Software	Pilha de bilhetes e caixas com ícones de lista, desfazer e documento, jogadores comemorando

O arquivo PDF da apresentação está disponível neste repositório.

11. Fontes das imagens

Todas as imagens dos slides 1 a 10 foram geradas por inteligência artificial e inseridas na plataforma Gamma, especificamente para este trabalho.

Slide	Imagem	Fonte
1	Zeca olhando o ginásio lotado	IA generativa — Gamma
2	Zeca conversando com os jogadores	IA generativa — Gamma
3	Zeca gritando durante o jogo	IA generativa — Gamma
4	Jogadores em disputa, Zeca ao fundo	IA generativa — Gamma
5	Zeca sobrecarregado	IA generativa — Gamma
6	Zeca escrevendo bilhetes	IA generativa — Gamma
7	Entrega do bilhete ao jogador	IA generativa — Gamma
8	Zeca escrevendo um bilhete novo	IA generativa — Gamma
9	Zeca com o bilhete em destaque	IA generativa — Gamma
10	Bilhetes e ícones de software	IA generativa — Gamma

Os personagens e acontecimentos apresentados são fictícios.

12. Referências bibliográficas
Refactoring Guru — Command: https://refactoring.guru/pt-br/design-patterns/command
Refactoring Guru — Padrões de Projeto: https://refactoring.guru/pt-br/design-patterns/
GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 1994.

Autor: João Pedro Lessa
Disciplina: Engenharia de Software II
Instituição: SENAC-RS
Ano: 2026

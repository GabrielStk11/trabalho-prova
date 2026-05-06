Desafio 1: Sistema de Votação para Representante
1. Problema que o programa resolve:

O sistema tem como objetivo facilitar o processo de votação para escolha do representante de turma. Ele permite que os alunos registrem seus votos em três candidatos disponíveis (Ana, Bruno ou Carlos), garantindo que apenas nomes válidos sejam aceitos. Quando o usuário digita "fim", o programa encerra a coleta de votos, realiza a contagem automaticamente e informa o vencedor ou se houve empate.

2. Estruturas utilizadas:
Lista (list): Armazena todos os votos inseridos e permite fazer a contagem de forma simples.
Laço de repetição (while True): Mantém o programa em execução contínua até que seja finalizado.
Condicionais (if/else): Verificam se o voto é válido e ajudam a determinar o resultado final.
Dicionário (dict): Relaciona cada candidato à quantidade de votos recebidos.
3. Como executar:

No terminal, execute o arquivo do desafio (por exemplo: python desafio1.py). O programa exibirá os candidatos e aguardará os votos. Para finalizar, basta digitar fim.

4. Exemplo:

Entrada:

Candidatos:
1 Ana
2 Bruno
3 Carlos
Digite o nome do candidato (fim para encerrar):

Saída possível:

Resultado final da votação:
Ana: 2 votos
Bruno: 3 votos
Carlos: 3 votos
Empate entre os candidatos.

ou

Resultado final da votação:
Ana: 5 votos
Bruno: 2 votos
Carlos: 2 votos
Candidato vencedor: Ana
Desafio 2: Editor de Texto (Pilha - LIFO)
1. Problema que o programa resolve:

Esse programa simula a função de desfazer de um editor de texto. Ele permite adicionar palavras e remover sempre a última inserida, seguindo o conceito de pilha (LIFO). Também evita erros caso o usuário tente desfazer sem ter conteúdo armazenado.

2. Estruturas utilizadas:
Lista como Pilha: Implementa o comportamento LIFO (último a entrar, primeiro a sair).
Métodos append() e pop(): Para adicionar e remover palavras.
Laço de repetição e condicionais: Controlam o funcionamento do menu interativo.
Manipulação de string: Uso do " ".join() para formar frases completas.
3. Como executar:

Execute o arquivo (python desafio2.py). Um menu com opções será exibido, e o usuário poderá escolher o que deseja fazer digitando um número.

4. Exemplo:

Entrada:

EDITOR DE TEXTO
[1] Digitar palavra
[2] Desfazer última palavra
[3] Exibir texto
[4] Encerrar
Escolha uma opção:

Saídas possíveis:

Digite uma palavra: minha
Palavra adicionada com sucesso: minha
Digite uma palavra: terra
Palavra adicionada com sucesso: terra
Texto atual: minha terra
Última palavra removida: terra
Desafio 3: Fila de Atendimento (Fila - FIFO)
1. Problema que o programa resolve:

O sistema organiza a ordem de atendimento em uma secretaria acadêmica, respeitando a sequência de chegada dos alunos. Ou seja, quem entra primeiro na fila será atendido primeiro, evitando confusão ou injustiça. Também impede chamadas quando não há ninguém aguardando.

2. Estruturas utilizadas:
Lista como Fila: Seguindo o conceito FIFO (primeiro a entrar, primeiro a sair).
Métodos append() e pop(0): Para adicionar no final e remover do início da fila.
Laços e condicionais: Controlam o menu e evitam erros.
Função enumerate(): Ajuda a exibir a fila numerada automaticamente.
3. Como executar:

Execute o arquivo (python desafio3.py). Utilize o menu para adicionar alunos, chamar o próximo ou visualizar a fila.

4. Exemplo:

Entrada:

SECRETARIA ACADÊMICA
[1] Retirar senha
[2] Chamar próximo
[3] Ver fila
[4] Sair
Escolha uma opção:

Saídas possíveis:

Informe o nome do aluno: Marco
Marco foi adicionado à fila.
Fila de atendimento:
1º - Marco
Atendendo agora: Marco
Nenhum aluno na fila no momento.
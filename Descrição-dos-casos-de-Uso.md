# Casos de uso requisitar monitor
## Fluxo de evento normal:
 1. O professor cria um mensagem informando a matéria requisitada, quantidade de vagas e se existe alguma observação.
 2. O sistema envia essa mensagem ao diretor.
 

# Casos de uso visualizar horário
## Fluxo de evento normal:
 1.O sistema busca o horário registrado de cada monitor deste semestre e exibe o resultado.
 

# Casos de uso registrar presença
## Fluxo de evento normal:
 1. O monitor informa:dia,hora_inicio,hora_fim,assunto e alunos participantes.[Exceção 1]
 2. O sistema registra o atendimento.
## Fluxo de evento de exceção:
 1.   Exceção 1: A(s) matrícula(s) não existe(m).
 a.O sistema de informar ao monitor sobre o problema.
 b.Retorna ao passo 1.
 

# Casos de uso inscrever vaga
## Fluxo de evento normal:
|Fluxo| Passos |
|-------------|---------|
|Cadastro para vaga|1. O aluno seleciona a vaga e confirma a opção.[Exceção 1]{RN05}  |
|                  |2. O sistema envia mensagem para o diretor de ensino informando a matrícula(do aluno) com a vaga pretendida. |
|Cadastro para vaga|3. O sistema envia mensagem para o aluno informa a confirmação na vaga.|
|Cadastro para vaga|4. O sistema envia mensagem para o professor, que requisitou aquela vaga, informando a matrícula do aluno.|
|Alteração de inscrição|1. O aluno seleciona a nova vaga de monitoria.|
|Alteração de inscrição|2. O sistema envia mensagem para o aluno informando a alteração.|
|Cancelamento de inscrição|1. O sistema apaga o cadastro do aluno.|
|Cancelamento de inscrição|2. O sistema envia mensagem para o aluno informando o cancelamento do processo.|
## Fluxo de evento de exceção:
|Fluxo| Passos |
|-------------|---------| 
|Cadastro para vaga| 2.  Exceção 1: O aluno selecionou 2 ou mais vagas.|
|Cadastro para vaga| a.  O sistema informa que somente é possível uma seleção.|
|Cadastro para vaga| b.  Retorna ao passo 2.|
  
# Casos de uso enviar mensagem
## Fluxo de evento normal:
 1. O remetente informa: destinatário(s), título, conteúdo.[Exceção 1]
 2. O sistema envia a mensagem a todos os destinatários.
## Fluxo de evento de exceção:
 Exceção 1.a: O destinatário não existe
 1a.1 O sistema informa ao cliente sobre o problema.
 1a.2 Retorna ao passo 1.
 

# Casos de uso escolher monitor
## Fluxo de evento normal: 
 1. O professor informa ao sistema qual é o candidato escolhido.
 2. incluir caso de uso cadastrar monitor. 

# Caso de uso abrir processo seletivo.
## Fluxo de evento normal:
 1. O diretor define as datas.
 2. O sistema informa aos professores, sobre a abertura de requisições, e informa aos alunos sobre a inscrição para vagas.

# Caso de uso avaliar monitor
## Fluxo de evento normal:
 1. O aluno informa: a nota e o comentário.
 
# Caso de uso consultar matéria.
## Fluxo de evento normal
 1. O sistema de monitoria informa a matricula do aluno.[Exceção 1]
## Fluxo de exceção
 Exceção 1.a: Falha ao obter informações.
 1a.1 O sistema informa ao usuário o problema.
 1a.2 O sistema termina o processo.

# Caso de uso gerar relatório.
## Fluxo de evento normal
 1. O sistema informa ao diretor os relatórios.

# Casos de uso Cadastrais
|Caso de uso| Ações | Detalhes |
|-------------|---------|---------|
|Cadastra matéria | I,A,C | [I] Informar: Nome,periodoNecessário, curso.[E,A] Não é possível se houver turma em andamento.|
|Cadastra diretor | I,A,C  | [I] informar: nome,email,matricula.  |
|Cadastra professor| I,A,C  | [I]informar: nome,email,matricula.  |
|Cadastra monitor| I,A,C  | [I] informar: aluno?(nome,email,matricula,semestreEntrada),horario |
|Cadastra aluno| I,A,C  | [I] informar:nome,email,matricula,semestreEntrada  |
|Cadastra turma| I,A,C  | [I] informar: semestre, e materia  |
|Cadastra curso| I,A,C  | [I] informar: diretor,nome, horario  |
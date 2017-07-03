# Casos de uso requisitar monitor
## Fluxo de evento normal:
 1. O professor cria um mensagem informando a matéria requisitada, quantidade de vagas e se existe alguma observação.
 2. O sistema envia essa mensagem ao diretor.
 

# Casos de uso horário monitoria
## Fluxo de evento normal:
 1.O sistema busca o horário registrado de cada monitor deste semestre e exibe o resultado.
 

# Casos de uso registrar atendimento
## Fluxo de evento normal:
 1. O monitor deve informar: data, hora de início, hora de término, conteúdo e matrícula dos participantes.[Exceção 1]
 2. O sistema registra o atendimento.
## Fluxo de evento de exceção:
 1.   Exceção 1: A(s) matrícula(s) não existe(m).
 a.O sistema de informar ao monitor sobre o problema.
 b.Retorna ao passo 1.
 

# Casos de uso inscrever para vaga
## Fluxo de evento normal:
|Fluxo| Passos |
|-------------|---------|
|Cadastro para vaga|1. O aluno seleciona a vaga e confirma a opção.[Exceção 1]{RN05}  |
|Cadastro para vaga|2. O sistema envia mensagem para o diretor de ensino informando a matrícula(do aluno) com a vaga pretendida. |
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

 
# Casos de uso cadastrar monitor
## Fluxo de evento normal:
 1. O diretor insere no sistema um novo monitor, passando a matricula do aluno.
 

# Casos de uso enviar mensagem
## Fluxo de evento normal:
 1. O remetente informa: destinatário(s), título, conteúdo.[Exceção 1]
 2. O sistema envia a mensagem a todos os destinatários.
## Fluxo de evento de exceção:
 Exceção 1: O destinatário não existe
 1. O sistema informa ao cliente sobre o problema.
 2. Retorna ao passo 1.
 

# Casos de uso escolher monitor
## Fluxo de evento normal: 
 1. O professor informa ao sistema qual é o candidato escolhido.
 2. O sistema informa ao direto qual é o aluno a ser cadastrado, como monitor.
 

# Casos de uso abrir inscrições
## Fluxo de evento normal:
 1. O diretor determina o dia e duração do evento.
 2. O sistema envia mensagem para os alunos, informando a abertura de inscrições.
 

# Casos de uso abrir pedidos
## Fluxo de evento normal:
 1. O diretor determina o dia e duração do evento.
 2. O Sistema envia mensagem para os professores, informando a abertura.

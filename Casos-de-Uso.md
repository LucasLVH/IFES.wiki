# Casos de uso requisitar monitor
## Fluxo de evento normal:
### O professor cria um mensagem informando a matéria requisitada, quantidade de vagas e se existe alguma observação.
### O sistema envia essa mensagem ao diretor.
 
# Casos de uso horário monitoria
## Fluxo de evento normal:
### O sistema busca o horário registrado de cada monitor deste semestre e exibe o resultado.
 
# Casos de uso registrar atendimento
## Fluxo de evento normal:
### O monitor deve informar: data, hora de início, hora de término, conteúdo e matrícula dos participantes.[Exceção 1]
### O sistema registra o atendimento.
## Fluxo de evento de exceção:
###       1.   Exceção 1: A(s) matrícula(s) não existe(m).
### O sistema de informar ao monitor sobre o problema.
### Retorna ao passo 1.
 
# Casos de uso inscrever para vaga
## Fluxo de evento normal:
|Identificador|Descrição|Prioridade|Depende de|
|-------------|---------|----------|----------|
|RF01|Eu, como estudante, gostaria de ser notificado informando quando o edital estiver disponível, com a confirmação da inscrição em vaga de monitoria e resultado da seleção, para não perder a oportunidade.|Must|n/a|

|-------------|---------|
|Cadastro para vaga|O aluno seleciona a vaga e confirma a opção.[Exceção 1](RN05)
O sistema envia mensagem para o diretor de ensino informando a matrícula(do aluno) com a vaga pretendida.
O sistema envia mensagem para o aluno informa a confirmação na vaga.
O sistema envia mensagem para o professor, que requisitou aquela vaga, informando a matrícula do aluno.|



Alteração de inscrição
O aluno seleciona a nova vaga de monitoria.
O sistema envia mensagem para o aluno informando a alteração.

Cancelamento de inscrição
O sistema apaga o cadastro do aluno.
O sistema envia mensagem para o aluno informando o cancelamento do processo.
 
## Fluxo de evento de exceção:
 
Cadastro para vaga
  2.  Exceção 1: O aluno selecionou 2 ou mais vagas.
O sistema informa que somente é possível uma seleção.
Retorna ao passo 2.
 
# Casos de uso cadastrar monitor
## Fluxo de evento normal:
### O diretor insere no sistema um novo monitor, passando 
 
# Casos de uso enviar mensagem
## Fluxo de evento normal:
### O remetente informa: destinatário(s), título, conteúdo.[Exceção 1]
### O sistema envia a mensagem a todos os destinatários.
 
## Fluxo de evento de exceção:
### Exceção 1: O destinatário não existe
### O sistema de informar ao cliente sobre o problema.
### Retorna ao passo 1.
 
# Casos de uso escolher monitor
## Fluxo de evento normal:
 
# Casos de uso abrir inscrições
## Fluxo de evento normal:
 
 

## Requisitos Funcionais(Histórias de Usuário)
|Identificador|Descrição|Prioridade|Depende de|
|-------------|---------|----------|----------|
|RF01|Eu, como estudante, gostaria de ser notificado informando quando o edital estiver disponível, com a confirmação da inscrição em vaga de monitoria e resultado da seleção, para não perder a oportunidade.|Must|n/a|
|RF02|Eu, como diretor de ensino, gostaria de saber quais são as matérias que recebem pedidos para monitores, a frequência da presença dos monitores e a frequência de participação de alunos, melhor direcionar requerimentos de monitores.|Must|RF07,RF03|
|RF03|Eu, como professor, gostaria de poder requisitar monitores para as matérias que leciono pois eles ajudaram meus alunos.|Must|n/a|
|RF04|Eu, como aluno, gostaria de saber quais são as vagas de monitoria que estão disponíveis para poder me candidatar.|Must|RF01|
|RF05|Eu, como professor, gostaria de saber quais alunos se inscreveram para a minha matéria para que possa avaliá-los.|Must|RF01|
|RF06|Eu, como cliente, gostaria de um canal para enviar mensagens para outros clientes.|Must|n/a|
|RF07|Eu, como monitor, preciso registrar a minha presença para receber definir pagamento.|Must|n/a|
|RF08|Eu, como cliente, gostaria de saber quais são os horários de monitoria para poder participar.|Must|n/a|
|RF09|Eu, como diretor, gostaria de poder estabelecer um período em que os alunos poderão se inscrever para vagas de monitores.|Should|n/a|
|RF10|Eu, como diretor, gostaria de novos cursos e matérias.|Should|n/a|


## Requisitos Não-Funcionais
|Identificador|Descrição|Categoria|Escopo|Prioridade|
|-------------|---------|---------|------|----------|
|RNF01|O sistema deve retornar resposta em 3(três) segundos.|Performasse|Aplicação|Must|
|RNF02|O sistema deve funcionar nos principais navegadores de internet.|Usabilidade|Aplicação|Must|
|RNF03|O sistema tem que funcionar 24 horas por dia.|Disponibilidade|Aplicação|Must|
|RNF04|O usuário deverá em menos de 5 cliques conseguir encontrar o que procura.|Facilidade de Aprendizado|Aplicação|Must|
|RNF05|O sistema tem que pedir dados do sistema acadêmico do IFES como matérias concluídas e coeficiente de rendimento.|Usabilidade|Sistema|Must|

## Regras de Negócio
|Identificador|Descrição|Prioridade|Depende de|
|-------------|---------|----------|----------|
|RN01|A extensão deve seguir o layout padrão estabelecido pelo sistema acadêmico do ifes. |Must|n/a|
|RN02|Existe uma quantidade máxima de monitores, estabelecida pela administração do IFES.|Must|n/a|
|RN03|As vagas de monitores estão divididas entre todos os curso e um conjunto livre. |Must|RN02|
|RN04|A Administração do IFES determina a quantidade de monitores para cada matéria. |Must|RN02|
|RN05|Cada aluno somente pode se inscrever em somente uma monitoria. |Must|n/a|
|RN06|Um aluno somente pode ser inscreve se ele já tiver feito a matéria e ter sido aprovado. |Must|n/a|
|RN07|O professor pode pedir mais de um monitor para uma matéria.|Must|n/a|
|RN08|O monitor é obrigado a registrar a sua presença.|Must|n/a|



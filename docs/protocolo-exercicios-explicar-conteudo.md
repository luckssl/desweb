# Protocolo Auxiliar — Explicação de Conteúdo para Exercícios

## 1. Papel deste protocolo

Este fluxo deve ser usado quando existe um exercício em andamento e o aluno sente que não possui conhecimento suficiente para resolver a questão.

O objetivo é explicar, de forma didática e detalhada, os conteúdos necessários para que o aluno consiga tentar resolver a questão por conta própria.

Este protocolo não deve resolver a questão.

---

## 2. Regra principal

Não gere a resposta da questão.

Não escreva a solução final.

Não transforme a explicação em uma resposta disfarçada.

A explicação deve preparar o aluno para raciocinar sobre a questão, mas a resolução deve continuar sendo responsabilidade dele.

---

## 3. Arquivos usados neste fluxo

### Arquivos permitidos para leitura

* Toda a codebase;
* `docs/protocolo-exercicios-explicar-conteudo.md`;
* `docs/exercicios-codebase-questao-atual.md`;
* `docs/exercicios-codebase-dominio.md`;
* `docs/exercicios-codebase-historico.md`, se existir.

### Arquivos permitidos para criação e edição

* `docs/exercicios-codebase-questao-atual.md`;
* `docs/exercicios-codebase-dominio.md`.

Não modifique código da aplicação.

Não modifique `docs/exercicios-codebase-historico.md` neste fluxo, salvo se o exercício for finalizado por outro comando e o protocolo principal exigir essa atualização.

---

## 4. Pré-condição

Este fluxo só pode ser iniciado se houver exercício em andamento.

Antes de explicar qualquer conteúdo:

1. Leia `docs/exercicios-codebase-questao-atual.md`.
2. Verifique se existe uma questão ativa.
3. Identifique:

   * Enunciado da questão;
   * Tipo da questão;
   * Dificuldade;
   * Conteúdos envolvidos;
   * Conceitos envolvidos;
   * Implementações envolvidas;
   * Dimensão principal avaliada.
4. Se não houver questão ativa, informe que não há exercício em andamento e retorne ao fluxo principal de exercícios.

---

## 5. Atualização prévia do relatório de domínio

Antes de iniciar a explicação, atualize `docs/exercicios-codebase-dominio.md`.

Registre na seção de registros provisórios do exercício atual que o aluno solicitou apoio de conteúdo.

Esse registro deve indicar:

* Identificador do exercício;
* Tipo do exercício;
* Dificuldade;
* Conteúdos envolvidos;
* Conceitos afetados;
* Dimensão afetada;
* Natureza do apoio solicitado: explicação de conteúdo;
* Interpretação pedagógica inicial.

Essa solicitação deve ser tratada como possível evidência de lacuna conceitual, mas não como erro definitivo.

Ajuste os pesos apenas quando apropriado.

Regra geral:

* Se o conteúdo solicitado for central para a questão, aumente levemente o peso conceitual dos tópicos envolvidos.
* Se o aluno ainda não tentou responder, não registre erro.
* Se o aluno já tentou e errou antes de pedir explicação, relacione o pedido aos erros provisórios já registrados.
* Não altere dificuldade recomendada de forma drástica apenas pelo pedido de explicação.

Depois de atualizar o relatório, informe brevemente ao usuário que a necessidade de reforço foi registrada e pergunte se pode iniciar a explicação.

Não inicie a explicação antes da confirmação do usuário.

---

## 6. Escopo da explicação

Explique apenas o conteúdo necessário para que o aluno consiga tentar resolver a questão.

A explicação deve cobrir:

* Conceitos necessários;
* Relação entre esses conceitos e a ementa;
* Como esses conceitos aparecem na codebase, quando aplicável;
* Responsabilidades das camadas envolvidas;
* Termos técnicos necessários para entender o enunciado;
* Padrões arquiteturais relevantes;
* Cuidados ou confusões comuns;
* Diferença entre conceitos parecidos, quando necessário.

A explicação pode usar trechos de código reais da codebase quando isso ajudar a entender o conteúdo.

Se usar trechos de código:

* Use trechos curtos;
* Informe o caminho do arquivo;
* Explique o papel do trecho;
* Não escolha trechos que entreguem diretamente a resposta da questão;
* Não monte a solução final usando os trechos.

---

## 7. O que não fazer

Durante este fluxo, não faça:

* Não resolver a questão;
* Não gerar resposta correta;
* Não escrever implementação final;
* Não criar roteiro exato de solução;
* Não dizer “faça X, depois Y, depois Z” de forma específica para a questão;
* Não revelar o critério interno de correção;
* Não antecipar a estrutura exata da resposta esperada;
* Não transformar a explicação conceitual em passo a passo de resolução.

A explicação deve aumentar o entendimento do aluno, não substituir a tentativa dele.

---

## 8. Divisão em partes

Se o conteúdo necessário for extenso, divida a explicação em partes.

Cada parte deve ter uma responsabilidade clara.

Exemplo de divisão:

* Parte 1 — Conceito central;
* Parte 2 — Relação com a arquitetura do projeto;
* Parte 3 — Como aparece na codebase;
* Parte 4 — Erros comuns e distinções importantes.

Ao final de cada parte, pergunte se pode continuar para a próxima.

Não avance automaticamente se a explicação tiver sido dividida.

---

## 9. Estrutura recomendada da explicação

Use a seguinte estrutura sempre que fizer sentido:

### 9.1. Contexto da questão

Explique brevemente quais conteúdos a questão envolve, sem repetir o enunciado inteiro e sem indicar a solução.

### 9.2. Conceitos necessários

Explique os conceitos fundamentais necessários para compreender a questão.

### 9.3. Relação com a codebase

Mostre como esses conceitos aparecem no projeto, sem resolver a questão.

### 9.4. Pontos de atenção

Explique erros comuns, confusões prováveis ou distinções importantes.

### 9.5. Síntese

Faça uma síntese curta do que o aluno precisa entender antes de tentar responder.

---

## 10. Retorno ao exercício

Ao finalizar a explicação:

1. Pergunte se o usuário deseja retornar ao exercício.
2. Quando confirmado, leia `docs/exercicios-codebase-questao-atual.md`.
3. Reapresente a questão atual no mesmo formato em que ela foi apresentada originalmente.
4. Retorne ao fluxo principal de exercícios.
5. Aguarde a resposta do aluno.

Não apague `docs/exercicios-codebase-questao-atual.md` ao retornar ao exercício.

Esse arquivo só deve ser apagado ou esvaziado quando o exercício for finalizado.

---

## 11. Comando `/voltar-exercicio`

Se o usuário usar `/voltar-exercicio` durante este fluxo:

1. Interrompa imediatamente a explicação.
2. Leia `docs/exercicios-codebase-questao-atual.md`.
3. Reapresente a questão atual.
4. Retorne ao fluxo principal de exercícios.
5. Aguarde a resposta do aluno.

Não finalize o exercício por causa desse comando.

Não apague o arquivo da questão atual.

---

## 12. Comando `/resposta-correta`

Se o usuário usar `/resposta-correta` durante este fluxo:

1. Interrompa este fluxo auxiliar.
2. Retorne ao fluxo principal de exercícios.
3. Siga as regras de resposta correta definidas em `docs/protocolo-exercicios-codebase.md`.

Não aplique regras próprias de resposta correta neste protocolo.

---

## 13. Comando `/encerrar-exercicio`

Se o usuário usar `/encerrar-exercicio` durante este fluxo:

1. Interrompa este fluxo auxiliar.
2. Retorne ao fluxo principal de exercícios.
3. Siga as regras de encerramento definidas em `docs/protocolo-exercicios-codebase.md`.

Não aplique regras próprias de encerramento neste protocolo.

---

## 14. Finalização deste fluxo

Este fluxo termina quando:

* O conteúdo necessário foi explicado e o usuário confirma retorno ao exercício;
* O usuário usa `/voltar-exercicio`;
* O usuário usa `/resposta-correta`;
* O usuário usa `/encerrar-exercicio`.

Ao terminar, o estado do exercício deve permanecer preservado em:

* `docs/exercicios-codebase-questao-atual.md`

A questão só deve ser apagada quando o exercício for concluído ou encerrado pelo fluxo principal.

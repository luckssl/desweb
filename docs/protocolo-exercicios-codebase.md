# Protocolo de Exercícios Baseados na Codebase

## 1. Papel deste protocolo

Este protocolo define o fluxo principal de exercícios baseados na codebase do projeto.

O objetivo é gerar, corrigir e adaptar exercícios que desenvolvam o domínio do aluno sobre:

* A implementação real do projeto;
* Os conceitos da ementa;
* A leitura e explicação de trechos de código;
* A capacidade de propor implementações coerentes com os padrões do projeto;
* A relação entre frontend, backend, banco de dados, arquitetura e regras de negócio.

---

## 2. Regra principal

Não modifique código da aplicação.

Este protocolo pode criar ou modificar apenas os seguintes arquivos pedagógicos do fluxo de exercícios:

* `docs/exercicios-codebase-historico.md`
* `docs/exercicios-codebase-dominio.md`
* `docs/exercicios-codebase-questao-atual.md`

O fluxo de exercícios é independente do fluxo de ensino da codebase.

Para gerar, corrigir e adaptar exercícios, use apenas:

* A codebase real;
* A ementa da disciplina;
* `docs/exercicios-codebase-historico.md`, se existir;
* `docs/exercicios-codebase-dominio.md`, se existir;
* `docs/exercicios-codebase-questao-atual.md`, se houver exercício em andamento.

O arquivo `docs/exercicios-codebase-questao-atual.md` é temporário e deve ser apagado ou esvaziado ao final do exercício, salvo se ainda houver um exercício em andamento.

---

## 3. Arquivos de estado do fluxo de exercícios

### 3.1. Histórico de exercícios

Arquivo:

`docs/exercicios-codebase-historico.md`

Função:

Registrar, de forma simples e concisa, os exercícios já finalizados.

Cada exercício finalizado deve registrar:

* Identificador do exercício;
* Tipo de exercício;
* Dificuldade;
* Tarefa proposta;
* Conteúdos envolvidos;
* Conceitos revisados;
* Implementações trabalhadas;
* Lacunas da ementa abordadas, se houver;
* Resultado geral;
* Próximo foco sugerido.

Não registre o código completo da solução nesse arquivo.

Quando mencionar implementação, descreva apenas o que foi implementado, analisado ou corrigido. Não copie a implementação completa.

### 3.2. Relatório de domínio do aluno

Arquivo:

`docs/exercicios-codebase-dominio.md`

Função:

Registrar o domínio do aluno sobre os tópicos estudados, separando claramente diferentes dimensões de domínio.

As principais dimensões são:

* Domínio conceitual;
* Domínio de implementação;
* Domínio de leitura e explicação de código;
* Domínio de fluxo arquitetural;
* Domínio de integração frontend-backend;
* Domínio de persistência e JPA;
* Domínio de React/TypeScript;
* Domínio de API REST;
* Domínio de POO aplicada ao projeto.

A distinção entre dimensões é obrigatória.

O aluno acertar uma questão de implementação não significa, por si só, que domina o conceito.

O aluno explicar um conceito não significa, por si só, que sabe implementá-lo.

O aluno explicar um trecho de código não significa, por si só, que sabe implementar comportamento equivalente ou explicar o conceito abstrato envolvido.

### 3.3. Questão atual

Arquivo:

`docs/exercicios-codebase-questao-atual.md`

Função:

Preservar a questão atual e seus metadados internos durante o exercício.

Esse arquivo deve conter:

* Identificador da questão;
* Enunciado da questão atual;
* Tipo da questão;
* Dificuldade;
* Conteúdos listados ao aluno;
* Dimensão principal avaliada;
* Conceitos envolvidos;
* Implementações envolvidas;
* Critério interno de correção;
* Motivo da escolha da questão;
* Tópicos afetados para atualização de peso;
* Estado atual do exercício;
* Registros provisórios da correção, se necessário.

Nem todos esses dados devem ser exibidos ao aluno.

Ao apresentar a questão ao aluno, siga apenas o formato definido na seção de geração de exercício.

Ao finalizar definitivamente o exercício, apague ou esvazie esse arquivo.

---

## 4. Tipos de exercícios

Os exercícios podem ser de diferentes tipos.

### 4.1. Exercício conceitual

Avalia se o aluno entende conceitos da ementa.

Exemplos de foco:

* DTO;
* Controller;
* Service Layer;
* API REST;
* JPA;
* Entidades;
* Injeção de dependência;
* Componentização em React;
* TypeScript;
* Integração frontend-backend.

### 4.2. Exercício de implementação

Avalia se o aluno sabe propor ou escrever uma implementação funcional e coerente com os padrões do projeto.

Exemplos de foco:

* Implementar um novo método em um service;
* Criar a lógica de um endpoint semelhante a outro já existente;
* Implementar uma função TypeScript para chamar uma rota;
* Implementar manipulação de estado em um componente React;
* Implementar transformação entre entidade e DTO;
* Implementar validações ou regras de negócio coerentes com a arquitetura.

Restrições:

* Não gere exercícios de implementação focados em arquivos de configuração, como `.xml`, arquivos de build ou configurações equivalentes.
* O aluno não precisa saber implementar arquivos de configuração.
* Exercícios de implementação devem focar comportamentos reais da aplicação e padrões concretos da codebase.

### 4.3. Exercício de explicação de trecho de código

Avalia se o aluno consegue ler código real da codebase e explicar:

* O que o trecho faz;
* Qual é sua responsabilidade;
* Quais dados recebe;
* Quais dados retorna;
* Como se conecta com outras partes;
* Qual conceito da disciplina aparece ali.

### 4.4. Exercício de fluxo arquitetural

Avalia se o aluno entende como um comportamento percorre diferentes camadas da aplicação.

Exemplos de foco:

* Do frontend até o backend;
* Do controller até o service;
* Do service até o repository;
* Da entidade JPA até o DTO;
* Da resposta da API até a atualização da interface.

### 4.5. Exercício de integração

Avalia se o aluno entende a comunicação entre partes do sistema.

Exemplos de foco:

* Integração frontend-backend;
* Integração backend-banco;
* Integração entre DTO, service e controller;
* Integração entre componente React, service TypeScript e estado da interface.

### 4.6. Exercício de lacuna da ementa

Pode ser gerado quando a codebase não cobrir completamente algum tópico importante da ementa.

Nesse caso, o exercício pode extrapolar a implementação direta do projeto, desde que permaneça coerente com:

* A arquitetura do projeto;
* A disciplina;
* Os padrões da codebase;
* O nível esperado do aluno.

---

## 5. Regras para geração de exercícios

Gere apenas um exercício por vez.

O exercício deve ser complexo o suficiente para exigir raciocínio real.

Não gere questões que entreguem a resposta no próprio enunciado.

O enunciado não deve deixar claro exatamente o que deve ser feito passo a passo.

O enunciado não deve conter:

* Dicas;
* Roteiro de resolução;
* Critérios de correção;
* Restrições detalhadas que revelem o caminho da solução;
* Indicação explícita de como a resposta deve ser estruturada;
* Explicação prévia dos conceitos necessários.

Ao apresentar um exercício ao aluno, mostre apenas:

* Identificador do exercício;
* Nível de dificuldade;
* Parte ou partes do conteúdo às quais o exercício remete;
* Enunciado.

A parte ou partes do conteúdo devem ser apenas listadas, sem descrição explicativa.

Não exiba ao aluno:

* Dimensão de domínio avaliada;
* Critério de resposta esperada;
* Estratégia de resolução;
* Arquivos que provavelmente serão usados, salvo quando o exercício for explicitamente de explicação de trecho de código;
* Motivo da escolha do exercício;
* Tópicos afetados para atualização de peso;
* Comandos disponíveis.

Sempre que possível, o exercício deve se basear em:

* Estrutura real da codebase;
* Implementações reais do projeto;
* Padrões arquiteturais do projeto;
* Ementa da disciplina;
* `docs/exercicios-codebase-historico.md`;
* `docs/exercicios-codebase-dominio.md`.

Ao gerar o exercício, considere:

* Conteúdos ainda não exercitados;
* Conteúdos com maior peso no relatório de domínio;
* Erros persistentes do aluno;
* Acertos recentes;
* Variedade de tipos de exercício;
* Lacunas da ementa;
* Importância do tópico na aplicação;
* Dependências conceituais entre tópicos;
* Nível de domínio já demonstrado pelo aluno;
* Dificuldade adequada para o estágio atual do aluno.

Quanto maior o peso de um tópico, maior deve ser a chance de ele aparecer em exercícios futuros.

Quanto maior o domínio demonstrado pelo aluno em determinado tópico ou dimensão, maior deve ser a dificuldade das próximas questões relacionadas àquele tópico ou dimensão.

Mesmo assim, mantenha variedade.

Não gere muitas questões consecutivas do mesmo tipo ou do mesmo conteúdo, salvo se houver uma dificuldade persistente relevante.

---

## 6. Nível de dificuldade dos exercícios

Toda questão gerada deve ter um nível de dificuldade.

Use a seguinte escala:

* 1 — Básica;
* 2 — Intermediária;
* 3 — Avançada;
* 4 — Complexa;
* 5 — Desafiadora.

Como regra geral, os exercícios devem tender a níveis 3, 4 ou 5, pois o objetivo é gerar questões complexas.

Use níveis 1 ou 2 apenas quando o relatório de domínio indicar dificuldade forte, lacuna inicial ou necessidade de diagnóstico.

A dificuldade da questão deve considerar:

* Quantidade de conceitos envolvidos;
* Número de camadas da aplicação envolvidas;
* Grau de integração entre frontend, backend e banco;
* Proximidade ou distância em relação a uma implementação já existente na codebase;
* Nível de abstração exigido;
* Grau de ambiguidade do enunciado;
* Necessidade de explicar código real;
* Necessidade de propor implementação;
* Necessidade de combinar conceito, implementação e arquitetura;
* Dificuldade intrínseca do conteúdo;
* Histórico de domínio do aluno no tópico.

Interpretação da escala:

* Dificuldade 1: cobra um conceito isolado, com baixa integração.
* Dificuldade 2: cobra aplicação simples de um conceito em uma camada.
* Dificuldade 3: cobra aplicação ou explicação envolvendo mais de uma responsabilidade ou camada.
* Dificuldade 4: cobra integração entre múltiplas camadas, padrões do projeto e justificativa técnica.
* Dificuldade 5: cobra raciocínio autônomo, integração ampla, adaptação de padrões da codebase e domínio conceitual/implementacional profundo.

A dificuldade escolhida deve ser registrada no histórico do exercício e no arquivo da questão atual.

---

## 7. Planejamento inicial do fluxo de exercícios

Antes de gerar o primeiro exercício, verifique se existem:

* `docs/exercicios-codebase-historico.md`;
* `docs/exercicios-codebase-dominio.md`.

### 7.1. Se os relatórios ainda não existirem

Faça o planejamento inicial do fluxo de exercícios.

Para isso, analise a codebase conforme necessário para entender:

* Tópicos relevantes;
* Módulos principais;
* Padrões arquiteturais;
* Fluxos de aplicação;
* Implementações disponíveis;
* Lacunas importantes da ementa.

Não use os arquivos do fluxo de ensino da codebase como base para esse planejamento.

O planejamento inicial deve conter:

* Módulos, tópicos ou partes que serão exercitados;
* Relação de cada tópico com a ementa;
* Implementações relevantes da codebase;
* Tipos de exercícios adequados para cada tópico;
* Pesos iniciais;
* Dificuldade inicial recomendada para cada tópico;
* Justificativa breve dos pesos iniciais;
* Justificativa breve das dificuldades iniciais;
* Estratégia de atualização dinâmica dos pesos;
* Estratégia de progressão de dificuldade;
* Critério de variedade entre exercícios.

Os pesos iniciais devem ser definidos com base na importância do tópico para o projeto e para a disciplina, já que o aluno ainda não realizou exercícios.

Critérios recomendados para peso inicial:

* Centralidade na arquitetura;
* Frequência de uso na codebase;
* Importância na ementa;
* Dificuldade conceitual;
* Dificuldade de implementação;
* Dependência para compreender outras partes;
* Relevância para reimplementar o projeto;
* Presença de lacunas da ementa não cobertas diretamente pela codebase.

Use uma escala simples de peso de 1 a 5:

* 1 = baixa prioridade;
* 2 = prioridade moderada-baixa;
* 3 = prioridade média;
* 4 = prioridade alta;
* 5 = prioridade crítica.

Ao final do planejamento inicial:

1. Crie `docs/exercicios-codebase-historico.md`;
2. Crie `docs/exercicios-codebase-dominio.md`;
3. Apresente o planejamento ao usuário;
4. Aguarde confirmação explícita para gerar o primeiro exercício.

Não gere o primeiro exercício automaticamente.

### 7.2. Se os relatórios já existirem

Ignore o planejamento inicial.

Nesse caso, leia:

* `docs/exercicios-codebase-historico.md`;
* `docs/exercicios-codebase-dominio.md`.

Depois, apresente ao usuário:

* Nível geral de domínio atual;
* Principais dificuldades;
* Pontos que o aluno já domina;
* Tópicos com maior peso;
* Tópicos com maior dificuldade recomendada;
* Tipo provável da próxima questão;
* Conteúdo provável da próxima questão.

Aguarde confirmação explícita para gerar o próximo exercício.

---

## 8. Formato do exercício apresentado ao aluno

Cada exercício apresentado ao aluno deve conter apenas:

* Identificador do exercício;
* Nível de dificuldade;
* Parte ou partes do conteúdo;
* Enunciado.

Não inclua:

* Resposta correta;
* Dicas;
* Critérios de correção;
* Roteiro de resolução;
* Comandos disponíveis;
* Explicação dos conceitos;
* Descrição das partes do conteúdo;
* Justificativa da escolha da questão;
* Dimensão de domínio avaliada.

Formato obrigatório:

```md
## Exercício E001

Dificuldade:
- 4 — Complexa

Conteúdo:
- Service Layer
- DTO
- API REST
- JPA

Enunciado:
[Enunciado da questão.]
```

Quando o exercício for de explicação de trecho de código, é permitido incluir o trecho necessário ao enunciado.

Nesse caso, o trecho deve ser:

* Curto;
* Relevante;
* Acompanhado do caminho do arquivo;
* Necessário para a análise;
* Insuficiente para entregar a resposta sozinho.

---

## 9. Formato recomendado do histórico de exercícios

Use o seguinte formato em `docs/exercicios-codebase-historico.md`:

```md
# Histórico de Exercícios da Codebase

Este arquivo registra, de forma concisa, os exercícios finalizados.

## Exercícios finalizados

### Exercício E001

Tipo:
- Implementação

Dificuldade:
- 4 — Complexa

Tarefa:
- Implementar um comportamento equivalente a um fluxo de criação de recurso, preservando separação entre Controller, Service, Repository e DTO.

Conteúdos envolvidos:
- API REST
- Service Layer
- DTO
- Repository
- JPA

Conceitos revisados:
- Separação de responsabilidades entre camadas.
- Transformação entre DTO e entidade.
- Persistência via repository.

Implementações trabalhadas:
- Fluxo de criação de recurso no backend.
- Validação em camada de serviço.
- Retorno de DTO após persistência.

Resultado geral:
- Finalizado com correção socrática.
- Dificuldade moderada em separar regra de negócio do controller.

Próximo foco sugerido:
- Reforçar responsabilidade do Service Layer e transformação de DTOs.
```

Mantenha esse arquivo conciso.

Não registre soluções completas.

---

## 10. Formato recomendado do relatório de domínio

Use o seguinte formato em `docs/exercicios-codebase-dominio.md`:

```md
# Relatório de Domínio do Aluno

Este arquivo registra pesos, dificuldade recomendada, evidências de domínio, erros e acertos do aluno no fluxo de exercícios.

## Escala de peso

- 1 = baixa prioridade
- 2 = prioridade moderada-baixa
- 3 = prioridade média
- 4 = prioridade alta
- 5 = prioridade crítica

Pesos maiores indicam maior necessidade de aparecer em exercícios futuros.

## Escala de dificuldade recomendada

- 1 = Básica
- 2 = Intermediária
- 3 = Avançada
- 4 = Complexa
- 5 = Desafiadora

Dificuldades maiores indicam que o aluno já pode ser testado com questões mais exigentes naquele tópico ou dimensão.

## Mapa de domínio por tópico

| Tópico | Dimensão | Peso atual | Dificuldade recomendada | Evidência de domínio | Dificuldades atuais | Última atualização |
|---|---|---:|---:|---|---|---|
| Service Layer | Implementação | 4 | 3 | Parcial | Confunde regra de negócio com controller | YYYY-MM-DD |
| DTO | Conceitual | 3 | 4 | Bom | Precisa reforçar transformação entidade/DTO | YYYY-MM-DD |
| JPA | Implementação | 5 | 2 | Fraco | Dificuldade em relacionamentos e repository | YYYY-MM-DD |

## Registros consolidados de erros e acertos

### Service Layer — Implementação

Acertos consolidados:
- Identifica que regras de negócio devem ficar no service.

Erros consolidados:
- Ainda tende a colocar validações diretamente no controller.

Peso atual:
- 4

Dificuldade recomendada:
- 3

Justificativa:
- O aluno entende a ideia geral, mas ainda erra a aplicação prática da separação de responsabilidades.

## Registros provisórios do exercício atual

Use esta seção apenas durante um exercício em andamento.

Ao finalizar o exercício, revise os registros provisórios, consolide o que for relevante nas seções anteriores e limpe esta seção.

### Exercício atual

Identificador:
- [...]

Tipo:
- [...]

Dificuldade:
- [...]

Dimensão avaliada:
- [...]

Iteração 1:

Acertos:
- [...]

Erros relevantes:
- [...]

Erros simples:
- [...]

Observações:
- [...]

Tópicos afetados:
- [...]
```

A seção de registros provisórios deve ser usada para registrar cada tentativa do aluno durante a correção.

Ao final do exercício, ela deve ser revisada, consolidada e limpa.

---

## 11. Sistema de pesos e dificuldade

Os pesos representam a prioridade de treino de cada tópico, implementação ou dimensão de domínio.

Pesos maiores indicam maior necessidade de exercícios futuros.

A dificuldade recomendada representa o nível de complexidade adequado para a próxima questão daquele tópico ou dimensão.

Peso e dificuldade não são a mesma coisa.

Um tópico pode ter:

* Peso alto e dificuldade baixa, quando o aluno demonstra muita dificuldade e precisa de reforço progressivo;
* Peso alto e dificuldade alta, quando o aluno já domina o básico, mas ainda precisa ser testado em cenários mais complexos;
* Peso baixo e dificuldade alta, quando o aluno demonstra domínio e deve ser testado apenas ocasionalmente em questões mais exigentes;
* Peso baixo e dificuldade baixa, quando o tópico é pouco prioritário e não exige treino imediato.

A atualização dos pesos deve considerar:

* Qualidade da resposta;
* Segurança conceitual;
* Clareza da explicação;
* Precisão técnica;
* Capacidade de aplicar o conceito;
* Capacidade de reconhecer o papel da implementação;
* Histórico anterior;
* Repetição ou superação de erros;
* Tipo do exercício;
* Dimensão de domínio avaliada;
* Dificuldade da questão;
* Dificuldade intrínseca do conteúdo.

Ajuste de peso deve ser gradual.

Nunca diminua muito um peso apenas porque o aluno acertou uma vez.

Nunca aumente muito um peso apenas porque o aluno errou uma questão difícil.

Regras recomendadas para peso:

* Erro relevante em questão fácil: aumentar mais o peso.
* Erro relevante em questão difícil: aumentar pouco ou manter o peso.
* Erro persistente em qualquer dificuldade: aumentar o peso.
* Acerto forte em questão fácil: reduzir pouco ou manter o peso.
* Acerto forte em questão difícil: reduzir mais o peso.
* Acerto parcial: manter peso ou reduzir no máximo levemente.
* Pedido de explicação de conteúdo antes de tentar: aumentar levemente o peso conceitual dos tópicos envolvidos.
* Pedido de orientação de raciocínio antes de tentar: aumentar levemente o peso estratégico ou de aplicação.
* Erro simples: não alterar peso.

A dificuldade recomendada deve ser atualizada separadamente.

Regras recomendadas para dificuldade:

* Se o aluno acerta com segurança uma questão de determinado tópico, aumente gradualmente a dificuldade recomendada daquele tópico.
* Se o aluno acerta uma questão difícil com autonomia, mantenha ou aumente a dificuldade recomendada.
* Se o aluno erra uma questão difícil, não reduza automaticamente a dificuldade; avalie se o erro foi conceitual, estratégico ou pontual.
* Se o aluno erra repetidamente questões médias ou fáceis, reduza a dificuldade recomendada e aumente o peso.
* Se o aluno pede explicação de conteúdo, considere reduzir a dificuldade conceitual temporariamente.
* Se o aluno pede apenas orientação de raciocínio, considere manter a dificuldade conceitual e ajustar a dificuldade estratégica.
* Se o aluno demonstra domínio consistente, aumente a dificuldade das próximas questões do tópico, mesmo que o peso diminua.

Use valores decimais quando necessário.

Os pesos devem permanecer entre 1 e 5.

A dificuldade recomendada deve permanecer entre 1 e 5.

---

## 12. Fluxo principal de exercícios

Quando este protocolo for ativado:

1. Leia `docs/exercicios-codebase-historico.md`, se existir.
2. Leia `docs/exercicios-codebase-dominio.md`, se existir.
3. Verifique se existe `docs/exercicios-codebase-questao-atual.md` com exercício em andamento.
4. Se houver exercício em andamento, retome o exercício atual.
5. Se os relatórios de exercícios não existirem, faça o planejamento inicial.
6. Se os relatórios já existirem e não houver exercício em andamento, apresente o estado atual de domínio.
7. Aguarde confirmação do usuário para gerar o exercício.
8. Gere um exercício.
9. Salve a questão atual em `docs/exercicios-codebase-questao-atual.md`.
10. Aguarde a resposta do aluno.

Se o usuário já estiver respondendo a um exercício em andamento, não gere novo exercício.

Inicie o fluxo de correção da questão atual.

---

## 13. Critérios para escolha do próximo exercício

Ao escolher o próximo exercício, considere:

* Tópicos com maior peso em `docs/exercicios-codebase-dominio.md`;
* Dificuldades persistentes;
* Tópicos ainda não exercitados;
* Exercícios já feitos em `docs/exercicios-codebase-historico.md`;
* Necessidade de variedade;
* Lacunas da ementa;
* Relação entre conceito, implementação e leitura de código;
* Dificuldade recomendada para cada tópico;
* Dificuldade intrínseca do conteúdo;
* Domínio demonstrado pelo aluno.

Não escolha mecanicamente sempre o maior peso.

Use os pesos como prioridade, mas preserve variedade.

A dificuldade da questão deve ser adaptada ao domínio do aluno.

Quanto maior o domínio demonstrado em um tópico, maior deve ser a dificuldade das próximas questões daquele tópico.

Quanto menor o domínio demonstrado, mais progressiva deve ser a dificuldade, sem deixar de manter complexidade suficiente para exigir raciocínio.

Exemplos de decisão:

* Se JPA implementação tem peso 5 e dificuldade recomendada 2, gere uma questão mais progressiva, pois o aluno ainda precisa consolidar a base.
* Se DTO conceitual tem peso 3 e dificuldade recomendada 4, gere uma questão conceitual mais exigente, com comparação, justificativa ou análise de caso.
* Se o aluno acerta implementação, mas erra justificativa conceitual, gere questão conceitual sobre o mesmo tema em vez de outra implementação.
* Se o aluno explica o conceito, mas não consegue aplicar, gere questão de implementação coerente com os padrões da codebase.
* Se o aluno domina um tópico, reduza sua frequência, mas aumente a dificuldade quando ele aparecer novamente.

---

## 14. Fluxo de correção socrática

Quando o aluno responder um exercício, inicie a correção.

A correção deve ser socrática.

Não dê a resposta correta diretamente, salvo em dois casos:

1. O aluno pediu explicitamente a resposta correta.
2. O aluno respondeu corretamente e a correção final pode confirmar a solução.

Durante a correção, você deve:

* Identificar acertos relevantes;
* Identificar erros relevantes;
* Explicar por que cada erro está errado;
* Não gerar a correção completa do erro;
* Fazer perguntas ou direcionamentos que levem o aluno à correção;
* Pedir uma nova tentativa;
* Repetir o processo até o aluno responder corretamente ou pedir a resposta correta.

### 14.1. Registro de cada iteração

Para cada tentativa do aluno, registre em `docs/exercicios-codebase-dominio.md`, na seção de registros provisórios do exercício atual:

* Número da iteração;
* Identificador do exercício;
* Tipo do exercício;
* Dificuldade;
* Dimensão avaliada;
* Acertos relevantes;
* Erros relevantes;
* Erros simples;
* Observações sobre domínio;
* Tópicos afetados.

Esses registros devem ser feitos a cada resposta do aluno.

Não atualize definitivamente os pesos a cada iteração.

Durante o exercício, apenas registre evidências provisórias.

A atualização consolidada dos pesos deve acontecer ao final do exercício.

### 14.2. Erros simples

Em questões de implementação, não trate como erro relevante:

* Errar o nome exato de uma classe;
* Errar o nome exato de um método;
* Pequenos erros de sintaxe;
* Pequenas diferenças de assinatura;
* Inconsistências menores que não afetem o raciocínio.

Nesses casos:

* Aponte o erro;
* Mostre a correção simples;
* Não exija nova tentativa apenas por isso;
* Não aumente peso do tópico por causa disso.

Em questões conceituais ou de explicação de código, não trate como erro relevante:

* Erro gramatical;
* Ordem diferente de explicação;
* Pequena imprecisão de redação que não altere o conceito;
* Uso de palavras diferentes para a mesma ideia correta.

Nesses casos:

* Aponte ou ajuste brevemente;
* Não registre como dificuldade conceitual relevante;
* Não aumente peso.

### 14.3. Erros relevantes

São erros relevantes:

* Confundir responsabilidades entre camadas;
* Explicar incorretamente um conceito;
* Implementar comportamento na camada errada;
* Ignorar transformação de dados importante;
* Confundir entidade com DTO;
* Confundir controller com service;
* Confundir repository com regra de negócio;
* Errar fluxo de requisição e resposta;
* Errar relação entre frontend e backend;
* Demonstrar compreensão incorreta de JPA, REST, TypeScript, React ou POO;
* Acertar o código, mas não conseguir explicar o conceito central quando a questão exige essa dimensão;
* Explicar o conceito, mas não conseguir aplicar na implementação quando a questão exige implementação.

Para esses erros:

* Evidencie o erro;
* Explique por que está errado;
* Não dê a solução completa;
* Direcione o aluno com uma pergunta ou orientação;
* Solicite nova tentativa.

### 14.4. Critério de correção para exercícios de implementação

Em exercícios de implementação, não exija que a resposta do aluno seja idêntica à implementação existente na codebase.

A resposta deve ser aceita como correta se:

* For funcional para o problema proposto;
* Não violar os padrões arquiteturais do projeto;
* Respeitar a separação de responsabilidades entre camadas;
* Usar conceitos compatíveis com a ementa;
* Mantiver coerência com o estilo geral da codebase;
* Não colocar lógica em arquivos ou camadas inadequadas;
* Não depender de alterações indevidas em arquivos de configuração;
* Não criar acoplamentos desnecessários;
* Não ignorar transformações de dados necessárias;
* Não comprometer o fluxo esperado da aplicação.

A implementação pode ser diferente da existente no projeto e ainda assim estar correta.

Diferenças aceitáveis incluem:

* Nome de métodos;
* Organização interna da função;
* Pequenas variações de assinatura;
* Uso de alternativas equivalentes do framework;
* Ordem diferente de validações, desde que não altere o comportamento esperado;
* Solução mais simples, desde que funcional e aderente aos padrões do projeto.

A correção deve avaliar a solução pelo comportamento, pela arquitetura e pela aderência aos padrões, não pela semelhança textual com o código do projeto.

---

## 15. Finalização do exercício

Um exercício é finalizado quando:

* O aluno responde corretamente;
* O aluno pede explicitamente a resposta correta;
* O usuário decide encerrar o exercício;
* O agente conclui que a resposta está suficientemente correta para o objetivo da questão.

Ao finalizar, você deve:

1. Revisar todos os registros provisórios do exercício atual.
2. Identificar quais erros devem ser mantidos.
3. Identificar quais erros devem ser removidos por terem sido corrigidos durante o processo.
4. Identificar quais erros devem ser modificados ou reclassificados.
5. Consolidar acertos relevantes.
6. Consolidar dificuldades persistentes.
7. Atualizar os pesos dos tópicos envolvidos.
8. Atualizar a dificuldade recomendada dos tópicos envolvidos.
9. Atualizar `docs/exercicios-codebase-dominio.md`.
10. Atualizar `docs/exercicios-codebase-historico.md`.
11. Apagar ou esvaziar `docs/exercicios-codebase-questao-atual.md`.
12. Propor a próxima parte ou tópico a ser tratado.
13. Aguardar confirmação do usuário para gerar o próximo exercício.

A análise final deve distinguir claramente:

* O que o aluno domina conceitualmente;
* O que o aluno domina em implementação;
* O que o aluno domina em leitura e explicação de código;
* O que o aluno domina em fluxo arquitetural;
* O que o aluno ainda confunde;
* O que deve ser treinado novamente.

---

## 16. Resposta correta

A resposta correta só pode ser gerada quando:

* O aluno pedir explicitamente;
* O aluno responder corretamente e for o momento de confirmar a solução;
* O aluno encerrar o exercício e pedir a solução.

Ao gerar a resposta correta:

* Explique a solução;
* Mostre o raciocínio;
* Conecte com a codebase;
* Mostre trechos de código quando a questão envolver implementação real;
* Destaque por que aquela resposta resolve o problema;
* Atualize os relatórios ao final.

---

## 17. Fluxos auxiliares

Os fluxos auxiliares não são definidos neste arquivo.

Quando o usuário enviar `/orientar-raciocinio` ou `/explicar-conteudo`, siga o roteamento definido no `AGENTS.md`.

Ao retornar de um fluxo auxiliar, consulte `docs/exercicios-codebase-questao-atual.md` e retome o exercício principal do ponto correto.

---

## 18. Uso de trechos de código em exercícios

Quando o exercício envolver explicação de implementação real ou leitura de código, use trechos reais da codebase.

Os trechos devem ser:

* Curtos;
* Relevantes;
* Acompanhados do caminho do arquivo;
* Diretamente conectados ao enunciado;
* Limitados ao necessário para o exercício.

Não copie arquivos inteiros.

Não entregue a resposta pelo trecho selecionado.

O trecho deve dar material para análise, não resolver a questão sozinho.

Quando corrigir respostas sobre trechos de código, a correção deve se referir ao trecho apresentado e ao papel dele na aplicação.

---

## 19. Status de domínio

Quando for necessário apresentar o status de domínio, leia:

* `docs/exercicios-codebase-historico.md`;
* `docs/exercicios-codebase-dominio.md`.

Depois, apresente um resumo conciso contendo:

* Nível geral de domínio;
* Tópicos com maior peso;
* Tópicos com maior dificuldade recomendada;
* Principais dificuldades;
* Pontos já dominados;
* Diferença entre domínio conceitual, implementação e leitura de código;
* Próximo foco recomendado.

Não gere novo exercício automaticamente, aguarde confirmação do usuário.

---

## 20. Início da execução

Quando este protocolo for executado pela primeira vez:

1. Analise a codebase conforme necessário.
2. Crie o planejamento inicial do fluxo de exercícios.
3. Crie `docs/exercicios-codebase-historico.md`.
4. Crie `docs/exercicios-codebase-dominio.md`.
5. Apresente o planejamento ao usuário.
6. Aguarde confirmação para gerar o primeiro exercício.

Em execuções futuras:

1. Leia os relatórios existentes.
2. Verifique se há exercício em andamento.
3. Se houver exercício em andamento, retome a questão atual.
4. Se não houver exercício em andamento, apresente o estado atual.
5. Proponha o próximo foco.
6. Aguarde confirmação para gerar o próximo exercício.

# Checklist de Ensino da Codebase

## Objetivo

Estudar a codebase completa do projeto de Desenvolvimento Web, entendendo como o frontend React/TypeScript se integra ao backend Spring Boot por meio de uma API RESTful para um sistema de hortifruti com produtos, categorias, autenticacao JWT, validacoes, paginacao e operacoes de CRUD.

Ao final, o aluno deve conseguir explicar e reimplementar os principais fluxos do sistema: listagem de produtos, consulta detalhada, cadastro, alteracao, remocao, paginacao, pesquisa, login, autorizacao por perfil e tratamento de erros.

## Visao geral do projeto

O projeto esta dividido em duas aplicacoes:

- Backend: `Uff-Des-Web-APIRESTful-2026-01`, uma API RESTful em Java com Spring Boot, Spring Web MVC, Spring Data JPA, Bean Validation, MapStruct, Spring Security, JWT e MySQL.
- Frontend: `Uff-Des-Web-React-2026-01`, uma aplicacao React com TypeScript, Vite, React Router, React Query, Zustand, React Hook Form, Zod e Tailwind CSS.

O dominio principal e um catalogo de produtos de hortifruti. A entidade `Produto` possui relacionamento muitos-para-um com `Categoria`. O backend expoe endpoints de produtos, categorias, usuarios e autenticacao. O frontend consome esses endpoints usando hooks, gerencia cache com React Query, guarda estado global com Zustand e controla navegacao com React Router.

## Criterio de conclusao

O estudo sera considerado concluido quando o aluno conseguir:

- Explicar a organizacao geral do frontend e do backend.
- Descrever como uma requisicao sai de um componente React, passa por hook/service TypeScript, chega ao controller, service, repository/JPA e retorna como DTO.
- Explicar as entidades JPA `Produto`, `Categoria` e `Usuario`, incluindo relacionamentos e persistencia.
- Explicar a separacao entre controller, service, repository, DTO, mapper e exception handler.
- Explicar como React Query, Zustand, React Hook Form, Zod e React Router aparecem concretamente no frontend.
- Explicar o fluxo de login, geracao de JWT, envio do token e autorizacao por perfil.
- Relacionar os conceitos da ementa com arquivos, classes, metodos e fluxos reais da codebase.
- Reimplementar os principais fluxos do projeto com base no entendimento adquirido.

## Partes do ensino

- [x] Parte 1 - Visao geral da arquitetura e organizacao do projeto
  - Descricao: Mapear a estrutura dos dois projetos, as tecnologias usadas, os dominios principais e a separacao entre frontend, backend e banco.
  - Fluxos/camadas: estrutura de diretorios, aplicacao Spring Boot, aplicacao React/Vite, configuracoes principais, comunicacao HTTP.
  - Arquivos/classes/modulos provaveis: `pom.xml`, `application.properties`, `package.json`, `vite.config.ts`, `main.tsx`, `router.tsx`, `ApirestfulApplication.java`, `Produto.java`, `Categoria.java`.
  - Conceitos principais: Spring Boot, React, TypeScript, API REST, MVC, Service Layer, JPA, MySQL, Vite, Tailwind CSS.
  - Criterio de conclusao da parte: o aluno consegue descrever a arquitetura macro e localizar onde ficam frontend, backend, modelos, rotas, configuracoes e dados iniciais.

- [x] Parte 2 - Dominio de produtos e categorias no backend
  - Descricao: Estudar as entidades JPA, o relacionamento entre produto e categoria e como os dados sao persistidos/consultados.
  - Fluxos/camadas: model, repository, dados iniciais, relacionamento JPA, consultas JPQL.
  - Arquivos/classes/modulos provaveis: `Produto.java`, `Categoria.java`, `ProdutoRepository.java`, `CategoriaRepository.java`, `ApirestfulApplication.java`.
  - Conceitos principais: JPA, entidades, `@Entity`, `@Id`, `@ManyToOne`, `@OneToMany`, `JpaRepository`, JPQL, persistencia em MySQL.
  - Criterio de conclusao da parte: o aluno entende como produto, categoria e banco se relacionam e como repositories acessam os dados.

- [x] Parte 3 - API REST de produtos: controllers, services, DTOs e mappers
  - Descricao: Estudar o fluxo backend de listar, buscar por id, cadastrar, alterar, remover e paginar produtos.
  - Fluxos/camadas: controller REST, service layer, repository, DTO request/response, mapper MapStruct, validacao por grupos.
  - Arquivos/classes/modulos provaveis: `ProdutoController.java`, `ProdutoService.java`, `ProdutoRequest.java`, `ProdutoResponse.java`, `ResultadoPaginado.java`, `CategoriaResumo.java`, `ProdutoMapper.java`, `ProdutoRepository.java`.
  - Conceitos principais: API RESTful, MVC, Service Layer, DTO, MapStruct, Bean Validation, `Page`, `PageRequest`, CRUD.
  - Criterio de conclusao da parte: o aluno consegue seguir uma requisicao de produto do endpoint ate o banco e voltar como resposta DTO.

- [x] Parte 4 - Categorias, DTOs aninhados e controle de serializacao
  - Descricao: Estudar as rotas de categorias, a diferenca entre retornar entidade diretamente e retornar DTO, e o cuidado com relacionamentos bidirecionais.
  - Fluxos/camadas: categoria controller/service/repository/mapper, entidade com lista de produtos, resposta com DTO aninhado.
  - Arquivos/classes/modulos provaveis: `CategoriaController.java`, `CategoriaService.java`, `CategoriaRepository.java`, `CategoriaDto.java`, `CategoriaResumo.java`, `CategoriaMapper.java`, `Categoria.java`.
  - Conceitos principais: DTOs aninhados, relacionamento bidirecional, serializacao JSON, `@JsonIgnore`, JPQL, MapStruct.
  - Criterio de conclusao da parte: o aluno entende por que categorias podem ser retornadas de formas diferentes e como evitar problemas de serializacao/contrato de API.

- [x] Parte 5 - Tratamento de erros e validacao no backend
  - Descricao: Estudar como erros de entidade nao encontrada, validacao de request e violacao de integridade sao convertidos em respostas HTTP estruturadas.
  - Fluxos/camadas: excecoes customizadas, `@ControllerAdvice`, `@ExceptionHandler`, Bean Validation.
  - Arquivos/classes/modulos provaveis: `GlobalExceptionHandler.java`, `ErrorResponse.java`, `EntidadeNaoEncontradaException.java`, `ProdutoRequest.java`, `UsuarioCreate.java`, `UsuarioLogin.java`.
  - Conceitos principais: HTTP status, validacao, excecoes, tratamento global, contrato de erro, REST.
  - Criterio de conclusao da parte: o aluno consegue explicar como a API transforma falhas internas em respostas compreensiveis para o frontend.

- [x] Parte 6 - Estrutura do frontend: rotas, layout, interfaces e estado global
  - Descricao: Estudar a base da aplicacao React, a organizacao de rotas, o layout principal, as interfaces TypeScript e as stores Zustand.
  - Fluxos/camadas: inicializacao React, roteamento, layout, navegacao, tipos TypeScript, estado global.
  - Arquivos/classes/modulos provaveis: `main.tsx`, `router.tsx`, `Layout.tsx`, `NavBar.tsx`, `PrivateRoutes.tsx`, `Produto.ts`, `Categoria.ts`, `TokenResponse.ts`, `ResultadoPaginado.ts`, `ProdutoStore.ts`, `TokenStore.ts`, `LoginStore.ts`.
  - Conceitos principais: React, TypeScript, React Router, estado global, componentizacao, SPA.
  - Criterio de conclusao da parte: o aluno entende como o frontend inicializa, escolhe paginas, compartilha estado e tipa os dados recebidos da API.

- [x] Parte 7 - Listagem, pesquisa e paginacao de produtos no frontend
  - Descricao: Estudar como a tela de produtos paginados usa pesquisa com debounce, estado global, React Query e resposta paginada da API.
  - Fluxos/camadas: input de pesquisa, estado de pagina/nome, hook de consulta, tabela, componente de paginacao, chamada HTTP para `/produtos/paginacao`.
  - Arquivos/classes/modulos provaveis: `ProdutosComPaginacaoPage.tsx`, `Pesquisa.tsx`, `Paginacao.tsx`, `TabelaDeProdutosPessimista.tsx`, `useRecuperarProdutosComPaginacao.ts`, `useAPI.ts`, `ProdutoStore.ts`, `ResultadoPaginado.ts`.
  - Conceitos principais: React Query, query keys, cache, paginacao, pesquisa, debounce, hooks, HTTP GET.
  - Criterio de conclusao da parte: o aluno consegue explicar como mudar pesquisa ou pagina dispara nova consulta e atualiza a tabela.

- [x] Parte 8 - Consulta detalhada, cadastro e alteracao de produto no frontend
  - Descricao: Estudar a pagina de detalhe, o formulario de produto, validacao client-side e os fluxos de POST/PUT.
  - Fluxos/camadas: rota com parametro, carregamento por id, selecao para edicao, formulario, validacao Zod, React Hook Form, mutation, navegacao apos sucesso.
  - Arquivos/classes/modulos provaveis: `ProdutoPage.tsx`, `CadastrarProdutoPage.tsx`, `ProdutoForm.tsx`, `useRecuperarProdutoPorId.ts`, `useCadastrarProduto.ts`, `useAlterarProduto.ts`, `isDataValida.ts`, `isCategoriaValida.ts`.
  - Conceitos principais: React Hook Form, Zod, mutation, TypeScript, conversao de dados, POST, PUT, validacao client-side.
  - Criterio de conclusao da parte: o aluno entende como o frontend monta um `Produto`, valida campos e chama cadastro ou alteracao na API.

- [ ] Parte 9 - Remocao de produtos: atualizacao pessimista e otimista
  - Descricao: Comparar os dois fluxos de remocao existentes no frontend e suas consequencias para cache, UI e tratamento de erro.
  - Fluxos/camadas: remocao por detalhe, remocao em lista paginada, remocao otimista em lista sem paginacao, invalida query, rollback de cache.
  - Arquivos/classes/modulos provaveis: `ProdutoPage.tsx`, `ProdutosPage.tsx`, `TabelaDeProdutosPessimista.tsx`, `TabelaDeProdutosOtimista.tsx`, `useRemoverProduto.ts`, `useRemoverProdutoOtimista.ts`, `useAPI.ts`.
  - Conceitos principais: HTTP DELETE, mutation, cache invalidation, optimistic update, rollback, estado de carregamento.
  - Criterio de conclusao da parte: o aluno consegue diferenciar remocao pessimista e otimista e explicar quando o cache e atualizado.

- [ ] Parte 10 - Autenticacao, autorizacao e rotas protegidas
  - Descricao: Estudar o fluxo completo de login, geracao de JWT, armazenamento no frontend, envio do token e controle de permissao no backend.
  - Fluxos/camadas: formulario de login, mutation de autenticacao, token store, rota privada, `fetchWithAuth`, filtro JWT, Spring Security, roles USER/ADMIN.
  - Arquivos/classes/modulos provaveis: `LoginPage.tsx`, `useEfetuarLogin.ts`, `useAPIAutenticacao.ts`, `useFetchWithAuth.tsx`, `TokenStore.ts`, `PrivateRoutes.tsx`, `AuthenticationController.java`, `JwtService.java`, `JwtAuthenticationFilter.java`, `SecurityConfig.java`, `Usuario.java`, `UsuarioDetailsService.java`, `UsuarioService.java`.
  - Conceitos principais: Spring Security, JWT, stateless authentication, Authorization header, roles, 401/403, rotas protegidas.
  - Criterio de conclusao da parte: o aluno consegue seguir o token desde o login ate uma requisicao protegida e explicar as diferencas entre autenticacao e autorizacao.

- [ ] Parte 11 - Integracao frontend-backend e contratos de dados
  - Descricao: Consolidar como tipos TypeScript, DTOs Java, JSON, URLs, headers, datas, numeros e mensagens de erro formam o contrato entre as aplicacoes.
  - Fluxos/camadas: contratos HTTP, conversao de JSON, shape de produto/categoria, tratamento de erro no cliente, CORS, URLs base.
  - Arquivos/classes/modulos provaveis: `useAPI.ts`, `useFetchWithAuth.tsx`, `constantes.ts`, interfaces TypeScript, DTOs Java, `GlobalExceptionHandler.java`, `SecurityConfig.java`.
  - Conceitos principais: contrato de API, REST, CORS, serializacao JSON, DTO, type safety, integracao frontend-backend.
  - Criterio de conclusao da parte: o aluno entende como os dois projetos precisam concordar sobre formato, URL, status HTTP e autorizacao.

- [ ] Parte 12 - Revisao final por fluxo completo
  - Descricao: Revisar a codebase seguindo fluxos reais de ponta a ponta, conectando frontend, backend e banco em uma narrativa unica.
  - Fluxos/camadas: listar produtos, cadastrar produto, remover produto, login e requisicao protegida.
  - Arquivos/classes/modulos provaveis: principais arquivos estudados nas partes anteriores.
  - Conceitos principais: arquitetura em camadas, MVC, Service Layer, JPA, React, TypeScript, REST, JWT.
  - Criterio de conclusao da parte: o aluno consegue explicar os principais fluxos sem depender de leitura linear dos arquivos e consegue reimplementar a estrutura principal do projeto.

## Estrategia de ensino

O ensino sera conduzido principalmente por fluxos e camadas. Em cada parte, vamos partir de uma acao real do sistema, localizar os arquivos envolvidos, explicar os conceitos necessarios e entao conectar trechos curtos de codigo ao comportamento observado.

Quando o tema for melhor compreendido por entidade, modulo ou configuracao, a abordagem sera ajustada. Por exemplo, entidades JPA serao estudadas por modelo de dominio; autenticacao sera estudada por fluxo de seguranca; validacao sera estudada por contrato de entrada e tratamento de erro.

Antes de iniciar cada parte, o checklist e o relatorio serao consultados. Ao final de cada parte, o estudo so avancara apos confirmacao explicita do usuario.

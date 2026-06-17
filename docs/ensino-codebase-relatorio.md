# Relatorio Conciso do Ensino da Codebase

Este arquivo registra, de forma breve, o que ja foi estudado em cada parte, para manter continuidade entre sessoes e evitar redundancia.

## Partes estudadas

## Parte 1 - Visao geral da arquitetura e organizacao do projeto

Arquivos/modulos estudados:
- Backend: `pom.xml`, `application.properties`, `ApirestfulApplication.java`, `Produto.java`, `Categoria.java`.
- Frontend: `package.json`, `main.tsx`, `router.tsx`.

Conceitos estudados:
- Separacao entre frontend React/TypeScript e backend Spring Boot.
- Estrutura macro da API RESTful, camadas do backend e organizacao do frontend.
- Configuracao de MySQL via `spring.datasource.*`.
- Papel inicial de JPA, entidades, React Router e React Query.

Fluxos compreendidos:
- Visao geral do caminho `React -> HTTP/JSON -> Controller -> Service -> Repository/JPA -> MySQL`.
- Inicializacao do backend com `SpringApplication.run` e carga inicial via `CommandLineRunner`.
- Inicializacao do frontend com `QueryClientProvider` e `RouterProvider`.

Observacoes para continuidade:
- A Parte 2 deve aprofundar `Produto`, `Categoria`, relacionamento JPA e repositories.
- MVC, Service Layer e DTOs foram apenas contextualizados em nivel macro; ainda nao foram explicados em profundidade.

## Parte 2 - Dominio de produtos e categorias no backend

Arquivos/modulos estudados:
- `Produto.java`, `Categoria.java`, `ProdutoRepository.java`, `CategoriaRepository.java`.
- `ApirestfulApplication.java` e `application.properties`.

Conceitos estudados:
- Entidades JPA com `@Entity`, `@Id` e `@GeneratedValue`.
- Relacionamento `Categoria 1 -> N Produto` com `@ManyToOne`, `@JoinColumn`, `@OneToMany(mappedBy = "categoria")`.
- Papel de `JpaRepository<Entidade, Id>` no acesso a dados.
- JPQL com `left join fetch`, filtro `like`, parametro nomeado com `@Param` e retorno `Page<Produto>`.
- Configuracao de MySQL, recriacao do schema com `ddl-auto=create` e carga inicial via `CommandLineRunner`.

Fluxos compreendidos:
- Na inicializacao, categorias sao salvas antes de produtos; produtos sao persistidos apontando para uma categoria.
- `ProdutoRepository.recuperarProduos()` busca produtos junto com categoria usando `left join fetch`.
- `ProdutoRepository.recuperarProdutosComPaginacao(...)` combina filtro por nome, ordenacao, paginacao e `countQuery` para metadados de pagina.

Observacoes para continuidade:
- Reforcar na Parte 3 que repositories retornam entidades JPA, enquanto a API transforma esses dados em DTOs por meio de services e mappers.
- O funcionamento de `Page`, `PageRequest` e `ResultadoPaginado` deve ser conectado ao controller e ao service na proxima parte.

## Parte 3 - API REST de produtos: controllers, services, DTOs e mappers

Arquivos/modulos estudados:
- `ProdutoController.java`, `ProdutoService.java`, `ProdutoRepository.java`, `ProdutoMapper.java`.
- `ProdutoRequest.java`, `ProdutoResponse.java`, `CategoriaResumo.java`, `ResultadoPaginado.java`.

Conceitos estudados:
- Fluxo REST de produtos com `GET`, `POST`, `PUT`, `DELETE` e rota `GET /produtos/paginacao`.
- Separacao entre controller, service, repository, mapper e DTO.
- Uso de `ProdutoRequest` para entrada e `ProdutoResponse` para saida da API.
- Validacao com `@Validated`, grupo `Default`, `OnCreate` e `OnUpdate`.
- MapStruct como gerador de implementacao em tempo de compilacao, com `componentModel = "spring"` para registrar o mapper como bean do Spring.
- Diferenca entre mapeamento gerado em compilacao e mapeamento por reflexao em runtime.
- `PageRequest` e `Page` como classes do Spring Data; `ResultadoPaginado` como DTO proprio do projeto.

Fluxos compreendidos:
- `GET /produtos`: controller chama service; service consulta repository; mapper converte `Produto` em `ProdutoResponse`.
- `GET /produtos/{id}`: service usa `findById` e lanca `EntidadeNaoEncontradaException` se nao encontrar.
- `POST /produtos` e `PUT /produtos`: controller recebe `ProdutoRequest`, valida grupos, service converte para entidade, salva com repository e retorna DTO.
- `DELETE /produtos/{id}`: service verifica existencia antes de remover.
- `GET /produtos/paginacao`: controller cria `PageRequest`, service aplica filtro `%nome%`, repository retorna `Page<Produto>`, mapper transforma em `Page<ProdutoResponse>` e controller monta `ResultadoPaginado`.

Observacoes para continuidade:
- Na Parte 4, retomar DTOs e mappers no contexto de categorias e relacionamentos bidirecionais.
- Na Parte 5, aprofundar as excecoes e validacoes que apareceram nesta parte, especialmente respostas de erro e `EntidadeNaoEncontradaException`.

## Parte 4 - Categorias, DTOs aninhados e controle de serializacao

Arquivos/modulos estudados:
- `CategoriaController.java`, `CategoriaService.java`, `CategoriaRepository.java`, `Categoria.java`, `Produto.java`.
- `CategoriaDto.java`, `CategoriaResumo.java`, `ProdutoResponse.java`, `CategoriaMapper.java`, `ProdutoMapper.java`.

Conceitos estudados:
- Comparacao entre `GET /categorias/v1`, que retorna entidade `Categoria`, e `GET /categorias/v2`, que retorna `CategoriaDto`.
- Relacionamento bidirecional `Categoria -> List<Produto>` e `Produto -> Categoria`.
- Risco de recursao na serializacao JSON em relacionamentos bidirecionais.
- Uso de `@JsonIgnore` em `Categoria.produtos` para impedir serializacao direta da lista na entidade.
- DTOs aninhados: `CategoriaDto` contem `List<ProdutoResponse>`, e `ProdutoResponse` contem `CategoriaResumo`.
- `CategoriaMapper` usa `ProdutoMapper` com `uses = ProdutoMapper.class`.

Fluxos compreendidos:
- `v1`: controller retorna `List<Categoria>` diretamente; o contrato fica acoplado a entidade JPA e `@JsonIgnore` impede que `produtos` seja serializado na resposta.
- `v2`: service converte entidades para `CategoriaDto`; o JSON fica mais controlado e evita ciclo usando categoria resumida dentro de produto.
- A `v2` melhora o contrato de saida, mas nao resolve sozinha o carregamento JPA da lista `produtos`.

Observacoes para continuidade:
- A query atual de `CategoriaRepository.recuperarCategoriasComProdutos()` usa `left outer join c.produtos`, mas nao usa `fetch`; portanto, nao garante por si so que `Categoria.produtos` esteja carregado para o mapper.
- Para carregar categorias com produtos de modo mais robusto, seria comum usar `left join fetch`, `@EntityGraph` ou uma projecao/DTO query. Isso foi discutido conceitualmente, sem alterar a aplicacao.
- Na Parte 5, continuar com erros/validacoes; se categorias reaparecerem, retomar apenas a diferenca entre problema de carregamento JPA e problema de serializacao JSON.

## Parte 5 - Tratamento de erros e validacao no backend

Arquivos/modulos estudados:
- `GlobalExceptionHandler.java`, `ErrorResponse.java`, `EntidadeNaoEncontradaException.java`.
- `ProdutoRequest.java`, `ProdutoController.java`, `ProdutoService.java`.
- `UsuarioCreate.java`, `UsuarioLogin.java`, `UsuarioController.java`, `AuthenticationController.java`.

Conceitos estudados:
- Centralizacao de tratamento de excecoes com `@ControllerAdvice`.
- Mapeamento de excecoes especificas com `@ExceptionHandler`.
- Uso de `ResponseEntity<ErrorResponse>` para definir corpo e status HTTP.
- `ErrorResponse` como contrato padronizado de erro contendo horario, codigo, nome do erro, metodo, URI, mapa de campos e mensagem.
- `EntidadeNaoEncontradaException` como excecao customizada para recurso inexistente.
- Validacao Bean Validation com `@Valid`, `@Validated`, `@NotEmpty`, `@NotBlank`, `@NotNull`, `@Null`, `@Min`, `@DecimalMin` e `@Email`.
- Grupos de validacao em `ProdutoRequest`: `OnCreate` para POST e `OnUpdate` para PUT.

Fluxos compreendidos:
- Produto inexistente: service lanca `EntidadeNaoEncontradaException`; handler converte em `404 NOT_FOUND`.
- Body invalido: validacao falha antes de entrar no metodo do controller; Spring lanca `MethodArgumentNotValidException`; handler converte em `400 BAD_REQUEST` com mapa de campos invalidos.
- Violacao de integridade SQL: handler especifico converte `SQLIntegrityConstraintViolationException` em `400 BAD_REQUEST`.
- Usuario e login usam `@Valid` porque nao usam grupos de validacao como `ProdutoRequest`.

Observacoes para continuidade:
- Na Parte 6, ao estudar o frontend, conectar `ErrorResponse` com o type guard `isErrorResponse` e a pagina `ErrorPage`.
- Erros de autenticacao/autorizacao como `401` e `403` serao retomados com mais profundidade na Parte 10, pois envolvem Spring Security.

## Parte 6 - Estrutura do frontend: rotas, layout, interfaces e estado global

Arquivos/modulos estudados:
- `main.tsx`, `router.tsx`, `Layout.tsx`, `NavBar.tsx`, `PrivateRoutes.tsx`, `ErrorPage.tsx`.
- Interfaces: `Produto.ts`, `Categoria.ts`, `TokenResponse.ts`, `ResultadoPaginado.ts`, `ErrorResponse.ts`.
- Stores: `ProdutoStore.ts`, `TokenStore.ts`, `LoginStore.ts`.
- Utilitarios/configuracao: `isErrorResponse.ts`, `constantes.ts`.

Conceitos estudados:
- Inicializacao da SPA React com `createRoot`.
- Uso global de `QueryClientProvider` para React Query e `RouterProvider` para React Router.
- `createBrowserRouter`, rotas filhas, `Navigate`, `Outlet` e `errorElement`.
- Rotas protegidas com `PrivateRoutes`, `useLocation` e estado de token.
- Zustand como store global criada com `create`.
- Selectors do Zustand, como `useTokenStore((s) => s.tokenResponse)`, para observar partes especificas da store.
- Interfaces TypeScript como espelho dos contratos do backend.
- Type guard `isErrorResponse(error): error is ErrorResponse` para refinar tipo em runtime.
- React Query como biblioteca de estado de servidor: cache, loading, erro, queries e mutations.

Fluxos compreendidos:
- `main.tsx` monta a aplicacao e disponibiliza React Query e Router para toda a arvore.
- `router.tsx` escolhe a pagina conforme a URL e injeta paginas dentro de `Layout`.
- `Layout` renderiza `NavBar` e `Outlet`.
- `PrivateRoutes` consulta `TokenStore`; se `idUsuario > 0`, libera o layout, senao redireciona para `/login`.
- `NavBar` usa `TokenStore` para alternar texto de login/logout e `ProdutoStore` para limpar produto selecionado antes de cadastrar.
- `ErrorPage` usa `isErrorResponse` para reconhecer erros estruturados vindos do backend.

Observacoes para continuidade:
- Na Parte 7, aprofundar React Query em consultas reais de produtos, query keys, cache, `isPending`, `isFetching` e paginação.
- Zustand ja foi explicado em nivel introdutorio; nas proximas partes, retomar apenas quando aparecer em fluxo concreto de produtos, pesquisa, paginação, login ou remoção.

## Parte 7 - Listagem, pesquisa e paginacao de produtos no frontend

Arquivos/modulos estudados:
- `ProdutosComPaginacaoPage.tsx`, `Pesquisa.tsx`, `Paginacao.tsx`, `TabelaDeProdutosPessimista.tsx`.
- `useRecuperarProdutosComPaginacao.ts`, `useAPI.ts`, `useFetchWithAuth.tsx`.
- `ProdutoStore.ts`, `ResultadoPaginado.ts`, `constantes.ts`.

Conceitos estudados:
- Composicao da tela paginada em pesquisa, tabela e paginacao.
- Estado compartilhado com Zustand: `pagina`, `tamanho`, `nome` e `idRemovendo`.
- Pesquisa com debounce usando `lodash.debounce`.
- React Query com `useQuery`, `queryKey`, `queryFn`, `placeholderData: keepPreviousData`, `isPending` e `isFetching`.
- `Record<string, string>` como objeto de query params com varias chaves string e valores string.
- `URLSearchParams` para transformar `{ pagina, tamanho, nome }` em `pagina=0&tamanho=5&nome=...`.
- Contrato `ResultadoPaginado<T>` com `totalDeItens`, `totalDePaginas`, `paginaCorrente` e `itens`.

Fluxos compreendidos:
- `ProdutosComPaginacaoPage` monta `Pesquisa`, `TabelaDeProdutosPessimista` e `Paginacao`.
- `Pesquisa` atualiza `nome` na store e reseta `pagina` para 0 apos debounce.
- `TabelaDeProdutosPessimista` observa `pagina`, `tamanho` e `nome`, chama `useRecuperarProdutosComPaginacao` e renderiza `resultadoPaginado.itens`.
- `Paginacao` usa a mesma query paginada para ler `totalDePaginas` e alterar `pagina` na store.
- A mudanca de `pagina` ou `nome` altera a `queryKey`, fazendo o React Query buscar/cachear outro resultado.
- `useAPI.recuperarComPaginacao` monta a URL `/produtos/paginacao?...` e devolve `ResultadoPaginado<Produto>`.

Observacoes para continuidade:
- Na Parte 8, reaproveitar a base de React Query para estudar consulta por id, cadastro e alteracao com `useMutation`.
- Remocao pessimista apareceu na tabela, mas sera aprofundada na Parte 9 junto com remocao otimista.

## Parte 8 - Consulta detalhada, cadastro e alteracao de produto no frontend

Arquivos/modulos estudados:
- `router.tsx`, `ProdutoPage.tsx`, `CadastrarProdutoPage.tsx`, `ProdutoForm.tsx`.
- `useRecuperarProdutoPorId.ts`, `useCadastrarProduto.ts`, `useAlterarProduto.ts`, `useAPI.ts`.
- `ProdutoStore.ts`, `Produto.ts`, `Categoria.ts`, `isDataValida.ts`, `isCategoriaValida.ts`.
- Contrato backend retomado: `ProdutoController.java` e `ProdutoRequest.java`.

Conceitos estudados:
- Rota com parametro usando `/produtos/:id` e `useParams`.
- Consulta de detalhe com `useQuery` e `queryKey ["produtos", id]`.
- Cadastro e alteracao com `useMutation`, `POST`, `PUT` e invalidacao de cache com `invalidateQueries`.
- React Hook Form com `register`, `handleSubmit`, `setValue`, `reset` e `formState.errors`.
- Zod como validacao runtime do formulario e `zodResolver(schema)` como integracao entre Zod e React Hook Form.
- Uso de Zustand para carregar um produto selecionado entre a tela de detalhe e o formulario de edicao.

Fluxos compreendidos:
- Consulta detalhada: rota `/produtos/{id}` -> `ProdutoPage` -> `useRecuperarProdutoPorId` -> `useAPI.recuperarPorId` -> `GET /produtos/{id}`.
- Edicao: `ProdutoPage` salva o produto no `ProdutoStore`, navega para `/cadastrar-produto`, `ProdutoForm` preenche campos com `setValue` e envia `PUT /produtos`.
- Cadastro: `ProdutoForm` abre vazio, valida os campos com Zod, monta um objeto `Produto` sem `id` e envia `POST /produtos`.
- Apos sucesso em cadastro ou alteracao, a aplicacao grava mensagem, invalida cache de `produtos` e navega para `/produtos/{id}`.

Observacoes para continuidade:
- React Query e Zustand ja foram estudados em fluxos concretos; na Parte 9 devem ser retomados apenas para comparar remocao pessimista e otimista.
- A remocao chamada em `ProdutoPage` foi vista apenas como contexto da pagina de detalhe; a analise completa de `DELETE`, invalidacao e rollback fica para a Parte 9.
- A validacao client-side com Zod foi relacionada ao contrato backend, mas o tratamento de erros de API ja havia sido estudado na Parte 5.

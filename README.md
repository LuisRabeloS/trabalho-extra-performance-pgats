# Testes de Performance com Apache JMeter — API de Pets

Plano de testes de performance desenvolvido no **Apache JMeter 5.6.3** para validar os endpoints `POST /pets` e `GET /pets` sob **modelo de carga fechado** e **modelo de carga aberto**, com autenticação prévia via `/login`.

## Pré-requisitos

* **Apache JMeter 5.6.3** instalado e configurado (com Java compatível).
* **API de Pets em execução local** antes de iniciar o teste (por exemplo, em `http://localhost:3000`), com o endpoint de autenticação (`/login`) e os endpoints `/pets` disponíveis.

## Estrutura do plano de testes (`.jmx`)

O arquivo `.jmx` está organizado nos seguintes componentes principais:

* **Test Plan**
  * **HTTP Header Manager:** Define `Content-Type: application/json` e o cabeçalho `Authorization` utilizando a propriedade global `${__P(JWT_TOKEN)}` obtida na autenticação.
  * **User Defined Variables:** Centraliza parâmetros de ambiente e credenciais (como host, porta, protocolo, usuário e senha) para facilitar a execução em diferentes máquinas.
* **setUp Thread Group:** Executa uma única vez antes dos grupos de carga para realizar o login (`POST /login`), extrair o token JWT via **JSON Extractor** e salvá-lo como propriedade global por meio de um **JSR223 PostProcessor** (Groovy).
* **Thread Group - Modelo fechado:** Simula um número definido de usuários virtuais (threads), ramp-up e repetições, executando `POST /pets` e `GET /pets` com **Response Assertions** para validar as respostas.
* **Thread Group - Modelo aberto (`Open Model Thread Group`):** Simula chegadas de requisições ao longo do tempo com base na expressão configurada no **Schedule**, executando `POST /pets` e `GET /pets` com **Response Assertions**.

## Configuração antes de executar

1. Abra o arquivo `.jmx` no **Apache JMeter 5.6.3**.
2. Acesse **User Defined Variables** e confira os valores de conexão (`HOST`, `PORT`, `PROTOCOL`) e das credenciais de login (`USERNAME`, `PASSWORD`), ajustando conforme o ambiente local da API.
3. Certifique-se de que a API de Pets esteja rodando e acessível antes de iniciar a execução.

## Como executar

### Via interface gráfica (JMeter GUI)

1. Inicie o Apache JMeter e abra o arquivo `.jmx` (**File → Open**).
2. Clique em **Start** (ícone de play verde) para executar o `setUp Thread Group` seguido pelos grupos de carga fechado e aberto.

### Via linha de comando (Non-GUI)

Para rodar sem interface gráfica e salvar os resultados em um arquivo `.jtl`:

```bash
jmeter -n -t nome-do-arquivo.jmx -l resultado.jtl
```
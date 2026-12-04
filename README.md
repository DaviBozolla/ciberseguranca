# Análise de Vulnerabilidades e Mitigação em Aplicação Web

Projeto acadêmico desenvolvido na disciplina **Tópicos em Ciência da Computação III**, da Universidade Estadual de Maringá (UEM), com o objetivo de analisar vulnerabilidades de segurança em uma aplicação web, realizar testes de exploração e implementar mecanismos de mitigação.

**Integrantes:** Eduarda Barragan da Silva e Davi Bozolla Oliveira.

## Sobre o projeto

O trabalho utilizou como base uma aplicação web previamente desenvolvida pelo professor, que simula um ambiente acadêmico com funcionalidades para professores e alunos, incluindo gerenciamento de disciplinas, consulta e atribuição de notas e fórum de mensagens.

A partir dessa aplicação, foram realizados testes de segurança para identificar vulnerabilidades, analisar seus impactos e implementar correções em pontos específicos do sistema.

## Tecnologias utilizadas

- **Python:** linguagem utilizada no backend.
- **Flask:** framework para desenvolvimento web.
- **SQLite:** sistema de gerenciamento de banco de dados.
- **HTML, CSS e JavaScript:** tecnologias utilizadas na interface e na elaboração das páginas de teste.
- **Flask-WTF:** biblioteca utilizada na implementação da proteção contra CSRF.

## Testes de segurança realizados

Foram identificadas e exploradas oito vulnerabilidades, distribuídas entre quatro categorias:

### 1. SQL Injection

**01 – Injeção SQL na autenticação**

Teste realizado na página de login, explorando a possibilidade de modificar a lógica da consulta SQL por meio de entradas manipuladas. O ataque permitiu acessar uma conta de professor sem possuir suas credenciais.

**02 – Injeção SQL na pesquisa de disciplinas**

Teste realizado no campo de pesquisa de disciplinas. A vulnerabilidade permitiu apresentar informações acadêmicas de outros alunos, incluindo notas que não deveriam estar disponíveis para o usuário autenticado.

### 2. Ataque de Dicionário

**03 – Ataque de dicionário na autenticação**

Foi desenvolvido um script para testar possíveis senhas utilizando informações dos usuários, como nome, e-mail e função no sistema, na composição de palavras candidatas. O teste possibilitou descobrir uma senha válida e acessar uma conta sem autorização.

### 3. Cross-Site Scripting (XSS)

**04 – XSS em campos de comentários**

Foi identificada uma vulnerabilidade na seção de comentários das disciplinas, permitindo a inserção de código JavaScript que era executado quando a página era carregada. O teste demonstrou que um aluno poderia utilizar a sessão de um professor para executar ações indevidas, incluindo alterações de notas.

### 4. Cross-Site Request Forgery (CSRF)

**05 – CSRF na exclusão de mensagens**

Utilização de uma página HTML externa para induzir um usuário autenticado a excluir uma mensagem do fórum utilizando sua própria sessão.

**06 – CSRF na publicação de mensagens**

Utilização de um formulário HTML externo para enviar mensagens ao fórum em nome de um usuário autenticado, sem seu consentimento.

**07 – CSRF no encerramento da sessão (Logout CSRF)**

Utilização de um link externo para realizar o logout de um usuário autenticado sem que ele solicitasse diretamente essa operação.

**08 – CSRF na atribuição de notas**

Utilização de uma página HTML externa para induzir um professor autenticado a enviar uma requisição de alteração de notas, comprometendo a integridade dos registros acadêmicos.

## Mecanismos de mitigação implementados

Após a identificação das vulnerabilidades, foram realizadas alterações pontuais no código da aplicação para reduzir os riscos identificados.

### 1. Parametrização de consultas SQL

Aplicada na autenticação e na pesquisa de disciplinas, substituindo a concatenação de strings por consultas parametrizadas. Dessa forma, os valores fornecidos pelos usuários passam a ser tratados como dados, sem modificar a estrutura dos comandos SQL.

### 2. Rate Limiting por atraso progressivo

Implementado na autenticação para dificultar ataques de dicionário. O sistema passou a contabilizar as tentativas de login malsucedidas por endereço IP e acrescentar um atraso progressivo antes de verificar novas senhas, limitado a três segundos.

A técnica reduz a velocidade das tentativas, mas não impede completamente a descoberta de senhas.

### 3. Proteção contra CSRF

Foi utilizada a biblioteca Flask-WTF, com a inicialização da proteção global por meio de `CSRFProtect(app)`.

As alterações incluíram:

- **Exclusão de mensagens:** mudança da operação de GET para POST e inclusão de token CSRF no formulário.
- **Publicação de mensagens:** inclusão de token CSRF no formulário de publicação.
- **Logout:** alteração de GET para POST e inclusão de token CSRF no formulário de encerramento da sessão.
- **Atribuição de notas:** alteração de GET para POST, adaptação do recebimento dos parâmetros e inclusão de token CSRF no formulário de gerenciamento de notas.

Com essas alterações, as operações passaram a exigir requisições com tokens válidos, reduzindo a possibilidade de ações realizadas por páginas externas sem o consentimento do usuário.

## Testes após as mitigações

Foram realizadas novas verificações para avaliar o comportamento do sistema após as alterações.

Nos testes de CSRF, foram utilizadas páginas HTML externas com diferentes versões de requisições, permitindo verificar separadamente a rejeição de métodos HTTP não permitidos e de requisições sem tokens CSRF válidos.

Também foram observadas as respostas HTTP 405 (Method Not Allowed) e 400 (Bad Request), utilizadas para diferenciar essas situações.

## Aprendizados

O trabalho proporcionou experiência prática com análise de segurança de aplicações web, exploração controlada de vulnerabilidades e implementação de medidas de mitigação.

Além disso, permitiu compreender melhor os riscos associados à autenticação, ao tratamento de entradas dos usuários, ao controle de sessões e às requisições HTTP, reforçando a importância da segurança durante o desenvolvimento e a manutenção de sistemas.

---

**Observação:** A aplicação utilizada como base foi desenvolvida pelo professor da disciplina. O trabalho concentrou-se na realização dos testes de segurança, análise das vulnerabilidades e implementação das medidas de mitigação descritas.

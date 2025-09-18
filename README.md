## 📚 Seções
<h4 align="left"><a href="https://github.com/caroolps/QA-AS2-Group">INÍCIO</a></h4>
<h4 align="left"><a href="https://github.com/caroolps/AUTOMATIZADO/blob/main/README.md">TESTES AUTOMATIZADOS</a></h4>

## 📋 Plano de Testes

Este plano de testes descreve os cenários e condições a serem validados no projeto de e-commerce da empresa Sauce Labs garantindo o correto funcionamento e a confiabilidade de suas funcionalidades no fluxo de vendas.

---

## 1. Introdução
- **Objetivo:**  
  Garantir que os casos de teste cubram todo o escopo do projeto e verifique se a ferramenta opera de forma eficiente, confiável e sem erros.
- **Escopo:**  
  - Validação do fluxo de login 
  - Validação do fluxo de compra
  - Validação do fluxo de logout  
  - Validação do fluxo de permissões 
 
- **Referências:**
  <details>
  <summary>📁 PDF_desafio_tecnico </summary>
  [desafio_tecnico_tester_vox.pdf](https://github.com/user-attachments/files/22407348/desafio_tecnico_tester_vox.pdf)


---

## 2. Estratégia de Testes

- **Tipos de Teste:**
  - Teste Funcional
  - Teste Exploratório

- **Níveis de Teste:**
  - Teste de sistema
  - Teste de aceitação
  
- **Ferramentas:**
  - Navegador web
  
- **Ambiente de Teste:**  
  - Ambiente executando a última versão implantada
  - Acesso a internet
  - Navegador
---

## 3. Critérios de Aceitação
- **Critérios de Aceitação:**  
Todos os cenários de testes devem ser executados com sucesso.


## 4. Plano de Execução dos Testes

- **Cronograma:**  
- **Responsável:**  

---

## 5. Casos de Teste

### 01. Caso de Teste: Validação de login
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|  1     |  Acessar a tela de logon do portal Sauce Labs    |    Sauce Labs deve apresentar a tela de login com os campos "usarnames", "password" e botão "login"               |
|   2    |    Acessar o portal Sauce Labs e clicar no botão "LOGIN"  |     Sauce Labs deve apresentar os campos "usernames" e "password" em vermelho informando que são campos obrigatórios               |
| 3 | Imputar valor apenas no campo "usernames" e clicar em login | Sauce Labs deve apresentar sinal de alerta no campo "password" |
| 4 | Imputar valor apenas no campo "password" e clicar em login  | Sauce Labs deve apresentar sinal de alerta no campo "usernames" |  
| 5 | Imputar credenciais inválidas nos campos "usernames" e "password", e clicar em login | Sauce Labs não deve efetuar logon e emite mensagem de alerta |
| 6 | Imputar um "usernames" válido e um "password" inválido e clicar em login| Sauce Labs não deve efetuar logon e emite mensagem de alerta |
| 7 | Imputar um "usernames" inválido e um "password" válido e clicar em login| Sauce Labs não deve efetuar logon e emite mensagem de alerta|
| 8 | Imputar credenciais inválidas nos campos "usernames" e "password", e clicar em login| Sauce Labs deve efetuar logon e redirecionar usuário para a página inicial |

---

### 02. Caso de Teste: Validação de Login com usuários fornecidos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|  1     |  Acessar a tela de logon do portal Sauce Labs    |    Sauce Labs deve apresentar a tela de login com os campos "usarnames", "password" e botão "login"               |
| 2 | Imputar as credencias do usuário standard_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|
| 3 | Imputar as credencias do usuário locked_out_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|
| 4 | Imputar as credencias do usuário problem_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|
| 5 | Imputar as credencias do performance_glitch_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|
| 6 | Imputar as credencias do usuário error_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|
| 7 | Imputar as credencias do usuário visual_user e clicar em login | Sauce Labs deve autenticar o usuário e redirecionar para a página inicial|

---

### 03. Caso de Teste: Validação da Visualização de Produtos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|  1     |   Acessar a tela de logon do portal Sauce Labs   |   Sauce Labs deve apresentar a tela de login com os campos "usarnames", "password" e botão "login"                 |
| 2 | Logar no portal Sauce Labs com todas as credenciais disponíveis | Sauce Labs deve carregar a página Swag Labs com os elementos:<br>- Produto <br>- Descrição <br>- Valor <br>- Botão ADD to cart <br>- Ordenação de listagem de A a Z |
| 3 | Ordenar os produtos de AZ e ZA | Sauce Labs deve listar os produtos conforme opção de ordenação selecionada|

---

### 04. Caso de Teste: Validação da seleção do produção
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação                  | Resultado Esperado |
|-------|------------------------|--------------------|
| 1     | Logar no portal Sauce Labs | Sauce Labs deve carregar a página Swag Labs com os elementos:<br>- Produto <br>- Descrição <br>- Valor <br>- Botão ADD to cart <br>- Ordenação de listagem de A a Z |
| 2 | Selecionar um produto e clicar em no botão "add to cart" | Sauce Labs deve inserir o produto no carinho e atualizar o contador para 1  |
| 3 | Selecionar o segundo produto e clicar em no botão "add to cart" | Sauce Labs deve inserir o produto no carinho e atualizar o contador para 2 |
| 4 | Clicar no botão "remove" de um produto selecionado | Sauce Labs deve remover o produto do carinho e atualizar o contador para 1|



---

### 05. Caso de Teste: Validação dos produtos no carrinho
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|    1   |   Logar no portal Sauce Labs   |     Sauce Labs deve carregar a página Swag Labs com os elementos:<br>- Produto <br>- Descrição <br>- Valor <br>- Botão ADD to cart <br>- Ordenação de listagem de A a Z               |
| 2 | Adicionar todos os produtos no carrinho | Sauce Labs deve atualizar o ícone com contador para 6 |
| 3 | Clicar no ícone de carrinho | Sauce Labs deve redirecionar o usuário para a tela confirmação de produtos |
| 4 | Comparar os valores dos produtos | Sauce Labs deve apresentar o mesmo preço exibido na tela de listagem de produtos|
| 4 | Comparar a descrição dos produtos | Sauce Labs deve apresentar a mesma descrição exibida na tela de listagem de produtos|
| 5 | Clicar no botão "remove" de um produto | Sauce Labs deve remover o produto da tela de confirmação de produtos e atualizar o contador no ícone de carrinho |

---

### 06. Caso de Teste: Validação do checkout e confirmação de compras
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|   1    |  Logar no portal Sauce Labs e adicionar produtor no carrinho    | Sauce Labs deve apresentar o ícone de carrinho com contador atualizado   |
| 2 | Clicar no ícone de carrinho | Sauce Labs deve listar todos os produtos adicionados  |
| 3 |  Clicar no botão "Checkout" | Sauce Labs deve redirecionar para a tela de confirmação com os campos <br>- Fist name <br>- Last name <br>- Valor <br>- Zip/Postal code <br>- Botão "Cancel" e "Continue"   |
| 4  | Clicar no botão "Cancel"  | Sauce Labs deve retornar para a tela de produtos no carrinho |
| 5 | Clicar no botão "checkout"| Sauce Labs deve redirecionar para a tela de confirmação com os campos <br>- Fist name <br>- Last name <br>- Valor <br>- Zip/Postal code <br>- Botão "Cancel" e "Continue" |
| 6 | Clicar no botão "continue" | Sauce Labs deve apresentar os campos em vermelho indicando obrigatoriedade|
| 7 | Imputar mais de 255 caracteres nos campos Firts Name, Last Name e Zip/Postal code| Sauce Labs nao deve permitir|
| 8 | Limpar os campos | Sauce Labs não deve apresentar dados nos campos Firts name, Last name e Zip/Postal code|
| 9 | Preencher o campo First name e clicar em continue | Sauce Labs deve indicar obrigatoriedade nos campos Last name e Zip/Postal code |
| 10 |  Preencher o campo Last name e clicar em continue | Sauce Labs deve indicar obrigatoriedade no campo Zip/Postal code |
| 11 | Preencher o campo Last name e clicar em continue | Sauce Labs deve redirecionar o usuário para tela de pagamento e finalização de compra |
| 12 | Clicar no ícone de carrinho > checkout > finalizar comprar | Sauce Labs não deve permitir finalizar compra sem ter no minímo um produto no carrinho|

---

### 07. Caso de Teste: Validação dos valores dos produtos no carrinho
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|   1    |   Logar no portal Sauce Labs e adicionar produtor no carrinho    |    Sauce Labs deve apresentar o ícone de carrinho com contador atualizado|
| 2 | Clicar em checkout e continuar | Sauce Labs deve apresentar a tela de pagamento e finalização de compra  |
| 3 | Analisar a tela de finalização de compra  | Sauce Labs deve apresentar a tela com as colunas <br>- Quantidade <br>- Descrição <br>- Campo Payment Information <br>- Shipping information <br>- Price total <br>- Botão "Cancel" e "Finish" |
| 4 | Clicar no nome do produto | Sauce Labs deve apresentar o produto com detalhes, descrição e preço|
| 5 | Clicar em cancel | Sauce Labs deve retornar o usuário para a tela inicial|
| 6 | Voltar para a tela de pagamento e confirmar preço | Sauce Labs deve apresentar o valor total corretamente conforme preço do produto e taxa|
| 7 | Adicionar mais produtos no carrinho | Sauce Labs deve apresentar atualizar o valor total corretamente conforme preço do produto e taxa|
| 8 | Remover produto do carrinho | Sauce Labs deve apresentar atualizar o valor total corretamente conforme preço do produto e taxa|
| 9 | Clicar em finish | Sauce Labs deve concluir a compra|


---

### 08. Caso de Teste: Validação do Logout
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|    1   |  Logar no portal Sauce Labs    |        Sauce Labs deve redirecionar o usuário para a tela inicial            |
| 2 | Clicar no menu lateral superior esquerdo | Sauce Labs deve apresentar os menus <br>- All items <br>- About <br>- Logout <br>- Shipping information <br>- Reset App State|
| 3 | Clicar no menu Logout | Sauce Labs deve retornar o usuário para a tela de logon|


---

### 09. Caso de Teste: Validação do menu Reset App State
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|   1    |  Logar no portal Sauce Labs e adicionar produtor no carrinho     |     Sauce Labs deve apresentar o ícone de carrinho com contador atualizado               |
| 2 | Acionar no menu lateral e clicar na opção Reset App | Sauce Labs deve zerar o carrinho e apresentar o botão add to cart nos produtos anteriormente adicionados |

---

## 6. Riscos e Mitigações
---

## 7. Relatórios e Registro de Defeitos
---
## 🐞 Bug Report

- **ID:** BUG-01  
- **Título:** Erro ao logar com usuário específico  
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Inserir usuário locked_out_user  
  3. Inserir senha inválida  
  4. Clicar em "Login"  
- **Resultado Atual:** Portal apresenta mensagem de erro e não autentifica o usuário  
- **Resultado Esperado:** Usuário deve ser logado  
- **Severidade:** Crítico  
- **Evidência:** (screenshot ou link, se houver)  


## 8. Aprovações
---

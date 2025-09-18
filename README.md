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

## 7. Registro de Defeitos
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
- **Evidência:**
- <img width="628" height="273" alt="Image" src="https://github.com/user-attachments/assets/e5f89171-8279-44dc-abd3-89f79c8c8fa8" />  

 **ID:** BUG-02  
- **Título:** Erro na descrição do produto Sauce Labs Backpack 
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Logar com um usuário válido  
  3. Analisar a descrição do produto Sauce Labs Backpack   
- **Resultado Atual:** Portal apresenta uma parte do código na descrição 
- **Resultado Esperado:** Portal deve apresentar a descrição corretamente  
- **Severidade:** Crítico  
- **Evidência:**
<img width="917" height="404" alt="Image" src="https://github.com/user-attachments/assets/3e348fda-f5e6-4c63-a30b-e8036c95f5fc" />

 **ID:** BUG-03  
- **Título:** Erro na exibição da imagem dos produtos
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Logar com o usuário problem_user  
  3. Analisar as fotos dos produtos Sauce Labs Backpack   
- **Resultado Atual:** Portal apresenta imagem de um cachorro no lugar dos produtos 
- **Resultado Esperado:** Portal deve apresentar a imagem dos produtos e não do cachorro  
- **Severidade:** Crítico  
- **Evidência:**
<img width="812" height="398" alt="Image" src="https://github.com/user-attachments/assets/874b0fea-4672-4802-8834-2b371109f7e0" />

**ID:** BUG-04
- **Título:** Erro no Reset App Store
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Adicionar produtos no carrinho 
  3. Clicar no menu Reset App store  
- **Resultado Atual:** Portal reseta os itens no carrinho mas o produto continua apresentando o botão remove 
- **Resultado Esperado:** Portal deve zerar o carrinho e o produto deve voltar a exibir o botão add to cart  
- **Severidade:** Crítico  
- **Evidência:**
- <img width="898" height="439" alt="Image" src="https://github.com/user-attachments/assets/39a0b4f1-b4e6-4b80-b8c4-4f380805d722" />

**ID:** BUG-05
- **Título:** Sistema finalizando compra com carrinho vazio
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Logar com usuário standard_user
  3. Clicar no ícone de carrinho
  4. Clicar em checkout
  5. Preencher os campos First name, last name and Postal
  6. Clicar em continuar
  7. Clicar em Finish 
- **Resultado Atual:** Sistema conclui processo de compras com carrinho vazio
- **Resultado Esperado:** Sistema nao deve concluir processo de compra sem produto 
- **Severidade:** Crítico  
- **Evidência:**
  <img width="936" height="383" alt="Image" src="https://github.com/user-attachments/assets/9b6b3d12-4c7c-4c63-921c-83966ec973d7" />

  **ID:** BUG-06
- **Título:** Sistema apresentando o mesmo produto para todos os usuários
- **Passos para Reproduzir:**  
  1. Acessar a tela de login  
  2. Logar com usuário standard_user
  3. Adicionar itens no carrinho
  4. Deslogar
  5. Logar com usuário error_user
 - **Resultado Atual:** Sistema apresenta o mesmo produto selecionado no carrimho para todos os usuários
- **Resultado Esperado:** Sistema deve apresentar o produto no carinho apenas o usuário que está efetuando a compra 
- **Severidade:** Crítico  

- Existem muitos outros bugs no portal, como ícone em posíções erradas, cada usuário apresenta um erro como de exibição de imagens, performance, campos bloqueados impossibitando conclusão da compra e sistema apresentando erro na expiração do tempo. 

## 8. Melhorias
- **ID:** IMP-01  
- **Título:** Melhorar a responsividade da tela  
- **Descrição:**  
  Quando clica no menu lateral os ícones ficam tapando a visualização dos produtos.  
- **Proposta de Melhoria:**  
  Necessário que ao expandir o menu lateral a visualização dos produtos se adegue e que o menu nao sobreponha a visualização dos itens

  - **ID:** IMP-02
- **Título:** Alterar a ordem do menu lateral 
- **Descrição:**  
  Quando clica no menu lateral a opção logout e about nao ficam por ultimo.  
- **Proposta de Melhoria:**  
  Necessário alterar a ordem para All items, Reset app state, about e logout

    - **ID:** IMP-03
- **Título:** Aplicar design think
- **Descrição:**  
  Design do portal está fora do padrão dos portais mais modernos.  
- **Proposta de Melhoria:**  
  Necessário deixar mais usual e moderno.

    - **ID:** IMP-04
- **Título:** Não é possível selecionar a quantidade de itens
- **Descrição:**  
  Portal nao permite alterar a quantidade de produtos.  
- **Proposta de Melhoria:**  
  Necessário aplicar a opção de quantidade e limitações conforme estoque. 

## 9. Aprovações
- O Plano de Teste deve ser aprovado pelo grupo VOX.
---

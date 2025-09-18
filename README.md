## 📚 Seções
<h4 align="left"><a href="https://github.com/caroolps/QA-AS2-Group">INÍCIO</a></h4>
<h4 align="left"><a href="https://github.com/caroolps/AUTOMATIZADO/blob/main/README.md">TESTES AUTOMATIZADOS</a></h4>

## 📋 Plano de Testes

Este plano de testes descreve os cenários e condições a serem validados no projeto de e-commerce da empresa Sauce Labs, garantindo o correto funcionamento e a confiabilidade de suas funcionalidades no fluxo de vendas.

---

## 1. Introdução
- **Objetivo:**  
  Garantir que os casos de teste cubram todo o escopo do projeto e verifiquem se a ferramenta opera de forma eficiente, confiável e sem erros.  

- **Escopo:**  
  - Validação do fluxo de login  
  - Validação do fluxo de compra  
  - Validação do fluxo de logout  
  - Validação do fluxo de permissões  

- **Referências:**
 <details>
  <summary>📁 PDF do desafio técnico</summary>
  
  [desafio_tecnico_tester_vox.pdf](https://github.com/user-attachments/files/22407348/desafio_tecnico_tester_vox.pdf)
</details>

---

## 2. Estratégia de Testes

- **Tipos de Teste:**
  - Teste funcional  
  - Teste exploratório  

- **Níveis de Teste:**
  - Teste de sistema  
  - Teste de aceitação  
  
- **Ferramentas:**
  - Navegador web  
  
- **Ambiente de Teste:**  
  - Ambiente executando a última versão implantada  
  - Acesso à internet  
  - Navegador compatível  

---

## 3. Critérios de Aceitação
- **Critérios de Aceitação:**  
  Todos os cenários de teste devem ser executados com sucesso.  

## 3.1 Critérios de Aceitação (Checklist)

- [ ] Sauce Labs deve permitir login apenas com credenciais válidas  
- [ ] Sauce Labs deve exibir mensagens claras para credenciais inválidas  
- [ ] Sauce Labs deve carregar a listagem de produtos corretamente após login  
- [ ] Sauce Labs deve permitir adicionar e remover produtos do carrinho  
- [ ] Sauce Labs deve manter consistência de valores e descrições no carrinho  
- [ ] Sauce Labs deve impedir checkout sem produtos no carrinho  
- [ ] Sauce Labs deve validar corretamente os campos obrigatórios no checkout  
- [ ] Sauce Labs deve calcular o valor total da compra de acordo com produtos e taxas  
- [ ] Sauce Labs deve concluir a compra somente após preenchimento correto dos dados  
- [ ] Sauce Labs deve permitir logout e reset do estado da aplicação sem falhas  

---

## 4. Plano de Execução dos Testes
- **Cronograma:**  
- **Responsável:**  

---

## 5. Casos de Teste

### 01. Caso de Teste: Validação de Login

**Rastreabilidade do requisito:**   
**Objetivo:** 


| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Acessar a tela de login do portal Sauce Labs | Sauce Labs deve apresentar os campos "username", "password" e botão "Login". |
| 2 | Clicar no botão "Login" sem preencher nada | Sauce Labs deve destacar os campos "username" e "password" em vermelho. |
| 3 | Preencher apenas "username" e clicar em "Login" | Sauce Labs deve exibir alerta de obrigatoriedade no campo "password". |
| 4 | Preencher apenas "password" e clicar em "Login" | Sauce Labs deve exibir alerta de obrigatoriedade no campo "username". |
| 5 | Inserir credenciais inválidas e clicar em "Login" | Sauce Labs deve impedir o login e exibir mensagem de atenção informando que a credencial está inválida. |
| 6 | Inserir "username" válido e "password" inválido | Sauce Labs deve impedir o login e exibir mensagem de atenção informando que a credencial está inválida. |
| 7 | Inserir "username" inválido e "password" válido | Sauce Labs deve impedir o login e exibir mensagem de atenção informando que a credencial está inválida. |
| 8 | Inserir credenciais válidas | Sauce Labs deve autenticar e redirecionar para a página inicial. |

---

### 02. Caso de Teste: Validação de Login com Usuários Fornecidos
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Acessar a tela de login | Sauce Labs deve exibir os campos de autenticação. |
| 2 | Inserir credenciais do usuário **standard_user** | Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 3 | Inserir credenciais do usuário **locked_out_user** | Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 4 | Inserir credenciais do usuário **problem_user** | Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 5 | Inserir credenciais do usuário **performance_glitch_user** | Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 6 | Inserir credenciais do usuário **error_user** | Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 7 | Inserir credenciais do usuário **visual_user** |Sauce Labs deve autenticar e redirecionar para a página inicial. |
| 8 | Bloquear um usuário e logar no portal | Sauce Labs não deve autenticar o usuário e deve informar que está bloqueado |

---

### 03. Caso de Teste: Visualização de Produtos
**Requirement Traceability:** 
**Objective:**
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar no portal com qualquer usuário válido | Sauce Labs deve carregar a página Swag Labs com listagem de produtos. |
| 2 | Verificar elementos da página | Sauce Labs deve exibir: <br>- Produto <br>- Descrição <br>- Valor <br>- Botão "Add to cart" <br>- Ordenação de A-Z |
| 3 | Ordenar produtos de A-Z e Z-A | Sauce Labs deve listar os produtos conforme opção de ordenação selecionada. |

---

### 04. Caso de Teste: Seleção de Produtos
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar no portal | Sauce Labs deve exibir a listagem de produtos. |
| 2 | Selecionar um produto e clicar em "Add to cart" | Sauce Labs deve adicionar o item ao carrinho e atualizar o contador para 1. |
| 3 | Selecionar outro produto e clicar em "Add to cart" | Sauce Labs deve adicionar o item ao carrinho e atualizar o contador para 2. |
| 4 | Clicar em "Remove" em um produto selecionado | Sauce Labs deve remover o item do carrinho e atualizar o contador. |

---

### 05. Caso de Teste: Validação do Carrinho
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar no portal | Sauce Labs deve carregar a tela inicial com os produtos. |
| 2 | Adicionar todos os produtos ao carrinho | Sauce Labs deve atualizar o contador do carrinho para 6. |
| 3 | Clicar no ícone do carrinho | Sauce Labs deve redirecionar para a tela de confirmação de produtos. |
| 4 | Comparar valores e descrições | Sauce Labs deve manter consistência com a tela de listagem de produtos. |
| 5 | Remover um produto | Sauce Labs deve atualizar a tela e o contador do carrinho. |

---

### 06. Caso de Teste: Checkout e Confirmação de Compra
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar no portal e adicionar produtos ao carrinho | Sauce Labs deve apresentar o ícone de carrinho com contador atualizado. | 
| 2 | Clicar no ícone de carrinho | Sauce Labs deve listar todos os produtos adicionados. | 
| 3 | Clicar no botão "Checkout" | Sauce Labs deve redirecionar para a tela de confirmação com os campos <br>- First name <br>- Last name <br>- Valor <br>- Zip/Postal code <br>- Botão "Cancel" e "Continue". | 
| 4 | Clicar no botão "Cancel" | Sauce Labs deve retornar para a tela de produtos no carrinho. | 
| 5 | Clicar no botão "Checkout"| Sauce Labs deve redirecionar para a tela de confirmação com os campos <br>- Fist name <br>- Last name <br>- Valor <br>- Zip/Postal code <br>- Botão "Cancel" e "Continue". | 
| 6 | Clicar no botão "Continue" | Sauce Labs deve apresentar os campos em vermelho indicando obrigatoriedade.| 
| 7 | Imputar mais de 255 caracteres nos campos "First Name", "Last Name" e "Zip/Postal code"| Sauce Labs nao deve permitir.| 
| 8 | Limpar os campos | Sauce Labs não deve apresentar dados nos campos "Firts name", "Last name" e "Zip/Postal code".| 
| 9 | Preencher o campo "First name" e clicar em continue | Sauce Labs deve indicar obrigatoriedade nos campos "Last name" e "Zip/Postal code". | 
| 10 | Preencher o campo "Last name" e clicar em continue | Sauce Labs deve indicar obrigatoriedade no campo "Zip/Postal code". | 
| 11 | Preencher o campo "Last name" e clicar em continue | Sauce Labs deve redirecionar o usuário para tela de pagamento e finalização de compra. | 
| 12 | Clicar no ícone de carrinho > checkout > finalizar comprar | Sauce Labs não deve permitir finalizar compra sem ter no minímo um produto no carrinho.|


---

### 07. Caso de Teste: Validação de Valores no Carrinho
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar e adicionar produto | Sauce Labs deve atualizar o carrinho. |
| 2 | Clicar em "Checkou" e prosseguir até tela de pagamento | Sauce Labs deve exibir resumo da compra. |
| 3 | Verificar colunas da tela | Sauce Labs deve apresentar: <br>- Quantidade <br>- Descrição <br>- Payment Info <br>- Shipping Info <br>- Price Total |
| 4 | Clicar no nome de um produto | Sauce Labs deve exibir detalhes completos do item. |
| 5 | Clicar no botão "Cancelar" | Sauce Labs deve retornar à tela inicial. |
| 6 | Adicionar novos itens ao carrinho | Sauce Labs deve recalcular o valor total corretamente. |
| 7 | Remover itens do carrinho | Sauce Labs deve recalcular o valor total corretamente. |
| 8 | Clicar em "Finish" | Sauce Labs deve concluir a compra. |

---

### 08. Caso de Teste: Logout
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar no portal | Sauce Labs deve carregar a tela inicial. |
| 2 | Clicar no menu lateral | Sauce Labs deve exibir opções: <br>- All Items <br>- About <br>- Logout <br>- Reset App State |
| 3 | Selecionar "Logout" | Sauce Labs deve redirecionar o usuário para a tela de login. |

---

### 09. Caso de Teste: Reset App State
**Rastreabilidade do requisito:**   
**Objetivo:** 
| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Logar e adicionar produtos ao carrinho | Sauce Labs deve atualizar o contador do carrinho. |
| 2 | Selecionar "Reset App State" no menu lateral | Sauce Labs deve zerar o carrinho e restaurar botões "Add to cart". |

---

## 6. Riscos e Mitigações
- Possíveis falhas de usabilidade e performance.  
- Mitigação: execução de testes exploratórios e regressivos adicionais.  

---

## 7. Registro de Defeitos (Bugs)

### 🐞 BUG-01
- **Título:** Erro ao expirar sessão  
- **Passos:**
  - Logar com o usuário **locked_out_user**
  - Adicionar produtos no carrinho
  - Aguardar por 30 minutos
- **Resultado Atual:** Sauce Labs desloga usuário e apresenta mensagem de erro.  
- **Resultado Esperado:** Sauce Labs não deve apresentar mensagem de erro ao encerrar sessão.  
- **Severidade:** Crítico  
<img width="645" height="450" alt="Image" src="https://github.com/user-attachments/assets/3b575d28-99d1-482a-bd8a-34a083fee583" />

---

### 🐞 BUG-02
- **Título:** Descrição incorreta do produto Sauce Labs Backpack  
- **Passos:**
  - Logar no portal
  - Verificar descrição do item  
- **Resultado Atual:** Sauce Labs exibe código no lugar da descrição.  
- **Resultado Esperado:** Sauce Labs deve exibir a descrição corretamente.  
- **Severidade:** Crítico  
<img width="917" height="404" alt="Image" src="https://github.com/user-attachments/assets/3e348fda-f5e6-4c63-a30b-e8036c95f5fc" />

---

### 🐞 BUG-03
- **Título:** Imagem e preço divergentes nos produtos
- **Passos:**
  - Logar com **problem_user**
  - Logar com **standard_user**
  - Logar com **visual_user**
  - Comparar imagens e preços
- **Resultado Atual:** Sauce Labs exibe imagem de cachorro em vez do produto e os preços divergem.  
- **Resultado Esperado:** Sauce Labs deve exibir imagens corretas dos produtos com preços iguais para todos os usuários.  
- **Severidade:** Crítico  
<img width="812" height="398" alt="Image" src="https://github.com/user-attachments/assets/874b0fea-4672-4802-8834-2b371109f7e0" />

---

### 🐞 BUG-04
- **Título:** Reset App State não restaura botões  
- **Passos:**
  - Logar no portal
  -  Adicionar produtos no carrinho
  -  Clicar no menu Reset App State  
- **Resultado Atual:** Sauce Labs zera o carrinho mas mantém botão "Remove".  
- **Resultado Esperado:** Sauce Labs deve zerar o carrinho e restaurar botão "Add to cart".  
- **Severidade:** Crítico  
<img width="898" height="439" alt="Image" src="https://github.com/user-attachments/assets/39a0b4f1-b4e6-4b80-b8c4-4f380805d722" />

---

### 🐞 BUG-05
- **Título:** Conclusão de compra com carrinho vazio  
- **Passos:**
  - Logar no portal
  - Clicar no carrinho
  - Clicar no botão "checkout"
  - Preencher os campos de informações
  - Clicar no botão "finish"  
- **Resultado Atual:** Sauce Labs conclui compra sem produtos.  
- **Resultado Esperado:** Sauce Labs não deve concluir compra sem produtos.  
- **Severidade:** Crítico  
<img width="936" height="383" alt="Image" src="https://github.com/user-attachments/assets/9b6b3d12-4c7c-4c63-921c-83966ec973d7" />

---

### 🐞 BUG-06
- **Título:** Itens persistindo entre usuários  
- **Passos:**
  - Logar no portal
  - Adicionar itens no carrinho
  - Deslogar
  - Logar com outro usuário
- **Resultado Atual:** Sauce Labs exibe itens no carrinho de outro usuário.  
- **Resultado Esperado:** Sauce Labs deve exibir itens apenas do usuário logado.  
- **Severidade:** Crítico  

---

### 📌 Observações Adicionais
- Existem muitos outros bugs no portal, como:  
  - Ícones em posições incorretas  
  - Erros de exibição de imagens diferentes por usuário  
  - Problemas de performance  
  - Campos bloqueados que impossibilitam a conclusão da compra  
  - Erros relacionados à expiração de sessão/tempo  

Esses pontos reforçam a necessidade de testes exploratórios mais profundos e regressivos em diferentes cenários.


## 8. Melhorias

### 💡 IMP-01
- **Título:** Melhorar responsividade do menu lateral  
- **Descrição:** Ícones sobrepõem os produtos quando o menu está expandido.  
- **Proposta:** Sauce Labs deve ajustar layout para que o menu não sobreponha os itens.  

---

### 💡 IMP-02
- **Título:** Reordenar opções do menu lateral  
- **Descrição:** Logout e About não aparecem no final da lista.  
- **Proposta:** Sauce Labs deve exibir ordem: All Items, Reset App State, About, Logout.  

---

### 💡 IMP-03
- **Título:** Atualizar design da aplicação  
- **Descrição:** Layout desatualizado e pouco intuitivo.  
- **Proposta:** Sauce Labs deve aplicar design mais moderno e usual.  

---

### 💡 IMP-04
- **Título:** Seleção de quantidade de itens  
- **Descrição:** Não é possível escolher quantidades no carrinho.  
- **Proposta:** Sauce Labs deve permitir seleção de quantidade limitada ao estoque.  

---

## 9. Aprovações
- O Plano de Testes deve ser aprovado pelo grupo VOX.  

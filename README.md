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

### 03. Caso de Teste: Validação da Visualização de Projetos Abertos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 04. Caso de Teste: Validação de Upload do Arquivo GCRAFT
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 05. Caso de Teste: Validação de Campos Importados no Sistema
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 06. Caso de Teste: Validação da Criação e Exportação de Relatórios
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 07. Caso de Teste: Validação de Alterações de Projetos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 08. Caso de Teste: Validação do Fluxo de Aprovação
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 09. Caso de Teste: Validação de Atualização de Projeto e Notificação
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 10. Caso de Teste: Validação da Visualização de Perfil do Líder de Projeto
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 11. Caso de Teste: Validação da Funcionalidade de Capitalização
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 12. Caso de Teste: Validação da Funcionalidade de CIP Negativo
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 13. Caso de Teste: Validação da Funcionalidade do Perfil Gerente de Linha
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 14. Caso de Teste: Validação de Envio de Notificação para o Líder de Projeto
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 15. Caso de Teste: Validação do Comportamento em Diferentes Dispositivos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 16. Caso de Teste: Validação do Comportamento Offline do Sistema
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

### 17. Caso de Teste: Validação de Login em Múltiplos Dispositivos
**Rastreabilidade de Requisitos:**  
**Objetivo:**  

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
|       |      |                    |

---

## 6. Riscos e Mitigações
---

## 7. Relatórios e Registro de Defeitos
---

## 8. Aprovações
---

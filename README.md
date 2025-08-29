# Projeto Sprint 6: QA - Bootcamp TripleTen  

Este projeto faz parte do Bootcamp de QA da **TripleTen** e consiste em trabalhar com logs no console e consultas a um banco de dados para um aplicativo de táxi.  

O objetivo é identificar erros, processar logs e extrair informações relevantes usando comandos no terminal e SQL.

---

## 📂 Estrutura do Projeto  

- **Parte 1 - Console**  
  Trabalhar com arquivos de logs para identificar erros e gerar relatórios.  

- **Parte 2 - Banco de Dados**  
  Executar consultas SQL para extrair informações do banco `chicago_taxi`.  

---

## 🖥️ Parte 1: Console  

### **Tarefa 1: Filtrar solicitações por endereço IP**  
Os desenvolvedores precisam verificar quais solicitações vieram de endereços IP que começam com `233.201.`.  

- **Local dos logs**: `logs/2019/12`  
- **Objetivo**: Obter todos os registros com IPs específicos sem saber o dia exato.  

**O que entregar:**  
1. Comando para buscar os registros;  
2. Registros encontrados.  

---

### **Tarefa 2: Separar erros 400 e 500**  
Um bug ocorreu em **30/12/2019** e gerou erros 400 e 500.  

**Passos:**  
1. Criar diretório `bug1` no diretório do usuário;  
2. Salvar todos os registros de 30/12/2019 no arquivo `main.txt`;  
3. Criar subpasta `events` dentro de `bug1`;  
4. Separar erros 400 e 500 em arquivos `400.txt` e `500.txt`.  

**O que entregar:**  
- Comandos para criar diretórios;  
- Comandos para extrair registros e salvar nos arquivos;  
- Conteúdo final dos arquivos `400.txt` e `500.txt`.  

---

## 🗄️ Parte 2: Banco de Dados  

O banco de dados utilizado é o **chicago_taxi**.  
- **Usuário**: `morty`  
- **Senha**: `smith`  

### **Tarefa 1: Quantidade total de táxis**  
- Contar todos os veículos disponíveis na tabela `cabs`.  
- Entregar:  
  - Total de carros;  
  - Comando SQL utilizado.  

---

### **Tarefa 2: Empresas com menos de 100 carros**  
- Contar carros por empresa (`company_name`) em ordem decrescente.  
- Usar o operador **HAVING** para filtrar empresas com menos de 100 carros.  
- Entregar:  
  - Lista de empresas;  
  - Comando SQL utilizado.  

---

### **Tarefa 3: Condições climáticas e coeficiente**  
- Usar a tabela `weather_records` para classificar o clima:  
  - `Good`: sem chuva ou tempestade;  
  - `Bad`: com chuva (`rain`) ou tempestade (`storm`).  
- Período: `2017-11-05 00:00:00` a `2017-11-05 23:59:59`.  
- Entregar:  
  - Tabela resultante;  
  - Comando SQL utilizado.  

---

### **Tarefa 4: Número de corridas por empresa**  
- Obter o número de corridas (`trips_amount`) por empresa (`company_name`) nos dias **15/11/2017** e **16/11/2017**.  
- Ordenar o resultado por `trips_amount` em ordem decrescente.  
- Entregar:  
  - Tabela resultante;  
  - Comando SQL utilizado.  

---

## 📑 Entregáveis  

Para cada tarefa, devem ser entregues:  
- Comandos utilizados (console ou SQL);  
- Resultados obtidos (trechos de logs ou tabelas).  

---

## 🛠️ Ferramentas  

- **Terminal/Linux** para manipulação de logs;  
- **PostgreSQL** para consultas ao banco de dados;  
- **Editor de Texto/VS Code** para salvar arquivos `.txt` e `.sql`.  

---

## 📅 Sprint  

- **Sprint:** 6  
- **Bootcamp:** TripleTen QA  
- **Foco:** Logs, Banco de Dados e SQL  

---

## 👨‍💻 Autor  

Projeto desenvolvido por estudante do Bootcamp TripleTen no módulo de QA.

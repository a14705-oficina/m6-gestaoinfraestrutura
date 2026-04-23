# 📊 Gestão de Infraestrutura Escolar – Aplicação Web

## 👤 Identificação
- **Nome do aluno:** Diogo Campelo
- **Turma:** 2I
- **Disciplina:** REDES – M6 – Programação de Sistemas de Informação  
- **Curso:** GPSI – 2.º Ano  

---

## 🎯 Objetivo do Projeto
Este projeto consiste no desenvolvimento de um Sistema de Informação para Gestão da Infraestrutura de Rede Escolar, permitindo organizar e controlar equipamentos de rede, salas, técnicos e intervenções realizadas na infraestrutura da escola.
O sistema foi desenvolvido com PHP, MySQL e HTML/CSS, permitindo armazenar, consultar e relacionar dados através de uma base de dados relacional com integridade entre tabelas.

## 🧱 Estrutura Geral do Projeto
O sistema foi organizado em várias páginas funcionais:

 - index.php – Página inicial do sistema com navegação para as diferentes áreas de gestão.
 - salas.php – Permite listar e gerir salas da escola. Possibilita inserção de novas salas através de formulário.
 - equipamentos.php – Gestão de equipamentos de rede (routers, switches, access points). Cada equipamento está associado a uma sala. Permite inserir e listar equipamentos com dados técnicos (IP, marca, modelo).
 - tecnicos.php – Gestão de técnicos responsáveis. Permite adicionar e listar técnicos (nome, email, contacto).
 - intervencoes.php – Registo e consulta de intervenções técnicas. Cada intervenção está associada a um equipamento e a um técnico. Permite visualizar histórico de manutenção.
 - config.php – Ficheiro responsável pela ligação à base de dados MySQL.

## ⚙️ Funcionalidades Desenvolvidas
Lista das funcionalidades que foram implementadas no projeto:

 - [x] Criação de base de dados relacional normalizada
- [x] Gestão de salas (CRUD básico)
- [x] Gestão de equipamentos de rede
- [x] Gestão de técnicos
- [x] Registo de intervenções técnicas
- [x] Relação entre tabelas com chaves primárias e estrangeiras
- [x] Consultas SQL com JOIN
- [x] Listagem de equipamentos por sala
- [x] Histórico de intervenções por equipamento
- [x] Consulta de intervenções por técnico
- [x] Identificação de equipamentos sem intervenções (LEFT JOIN)
- [x] Interface simples e organizada
- [x] Formulários com validação básica

---

## 🤖 Utilização da Inteligência Artificial (IA)
Nesta secção descrevo de forma clara como utilizei Inteligência Artificial no desenvolvimento do projeto.

### 🔹 Onde utilizei IA

 - Apoio na criação e correção de queries SQL (SELECT, JOIN e LEFT JOIN)
 - Sugestões para modelação da base de dados relacional (salas, equipamentos, técnicos e intervenções)
 - Apoio na implementação das relações entre tabelas (chaves primárias e estrangeiras)
 - Ajuda na organização das páginas PHP (salas.php, equipamentos.php, tecnicos.php, intervencoes.php)
 - Resolução de erros de ligação entre PHP e MySQL
 - Melhoria da lógica das consultas de intervenções e equipamentos

### 🔹 Como utilizei a IA

Utilizei a Inteligência Artificial como ferramenta de apoio durante o desenvolvimento do sistema de gestão de rede escolar, principalmente para compreender melhor a relação entre as tabelas da base de dados e para melhorar a construção das consultas SQL.
A IA foi utilizada para:
 - Apoiar a criação da estrutura relacional da base de dados (salas, equipamentos, técnicos e intervenções);
 - Ajudar a desenvolver queries com JOIN para relacionar informação entre tabelas;
 - Melhorar a lógica das funcionalidades de inserção e consulta de dados;
 - Corrigir erros de sintaxe e problemas de ligação entre PHP e MySQL;
 - Sugerir melhorias na organização do projeto e do código.

## ✍️ Trabalho Desenvolvido Manualmente

O desenvolvimento do projeto foi realizado por mim, com recurso pontual à Inteligência Artificial como ferramenta de apoio. Em particular:

 - A modelação da base de dados foi planeada e implementada por mim;
 - As páginas PHP (salas, equipamentos, técnicos e intervenções) foram criadas manualmente;
 - A ligação entre tabelas e a estrutura do sistema foi desenvolvida e testada por mim;
 - As consultas SQL foram ajustadas, compreendidas e validadas por mim;
 - A organização final do sistema e decisões técnicas foram da minha responsabilidade.

---
  
## 🚧 Dificuldades Encontradas
Durante o desenvolvimento deste projeto foram encontradas algumas dificuldades, principalmente ao nível técnico e de organização:
 - Criação da base de dados relacional com várias tabelas interligadas;
 - Implementação correta das chaves estrangeiras entre salas, equipamentos, técnicos e intervenções;
 - Construção de queries SQL com JOIN para relacionar dados entre tabelas;
 - Desenvolvimento da funcionalidade de listagem de intervenções com informação completa (equipamento + técnico);
 - Debugging de erros em PHP e MySQL;
 - Organização do código entre várias páginas do sistema;
 - Garantir que os dados inseridos fossem coerentes e corretamente relacionados.

---

## 📚 Aprendizagens Realizadas
 - Criação de bases de dados relacionais com integridade referencial;
 - Utilização de chaves primárias e estrangeiras;
 - Desenvolvimento de consultas SQL com JOIN e LEFT JOIN;
 - Ligação entre PHP e MySQL utilizando PDO;
 - Estruturação de um sistema web completo com várias páginas;
 - Gestão de dados interligados (equipamentos, salas, técnicos e intervenções);
 - Resolução de problemas técnicos e debugging;
 - Utilização da Inteligência Artificial como apoio ao desenvolvimento e não como substituição.

---

## 🔗 URL Aplicação Web
➤ https://a14705-oficina.infinityfree.me/m6-fp01-fase3/login_index.php

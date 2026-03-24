<div align="center">

<img src="images/Icone_IonGuard.png" width="180"/>

# 🚲🛡️ Ion Guard

> Proteção inteligente para e-bikes com tecnologia e eficiência.

</div>

---

## 🚀 Sobre o Projeto

O **Ion Guard** é uma API desenvolvida para gerenciar apólices de seguro voltadas para bicicletas elétricas (e-bikes).

O sistema permite o controle completo de contratos, valores e vigência, garantindo organização, segurança e confiabilidade no gerenciamento de seguros.

---

## 🎯 Objetivo

- Gerenciar apólices de seguro de e-bikes  
- Controlar vigência de contratos  
- Garantir integridade dos dados  
- Facilitar a gestão financeira dos planos  

---

## 🧠 Funcionalidades

- 📄 Cadastro de apólices  
- 🔍 Consulta de seguros  
- ✏️ Atualização de dados  
- ❌ Remoção de apólices  
- 📅 Controle de vigência (início e fim)  
- 💰 Gestão de valores com precisão decimal  
- 🔐 Validação de dados  

---

## ⚙️ Tecnologias

### 💻 Backend  
<img src="https://skillicons.dev/icons?i=nodejs,nestjs,ts" />

### 🗄️ Banco de Dados  
<img src="https://skillicons.dev/icons?i=mysql" />

### 🔄 ORM  
<img src="https://img.shields.io/badge/TypeORM-ORM-FE0803?style=for-the-badge" />

### 🔐 Validação  
<img src="https://img.shields.io/badge/Class--Validator-Validation-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/Class--Transformer-Data%20Transform-purple?style=for-the-badge" />

### 🛠️ Ferramentas  
<img src="https://skillicons.dev/icons?i=git" />

---

## 🏗️ Arquitetura

O projeto segue padrões modernos de desenvolvimento backend:

- 🌐 API RESTful  
- 🧩 Arquitetura modular (NestJS)  
- 🔄 Separação de responsabilidades (Controller, Service, Entity)  
- 📦 Organização por módulos  
- 🗄️ Integração com banco relacional  

---

## 📁 Estrutura do Projeto

```text
src/
├── apolice/           # Módulo principal de seguro
│   ├── controllers/  # Camada HTTP
│   ├── entities/     # Modelos do banco (tb_apolice)
│   ├── services/     # Regras de negócio
│   └── apolice.module.ts
├── main.ts           # Entry point
└── app.module.ts     # Módulo raiz
```
```
# Clonar repositório
git clone https://github.com/ON-ToMany/Gerenciador-de-seguros.git

# Instalar dependências
npm install

# Rodar projeto
npm run start:dev
```

---
<p align="center">
  Desenvolvido por <b>ONEtoMany</b>.
</p>

<p align="center">
<img width="300" height="400" alt="onetomany" src="https://github.com/user-attachments/assets/66ceac0b-c09f-4317-b576-a4962622abfc" />
</p>

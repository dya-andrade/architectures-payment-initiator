# 📚 **Referências**

1. **Tech Leads Club – Arquiteturas emergentes (Package by Feature, Vertical Slice, Modularização)**
   [https://www.techleads.club/c/blog/quando-usar-arquiteturas-emergentes-package-by-feature-vertical-slice-e-modularizacao](https://www.techleads.club/c/blog/quando-usar-arquiteturas-emergentes-package-by-feature-vertical-slice-e-modularizacao)

2. **Medium – Package by Layer vs Package by Feature**
   [https://medium.com/sahibinden-technology/package-by-layer-vs-package-by-feature-7e89cde2ae3a](https://medium.com/sahibinden-technology/package-by-layer-vs-package-by-feature-7e89cde2ae3a)

---

# 🧩 Visão Geral das Arquiteturas (com base nos artigos)

Os dois artigos tratam das vantagens e limitações de diferentes modelos de organização de pastas e modularização em aplicações Java/Spring:

* **Package by Layer** (tradicional)
* **Package by Feature** (moderno)
* **Vertical Slice** (evolução do Package by Feature)
* **Clean Architecture** (arquitetura orientada a independência e regras de negócio)

A seguir estão as explicações unificadas e sem redundância.

---

# 🎭 1. Package by Layer (Arquitetura Tradicional)

### 📌 Conceito

Organização por **camadas técnicas**, separando responsabilidades por tipo, não por funcionalidade.

```
controller/
service/
repository/
model/
```

### ✔ Pontos Fortes

* Simples, direto e fácil para iniciantes.
* Boa opção para aplicações pequenas ou protótipos.

### ✘ Limitações

* Baixa coesão — lógica dispersa em várias pastas.
* Pastas superlotadas conforme o sistema cresce (“god folders”).
* Dependência grande entre camadas → difícil modularizar.
* Difícil localizar o código relacionado a um caso de uso específico.

### 🧠 Uso recomendado

Projetos pequenos, times iniciando, ou aplicações com poucas funcionalidades.

---

# 📦 2. Package by Feature (Recomendado pelos artigos)

### 📌 Conceito

Organiza pastas pela **função do sistema**, criando módulos autônomos e coesos.

```
payment/
recurring-payment/
user/
checkout/
```

Cada feature contém suas próprias camadas:

* controller
* service
* repository
* model
* mappers
* jobs (se aplicável)

### ✔ Pontos Fortes

* Alta coesão e isolamento.
* Escala muito bem em sistemas grandes.
* Reduz conflito entre squads.
* Mapeamento direto entre domínio e código.
* Facilita migração para modularização ou Clean Architecture.

### ✘ Limitações

* Requer disciplina para manter consistência.
* Pode ser estranho para equipes habituadas ao modelo clássico.

### 🧠 Uso recomendado

Projetos médios ou grandes, sistemas com squads, domínios amplos, alta complexidade.

---

# 🥪 3. Vertical Slice Architecture

### 📌 Conceito

Variação do Package by Feature, mas ainda mais focada em **casos de uso**.
Cada *slice* contém tudo relacionado a um único fluxo (command/query).

```
create-payment/
process-payment/
update-status/
```

Componentes típicos:

* Controller
* Handler (UseCase)
* Validator
* DTOs
* Port/Repository

### ✔ Pontos Fortes

* Máxima coesão por caso de uso.
* Combina perfeitamente com CQRS, MediatR, e pipelines específicos.
* Facilita testes de ponta a ponta por caso de uso.

### ✘ Limitações

* Pode gerar repetição de código.
* Pode ser considerado “radical” para times acostumados com camadas.

### 🧠 Uso recomendado

Sistemas com regras de negócio independentes, CQRS, alta rastreabilidade de casos de uso.

---

# 🧼 4. Clean Architecture (Complemento Importante)

> Pode coexistir com Package by Feature ou Vertical Slice.
> Separa o sistema em **camadas concêntricas**, com dependências sempre apontando para o domínio.

### 📌 Estrutura típica

```
domain/        (regras de negócio puras)
application/   (casos de uso)
adapters/      (controllers, gateways, presenters)
infrastructure/ (banco, clientes externos, drivers)
```

### ✔ Pontos Fortes

* Independência de frameworks.
* Domínio isolado.
* Testabilidade maximizada.
* Altamente escalável e sustentável.

### ✘ Limitações

* Estrutura mais complexa.
* Excesso de boilerplate para projetos pequenos.

### 🧠 Uso recomendado

Sistemas complexos, enterprise, alto volume de regras de domínio.

---

# 🔥 Comparação Consolidada

| Arquitetura            | Melhor para                   | Forças                                    | Fraquezas                   |
| ---------------------- | ----------------------------- | ----------------------------------------- | --------------------------- |
| **Package by Layer**   | Projetos pequenos             | Simples, fácil de aprender                | Não escala, baixa coesão    |
| **Package by Feature** | Projetos médios/grandes       | Coesão, modularização, escalabilidade     | Requer mudança cultural     |
| **Vertical Slice**     | CQRS / casos de uso isolados  | Isolamento total, testabilidade por fluxo | Pode duplicar código        |
| **Clean Architecture** | Sistemas enterprise/complexos | Independência, testabilidade, robustez    | Curva de complexidade maior |

---

# 🎨 Diagramas ASCII

A seguir diagramas enxutos representando cada arquitetura.

---

## 🏛️ Package by Layer

```
com.example.payments
│
├── controller
├── service
├── repository
└── model
```

---

## 📦 Package by Feature

```
com.example.payments
│
├── payment
│     ├── controller
│     ├── service
│     ├── repository
│     └── model
│
└── recurring
      ├── controller
      ├── service
      ├── repository
      └── model
```

---

## 🍰 Vertical Slice

```
com.example.payments
│
├── create-payment
├── process-payment
└── update-status
```

---

## 🧼 Clean Architecture

```
com.example.payments
│
├── domain
├── application
├── adapters
└── infrastructure
```

---

# 📌 Síntese dos Artigos

Os dois links explicam que:

* **Package by Layer** é simples, mas não escala.
* **Package by Feature** resolve os problemas de organização e modularização.
* **Vertical Slice** é uma versão ainda mais focada em casos de uso.
* **Clean Architecture** combina muito bem com Package by Feature, criando sistemas robustos, independentes e escaláveis.

Conclusão unificada:

> Para sistemas reais e crescentes, **Package by Feature + Clean Architecture** é o melhor caminho.
>
> Para casos de uso bem definidos, **Vertical Slice** eleva ainda mais a clareza e modularidade.

---

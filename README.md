# QI Debêntures

## 1. Didática da Ideia: Democratizando o Mercado de Capitais para PMEs

### O Problema

O acesso ao mercado de capitais no Brasil é um privilégio para poucos. Pequenas e Médias Empresas (PMEs), a espinha dorsal da nossa economia, enfrentam um abismo para captar recursos via títulos de dívida, um processo tradicionalmente caro, burocrático e dominado por grandes corporações. Essa barreira de acesso cria uma ineficiência crítica, limitando o crescimento e a inovação onde eles mais importam.

### Nossa Solução

Propomos a "QI Debêntures", um ecossistema tecnológico que conecta PMEs a investidores através de uma plataforma P2P (Peer-to-Peer) baseada em blockchain. Em nossa visão final, PMEs poderão emitir debêntures tokenizadas, permitindo que investidores (de varejo a institucionais) as adquiram de forma fracionada, segura e transparente.

Para este hackathon, desenvolvemos um MVP estratégico que simula o fluxo completo da plataforma, focando em seu componente mais crítico e inovador: **um motor de score de crédito proprietário para PMEs**, a tecnologia chave para quebrar a assimetria de informação que hoje trava este mercado.

### Proposta de Valor

* **Para PMEs:** Acesso a uma nova fonte de financiamento mais barata, rápida e desburocratizada.
* **Para Investidores:** Oportunidade de investir diretamente no crescimento de empresas reais com alto potencial, com transparência e segurança.
* **Para o Ecossistema:** Geração de liquidez, redução de custos operacionais e criação de um canal de investimento direto e eficiente.

## 2. Arquitetura da Solução Proposta (MVP)

Nosso MVP foi desenhado para ser uma prova de conceito funcional e coesa, integrando os quatro componentes exigidos pelo desafio em um fluxo de simulação completo.

### Visão Geral da Arquitetura

```mermaid
graph TD
    A[Frontend - Dashboard de Simulação] -->|1. Coleta Dados da PME| B(Backend - API RESTful);
    B -->|2. Processa| C[Componente 1: Motor de Score de Crédito];
    C -->|3. Retorna Score| B;
    B -->|4. Exibe Score e Debênture Simulada| A;
    A -->|5. Usuário 'Investe'| D{Componente 2: Lógica P2P};
    D -->|6. Debita Simulado| E[Componente 3: Carteira Digital];
    D -->|7. Registra Transação| F[Banco de Dados];
    G[Componente 4: Segurança Antifraude] -->|Monitora Ações| A;
    G -->|Valida Transações| D;
```

### Componente 1: Sistema de Score de Crédito (Core da Inovação)

O coração do nosso projeto. Uma API que recebe dados financeiros e operacionais de uma PME e, utilizando um modelo de Machine Learning, calcula um score de crédito preciso. A API retorna não apenas o score, mas também a probabilidade de inadimplência e os fatores de influência, garantindo a transparência do modelo. 

### Componente 2: Infraestrutura P2P e Marketplace Simulado

No nosso dashboard, uma vez que uma PME é analisada e recebe um score, uma "debênture tokenizada" simulada é gerada e listada em um marketplace. Usuários com perfil de "investidor" podem visualizar essas oportunidades e optar por "investir" nelas, simulando uma transação P2P. 

### Componente 3: Carteira Digital (Wallet)

Cada usuário "investidor" em nossa simulação possui uma carteira digital com um saldo fictício. Ao executar um "investimento" no marketplace P2P, o valor correspondente é debitado desta carteira, e um registro do "token" adquirido é adicionado ao seu portfólio simulado. 

### Componente 4: Mecanismos de Segurança e Antifraude

A segurança é simulada em duas camadas: 

- Nível de Acesso: Implementação de autenticação para acesso ao dashboard.

- Nível Transacional: A lógica de backend inclui validações para as operações de "investimento", como verificar se o saldo na carteira é suficiente e se a oferta ainda está disponível, prevenindo "gastos duplos" no ambiente simulado.

## 3. Detalhamento Técnico

**API RESTful do Motor de Score**

Endpoint: ``POST /api/v1/credit-score`` 

**Request Body (Exemplo):**

```JSON

{
  "cnpj": "12.345.678/0001-99",
  "faturamento_anual": 5000000.00,
  "ano_fundacao": 2018,
  "setor": "Tecnologia",
  "divida_total": 250000.00
}
```

**Response Body (Exemplo):**

```JSON

{
  "score": 785,
  "probabilidade_inadimplencia": "5.2%",
  "fatores_positivos": ["Faturamento crescente", "Baixo endividamento"],
  "fatores_negativos": ["Empresa jovem"]
}
```

**Tecnologias Escolhidas e Justificativas**

A escolha de tecnologia é livre, e nossas decisões foram baseadas em agilidade, escalabilidade e alinhamento com o mercado. Seremos questionados pelas escolhas feitas. 


- Backend: Python com Flask/FastAPI.

  - Justificativa: Python é o padrão da indústria para Machine Learning (Scikit-learn, Pandas), permitindo a integração nativa do nosso motor de score. FastAPI oferece performance excepcional e documentação automática de APIs, ideal para um MVP robusto.

- Frontend: React.js com TypeScript.

  - Justificativa: React permite a criação de interfaces de usuário dinâmicas e reativas, perfeitas para um dashboard de simulação. TypeScript adiciona segurança e escalabilidade ao código, refletindo uma preocupação com qualidade técnica.

- Banco de Dados: PostgreSQL.

  - Justificativa: Um banco de dados relacional robusto e confiável, com suporte nativo a tipos de dados complexos como JSONB, ideal para armazenar os resultados da nossa API de score de forma estruturada.

## 4. Inovação, Aplicabilidade e Visão de Futuro

**Nosso Diferencial Inovador**

A inovação não está apenas na tokenização, mas na **criação de um modelo de risco proprietário** focado no universo das PMEs, utilizando dados alternativos e Machine Learning para gerar uma análise mais justa e precisa do que os modelos tradicionais. 

Roadmap Estratégico de Go-to-Market
Apresentamos um plano faseado que é ambicioso na visão e pragmático na execução.

- **Fase 1 - Validação (O Hackathon):** Construir e apresentar o MVP da plataforma de simulação para validar a qualidade técnica e a didática da ideia.

- **Fase 2 - Tração (Modelo B2B SaaS):** Licenciar nossa API de score de crédito para instituições financeiras. Isso nos permite gerar receita, refinar nosso algoritmo com dados do mundo real e construir uma reputação de mercado antes de entrar em um ambiente regulado.

- **Fase 3 - Expansão (Marketplace P2P):** Com a tecnologia validada e tração comercial, aplicaremos para o Sandbox Regulatório da CVM para lançar a plataforma completa de negociação de debêntures tokenizadas.

## 5. Alinhamento com a Cultura QI Tech
Acreditamos que nossa abordagem demonstra um profundo entendimento do desafio proposto:

- **Solução Criativa e Viável:** Unimos uma visão de futuro (tokenização) com um plano de execução pragmático que navega as complexidades do mercado financeiro.

- **Foco em Infraestrutura:** Nossa Fase 2 espelha o modelo de "fintech as a service", propondo a criação de uma peça de infraestrutura (o motor de score) que habilita o ecossistema. É "próximo, mas não exatamente o que [a QI Tech] fazemos".

- **Pensamento Estratégico:** Mais do que uma funcionalidade, entregamos uma estratégia. A decisão de apresentar um MVP simulado e um roadmap faseado demonstra como nossa equipe pensa: com ambição de longo prazo e pragmatismo de curto prazo, garantindo uma solução escalável e sustentável.

# Especificação de Requisitos de Software (SRS)

## Projeto: Portal Web de Gestão 5S e Cultura da Qualidade

**Versão do Documento:** 1.0
**Status:** Definição Técnica para TCC
**Stack Tecnológica:** Next.js (React), PostgreSQL, Node.js.

---

## 1. Visão Geral e Escopo

O projeto consiste em uma Aplicação Web Responsiva (PWA) para gerenciamento da metodologia 5S. O sistema visa substituir formulários em papel, centralizar dados em um banco relacional (PostgreSQL), gerar indicadores de desempenho em tempo real e engajar colaboradores através de gamificação.

### 1.1 Tecnologias Definidas

* **Front-end / Back-end (Fullstack):** Next.js (v13+ com App Router).
* **Banco de Dados:** PostgreSQL.
* **ORM (Sugestão):** Prisma (facilita a comunicação Next.js <-> Postgres).
* **Autenticação:** NextAuth.js.
* **Estilização:** Tailwind CSS (para agilidade e responsividade).

---

## 2. Atores do Sistema (Personas)

1. **Administrador (Gestor):** Tem acesso total. Cria usuários, define setores, visualiza todos os dashboards e exporta relatórios.
2. **Auditor:** Perfil operacional. Realiza as auditorias (checklists), tira fotos e envia os dados.
3. **Colaborador:** Visualiza seus próprios pontos, ranking, trilha de aprendizado e envia sugestões.

---

## 3. Requisitos Funcionais (RF)

### Módulo 1: Autenticação e Perfil

* **RF 01 - Login:** O sistema deve permitir login via e-mail e senha (criptografada).
* **RF 02 - Gestão de Perfil:** O usuário pode visualizar seus dados e seu saldo de pontos (XP).

### Módulo 2: Central de Atividades (Auditoria)

* **RF 03 - Realizar Auditoria:** O sistema deve apresentar um formulário dinâmico baseado nos 5 sensos (Seiri, Seiton, Seiso, Seiketsu, Shitsuke).
* **RF 04 - Evidência Fotográfica:** O sistema deve permitir o upload de imagens (armazenadas em Base64 no banco ou via Bucket S3/Supabase) para justificar notas baixas ou altas.
* **RF 05 - Geolocalização/Timestamp:** O sistema deve registrar automaticamente a data e hora do envio da auditoria para evitar fraudes.

### Módulo 3: Indicadores e Exportação (Dashboard)

* **RF 06 - Dashboard Geral:** Exibir gráficos de:
* Evolução temporal (Linha) das notas nos últimos 6 meses.
* Radar Chart (Teia) comparando os 5 Sensos.


* **RF 07 - Filtragem:** Permitir filtrar os gráficos por Setor e Período.
* **RF 08 - Exportação de Dados (Crítico):** O sistema deve possuir uma funcionalidade que consulta o PostgreSQL e gera um arquivo `.xlsx` (Excel) ou `.csv` para download, contendo os dados brutos das auditorias filtradas.

### Módulo 4: Trilha de Conhecimento

* **RF 09 - Conteúdo Educativo:** Listagem de cards com títulos e links para PDFs ou vídeos sobre o 5S.
* **RF 10 - Quiz:** Questionário rápido de 3 a 5 perguntas. Ao acertar, o sistema dispara a regra de pontuação.

### Módulo 5: Sugestões (Kaizen)

* **RF 11 - Envio de Ideias:** Formulário para texto descritivo e foto do "Antes".
* **RF 12 - Moderação:** O Administrador deve poder alterar o status da sugestão para "Aprovada" ou "Rejeitada".

### Módulo 6: Gamificação

* **RF 13 - Ranking:** Tela exibindo tabela ordenada decrescente pelos pontos dos usuários.
* **RF 14 - Vitrine de Prêmios:** Exibição de itens cadastrados e seus valores em pontos.

---

## 4. Regras de Negócio (RN) - A Lógica do Sistema

Estas regras devem ser implementadas no Back-end (API Routes do Next.js).

* **RN 01 - Cálculo da Nota 5S:** A nota final é a média aritmética das respostas.
* *Fórmula:* `(Soma das Notas dos Itens / Quantidade de Itens) * 10` para normalizar em escala 0-100.


* **RN 02 - Pontuação (Gamificação):**
* Auditoria realizada: +50 pontos.
* Nota da auditoria > 90%: +20 pontos bônus para o setor.
* Sugestão enviada: +10 pontos.
* Sugestão aprovada: +100 pontos.


* **RN 03 - Restrição de Auditoria:** Um mesmo setor não pode ser auditado duas vezes no mesmo dia pelo mesmo auditor (prevenção de duplicidade).
* **RN 04 - Alerta de Nível Crítico:** Se a Nota Final for inferior a 60%, o sistema deve marcar a auditoria visualmente como "CRÍTICA" no Dashboard.

---

## 5. Requisitos Não-Funcionais (RNF)

* **RNF 01 - Responsividade:** O layout deve se adaptar a telas de desktop (para o Gestor ver gráficos) e telas de celular (para o Auditor tirar fotos). O uso do **Tailwind CSS** é obrigatório para garantir isso.
* **RNF 02 - Performance de Banco:** As consultas SQL para o Dashboard devem ser otimizadas (usar índices no PostgreSQL nas colunas de `data` e `setor`).
* **RNF 03 - Tempo de Resposta:** A geração do arquivo Excel para exportação não deve travar a interface (processamento assíncrono).

---

## 6. Modelo de Dados (Sugestão de Schema Prisma/SQL)

Para o seu TCC, apresentar o diagrama do banco é fundamental. Como você vai usar Next.js + Postgres, aqui está a estrutura sugerida para o arquivo `schema.prisma`:

```prisma
// Tabela de Usuários
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  password  String
  role      String   @default("COLLABORATOR") // ADMIN, AUDITOR, COLLABORATOR
  points    Int      @default(0)
  sectorId  Int?
  sector    Sector?  @relation(fields: [sectorId], references: [id])
  audits    Audit[]
  ideas     Idea[]
}

// Tabela de Setores da Empresa
model Sector {
  id    Int    @id @default(autoincrement())
  name  String
  users User[]
  audits Audit[]
}

// Tabela Principal de Auditorias
model Audit {
  id          Int      @id @default(autoincrement())
  createdAt   DateTime @default(now())
  finalScore  Float    // Nota calculada 0 a 100
  auditorId   Int
  auditor     User     @relation(fields: [auditorId], references: [id])
  sectorId    Int
  sector      Sector   @relation(fields: [sectorId], references: [id])
  items       AuditItem[]
}

// Itens individuais (Respostas do Checklist)
model AuditItem {
  id          Int     @id @default(autoincrement())
  auditId     Int
  audit       Audit   @relation(fields: [auditId], references: [id])
  question    String  // Ex: "O chão está limpo?"
  sense       String  // Ex: "Seiso"
  status      String  // "Conforme", "Não Conforme"
  photoUrl    String? // Link da foto ou Base64
}

// Tabela de Sugestões (Kaizen)
model Idea {
  id          Int      @id @default(autoincrement())
  content     String
  status      String   @default("PENDING") // PENDING, APPROVED, REJECTED
  authorId    Int
  author      User     @relation(fields: [authorId], references: [id])
}

```

---

## 7. Roteiro de Implementação (Next.js)

Se for desenvolver, siga esta ordem para facilitar:

1. **Setup:** Instalar Next.js (`npx create-next-app`) e configurar conexão com PostgreSQL.
2. **Database:** Rodar as migrations do banco baseadas no modelo acima.
3. **API:** Criar as rotas de API (`/api/audits`, `/api/export`, etc.).
* *Dica:* Para exportação, use a biblioteca `xlsx` (`npm install xlsx`) no backend.


4. **Front-end (Formulários):** Criar a tela de auditoria.
5. **Front-end (Dashboard):** Criar a tela de gráficos usando `Chart.js` ou `Recharts`.
6. **Integração:** Conectar os gráficos com a API do banco.


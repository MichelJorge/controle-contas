# Controle de Contas Mensais

Aplicação web simples e direta para controle financeiro mensal, com persistência de dados no **Supabase**, interface responsiva em **Tailwind CSS** e identidade visual baseada na regra **60-30-10** (azul marinho noturno, marfim pérola e ouro envelhecido).

## Funcionalidades

* **Filtro por competência (`YYYY-MM`):** Visualize e gerencie contas mês a mês, iniciando automaticamente no mês atual.
* **Resumo financeiro em tempo real:**
  * Totais separados por **Bloco Principal**, **Recorrentes / Secundário** e **Total Geral do Mês**.
  * Cards de **Já Pago** e **Falta Pagar (Pendente)** com contagem de contas.
  * **Barra de progresso** indicando o percentual de quitação do mês.
* **CRUD completo de contas:**
  * **Criar:** Adicione novas contas com descrição, valor, grupo, status e observação/lembrete.
  * **Ler:** Liste os lançamentos filtrados pelo mês selecionado.
  * **Atualizar:** Edite dados de uma conta existente ou altere o status rapidamente entre **Pendente** e **Pago** direto na tabela.
  * **Excluir:** Remova contas com confirmação.

## Paleta de Cores (60-30-10)

* **60% — Azul Marinho Noturno (`#0A1628` / `#11223D`):** Fundo geral, cards, inputs e estrutura da tabela.
* **30% — Marfim Pérola (`#F5F1E8` / `#D6CFC2`):** Tipografia principal, superfícies de contraste e indicadores de contas pagas.
* **10% — Ouro Envelhecido (`#C5A059`):** Botões principais, barra de progresso, destaques de pendência e bordas de foco.

## Tecnologias Utilizadas

* **HTML5**
* **Tailwind CSS** (via CDN)
* **JavaScript (Vanilla)**
* **Supabase JS SDK v2** (via CDN)

## Estrutura Esperada no Supabase

O código espera uma tabela chamada `contas` no banco de dados do Supabase com os seguintes campos:

| Coluna | Tipo sugerido | Descrição |
| :--- | :--- | :--- |
| `id` | `uuid` ou `bigint` (PK) | Identificador único do registro |
| `created_at` | `timestamptz` | Data/hora de criação (usado para ordenação) |
| `competencia` | `text` | Mês de referência no formato `YYYY-MM` (ex: `2026-12`) |
| `descricao` | `text` | Nome ou descrição da conta |
| `valor` | `numeric(10,2)` | Valor monetário da conta |
| `grupo` | `text` | `principal` ou `secundario` |
| `status` | `text` | `pendente`, `pago` ou `cancelar` |
| `observacao` | `text` (opcional) | Lembretes, vencimentos ou anotações |

### Exemplo de SQL para criar a tabela

```sql
create table public.contas (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  competencia text not null,
  descricao text not null,
  valor numeric(10,2) not null default 0,
  grupo text not null default 'principal',
  status text not null default 'pendente',
  observacao text
);

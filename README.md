<div align="center">

# 💅 Esmaltes — Coleção por Validade

Aplicação web mobile-first para catalogar esmaltes e acompanhar suas datas de validade.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)

</div>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias utilizadas](#-tecnologias-utilizadas)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Como executar](#-como-executar)
- [Estrutura do projeto](#-estrutura-do-projeto)

---

## 📖 Sobre o projeto

**Esmaltes** é uma aplicação web, otimizada para uso em celulares, que funciona como um catálogo pessoal de esmaltes com controle de validade.

Esmaltes têm prazo de validade e, em coleções grandes, é fácil perder o controle de quais já venceram, quais estão perto de vencer e quais nunca foram usados. O projeto resolve isso ao reunir cada esmalte (foto, nome, marca e validade) em um só lugar e destacar automaticamente os itens vencidos e os que vencem em breve, além de sugerir um esmalte aleatório para usar.

Os dados são armazenados no **Supabase** e sincronizados em tempo real.

---

## ✨ Funcionalidades

### Gestão da coleção
- Cadastro de esmaltes com **nome**, **marca**, **data de validade** e **foto**.
- Foto enviada pela galeria do dispositivo (compactada no navegador antes do envio) ou informada por **URL**.
- Edição e remoção de esmaltes (a remoção pede confirmação).
- Marcação de esmaltes como **"já usei"**.

### Controle de validade
- Classificação automática em **vencidos**, **a vencer** (até 30 dias) e **válidos**, em seções separadas.
- Banners de alerta para esmaltes vencidos e para os que vencem em até 7 dias.
- Painel de estatísticas com total, a vencer e vencidos.
- Contador de itens vencidos no título da aba do navegador.

### Busca e filtros
- Pesquisa pelo nome.
- Filtro por marca: Risqué, Impala, Colorama e Outras.
- Filtro por status: A vencer, Vencidos, Já usei e Não usei.

### Experiência de uso
- 🎲 **Surpreenda-me**: sorteia um esmalte válido para usar.
- Sincronização em tempo real com o banco de dados (indicador "ao vivo").
- Tema claro/escuro, com preferência salva no navegador.
- Paginação de 20 itens por vez na coleção ("Ver mais").
- Animação de confete ao adicionar um esmalte.

---

## 🛠️ Tecnologias utilizadas

| Categoria | Tecnologia |
|---|---|
| Marcação e estilo | HTML5, CSS3 |
| Lógica | JavaScript (vanilla, sem framework) |
| Backend / Banco de dados | [Supabase](https://supabase.com/) (Database, Realtime e Storage) |
| Cliente Supabase | [`@supabase/supabase-js@2`](https://www.npmjs.com/package/@supabase/supabase-js), carregado via CDN (jsDelivr) |
| Fontes | Google Fonts: Playfair Display, DM Sans e Cinzel |

> O projeto não utiliza gerenciador de pacotes nem etapa de build.

---

## ✅ Pré-requisitos

- Navegador moderno com suporte a ES Modules.
- Conexão com a internet (necessária para o Supabase, o CDN do `supabase-js` e as fontes do Google).
- Um servidor HTTP local para desenvolvimento (veja [Como executar](#-como-executar)).
- Um projeto Supabase próprio, caso você queira usar seu próprio banco de dados (veja [Configuração do Supabase](#configuração-do-supabase)).

---

## 📦 Instalação

1. Clone o repositório:

```bash
git clone https://github.com/EduardoPCarvalho/esmaltes_data_validade_mobile.git
cd esmaltes_data_validade_mobile
```

2. Não há dependências para instalar.

### Configuração do Supabase

O arquivo `app.js` define as constantes `SUPABASE_URL` e `SUPABASE_ANON_KEY`. Para usar o seu próprio projeto Supabase, substitua esses valores.

Com base no código, o projeto espera:

| Recurso | Nome | Detalhes |
|---|---|---|
| Tabela | `esmaltes` | Colunas: `id`, `name`, `brand`, `date`, `img`, `used` e `created_at` (esta última não é usada pelo código) |
| Bucket de Storage | `fotos` | Armazena as imagens em `esmaltes/<timestamp>.<extensão>`; o bucket precisa permitir URLs públicas |
| Realtime | tabela `esmaltes` | Eventos `INSERT`, `UPDATE` e `DELETE` |

Execute o script abaixo no **SQL Editor** do Supabase:

```sql
-- Tabela (tipos conforme o Table Editor; valores padrão e "not null" são estimados)
create table if not exists esmaltes (
  id         uuid primary key default gen_random_uuid(),
  name       text not null,
  date       date not null,
  img        text,
  created_at timestamptz default now(),
  brand      text,
  used       boolean default false
);

-- Habilitar RLS (caso não esteja)
alter table esmaltes enable row level security;

-- Criar policy (se ainda não existir)
do $$
begin
  if not exists (
    select 1 from pg_policies where tablename = 'esmaltes' and policyname = 'acesso publico'
  ) then
    execute 'create policy "acesso publico" on esmaltes for all using (true) with check (true)';
  end if;
end$$;

-- Bucket de fotos (ignorar se já existir)
insert into storage.buckets (id, name, public)
values ('fotos', 'fotos', true)
on conflict (id) do nothing;

-- Policy de storage
do $$
begin
  if not exists (
    select 1 from pg_policies where tablename = 'objects' and policyname = 'fotos publicas'
  ) then
    execute 'create policy "fotos publicas" on storage.objects for all using (bucket_id = ''fotos'') with check (bucket_id = ''fotos'')';
  end if;
end$$;
```

Se a tabela `esmaltes` já existir sem a coluna `used`, adicione-a com:

```sql
alter table esmaltes add column if not exists used boolean default false;
```

> ⚠️ As policies acima liberam **leitura e escrita públicas** na tabela `esmaltes` e no bucket `fotos` para qualquer pessoa com a chave `anon`, que fica exposta no front-end. Isso atende a um app pessoal sem login; para restringir o acesso, ajuste as policies.

---

## ▶️ Como executar

Como o `app.js` é carregado como módulo ES (`type="module"`), abrir o `index.html` diretamente pelo sistema de arquivos (`file://`) pode ser bloqueado pelo navegador. Sirva a pasta por HTTP, por exemplo:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000` no navegador. Qualquer outro servidor estático também serve.

### Uso básico

1. Toque no botão **＋** para cadastrar um esmalte (nome, marca, validade e foto).
2. Use a busca e os filtros no topo para localizar itens.
3. Em cada card, use **✓** (já usei), **✎** (editar) e **✕** (remover).
4. Toque em **🎲** para receber uma sugestão de esmalte para usar hoje.

**Demo:** [eduardopcarvalho.github.io/esmaltes_data_validade_mobile](https://eduardopcarvalho.github.io/esmaltes_data_validade_mobile/)

---

## 🗂️ Estrutura do projeto

```text
esmaltes_data_validade_mobile/
├── index.html     # Estrutura da página, modais e formulários
├── style.css      # Estilos, temas claro/escuro e layout responsivo
├── script.js      # Interface: filtros, alertas, tema, "Surpreenda-me", upload e compressão de imagens
├── app.js         # Integração com o Supabase (CRUD, Storage, Realtime) e renderização da coleção
├── B.ico          # Favicon
└── .gitattributes # Normalização de fins de linha
```

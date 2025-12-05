# 📚 FMDS – Avaliação 2

Repositório destinado à **Avaliação 2** da disciplina **Frameworks Modernos para Desenvolvimento de Sistemas**.

## 👥 Alunos

- **Ryller Brito Pereira**
- **Kaila Giovanna A. M. da Silva**
- **CARLA EDUARDA A. IZIDORIO**

---

# 📝 Tema: Empréstimos para Amigos

Gerencie tudo aquilo que você emprestou e **nunca mais esqueça quem está te devendo!**  
O sistema facilita o controle de objetos, dinheiro e outros itens emprestados.

---

# 🧩 Principais Funcionalidades

- Cadastro do nome do amigo que pegou o item  
- Descrição breve do empréstimo  
- Valor opcional (para casos com dinheiro)  
- Definição da categoria do empréstimo  
- Status atualizado da pendência  
- Data combinada de devolução  

---

# 📂 Categorias de Empréstimo

- 🍔 **Comida**
- 💵 **Dinheiro**
- 🤝 **Favor**
- 📦 **Objeto**
- ❓ **Outros**

---

# 🔖 Status dos Empréstimos

- ⏰ **Atrasado**
- 📬 **Pendente**
- 🔄 **Devolvido**
- ❌ **Perdido**

---
# 🗄️ Banco de Dados – Supabase

Abaixo estão as tabelas utilizadas no projeto:

### 🔸 Tabela: `categories`
```sql
CREATE TABLE public.categories (
  id uuid NOT NULL DEFAULT uuid_generate_v4(),
  name text NOT NULL UNIQUE,
  description text,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT categories_pkey PRIMARY KEY (id)
);

CREATE TABLE public.statuses (
  id uuid NOT NULL DEFAULT uuid_generate_v4(),
  name text NOT NULL UNIQUE,
  description text,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT statuses_pkey PRIMARY KEY (id)
);

CREATE TABLE public.loans (
  id uuid NOT NULL DEFAULT uuid_generate_v4(),
  friend_name text NOT NULL,
  description text NOT NULL,
  amount numeric,
  due_date date,
  category_id uuid NOT NULL,
  status_id uuid NOT NULL,
  created_at timestamp with time zone DEFAULT now(),
  CONSTRAINT loans_pkey PRIMARY KEY (id),
  CONSTRAINT loans_category_id_fkey FOREIGN KEY (category_id) REFERENCES public.categories(id),
  CONSTRAINT loans_status_id_fkey FOREIGN KEY (status_id) REFERENCES public.statuses(id)
);


🔐 Configuração (.env)

As chaves de conexão foram adicionadas no arquivo .env, utilizando as API Keys do Supabase.
A autenticação foi configurada via Google Cloud, integrando com o Supabase para login.


# 🗄️ Comandos para rodar o backend e fronted

Instalar dependências
npm install

Rodar em modo desenvolvimento 
npm run dev


```





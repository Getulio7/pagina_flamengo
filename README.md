# 🔴⚫ Flamengo - Nação Rubro-Negra

Página web estática desenvolvida como projeto de aprendizado em HTML e CSS, dedicada ao **Clube de Regatas do Flamengo**.

---

## 📋 Sobre o Projeto

Este projeto é uma página informativa sobre o Flamengo, apresentando a história do clube, títulos, ídolos e um formulário de contato. Foi desenvolvido com HTML e CSS puros, sem o uso de frameworks ou bibliotecas externas.

---

## 🗂️ Estrutura da Página

A página é dividida nas seguintes seções:

- **História** — Fundação do clube (1895) e informações sobre a torcida
- **Títulos** — Lista dos principais títulos conquistados
- **Ídolos** — Destaque para Zico, maior ídolo do clube
- **Estádio** — Informações sobre o Maracanã
- **Contato** — Formulário para envio de mensagens

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — Estrutura e semântica da página
- **CSS3** — Estilização inline (via tag `<style>` no `<head>`)

---

## 📁 Estrutura de Arquivos

```
projeto-flamengo/
│
└── index.html       # Arquivo principal da página
```

---

## ▶️ Como Executar

1. Faça o download ou clone este repositório
2. Abra o arquivo `index.html` em qualquer navegador moderno

Não é necessário instalar nenhuma dependência ou servidor.

---

## ⚠️ Observações

- Uma das imagens (`img src`) utiliza um **caminho local absoluto** (`C:\Users\...`), o que significa que ela só será exibida na máquina original do desenvolvedor. Para deploy ou compartilhamento, substitua por um caminho relativo ou URL externa.
- O formulário de contato ainda **não possui backend** configurado (`action=""`), ou seja, não envia dados para nenhum servidor.

---

## 🎨 Layout

| Elemento  | Cor              |
|-----------|------------------|
| Header    | Vermelho `#b30000` |
| Background | Cinza claro `#f4f4f4` |
| Seções    | Branco `#ffffff`  |
| Footer    | Preto `#000000`   |

---

## ✅ Funcionalidades

- [x] Navegação por âncoras (`#historia`, `#titulos`, `#idolos`, `#contato`)
- [x] Layout responsivo básico com `max-width`
- [x] Imagens com texto alternativo (`alt`)
- [x] Semântica HTML com `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`
- [x] Formulário com campos de nome, e-mail e mensagem
- [ ] Backend para envio do formulário
- [ ] Responsividade avançada (media queries)

---

## 👤 Autor

Desenvolvido por **Young Getulio**  
📍 Rio de Janeiro - Brasil  
📸 [@flamengo](https://www.instagram.com/flamengo/)

---

## 📄 Licença

Este projeto é de uso pessoal/educacional. Todos os direitos sobre as imagens e marca do Flamengo pertencem ao **Clube de Regatas do Flamengo**.

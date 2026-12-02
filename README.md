# Portfólio — Isabelle Guilherme

Site estático em HTML, CSS e JavaScript puro. Não precisa instalar dependências nem usar um framework.

## Rodar localmente
1. Extraia o ZIP.
2. Abra `index.html` no navegador.

Opcional: no VS Code, instale a extensão Live Server e escolha **Open with Live Server**.

## Personalizar antes de publicar
Abra `index.html` e procure por:
- `Isabelle Guilherme`: nome e textos.
- `linkedin.com`: substitua pelo seu perfil real.
- `seuemail@exemplo.com`: substitua pelo seu e-mail.
- `github.com`: substitua pelo seu perfil GitHub.
- Os quatro cards em `id="projetos"`: inclua imagens, links, contexto e resultados reais.
- A seção Formação: confira os nomes exatos dos cursos e certificados.

Dica: não publique telefone, endereço residencial, CPF ou outros dados pessoais.

## Publicar gratuitamente na Vercel usando GitHub
1. Crie uma conta em https://github.com/ e entre.
2. Clique em **New repository**.
3. Dê um nome, por exemplo `isabelle-portfolio`. Marque **Public** (ou Private, se preferir) e crie.
4. No repositório, clique em **Add file → Upload files**.
5. Envie o `index.html` (e este README, se quiser) e clique em **Commit changes**.
6. Crie uma conta em https://vercel.com/ usando **Continue with GitHub**.
7. No painel da Vercel, clique em **Add New → Project**.
8. Importe `isabelle-portfolio`.
9. Como é um site estático simples, deixe o framework como **Other** e não precisa preencher Build Command nem Output Directory.
10. Clique em **Deploy**. Ao terminar, a Vercel mostrará o endereço público do site.

## Atualizar depois
Edite o `index.html`, envie a versão atualizada ao mesmo repositório no GitHub e faça **Commit changes**. A Vercel publica a atualização automaticamente.

## Domínio
A Vercel fornece um subdomínio `*.vercel.app`. Um domínio próprio (ex.: `isabelleguilherme.com.br`) é opcional e normalmente é comprado separadamente.

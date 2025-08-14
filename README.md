# Meu Blog (Netlify + Decap CMS)

Site estático em **HTML** onde **apenas o dono** posta. Os posts vivem em um único arquivo versionado: `data/posts.json`, atualizado automaticamente pelo painel `/admin` (Decap/Netlify CMS) usando **Netlify Identity + Git Gateway**.

## Como publicar
1. **Fork/importe** este projeto para GitHub/GitLab/Bitbucket.
2. No **Netlify**, crie um novo site a partir do repositório.
3. Em *Site settings → Identity*, clique **Enable Identity**.
4. Em *Identity → Registration*, selecione **Invite only**. Em seguida, clique **Invite users** e convide **apenas o seu e‑mail** (o dono).
5. Em *Identity → Services*, ative **Git Gateway**.
6. Acesse `/admin/`, faça login com o e‑mail convidado e publique posts. O CMS editará `data/posts.json` e fará commit no repositório automaticamente.

## Estrutura
```
/
├─ index.html           # Lista e renderiza posts do JSON (Markdown → HTML)
├─ data/posts.json      # ÚNICO arquivo com todos os posts (editado pelo CMS)
├─ admin/index.html     # Painel Decap/Netlify CMS (login com Netlify Identity)
├─ admin/config.yml     # Configura coleção para editar posts.json
├─ netlify.toml         # Configurações do site/redirect
└─ assets/uploads/      # (criado automaticamente para mídias)
```

## Observações
- Cada post tem `{ title, date, tags[], body }`. O `body` aceita **Markdown**.
- A página inicial carrega `data/posts.json` sem cache e ordena por data.
- Se preferir workflow com vários arquivos Markdown, troque a coleção para `folder` e gerador estático — este projeto foca em **um arquivo JSON** simples.

Boa publicação! 🚀

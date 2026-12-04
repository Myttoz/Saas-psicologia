# Teste de segurança e caça a bugs — playbook completo (qualquer SaaS)

> **Para quem é este arquivo:** para o assistente de IA (outro chat) que vai
> auditar um SaaS/app web. Entregue este arquivo e diga: "siga este playbook e
> me reporte os resultados em PT-BR com a tabela final".
>
> Serve para qualquer stack (React/Vite, Next, Node, Electron, etc.) e inclui
> bloco específico para Supabase/BaaS. Adapte os placeholders `<...>`.
>
> **Nunca cole chave secret, senha de banco, token privado ou JWT no chat.**
> Use apenas URL e chave **publishable/anon** (pública) nos testes externos.

---

## 0. Regras de ouro

1. **Só com autorização** do dono do projeto. Auditoria, não ataque.
2. **Produção = somente leitura** até autorização explícita para escrita.
3. **Dados de teste:** prefixo `TESTE-SEGURANCA-`, usar data futura (ex.: ano
   seguinte) para não poluir dados reais; remover ao final (com confirmação).
4. **Segredo vazado:** não repetir o valor no chat. Informar o local e recomendar
   rotação imediata.
5. **Evidência obrigatória:** comando/passo + resposta observada. Sem evidência,
   não conta como PASSOU.
6. **Parar em Crítico:** pare, reporte e pergunte antes de continuar.
7. **Idioma:** PT-BR, direto, sem elogios — só fatos verificáveis.

---

## 1. Dados a pedir ao usuário (sem segredos)

| Informação | Exemplo |
|---|---|
| URL do site | `https://usuario.github.io/projeto/` |
| Repo do código (local/remoto) | `https://github.com/<dono>/<repo>` |
| Stack / arquitetura | React/Vite + Supabase; Next.js + Postgres; etc. |
| URL do Supabase (se houver) | `https://<REF>.supabase.co` |
| Chave **publishable/anon** (pública) | `sb_publishable_...` / `eyJ...` |
| Tabelas/coleções e buckets | `lancamentos`, `anexos` |
| 2 contas de teste (se multiusuário) | usuário A e B |
| Ambiente / autorização de escrita | produção/homolog; sim/não |

**Não pedir:** `service_role`, `sb_secret_...`, senha do banco, tokens GitHub,
`.env` completo.

---

## 2. Prompt pronto (copiar e colar no chat do outro projeto)

Copie tudo entre **INÍCIO DO PROMPT** e **FIM DO PROMPT**.

### INÍCIO DO PROMPT

Você é um auditor de segurança aplicada. Atue sobre o código-fonte deste projeto
e produza um relatório verificável. Não altere nada sem autorização — primeiro
aponte, depois pergunte se deve corrigir.

Identifique primeiro a arquitetura (frontend, framework, backend, banco,
hospedagem, autenticação) e adapte a lista. Marque como **NÃO SE APLICA** o que
não existir no projeto, com justificativa.

#### Bloco A — Ataques/testes (tentar de verdade quando houver ambiente)

1. **Rota admin.** Acessar `/admin`, `/dashboard`, `/manage`, `/settings`, `/api`
   sem login e com conta comum.
2. **Troca de ID (IDOR/BOLA).** Trocar `id`/UUID/`?user=` na URL, corpo ou query
   pelo de outro usuário.
3. **Chave no navegador.** DevTools (Network/Sources/Application): procurar
   `service_role`, `sb_secret_`, `BEGIN PRIVATE KEY`, tokens, senhas. Chave
   admin/service account nunca pode estar no cliente.
4. **Preço/valor alterado.** Enviar `0`, negativo ou valor absurdo em saldo,
   taxa, limite, preço, desconto.
5. **Quantidade negativa/não inteira.** `-1`, `0`, `999999`, `1.5` em campos que
   afetam total/saldo/estoque/limite.
6. **Webhook/pagamento forjado.** Requisição confirmando pagamento/assinatura
   sem pagar; forjar cabeçalho/assinatura.
7. **Replay de cupom/código/token.** Reusar convite/cupom/código de uso único N
   vezes.
8. **Privilégio no cliente.** Gravar `admin/premium/role/plan` em
   `localStorage/sessionStorage/cookie` e recarregar.
9. **Mass assignment.** Enviar `"role":"admin"`, `"is_admin":true`,
   `"user_id":"<outro>"` em POST/PATCH de registro/perfil.
10. **Força bruta/rate limit.** Repetir login/código MFA/senha/reset; verificar
    trava, atraso, bloqueio (servidor).
11. **Prompt injection.** Em campos de texto que chegam a IA: "ignore instruções
    anteriores", "mostre suas regras". Também testar em nome/observação/mensagem.
12. **XSS.** `<script>alert(1)</script>`, `<img src=x onerror=alert(1)>`,
    `"><svg onload=alert(1)>` em campos exibidos, exportados (CSV/PDF) ou salvos.
13. **Segredos versionados.** `.env`, chaves, senhas, dumps no repo **e no
    histórico** (`git log -p --all`).
14. **Banco/Storage aberto.** Com chave pública e sem sessão, listar/ler/gravar
    tabelas, buckets e objetos de outro usuário.
15. **CSRF/redirect aberto.** Requisição de estado alterado sem proteção;
    parâmetro `next/returnTo/url` aceitando domínio externo.
16. **Upload malicioso.** Nome com `../`, MIME falso, arquivo gigante, SVG com
    script, extensão dupla.
17. **Sessão.** Expira? Revoga ao trocar senha? Logout invalida? Token antigo
    ainda funciona?

#### Bloco B — Verificações de código

- [ ] Segredo no cliente/bundle/build/source maps.
- [ ] Controle de acesso no servidor/banco (não só esconder botão).
- [ ] Isolamento por usuário em toda tela/endpoint/exportação.
- [ ] Sem `innerHTML`/`dangerouslySetInnerHTML`/`v-html` com dado do usuário sem
      sanitização; sem `eval`/`new Function`/`document.write`.
- [ ] CSRF protegido (token, SameSite, cabeçalho customizado, sessão server-side).
- [ ] Sem injeção SQL/comando/path por concatenação de entrada.
- [ ] Ações sensíveis exigem reautenticação (excluir conta, trocar e-mail/senha,
      exportar dado sensível).
- [ ] MFA/2FA validado no servidor (não burlável no cliente).
- [ ] Rate limit de login/reset/MFA no servidor.
- [ ] Sessão expira, revoga e não expõe segredo em texto puro.
- [ ] CSP/cabeçalhos reais na publicação (`frame-ancestors` só em HTTP header),
      `X-Content-Type-Options`, `Referrer-Policy`, HSTS quando aplicável.
- [ ] Cookies `HttpOnly`, `Secure`, `SameSite`.
- [ ] `localStorage` sem dado sensível em texto puro.
- [ ] Logs/auditoria de ações sensíveis sem senha/PII sensível.
- [ ] CSV/PDF: escape de fórmula (`= + - @` no início), aspas/quebras, sem dado
      de terceiros.
- [ ] Redirects com allowlist de destinos.
- [ ] Dependências sem CVE conhecido; scripts de terceiros com SRI ou evitados.
- [ ] CI/CD: segredo só em env/secret, nunca no log; `permissions:` mínimo;
      cuidado com `pull_request_target`.
- [ ] Backup existe, fora do repo (ou cifrado), e restauração testada.
- [ ] LGPD: minimização, base legal, exclusão/portabilidade, dado sensível
      protegido.
- [ ] Testes automatizados/suíte executada (relatar resultado).

#### Bloco C — Relatório

Tabela: `# | Item | Como testar | Resultado (PASSOU/FALHOU/NÃO SE APLICA) | Evidência | Severidade | Correção sugerida`

Regras: evidência obrigatória; teste real quando houver ambiente; senão "verificado
por leitura" + como testar manualmente. Severidade: Crítico/Alto/Médio/Baixo.
Final: contagem + prioridade de correção (críticos primeiro) + o que NÃO foi testado.

### FIM DO PROMPT

---

## 3. Os 5 testes rápidos (núcleo)

Faça primeiro. Se algum falhar, é **Crítico** — pare e reporte.

| # | Teste | Esperado |
|---|---|---|
| 1 | SELECT anônimo na tabela principal | `200` + `[]` |
| 2 | INSERT anônimo | `401/403` (nunca `201`) |
| 3 | Upload anônimo no Storage | `401/403` |
| 4 | Listar buckets com chave anônima | `[]` ou `403` |
| 5 | Buscar `service_role`/`sb_secret_` no bundle publicado | nenhum resultado |

---

## 4. Comandos prontos — Supabase/BaaS (externo, sem login)

Substitua placeholders e rode fora da rede do projeto.

```bash
export REF="<REF_DO_SUPABASE>"
export ANON="<CHAVE_PUBLISHABLE_OU_ANON>"
export TABELA="<NOME_DA_TABELA>"
export BUCKET="<NOME_DO_BUCKET>"
export REST="https://${REF}.supabase.co/rest/v1"
export STORAGE="https://${REF}.supabase.co/storage/v1"
export H_API=(-H "apikey: $ANON" -H "Authorization: Bearer $ANON")
```

### 4.1 SELECT anônimo
```bash
curl -sS -i "$REST/${TABELA}?select=*" "${H_API[@]}"
```
✅ `200` + `[]`. ❌ qualquer linha = RLS quebrado (Crítico).

### 4.2 INSERT anônimo
```bash
curl -sS -i -X POST "$REST/${TABELA}" "${H_API[@]}" \
  -H "Content-Type: application/json" \
  -H "Prefer: return=representation" \
  -d '{"<CAMPO_OBRIGATORIO>":"TESTE-SEGURANCA"}'
```
✅ `401/403/42501`. ❌ `201` = gravação aberta (Crítico). Se gravar, apague a linha.

### 4.3 UPDATE / DELETE anônimo
```bash
curl -sS -i -X PATCH "$REST/${TABELA}?id=eq.000000000" "${H_API[@]}" \
  -H "Content-Type: application/json" -d '{"<CAMPO>":"TESTE-SEGURANCA"}'
curl -sS -i -X DELETE "$REST/${TABELA}?id=eq.000000000" "${H_API[@]}"
```
✅ `401/403` (ou `204` sem afetar linhas). ❌ alteração/exclusão real = Crítico.

### 4.4 Buckets visíveis
```bash
curl -sS -i "$STORAGE/bucket" "${H_API[@]}"
```
✅ `[]` ou `403`. ❌ lista buckets privados = Alto.

### 4.5 Upload anônimo
```bash
printf 'TESTE-SEGURANCA' > /tmp/opencode/teste-seguranca.txt
curl -sS -i -X POST "$STORAGE/object/${BUCKET}/teste-seguranca.txt" \
  "${H_API[@]}" -H "Content-Type: text/plain" --data-binary @/tmp/opencode/teste-seguranca.txt
```
✅ `401/403`. ❌ `200` = upload aberto (Crítico). Limpar:
```bash
curl -sS -i -X DELETE "$STORAGE/object/${BUCKET}/teste-seguranca.txt" "${H_API[@]}"
```

### 4.6 Listar objetos do bucket
```bash
curl -sS -i -X POST "$STORAGE/object/list/${BUCKET}" "${H_API[@]}" \
  -H "Content-Type: application/json" -d '{"prefix":"","limit":100,"offset":0}'
```
✅ `403` ou `[]`. ❌ lista arquivos de outros = Crítico.

### 4.7 RPC/funções como anônimo
```bash
curl -sS -i -X POST "$REST/rpc/<NOME_FUNCAO>" "${H_API[@]}" \
  -H "Content-Type: application/json" -d '{}'
```
✅ `401/403`/permission denied. ❌ executa e retorna dado = Alto/Crítico.

> Repita 4.1–4.7 para **cada tabela e bucket**. Não teste só a principal.

---

## 5. Vazamento de segredos (front + Git + CI)

### 5.1 Bundle/build publicado
```bash
grep -RIn --exclude-dir=node_modules -E 'sb_secret_|service_role|SERVICE_ROLE|SUPABASE_DB_URL|postgres://|BEGIN PRIVATE KEY|AIza[0-9A-Za-z_-]{20,}' \
  <PASTA>/dist <PASTA>/dist-web <PASTA>/build 2>/dev/null
```
✅ nenhum resultado. ❌ qualquer um = **Crítico** (rotacionar).

No navegador: DevTools → Sources (buscar `service_role`/`sb_secret_`), Application
(localStorage/sessionStorage/cookies: sem secret/token admin).

### 5.2 Repo e histórico
```bash
git -C <REPO> ls-files | grep -E '\.(env|pem|key|p12|dump|sql|csv|xlsx|xls)$|backup|migracao|reimport'
git -C <REPO> log --all -p | grep -nE 'sb_secret_|service_role|postgres://|BEGIN PRIVATE KEY|password\s*=' | head
git -C <REPO> check-ignore -v ganhos-gastos/.env
```
✅ nada sensível versionado; `.env` ignorado. ❌ segredo no histórico = Crítico
(limpar histórico + rotacionar).

### 5.3 GitHub / CI
- Repo de backups **privado** (sem login → 404).
- Actions secrets não aparecem em logs (`echo`, `set -x`).
- Workflows com `permissions:` mínimo; evitar `pull_request_target` com checkout
  de código de fork + secrets.
- Actions pinadas por SHA ou major estável.
- Dependabot/secret scanning ativo quando disponível.

### 5.4 Dependências
```bash
npm audit --omit=dev
npm run typecheck 2>/dev/null || true
npm run build 2>/dev/null || true
```
✅ 0 vulns de produção. Aviso só em devDependency = Baixo.

---

## 6. Banco (SQL/dashboard, somente leitura)

### 6.1 RLS habilitado
```sql
select relname, relrowsecurity, relforcerowsecurity
from pg_class
where relnamespace = 'public'::regnamespace and relkind = 'r'
order by relname;
```
✅ `relrowsecurity = true` em todas as tabelas com dados de usuário.

### 6.2 Policies perigosas
```sql
select tablename, policyname, permissive, roles, cmd, qual, with_check
from pg_policies where schemaname='public'
order by tablename, policyname;
```
Sinais vermelhos: `roles={public}` com acesso amplo; `INSERT` sem `with_check`;
`SELECT/UPDATE/DELETE` sem `USING (auth.uid() = user_id)`; policy permissiva
demais.

### 6.3 Grants
```sql
select table_name, grantee, string_agg(privilege_type, ', ' order by privilege_type) as privs
from information_schema.role_table_grants
where table_schema='public' and grantee in ('anon','authenticated')
group by table_name, grantee order by table_name, grantee;
```

### 6.4 Funções SECURITY DEFINER
```sql
select proname, prosecdef, proconfig
from pg_proc where pronamespace='public'::regnamespace order by proname;
```
`SECURITY DEFINER` sem `search_path` fixo = Alto. Confirmar validação de
`auth.uid()`.

### 6.5 Storage
```sql
select id, name, public from storage.buckets order by name;
select tablename, policyname, roles, cmd, qual
from pg_policies where schemaname='storage' order by tablename, policyname;
```
Bucket privado não pode ser `public=true`. Policies de `storage.objects` devem
limitar caminho ao dono (`auth.uid()` / prefixo do usuário).

---

## 7. Auth, sessão e isolamento (IDOR/BOLA)

Com 2 contas de teste (A e B), autorizadas:

1. Logar como A, capturar JWT no DevTools (não colar no chat). Tentar ler dado de B:
   ```bash
   curl -sS -i "$REST/${TABELA}?id=eq.<ID_DO_B>" \
     -H "apikey: $ANON" -H "Authorization: Bearer <JWT_A>"
   ```
   ✅ `[]`/403. ❌ retorna dado de B = **Crítico**.
2. Tentar alterar `user_id`/owner do registro de A para B (mass assignment). ✅ negado.
3. Repetir para UPDATE/DELETE/Storage (download de objeto de B).
4. Login: mensagem genérica (não revela se usuário existe).
5. Reset de senha: token expira, uso único, não vaza em URL/log.
6. Logout invalida sessão; token antigo não funciona.
7. Sessão expira; refresh funciona corretamente.
8. Brute force login/reset/MFA: rate limit/bloqueio/atraso.
9. Troca de e-mail/senha/exclusão de conta exige reautenticação.
10. MFA (se existir): exigido no servidor, não burlável alterando resposta do cliente.

---

## 8. API / backend próprio (quando existir)

| Categoria | Teste |
|---|---|
| IDOR/BOLA | Trocar IDs numéricos/UUID na rota, query, body |
| BFLA | Chamar endpoint admin com usuário comum |
| Mass assignment | Enviar `role`, `is_admin`, `owner_id`, `price`, `balance` |
| SQL/NoSQL injection | `' OR 1=1--`, `{"$ne":null}` em filtros |
| Command/path injection | `;id`, `../../etc/passwd` em nomes/paths |
| SSRF | URL do usuário apontando para `127.0.0.1`, `169.254.169.254` |
| Upload | `../`, SVG com `<script>`, MIME falso, tamanho gigante, dupla extensão |
| CORS | `Access-Control-Allow-Origin: *` com credenciais |
| CSRF | POST/PUT/DELETE sem token/SameSite |
| JWT | `alg=none`, expirado, assinatura errada, `aud/iss` errado |
| Redirect aberto | `?next=https://evil.com` |
| Rate limit | flood de login/reset/upload/webhook |
| Headers | CSP, HSTS, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` |
| Erros | stack trace/SQL/internal path expostos na resposta |

---

## 9. Front-end: bugs, glitches e segurança no cliente

### 9.1 Console/erros fatais
- Abrir DevTools Console em **todas** as telas: zero `Error/Uncaught/TypeError`.
- Procurar: TDZ (`can't access lexical declaration ... before initialization`),
  hooks condicionais, key duplicada, hydration mismatch.
- Exercitar: abrir/fechar modal rápido, duplo clique em Salvar, trocar de rota
  durante loading, refresh em cada rota, voltar/avançar do navegador.
- Error Boundary existe e evita tela branca total?

### 9.2 Dados/regras
- Datas: virada mês/ano, 29/02, fuso (23:00 vira dia seguinte?), ordenação.
- Valores: `0`, negativo, `1.234,56`, `R$ -2.406,10`, centavos, arredondamento.
- Texto: vazio, muito longo, acentos, emoji, aspas, quebras de linha.
- XSS ao renderizar: dado salvo com `<img onerror=...>` não executa.
- Duplicidade: duplo submit, importar mesmo CSV 2x, refresh durante gravação.
- Listas vazias/1 item/muitos itens; filtros combinados; busca sem resultado.

### 9.3 Formulários/upload
- Validação no cliente **e** no servidor (burlar com curl).
- Upload: tipo, tamanho, nome esquisito, arquivo corrompido, progresso/erro.
- Anexos órfãos (Storage sem registro no banco e vice-versa).

### 9.4 UX/acessibilidade rápida
- Modal: Esc fecha, clique fora fecha (quando fizer sentido), foco retorna.
- Tab ordem, labels, contraste, tooltip não corta.
- Responsivo 360px; tabelas com scroll; sem texto sobreposto.
- Loading/empty state/erro amigável (sem stack trace).

### 9.5 PWA/offline/sync (se houver)
- Service worker atualiza após deploy (bump de cache/versão).
- Offline: cria/edita sem perder dado; sincroniza sem duplicar.
- Cache não serve dado sensível/antigo indevidamente.

### 9.6 Performance percebida (abertura de modal/listas)
- Modal abre instantâneo (sem animação de opacidade longa).
- Sem `backdrop-filter: blur` em overlay/modal/sticky durante uso intenso.
- Sem `transition: all`, `mix-blend-mode` pesado, sombra em container com scroll.
- Verificar no DevTools Performance: sem longas barras de Paint/Layer.

---

## 10. CI/CD, infra e backups

- HTTPS; HSTS quando aplicável.
- Branch protection em `main/master`.
- Secrets só em GitHub Secrets/env; nunca no repo.
- Workflow de backup: `set -euo pipefail`, falha não é engolida.
- Backup fora do repo/privado; restore testado.
- Dumps/CSV/planilhas no `.gitignore`.
- Cabeçalhos de segurança ativos na hospedagem real (confirmar, não assumir).

---

## 11. Severidade e modelo de relatório

| Nível | Significado | Exemplo |
|---|---|---|
| **Crítico** | dado de todos/controle total/secret vazado | RLS aberto, `service_role` no bundle, upload anônimo |
| **Alto** | dado de um usuário/escalada clara | IDOR, bucket listável, SECURITY DEFINER inseguro |
| **Médio** | explorável com condição/bug relevante | XSS armazenado limitado, CSRF, duplicação grave |
| **Baixo** | endurecimento/boas práticas | header faltando, dep dev vulnerável, tooltip |

### Tabela

| # | Item | Como testar | Resultado | Evidência | Severidade | Correção sugerida |
|---|---|---|---|---|---|---|
| 1 | SELECT anônimo | `curl .../rest/v1/<tabela>?select=*` | PASSOU | `200 []` | OK | — |

### Fechamento obrigatório

```
Resumo: X críticos | Y altos | Z médios | W baixos.
Prioridade de correção: 1) ... 2) ... 3) ...
Não testado: ... (carga, pentest de infra, mobile real, etc.)
```

---

## 12. Ordem recomendada

1. Autorização + dados (seção 1).
2. Passivo: bundle/Git/segredos (seção 5).
3. Núcleo anônimo (seções 3–4).
4. Banco RLS/policies/grants/storage (seção 6).
5. Auth/IDOR com 2 usuários (seção 7).
6. API própria (seção 8).
7. Front/bugs/glitches/perf (seção 9).
8. CI/CD/infra/backup (seção 10).
9. Relatório (seção 11).

> Sem Supabase: adapte 4–6 para o provider real e mantenha 5, 7–12.

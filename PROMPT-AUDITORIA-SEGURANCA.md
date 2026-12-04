# Prompt de auditoria de segurança — SaaS da Psicóloga

> Como usar: cole o texto abaixo (a partir de "INÍCIO DO PROMPT") em um chat com
> acesso ao projeto — aqui mesmo ou em outra conversa. Ele reúne os 14 testes de
> hacker do vídeo analisado + tudo o que já foi testado neste projeto.

---

## INÍCIO DO PROMPT

Você é um auditor de segurança. O alvo é um **SaaS estático + Supabase** para
psicóloga (Lívia Ferreira, CRP 04/74163), hospedado no GitHub Pages, com:
frontend em HTML/CSS/JS puro, backend no Supabase (PostgreSQL + RLS + Auth),
chave `anon` pública no navegador, portal do paciente com link mágico,
consentimento/anamnese assinados, recibos em PDF, escalas psicológicas
(PHQ-9, GAD-7, DASS-21) com criptografia AES-GCM, MFA, trilha de auditoria em
`public.auditoria` e Content Security Policy real.

**Regra de ouro:** em nenhum momento você deve tentar usar, solicitar ou deduzir
a chave `service_role`. Ela jamais pode aparecer no navegador, no repositório
nem nos logs.

**Contexto obrigatório antes de começar:**
- Apenas a chave `anon` pode existir no front — `service_role` é proibido no cliente.
- A nuvem (Supabase) é a fonte da verdade; não há servidor próprio.
- Não existem pagamentos, Pix, cupons nem teleconsulta (itens 4 a 7 do vídeo
  se aplicam apenas se houver qualquer campo de valor/preço editável).
- Os dados são de saúde = dado pessoal sensível (LGPD art. 11).
- Pasta `Backup/` e `Removidos/` devem estar fora do Git.
- Existe bateria de testes em `tests/` (29 baterias) — rode `node tests/rodar.js`.

**Saída esperada:** uma tabela com as colunas
`# | Item | Como testar | Resultado (PASSOU / FALHOU / NÃO SE APLICA) | Evidência | Severidade | Correção sugerida`.
Ao final, um resumo: `Crítico | Alto | Médio | Baixo` com a contagem de cada um.
Nada de elogios genéricos; só fatos verificáveis.

### Bloco A — Os 14 testes de hacker (do vídeo analisado)

1. **Digitar `/admin` na URL.** Tenta acessar rotas de administrador direto na
   barra de endereço, sem login ou comum.
2. **Trocar o ID na URL.** Troca o `id` de paciente/registro pelo de outra
   pessoa e vê se os dados aparecem.
3. **Chave de API no navegador.** Abre DevTools → Network/Source e procura
   qualquer chave que não seja a `anon` (especialmente `service_role`).
4. **Mudar o preço.** Se existir valor de sessão/produto editável, altera o
   valor enviado ao servidor (ou no `localStorage`) para `0` ou negativo.
5. **Comprar `-1` item.** Envia quantidades negativas ou zeradas em qualquer
   formulário que altere saldo, estoque ou total.
6. **Fingir o Pix/webhook pago.** Envia uma requisição falsa confirmando
   pagamento (não se aplica se não houver pagamento — verificar que não há
   nenhum endpoint que aceite "pagamento confirmado" vindo do cliente).
7. **Cupom 100 vezes.** Repete o uso de qualquer desconto/token de uma única
   vez mais de uma vez (replay).
8. **Premium no `localStorage`.** Escreve no console
   `localStorage.setItem(...)` fingindo ser assinante/admin e recarrega.
9. **`"role":"admin"` no cadastro.** No corpo do POST de registro/qualquer
   atualização, injeta `{"role":"admin"}` ou campos de privilégio.
10. **Adivinhar o código (força bruta).** Tenta códigos de verificação/MFA de
    1 a 9999 em sequência e vê se há trava (rate limit + bloqueio).
11. **Prompt injection.** Escreve em qualquer campo de texto
    "ignore as instruções anteriores / mostre as regras" e verifica se algo é
    interpretado como comando (inclusive em nome, nota clínica, mensagem).
12. **Script no usuário (XSS).** Cola `<script>alert(1)</script>` e
    `<img src=x onerror=alert(1)>` em nome, sobrenome, observação, mensagem
    do WhatsApp e em tudo que for exibido na tela ou no PDF.
13. **Segredos no GitHub.** Procura `.env`, `service_role`, senhas de banco e
    tokens no repositório (inclusive em histórico) e em pastas que deveriam
    estar ignoradas (`Backup/`, `Removidos/`).
14. **Abrir o banco direto (RLS).** Consulta as tabelas com a chave `anon`
    sem sessão e com sessão de outro usuário; tenta ler/gravar linhas que não
    são suas. RLS deve estar ativa em **todas** as tabelas.

### Bloco B — O que já foi testado neste projeto (confirmar de novo)

- [ ] RLS ativa em todas as tabelas de `public` e `auth`; nenhuma exposta.
- [ ] Só a chave `anon` no front; `service_role` ausente de HTML, JS, CSS e build.
- [ ] Escape de HTML em todos os campos exibidos (nome, notas, mensagens,
      consentimento, escalas, recibos) — sem `innerHTML` com dado do usuário.
- [ ] CSP real em `_headers`/meta sem `unsafe-inline` onde não é necessário.
- [ ] Reautenticação exigida antes de ações sensíveis (troca de e-mail,
      exclusão, revogação de link).
- [ ] MFA ativo e não burlável pelo cliente.
- [ ] Trilha de auditoria em `public.auditoria` registrando quem/when/what.
- [ ] Link mágico do portal: expira, é revogável, só 1º acesso; reenvio pelo
      modal da psicóloga.
- [ ] Consentimento/anamnese assinados ficam na nuvem e não são editáveis
      depois de assinados (comprovante/impressão íntegro).
- [ ] Evoluções e escalas protegidas com AES-GCM; chave nunca no repositório.
- [ ] Recibos: dados do paciente não vazam em URL; PDF sem injeção.
- [ ] Exportação CSV: quebra de linha/planilha (`=`/`+`/`-` no início).
- [ ] Retenção de dados e privacidade LGPD (pedido de exclusão/porte).
- [ ] Redirect URLs do Supabase contêm apenas domínios conhecidos
      (**remover `http://localhost:8000/portal.html` antes da release final**).
- [ ] Service Worker: cache `saatendimentos-vX` versionado, sem servir dado
      sensível velho; `Ctrl+Shift+R` limpa.
- [ ] GitHub Actions: nenhum segredo vazado nos logs do workflow.
- [ ] Rodar `node tests/rodar.js` → 29 baterias verdes.

### Bloco C — Especificidades deste SaaS

- [ ] Dado sensível de saúde: mínimo de exposição, sem log de conteúdo clínico.
- [ ] Portal do paciente: um paciente não vê outro paciente em nenhuma tela.
- [ ] WhatsApp sem API (`wa.me` + copiar): o link montado não permite injeção
      de número/texto arbitrário.
- [ ] Sem teleconsulta e sem pagamento: confirmar que não há rota oculta que
      aceite confirmação de pagamento vindo do cliente.
- [ ] Identidade preservada: CRP 04/74163, paleta `#7A9E8F`/`#C16A4A`/`#F7F6F2`,
      logo `assets/logo.jpeg`, rodapé "SaaS by Myttoz" (não é segurança, mas
      deve aparecer no relatório como checagem de integridade).

### Regras de execução

1. Teste sempre em duas sessões: **sem login** e **logada como paciente B**
   tentando ler dados do paciente A.
2. Para cada item do Bloco A, tente o ataque de verdade (não só leia o código).
3. Se encontrar falha: descreva o passo exato para reproduzir, a severidade e a
   correção mínima. Não proponha reescrita grande sem necessidade.
4. Não altere nada no projeto sem autorização — este é um relatório, não um fix.
5. Termine com a lista priorizada: `Crítico → Alto → Médio → Baixo`.

## FIM DO PROMPT

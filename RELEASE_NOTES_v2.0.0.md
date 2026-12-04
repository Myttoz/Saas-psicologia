# v2.0.0 — Portal do paciente, escalas e recibo completo

A grande atualização do sistema: o paciente passa a ter o próprio portal (com
recados, recibos e o termo assinado), o sistema ganhou escalas psicológicas e
tudo ficou bem mais rápido para abrir e rolar.

**Data:** 04/12/2026

---

## ✨ Novidades

- **Portal do paciente**: a profissional convida por e-mail, o paciente cria a
  própria senha e entra pelo site. Pela sidebar ele vê **Início**, **Recados**,
  **Recibos**, **Escalas** e **Privacidade**. O convite pode ser revogado e
  reenviado pela ficha do paciente.
- **Termo de consentimento e anamnese assinados na nuvem**: o paciente lê,
  digita o nome e assina no celular. A assinatura fica guardada no Supabase e a
  psicóloga vê o status na ficha. Tem botão **Comprovante** para imprimir ou
  salvar em PDF, e o texto muda entre *Termo de consentimento* e *Anamnese* —
  sem apagar o que a profissional já escreveu.
- **Escalas PHQ-9, GAD-7 e DASS-21**: com histórico por paciente, resultado
  cifrado (AES-GCM) e aviso de que o resultado não é diagnóstico. Também dá para
  criar **escalas próprias** de perguntas com pontuação, e as questões podem ser
  minimizadas na tela.
- **WhatsApp com 4 modelos prontos**: confirmação, lembrete, retorno e aviso de
  falta — escolhe, copia ou envia. Sem API e sem custo.
- **Recibo em PDF com assinatura**: baixa o comprovante com a assinatura
  digitada, a marca d'água e os dados da profissional (CRP `04/74163`).
- **Histórico de recibos** no portal do paciente, com o comprovante de cada um.
- **Selo "Nova resposta"** nos recados do portal e aviso quando não é possível
  marcar como lida.
- **Aviso de guarda dos registros** no prontuário, lembrando que o texto é
  cifrado e que a senha não tem recuperação.
- **Backup automático semanal** no GitHub (secret do banco) e backup local pela
  pasta `Backup/` com o atalho `backup-psi`.

## 🔧 Melhorias

- **Abre na hora**: os modais de lançamento, cadastro e edição aparecem sem
  passar por estado transparente. Tiramos o desfoque do fundo, a animação de
  abertura e as transições genéricas — o que antes travava vários segundos.
- **Rolagem fluida**: listas e tabelas rolam sem engasgar (sem sombra em
  contêiner rolável, sem filtro no hover, transições de 0,12s só nas cores).
- **Visual novo do sidebar do portal** com a mesma paleta do sistema
  (`#7A9E8F`, `#C16A4A`, `#F7F6F2`).
- Título curto na tabela de pacientes, modelo de pergunta conforme o tipo de
  escala e botão da ficha consertado na aba Escalas.
- Publicação do GitHub Pages sem erro de artefato duplicado.

## 🐛 Correções

- Trocar de paciente na aba Escalas agora atualiza a tela.
- Separador do PDF não corta mais o texto em duas linhas.
- Aviso ao salvar escala aponta para o histórico certo.
- O aviso de resposta não lida não some mais sem motivo.
- Cache do portal e do `service worker` tratam `portal.html` corretamente.

## 🔒 Segurança

- **CSP agora também no `portal.html`**: descobrimos que o GitHub Pages ignora
  o arquivo `_headers`, então o portal do paciente estava sem Content Security
  Policy na publicação. Corrigido com `<meta>` igual ao da página principal, e
  um teste novo impede que volte a acontecer.
- Auditoria de segurança completa antes desta release: **29 baterias verdes**,
  RLS ligado em 9 tabelas com 47 políticas, nenhuma `service_role` no navegador,
  escape de HTML em todos os campos, trava de força bruta (3 tentativas → 30s),
  registro de senha em PBKDF2 e proteção contra fórmula maliciosa no CSV.
- `PROMPT-AUDITORIA-SEGURANCA.md`: prompt genérico, reutilizável em qualquer
  projeto, com os 14 testes de ataque e as verificações de código.

## 🚀 Como atualizar

1. Abra https://myttoz.github.io/Saas-psicologia/ e recarregue com
   **Ctrl+Shift+R** (ou Command+Shift+R) três vezes — é o cache do aplicativo.
2. Para o portal do paciente: use o convite enviado por e-mail ou reenvie pela
   ficha do paciente.
3. Nada do que já existia foi perdido: login, MFA, RLS, AES-GCM, chave `anon`,
   WhatsApp, recibo, CRP, cores e logo continuam iguais.

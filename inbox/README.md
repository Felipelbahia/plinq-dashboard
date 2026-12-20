# Inbox — itens pendentes e contribuições

Porta de entrada para itens adiados, ideias e melhorias para este projeto.

## Como funciona
1. Arquivos seguem o padrão `inbox/NNN-<assunto>.md`.
2. Itens resolvidos movem-se para `inbox/arquivo/`, nunca são apagados.

<!-- protocolo-inbox -->
## Tipos de nota e prefixos

Regra única do kit, nunca copiada aqui: `/Users/macbookpro/Documents/IA Projects/_Plataforma/0 Padrões/docs/protocolo-inbox.md` (qual prefixo usar, nome, contador, origem no nome, isenção) e o modelo de nota `/Users/macbookpro/Documents/IA Projects/_Plataforma/0 Padrões/docs/modelo-nota-inbox.md`. Resumo: `NNN-assunto`, `GERAL-NNN` (aviso do kit), `CONTINUAR-NNN-Titulo` (sessão parou com trabalho inacabado), `MELHORIA-NNN-Titulo` (melhoria rápida, cabe numa sessão), `FUNCTION-NNN-Titulo` (implementação nova a fazer), `EXECINIT-NNN-Titulo` (pronto e testado, falta a primeira execução). Cada prefixo tem contador próprio, contando `arquivo/`; nenhum outro prefixo. Nota que vem de outro projeto leva a origem no nome (`NNN-<origem>-assunto.md`). Quem cria a nota não começa o trabalho nem commita sem pedido. Check: `python3 /Users/macbookpro/Documents/IA Projects/_Plataforma/0 Padrões/.agents/scripts/check_inbox.py .` (só avisa; notas abertas antes de 2026-12-03 são isentas).
<!-- protocolo-inbox -->

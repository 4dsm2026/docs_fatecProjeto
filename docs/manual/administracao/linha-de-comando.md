---
sidebar_position: 6
title: Linha de comando (wf)
---

# Linha de comando do servidor (`wf`)

Algumas tarefas de conta não têm tela no portal, ou precisam funcionar mesmo quando ninguém consegue entrar nele. Para isso, o servidor tem o comando **`wf`**.

:::info Quem pode usar
Só quem tem acesso SSH ao servidor de produção, ou seja, quem cuida da infraestrutura. Quem não tem esse acesso pede a uma dessas pessoas.
:::

## Quando usar

| Situação | Comando |
|---|---|
| Alguém da equipe esqueceu a senha e o e-mail de recuperação não chega | `wf senha definir <email>` |
| Passar uma senha provisória, que a pessoa troca ao entrar | `wf senha definir <email> --trocar-no-login` |
| Conta bloqueada por senhas erradas e a pessoa não pode esperar os 15 minutos | `wf usuario desbloquear <email ou RA>` |
| Pessoa saiu da equipe ou a conta não deve mais entrar | `wf usuario desativar <email>` |
| Reativar uma conta desativada | `wf usuario ativar <email>` |
| Suspeita de que alguém está usando a conta de outra pessoa | `wf sessoes encerrar <email ou RA>` e depois `wf senha definir` |
| Suspeita de acesso indevido em várias contas | `wf sessoes encerrar todos` |

## Como rodar

Do seu computador, conecte ao servidor e rode o comando de uma vez. O `-t` é necessário para a senha poder ser digitada:

```bash
ssh -t <usuario>@<servidor> wf ajuda
```

O usuário é identificado pelo **e-mail** (pessoal ou educacional) ou pelo **RA**.

### Definir uma senha

```bash
ssh -t <usuario>@<servidor> wf senha definir coordenacao@exemplo.com
```

```text
Usuário: Coordenação <coordenacao@exemplo.com> (BACKOFFICE)
Senha nova:
Repita a senha:
Senha de Coordenação <coordenacao@exemplo.com> (BACKOFFICE) alterada. Não será pedida troca no próximo login. 1 sessão(ões) encerrada(s).
```

- A senha **não aparece na tela** enquanto é digitada e **não fica no histórico** do terminal.
- Ela segue a mesma regra do portal (8 caracteres, maiúscula, minúscula, número e símbolo). Para **contas da equipe**, que veem os dados de todos os alunos, o mínimo é **12 caracteres**.
- O comando também zera o bloqueio por senhas erradas e desconecta a pessoa de todos os aparelhos.

:::tip Senha provisória
Ao passar uma senha para outra pessoa, use `--trocar-no-login`. Assim ela é obrigada a criar a própria senha no primeiro login, e a senha que você conhece deixa de valer.
:::

### Desconectar todo mundo

```bash
ssh -t <usuario>@<servidor> wf sessoes encerrar todos
```

O comando pede que você digite `todos` para confirmar. Todos os usuários terão de entrar de novo.

## O que saber

- **Desconectar não é instantâneo.** Encerrar sessões impede que o acesso seja renovado; o acesso que a pessoa já tem vale por mais alguns minutos, até expirar.
- **Nada é apagado.** Desativar uma conta só impede o login; os chamados e o histórico continuam lá.
- **O último administrador ativo não pode ser desativado.** Ative outro antes.
- **Tudo fica registrado.** Cada comando grava na auditoria quem rodou, o quê e em qual conta. A senha nunca é gravada.
- **Nunca mande senha por chat ou e-mail.** Se precisar passar uma, use uma provisória com `--trocar-no-login` e avise a pessoa por outro canal.

## No ambiente de desenvolvimento

Com o backend rodando localmente, o mesmo comando funciona com `pnpm wf`, usando o banco do seu `.env`:

```bash
cd backend_fatecProjeto
pnpm wf ajuda
pnpm wf usuario desbloquear admin@example.com
```

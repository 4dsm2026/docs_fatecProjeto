---
sidebar_position: 7
title: Segurança do servidor
---

# Segurança do servidor

Esta página resume, em linhas gerais, como o servidor de produção é protegido e o que fazer quando algo parece errado. Os detalhes de configuração ficam no repositório de infraestrutura, que é privado.

## Como o sistema é isolado

O portal roda em partes separadas: o **site** (o que aparece no navegador), a **API** (as regras e os dados) e o **banco de dados**. Cada parte tem só o acesso de que precisa:

- **O site não acessa a internet.** Ele só conversa com a API. Se alguém conseguir executar código nele, não consegue baixar programas nem mandar dados para fora.
- **O site não pode alterar os próprios arquivos.** Tudo que ele grava é temporário e some ao reiniciar.
- **O banco de dados não fica exposto na internet.** Só a API fala com ele.
- **Cada parte tem limite de memória, processador e processos**, e roda sem privilégios de administrador do sistema.
- **Só o necessário fica aberto para fora:** o acesso ao portal e o acesso SSH de quem cuida da infraestrutura.

## Contas e senhas

- Senhas são guardadas com **hash** (nunca em texto), e a política exige 8 caracteres com maiúscula, minúscula, número e símbolo. Contas da equipe devem usar **12 ou mais**.
- Depois de **5 senhas erradas seguidas**, a conta fica bloqueada por 15 minutos.
- O acesso dura poucos minutos e é renovado automaticamente. Ao sair, trocar a senha ou ter as sessões encerradas, a renovação deixa de funcionar.
- As **senhas de demonstração** publicadas neste manual valem **só para as contas de demonstração**. Nenhuma conta real deve usá-las.
- Ações sensíveis (login, troca de senha, mudança de papel, comandos do `wf`) ficam na **auditoria**.

## Atualizações

- Cada nova versão é testada antes num **ensaio**: uma cópia do sistema com uma cópia do banco, que não envia e-mails. Só depois ela substitui a produção.
- Há **backup do banco** antes de cada atualização, e a versão anterior pode ser restaurada.
- As dependências do código são revisadas com `pnpm audit`, e as vulnerabilidades encontradas viram issues.

## Se algo parecer errado

Sinais de alerta: o portal muito lento sem motivo, logins que ninguém reconhece, senhas que pararam de funcionar, e-mails estranhos enviados pelo sistema.

1. **Não apague nada.** Logs e arquivos ajudam a entender o que aconteceu.
2. Avise quem cuida da infraestrutura.
3. Se houver suspeita de conta invadida, encerre as sessões e troque a senha com o [`wf`](./linha-de-comando.md).
4. Vulnerabilidades no código devem ser relatadas **em particular**, pela aba **Security → Report a vulnerability** do repositório no GitHub, e não em issues públicas.

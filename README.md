# ♜ SIAE · Bolsa Família

Página para conferir o cadastro do **Programa Bolsa Família** entre o
**SIGEDUC** e o **Sistema Presença**. Ela faz parte do SIAE (Sistema
Integrado de Apoio Escolar) e serve a qualquer escola.

Ela apoia o SIGEDUC e o Sistema Presença e não os substitui: o registro
oficial continua nesses sistemas.

## O que ela faz

- Cruza a base do SIGEDUC com o relatório do Sistema Presença e monta a
  lista de trabalho: quem acertar no SIGEDUC, quem pedir no Presença e quem
  cobrar da escola de origem.
- Mostra quem está abaixo do limite de frequência (75% ou 85%) ou perto dele.
- Agrupa as famílias: irmãos e rede familiar.
- Monta o **lote do Presença**, com a frequência do SIGEDUC.

## Como usar

1. Abra a página.
2. Solte os arquivos na tela **Arquivos**, todos de uma vez. Na página, cada
   arquivo que falta tem o botão **📋 Como baixar**, com o passo a passo.

   | Arquivo | Onde baixar |
   | --- | --- |
   | Base (obrigatória) | SIGEDUC → Estudantes → Consulta Avançada de Estudantes → Gerar Planilha com Dados Discente. **Só a sua escola**: a da rede inteira é recusada. |
   | Relatório de frequência (obrigatório) | Sistema Presença → Relatório → Registro da Frequência → Pesquisar → olho (coluna Ação) → Gerar CSV → Atualizar até o ✓ → baixar. **Solte o .zip como veio.** |
   | Frequência mensal, 1 por mês | SIGEDUC → Diário de Classe → Relatório de Frequência Mensal dos Estudantes → Gerar Planilha |
   | Justificativas | SIGEDUC → Relatórios → Relatórios de Pendências → Relatório de Justificativas de Baixa Frequência → Buscar, espere a lista → Gerar Planilha |
   | Transferidos (opcional) | SIGEDUC → Estudantes → Consulta de Estudantes Transferidos → Tipo de Transferência em branco → Gerar Planilha |

3. Siga as telas, de cima para baixo.

O nome da escola vem da base do SIGEDUC. Nada da escola fica no código.

**Esta versão vale para o ano letivo de 2026.** Ela usa o calendário do Bolsa
Família de 2026 e recusa bases de outro ano.

**Calendário da escola:** a página não tem o calendário da sua rede. Os dias
letivos são contados de segunda a sexta, sem os feriados nacionais. Essa conta
só decide quem registra a frequência de quem chegou ou saiu no meio do
período. Quando ela é usada, a página diz "conta aproximada". Se a diferença
for de poucos dias, confira no calendário da escola.

Para ver a página funcionando sem dados reais, clique em **Ver um exemplo
com dados inventados**, no fim da tela Arquivos.

## Privacidade

- **Os dados não vão para a internet.** A página é baixada uma vez. Os
  arquivos que você solta são lidos no seu navegador, e uma regra de
  segurança (CSP) bloqueia qualquer envio.
- **Os arquivos não ficam guardados.** Eles somem quando você fecha a página.
- Fica guardado, só no seu navegador, o que você digita: status, data,
  anotações, o relato do 20a e o histórico de uso do módulo experimental.
  Para apagar: tela **Privacidade** → **Apagar tudo**.
- O CPF do responsável junta as famílias, mas nunca aparece e nunca é guardado.
- Num computador de uso comum, apague tudo ao terminar.
- Não mande a ninguém um CSV ou uma impressão com dados de estudantes.

## 🧪 Módulo experimental: copiar e lançar

O lançamento automático da frequência no Sistema Presença, com o favorito
**Assistente do Presença**, está **em teste**.

- Ele começa desligado. Para ligar, são 3 telas: o que ele faz e os riscos,
  os compromissos de acompanhamento e a confirmação.
- A ativação vale até fechar a página.
- O uso deve ser acompanhado por quem lança e pela coordenação. Confira no
  Presença tudo o que for lançado.
- Cada ativação, cópia do lote e desligamento fica no histórico de uso da
  tela Lote do Presença, no computador onde aconteceu.
- O favorito não tem dados de estudantes. Ele lê o lote da área de
  transferência e salva no Presença o que bate com o lote. Na dúvida, ele
  para e diz o motivo. **Esc** para tudo.

## Publicar no GitHub Pages

Esta pasta já está pronta: `index.html` é a página inteira, num arquivo só.

1. Crie um repositório e envie os arquivos desta pasta (`index.html`,
   `README.md` e `.nojekyll`).
2. No repositório: **Settings → Pages → Build and deployment → Deploy from a
   branch**. Escolha a branch principal e a pasta `/ (root)`. Salve.
3. Em alguns minutos, o endereço aparece na mesma tela.

Para atualizar, troque o `index.html` pelo novo.

---

♜ SIAE · Sistema Integrado de Apoio Escolar. A escola em dia.
Desenvolvido por Ytalo Simôa ([@simoaweb](https://instagram.com/simoaweb)).

# Captação

Captação de pessoas interessadas em terapia para um terapeuta, e a entrega dessas
pessoas a ele pelo WhatsApp. O objetivo do contexto é a consulta marcada, não o
contato feito.

## Language

**Terapeuta**:
O profissional que atende as consultas e para quem os leads são entregues. Há um
só neste contexto.
_Avoid_: profissional, psicólogo, terapeuta responsável, **cliente**

**Visitante**:
Pessoa que chega à captação sem ser conhecida do terapeuta e sem qualquer vínculo
prévio. Deixa de ser visitante no instante em que manifesta interesse.
_Avoid_: usuário, visita, lead (antes de manifestar interesse)

**Lead**:
Visitante que manifestou interesse em consulta e cujo contato o terapeuta
consegue retomar. É o que a captação produz.
_Avoid_: contato, interessado, prospect, paciente, **cliente**

**Paciente**:
Pessoa que já tem consulta marcada ou em curso com o terapeuta. Um lead vira
paciente ao marcar. _(O caminho de volta — paciente que procura de novo conta
como lead? — está em aberto: `docs/discovery/captacao-de-leads.md` › Q3.)_
_Avoid_: cliente, atendido

**Consulta**:
O encontro de terapia entre o terapeuta e um paciente. É o desfecho que a
captação persegue.
_Avoid_: sessão, atendimento, agendamento, horário

**Captação**:
O trajeto inteiro de tornar visitante em lead e entregá-lo ao terapeuta. Nomeia o
contexto, não uma tela nem uma campanha.
_Avoid_: funil, aquisição, marketing, conversão

### Uma nota sobre "cliente"

A palavra tem dois donos neste projeto e por isso não é usada para nenhum: o
terapeuta é o *cliente* de quem constrói o produto, e a pessoa em terapia é o
*cliente* no vocabulário de parte da área. Escreva **terapeuta** ou **lead** /
**paciente** — nunca "cliente" — em regra de negócio, issue, código ou teste.

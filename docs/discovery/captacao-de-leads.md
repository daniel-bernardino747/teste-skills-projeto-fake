# Captação de leads para consulta

> **Aviso sobre a base deste documento.** Todo o material disponível foi um
> briefing de três frases, repassado por quem falou com o cliente. As regras
> abaixo são as poucas que o briefing realmente afirma; tudo o que exigiria uma
> escolha nossa está em `## Open`, não decidido. A proporção entre as duas seções
> é o retrato honesto do que ainda não se sabe.

## Business rules

**BR-1 — Interesse manifestado vira lead**
Todo visitante que manifesta interesse em consulta deve resultar em um lead
identificável para o terapeuta — alguém que ele consegue contactar de volta.
Visita sem manifestação de interesse não é lead.
_Source_: briefing — "landing page de captação... captar e receber mais leads".

**BR-2 — O lead chega ao terapeuta pelo WhatsApp**
O WhatsApp é o canal por onde o terapeuta toma conhecimento do lead. Um lead que
exista em algum registro mas não chegue ao WhatsApp dele não cumpre a regra.
_Source_: briefing — "receber mais leads no whatsapp".

**BR-3 — Todo lead pertence a um único terapeuta**
Não há distribuição, fila ou roteamento entre profissionais: existe um
destinatário só. _(Confirmar — ver Open Q7.)_
_Source_: briefing — "Meu cliente é um terapeuta" (singular).

**BR-4 — O desfecho que conta é a consulta, não o contato**
A captação só cumpre seu objetivo quando o interesse vira consulta de terapia
marcada. Volume de contato sem consulta agendada não é sucesso.
_Source_: briefing — "landing page de captação **para agendar consulta** de terapia".

**BR-5 — Virar lead não exige cadastro nem identificação prévia**
O visitante chega sem conta, sem login e sem vínculo anterior com o terapeuta.
Nada pode exigir autenticação antes de o interesse ser registrado.
_Source_: decorre de "landing page de captação" — página pública de entrada, cuja
premissa é que quem chega ainda não é conhecido.

## Use cases

**UC-1 — Visitante manifesta interesse em consulta**
1. O visitante chega à página sem ser conhecido do terapeuta.
2. Ele toma conhecimento do que o terapeuta oferece.
3. Ele manifesta interesse em consulta, deixando meio de contato ou iniciando o contato ele mesmo.
4. O interesse passa a existir como lead endereçado ao terapeuta (BR-1).
- **Alternative**: o visitante manifesta interesse mais de uma vez — ver Open Q3.
- **Alternative**: o visitante manifesta interesse por alguém que não é ele (um familiar buscando terapia para outra pessoa) — ver Open Q6.
- **Fails when**: o interesse não chega ao terapeuta (BR-2 quebrada) e o lead se perde sem que ninguém saiba que existiu — ver Open Q9.

**UC-2 — Terapeuta recebe o lead e o converte em consulta**
1. O lead chega ao WhatsApp do terapeuta (BR-2).
2. O terapeuta lê quem é a pessoa e o que ela quer.
3. Ele decide se atende esse caso.
4. Ele e a pessoa acordam data e horário.
5. A consulta fica marcada — o objetivo de BR-4 é cumprido.
- **Alternative**: o terapeuta não atende esse caso (fora da especialidade, fora da faixa de preço, fora da modalidade) e precisa recusar ou encaminhar — ver Open Q6.
- **Alternative**: a pessoa some entre o passo 1 e o 4 — quem persegue, e por quanto tempo? Ver Open Q10.
- **Fails when**: o terapeuta não consegue distinguir esse lead dos demais no WhatsApp e ele se perde na caixa de entrada.

## Open — needs the client

- **Q1 — O lead é uma mensagem que a pessoa envia, ou um registro que o sistema
  entrega?** Esta é a bifurcação mais cara do projeto. "Receber leads no
  WhatsApp" comporta dois desenhos incompatíveis: (a) a página só empurra a
  pessoa para uma conversa no WhatsApp e o lead *é* a mensagem que ela manda; ou
  (b) a página coleta os dados e o sistema entrega o lead ao terapeuta via
  WhatsApp. As duas diferem em custo, em integração e em quanto o terapeuta sabe
  antes de responder. _Bloqueia BR-2, UC-1 e UC-2 inteiros._

- **Q2 — O que o terapeuta precisa saber sobre a pessoa antes de responder?**
  Nome e telefone bastam, ou ele precisa de algo (o que a pessoa procura,
  modalidade, disponibilidade) para decidir se atende? Cada campo a mais reduz
  quantas pessoas completam. _Bloqueia BR-1 (o que constitui um lead) e o passo 3
  de UC-2._

- **Q3 — Segunda vez: a mesma pessoa volta e manifesta interesse de novo.** É um
  lead novo, ou o mesmo lead? Se ela já é paciente ativo, ainda vira lead?
  _Bloqueia BR-1 e a primeira alternativa de UC-1._

- **Q4 — "Agendar consulta" significa marcar horário na página, ou abrir
  conversa?** BR-4 diz que o desfecho é a consulta marcada, mas não diz onde ela
  é marcada. Se for na página, aparece agenda, disponibilidade e confirmação —
  outro projeto, outra ordem de grandeza. Se for no WhatsApp, a página só precisa
  levar até a conversa. _Bloqueia BR-4 e os passos 4–5 de UC-2._

- **Q5 — O lead precisa ficar registrado em algum lugar além do WhatsApp?** Se a
  única memória for a conversa, não existe como responder "quantos leads
  chegaram este mês" — e o próprio pedido do cliente é *mais* leads, o que
  pressupõe contar. _Bloqueia BR-1 e Q11._

- **Q6 — O terapeuta atende quem?** Online ou presencial, adulto ou infantil,
  abordagem, faixa de preço, convênio. Duas consequências: a página precisa
  afastar quem ele não atende (senão "mais leads" vira mais trabalho de recusa),
  e o terapeuta precisa de um caminho para recusar. _Bloqueia a alternativa de
  UC-2 e o passo 2 de UC-1._

- **Q7 — É mesmo um terapeuta só, hoje e daqui a um ano?** Se ele tem ou pretende
  ter uma clínica, sócios ou supervisionados, BR-3 muda de "um destinatário" para
  "distribuição entre profissionais" — e isso não é um ajuste, é outro modelo.
  _Bloqueia BR-3._

- **Q8 — Dados de saúde mental e publicidade profissional.** Quem procura
  terapia expõe dado sensível pela LGPD já ao manifestar interesse; e a
  divulgação de serviço psicológico tem regras próprias do conselho (registro
  profissional visível, o que pode e não pode ser prometido). Precisamos saber o
  registro do profissional e o que ele pode afirmar na página. _Bloqueia BR-1 e
  BR-5 — o que é lícito guardar, por quanto tempo e com qual consentimento._

- **Q9 — O que a pessoa deve ver quando falha?** Se o WhatsApp não abre, se ela
  está no computador sem o app, se o envio não completa — ela desiste em
  silêncio e ninguém fica sabendo. _Bloqueia o "fails when" de UC-1._

- **Q10 — Quem persegue o lead que esfria, e por quanto tempo?** A pessoa
  manifesta interesse, o terapeuta responde, ela some. Existe follow-up, ou o
  lead morre ali? _Bloqueia a segunda alternativa de UC-2._

- **Q11 — O que o cliente entende por "mais leads"?** Mais do que quanto? Ele tem
  hoje algum número, ou alguma fonte de captação já rodando? Sem a linha de base,
  não existe forma de dizer se o projeto funcionou. _Bloqueia BR-4 — é o critério
  de sucesso do entregável inteiro._
